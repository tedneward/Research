title=Emlang
tags=language, event modeling, dsl
summary=A text-based DSL for Event Modeling that lets you write event models in YAML.
~~~~~~

[Website](https://emlang-project.github.io/) | [Source](https://github.com/emlang-project/emlang)

Emlang is a text-based DSL for Event Modeling that lets you write event models in YAML. It's also a complete toolchain that validates syntax and generates HTML diagrams.

Event Modeling traditionally uses walls and visual tools for collaborative workshops. Emlang complements these practices by letting you maintain models as code. This helps to document existing systems, to write normalized specs, or when text-based workflows fit better. See the language specification for the full syntax.

## Examples

### User Registration with Test

```
slices:
  # A customer creates an **account**.
  # This comment shows in the diagram.
  User registration:
    steps:
      - t: Customer / Registration form     # trigger on the Customer swimlane
      - c: Register user                    # command
        props:                              # free-form properties
          email: string
          password: string
      - e: User / User registered           # event on the User swimlane
        props:
          userId: uuid
          email: string
          registeredAt: datetime
      - v: User profile                     # view (read model)
    tests:
      # The email is checked *before* the account is created.
      Email must be unique:                 # Given-When-Then test
        given:
          - e: User / User registered
            props:
              email: joe@example.com
        when:
          - c: Register user
            props:
              email: joe@example.com
        then:
          - x: Email already in use         # exception
```

#### Multiple paths with timelines

```
slices:
  Search books:
    - t: Member / Catalog
    - c: Search books
    - e: Search / Books searched
  Borrow book:
    steps:
      - t: Member / Catalog
      - c: Borrow book
      - e: Loan / Book borrowed
    tests:
      Only available copies:          # shown once, under its first timeline
        given:
          - e: Loan / Book borrowed
        when:
          - c: Borrow book
        then:
          - x: No copy available
  Return book:
    - t: Member / My loans
    - c: Return book
    - e: Loan / Book returned
  Send reminder:                      # processor pattern
    - e: Loan / Loan overdue
    - t: Library / Reminder job
    - c: Send reminder
    - e: Loan / Reminder sent
  Rate book:                          # named by no timeline: drawn last
    - t: Member / My loans
    - c: Rate book
    - e: Rating / Book rated

timelines:
  # The member returns the book on time.
  Happy path:
    - Search books
    - Borrow book
    - Return book
  Late return:                        # shares its first slices
    - Search books
    - Borrow book
    - Send reminder
    - Return book
```

