title=Skipper
tags=distribution, jvm, durable, workflow
summary=Durable workflow execution for the JVM.
~~~~~~

[Website](https://skipper.airbnb.tech/) | [Source](https://github.com/airbnb/skipper)

Build reliable agent orchestration and business workflows in plain Java or Kotlin. Skipper handles durable state, retries, and recovery, without a separate orchestration cluster.

Some workflows require **durable execution**: once started, they must be guaranteed to reach a terminal state. A payment. An order. A multi-step approval. Skipper makes that guarantee hold in spite of crashes, deploys, and flaky downstreams.

Skipper is a library you add to a service you already run. There is no control plane to stand up, no cluster to keep alive, and no new datastore to own — workflow state is checkpointed to the database you already have.

## [A workflow is just a class](https://github.com/airbnb/skipper#a-workflow-is-just-a-class)

```
class CheckoutWorkflow : Workflow() {
  private val payments = actions<PaymentActions>()
  private val email = actions<EmailActions>()

  @StateField var reviewCleared: Boolean? = null

  @WorkflowMethod
  suspend fun checkout(order: Order): Receipt {
    if (order.total > 1_000) {
      // Hibernate until a human decides — up to a day — holding no thread and
      // polling nothing. Survives deploys and restarts while it waits.
      val reviewed = waitUntil({ reviewCleared != null }, Duration.ofDays(1))
      if (!reviewed || reviewCleared != true) return Receipt.declined(order)
    }

    // Checkpointed once it completes, so a resume skips it. Delivery is at-least-once —
    // keep actions idempotent.
    val charge = payments.charge(order)
    // Retried on failures you classify as transient, per the retry policy you set.
    email.sendReceipt(order, charge)
    return Receipt(charge.id)
  }

  // Wakes the waiting workflow from the outside: an API handler, a queue consumer, a human.
  @SignalMethod
  fun clearReview(cleared: Boolean) {
    reviewCleared = cleared
  }
}
```

No retry loop, no state machine, no queue plumbing, and no scheduled job of your own polling for approvals. Completed steps are checkpointed, so a resumed workflow picks up where it stopped.

Starting one is a call from your API handler, a queue consumer, anywhere:

```
val factory = runtime.workflowFactory.get()

// The workflow id is the idempotency key: the same id never starts a second instance,
// it joins the one already running.
val checkout = factory(CheckoutWorkflow::class.java, "order-${order.id}")
val receipt = checkout.checkout(order)

// Later, from another request — the same id hands you the live instance to signal.
factory(CheckoutWorkflow::class.java, "order-${order.id}").clearReview(true)
```

## How it works

-   **Your replicas are the workers.** Every replica of your service runs Skipper's scheduler. There is no worker fleet to deploy and no task queue to size: work is claimed from the shared store by lease, so replicas need no coordination with each other.
-   **State is a snapshot, not an event log.** A workflow's state and each action's result live in a row, which is why they should stay small.
-   **Workflow methods must be deterministic.** Skipper re-runs the method and skips the steps it has already checkpointed, so the code has to take the same path twice — clocks, randomness, and I/O belong in actions, not in the workflow.