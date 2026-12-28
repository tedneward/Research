title=AI Glossary
tags=ai, glossary
summary=A collection of terms and definitions around artificial intelligence.
~~~~~~

#### Agent
(1) There are a lot of uses of the term ‘agent’ but in this specific area of AI and LLMs, an Agent is a process that has access to an LLM but also access to run time and tools or APIs. You can think of it this way — an LLM can produce code for you but an Agent can write the code and execute it.

(2) The term comes from Reinforcement Learning (RL), where an agent is simply a function that takes an observation as input and returns an action. The environment takes that action and returns a new observation, and the loop repeats. That loop is still at the core of how LLM agents work. 

In the LLM world, the term has expanded. An agent is a model plus everything around it that lets it act, not just respond. It turns raw text generation into something that can act in a loop. It takes in information, decides what to do, and acts on the results.

Take a coding agent as a concrete example. The system prompt, tool descriptions, and the output format the model follows form the scaffolding. The loop that calls the model, handles its tool calls, and decides when to stop is the harness. At training time, the harness also runs many of these loops in parallel and feeds the results back to update the model. 

[![Agent diagram showing Harness, Scaffold, and Model as components inside Agent, with Sub-agent below](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/agent-glossary/agent-diagram.png)](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/agent-glossary/agent-diagram.png)

In the community, it's usually put as **Agent = Model + Harness** ([@Vtrivedy10](https://x.com/Vtrivedy10/status/2031408954517971368) and [Will Brown's tweet](https://x.com/willccbb/status/2049844685095715289) for reference). If you're not the model, you're the harness.

When people talk about products like Claude Code, Codex, or Cursor, they're referring to a specific harness built on top of a specific model, designed and optimized together. Two products using the same underlying model can feel completely different because their harnesses make different choices. And swapping a better model into the same harness also changes the experience. The model, the harness, and the product are three different things. -- [Source](https://huggingface.co/blog/agent-glossary#agent)

#### Agent Skill
An agent skill is a predefined capability or behavior that an AI agent uses to accomplish specific tasks like searching the web, writing code, sending emails, or reading files. Skills give agents a structured way to interact with tools, APIs, or data sources, making them more reliable and reusable across workflows. Think of them as modular “superpowers” you can plug into an agent.

At a minimum, skills are just folders the agent reads, containing logic, instructions, assets, templates, and more. Most of today’s state-of-the-art agent apps let you create your own custom skills.

#### Agent Tool
A tool is a function (code) that an AI agent can execute when it decides to. That’s why each tool has a name and a description, which influence when the model chooses to use it (for example, “Use this function to pull the latest tickets from a Jira project”).

Besides the name and description, the function contains the code that the AI agent runs with the required arguments. For example, the agent could call:

        jira_fetch_tickets(project="AI", limit=10)

Tools are also components that power MCP servers. In Open WebUI project, users can even write custom Python tools that agents can invoke.

#### Artificial General Intelligence (AGI)
It means AI that performs and has all the capabilities that a human has — deep general knowledge on a lot of things, the ability to dynamically improve via usage, abilities to learn and acquire new skills. This is the realm of science fiction and alarmist views on AI.

#### AI Agent
An AI agent is a software system powered by LLMs that performs tasks, answers questions, and automates processes for users. They can range from simple chatbots to advanced digital or robotic systems capable of running complex workflows autonomously. Key features include planning, using tools, perceiving their environment, and remembering past interactions, which help them improve performance over time.

#### Bot
I use this term synonymously with an Agent, though I believe Bot is a more generalized version of the concept whereas an Agent has a specific meaning. You will hear this term often in names of things / frameworks.

#### Bounding box and coordinates
To provide attribution to a specific sentence or paragraph within a document, a RAG system needs to be able to assign some kind of value to each content chunk. This is done through bounding box/coordinate values. The RAG system’s computer vision model analyzes the layout of a document and assigns each chunk a coordinate value. These coordinates are stored as metadata within a vector database. When the LLM delivers a response, it retrieves the coordinates of the source chunk, so a link to the source chunk (attribution) can be added to the response.

This concept is also referenced in the realm of object detection, a technique used in computer vision. Object detection models receive an image as input and output coordinates of the bounding boxes and associated labels of the detected objects. An image can contain multiple objects, each with its own bounding box and a label (e.g. it can have a car and a building), and each object can be present in different parts of an image (e.g. the image can have several cars). This task is commonly used in autonomous driving for detecting things like pedestrians, road signs, and traffic lights. Other applications include counting objects in images, image search, and more.

#### Cognition
Awareness of the world / environment around an AI / Agent / Model.

#### Collaborative AI
A paradigm for building AI by uniting multiple AI models/engines in a way that they can work together for a single goal.

#### Context Engineering
It is the practice of designing what goes into the agent's context window: what the model sees at each step, including the system prompt, tool descriptions, conversation history, and retrieved knowledge. As the model runs, previous turns shape what goes into future calls, and the harness actively manages this throughout the run. It applies at both training and inference, but the cost of getting it wrong is very different.

At training, what the model sees shapes what gets learned. Get it wrong and you're retraining. At inference, it's just text: you can change a prompt and redeploy. The [HF Context Engineering Course](https://huggingface.co/learn/context-course/en/unit0/introduction) covers this in depth.

Memory is part of this picture. **Short-term memory** is what stays in the context window during a single run like the conversation history, tool results, previous reasoning. **Long-term memory** persists across sessions, stored externally and retrieved on demand, then injected back into context when relevant. -- [Source](https://huggingface.co/blog/agent-glossary#context-engineering)

#### Context Window
(1) The amount of input that can be fed into an LLM. The window length is measured in tokens — the fragments of text that LLMs use to break down words for more understandability. [Read more.](https://medium.com/@crskilpatrick807/context-windows-the-short-term-memory-of-large-language-models-ab878fc6f9b5)

(2) The context window is the number of tokens an LLM can process as input or generate as output. Input and output limits are usually different, with the input capacity typically much larger than the output. For example, GPT-4o has an input limit of 128.000 tokens and an output limit of 16.384 tokens.

#### Digital Twin
Digital twins are virtual representations of assets, people, or processes and their environments that simulate strategies and optimize behaviors. In the CPaaS space, this usually refers to AI agents that mimic people using audio and video modalities.

#### Embedding
This is a powerful concept and enabling technology for AI powered applications. Embeddings are representations of text as numbers. These numbers have meaning though — a car and a truck will be mathematically closer than a car and a tree.

#### Embedding Model
An embedding model is a machine learning model trained to convert input text into numerical vectors, which can then be used for vector similarity search. Embedding models are a key part of the RAG (Retrieval-Augmented Generation) pipeline, as they transform user questions into vector representations.

#### Ethical AI
The growing field related to both policy and technical governance around AI with the intention of reducing harm.

#### Fine Tuning
(1) The process of creating specialized model by starting with an existing, trained model and running a short training cycle with task specific input.

(2) Fine-tuning is the process of modifying a language model’s neural network using your own data. It’s different from simply adding documents to a conversation or adjusting prompts, which don’t change the model’s underlying structure (see RAG for an alternative approach).

#### Generative AI (GenAI)
The class of AI solutions around creating content of some sort. The current major areas are text and image generation.

#### GPU
(1) This stands for Graphical Processing Unit. This is the hardware component that has made the creation of modern AI models possible. GPUs allow for millions of simultaneous computations but are often limited by the amount of data that can be stored in memory (VRAM).

(2) GPUs, or graphics processing units, power LLMs and SLMs (small language models). Historically, computers were powered solely by CPUs, but in the last couple of decades, computer engineers realized GPUs were more efficient at certain computing tasks — not just producing graphics, as the name implies, but also tasks related to AI. As their usage has skyrocketed, GPUs — made by companies like NVIDIA — have consumed more and more energy and require more cooling methods, which can have major negative effects on the environment. Pryon’s proprietary set of LLMs and SLMs use less GPU resources than many competing language models, making Pryon RAG Suite an energy-efficient way to deploy generative AI at enterprise scale.

#### Hallucination
The phenomenon in which AI seemingly makes up reality — either real world facts or facts from an interaction like details from a chat history.

#### Harness
Harness is the execution layer inside the agent. It calls the model, handles its tool calls, decides when to stop. The harness is what makes the agent run. Scaffolding, defined above, is what the model works from: its instructions, its tools, its format.

#### Harness engineering
The discipline of designing the harness layer well. It includes deciding when the agent should stop, how errors get handled, and what guardrails keep it on track. It applies at both training and inference. [Addy Osmani's piece](https://www.oreilly.com/radar/agent-harness-engineering/) and [OpenAI's account of building with Codex](https://openai.com/index/harness-engineering/) both cover this from the inference side. At evaluation time, the same pattern shows up as an **eval harness**. Instead of collecting training data, it runs a fixed set of scenarios at a model checkpoint and records metrics rather than updating weights. Some frameworks use **orchestrator** for a higher-level controller that coordinates work across multiple agents. Unlike a harness, which drives a model through its execution loop, an orchestrator manages agents as units, each running their own harness (see [Sub-agents](https://huggingface.co/blog/agent-glossary#sub-agents) below). -- [Source](https://huggingface.co/blog/agent-glossary#harness)

#### Hybrid Search
Hybrid search combines the strengths of vector search and traditional full-text search to improve the relevance of retrieved results. Vector search captures the semantic meaning of queries, matching based on context and intent, while full-text search ensures precise keyword matches. By blending these approaches, hybrid search increases the likelihood of retrieving the most relevant documents, even when queries are vague or phrased differently from the source content. This boosts the accuracy of retrieval and enhances the overall effectiveness of the RAG (Retrieval-Augmented Generation) pipeline.

#### Inference
This simply means “using” a model, as opposed to creating or training it.

#### Inference Engine
The inference engine speeds up generation by optimizing graphics processing unit (GPU) usage. It increases computational speed by applying algorithms like PagedAttention to manage the key value (KV) cache and continuous batching for optimized request scheduling.

#### Inference Server
Manages the queue of users waiting for service and handles external network traffic. The inference server’s job isn't to perform intensive computation; it's to handle the communication protocol that gets data in and out of the system.

#### Large Language Model (LLM)
(1) This is a specific type of AI model which has been trained to generate text. These models are called “large” because they consist of billions of parameters which allow them to understand very complex and nuanced elements of natural language. _Examples_: GPT, Bard, Claude, LLaMa. 

(2) An AI model within the deep learning spectrum, primarily designed for language understanding and content generation. LLMs excel at processing and generating human-like text. 

(3) LLMs are what enable an AI application to provide outputs (responses) to users. LLMs are typically trained on a large set of data so they can learn what to "say," similar to how humans are educated through books and other media so we know how to communicate. Many companies have introduced their own LLMs, such as OpenAI (GPT), Google (Gemini), Meta (LLaMa), and Mistral (Mixtral). At Pryon, we have our own set of LLMs that are expertly designed to ingest enterprise content and provide trustworthy outputs for trusted answers.

#### LLM Based App
This doesn’t have to mean a “chat” application. This simply means an application that uses an LLM to perform some part of it’s core functionality. There may not even be any visible language component.

#### LLM Parameters
LLM parameters are the components within a large language model that determine its behavior and capabilities. Learned during training, they include weights and biases that help the model understand and generate language. Generally, more parameters mean a smarter model, but they also require more computing power, especially memory (RAM), to run.

#### Low Rank Adaptation (LoRA)
A technique to capture the result of fine-tuning on a model in a memory and storage efficient way. “Low Rank” refers the smaller matrices stored separately from the model which can be used as needed to create a modified model for inference. This is a type of PEFT.

#### Machine Learning
Think of ML as a subset of AI. One of the reasons artificial intelligence can do certain tasks so well (and so much faster than a human could), from predicting equipment failure or identifying the sales opportunity most likely to close, is because it's capable of progressively learning at a rapid rate. ML is what makes it possible for AI to understand data, learn from patterns in the data, make predictions or classify items into groups, and incrementally improve over time. As machine learning technology improves, so does artificial intelligence.

#### Metacognition
Awareness of “self” inside the world / environment around an AI / Agent / Model.

#### [Model Context Protocol](/ai/llm/mcps/) (MCP)
An open standard that lets AI agents connect to external tools and data sources consistently. Instead of creating a custom integration for every service (like Slack, Google Drive, or GitHub…) MCP provides a universal “plug-in” format, allowing any MCP-compatible server to communicate with any MCP-compatible AI. Think of it as USB-C, but for AI tool integrations.

#### Machine Learning (ML)
I hear some confusion about ML vs AI. ML is specifically the process of taking a set of inputs (training set) and producing a set of outputs. The quality or accuracy of those outputs improves with more training.

#### Model
A model is the output of training and the real brain of AI. Once a model is trained, it can be used (called inference) by asking it to produce outputs given some new input. | The model is the brain. It is a Large Language Model (LLM), which takes text (also images, audio, video) as input and produces text as output (e.g., Claude, Qwen, GPT, Kimi, DeepSeek). On its own, the model has no memory between calls and no loop. It answers one prompt and stops. The model can express the intent to make a tool call (to achieve a task), but it needs a [harness](https://huggingface.co/blog/agent-glossary#harness) to actually execute it. -- [Source](https://huggingface.co/blog/agent-glossary)

#### Mixture of Experts (MoE)
A technique used to create large but computationally efficient models by effectively creating separate smaller models that work together to produce a single output. OpenAI’s GPT and [Mistral AI](https://medium.com/tales-of-tomorrow/a-quiet-revolution-mistral-ai-releases-sensational-new-ai-model-c17c663287f0).

#### Multimodal
Multimodal refers to the ability of AI systems to process and combine multiple types of data inputs (text, images, audio, video) to perform tasks or generate outputs. This approach allows AI models to understand and create content across different modalities, resulting in more comprehensive and context-aware applications.

#### Neural Network
(1) The technical way in which a model is architected. Neural nets are intended to mimic the way human brains work and learn by strengthening or weakening connections, which neural nets do by adjusting weights.

(2) Neural networks are used in machine learning as a way to mimic how neurons in the human brain communicate. Just as neurons "fire" together to enable us to do things like walk, talk, and understand a book, neural networks are a series of nodes that work together to accomplish a certain task, such as summarizing text, doing natural language processing (NLP), and recognizing images.

#### Orchestration
(1) In the LLM space this refers the concept of using a process to combine an LLM with an executable process, as well as with tools/APIs that are available. An _agent_ is what performs the _orchestration_. 

(2) The process of contributing and managing the interactions between different AI components to work together effectively. This process involves a central platform that manages the deployment, integration, and interaction of AI components such as databases, algorithms, AI models, and neural networks.

#### Parameter-Efficient Fine Tuning (PEFT)
This is the general term for techniques that involve fine tuning a model in an efficient way that does not require as much time or compute resources as training the model itself. Not only does fine-tuning imply less training cycles applied to an existing model, but the efficiency implies that the number of parameters that are effected are a subset of the full model which are now in the hundreds of billions.

#### [Persistent Agent](https://www.langchain.com/blog/building-persistent-agents)
For the past few years, most of the work of building agents has gone into getting a model to do a sufficient job at a given task. Models and harnesses are now good enough that we can push agents to do more: to work on loftier goals rather than one-off tasks. We're calling this new category of agents _persistent agents_, which: **Work toward a goal** that outlasts any single run; **Are always-on**, waking up when something happens and picking up where they left off; **Get better over time** by learning from past runs; and **Are multiplayer and multi-surface**, working directly inside the systems we already use across people and teams.

What makes an agent persistent: Goal-oriented; Always-on; Event-driven; Improving over time; Multiplayer and multi-surface.

#### Policy
A policy is the behavior an agent follows. Given any situation, a policy will define the probability of taking each possible action. In LLM systems, part of that policy is learned in the model weights, but the behavior also depends on the surrounding scaffolding and harness. The same model can behave very differently depending on its prompts, tools, memory, and execution loop.

A policy is not an agent. The policy defines behavior; the agent is the full system that acts in an environment. Wrap a checkpoint in scaffolding and a harness and deploy it, and you get an agent _whose behavior is the policy_. --[Source](https://huggingface.co/blog/agent-glossary#policy)

#### Position Interpolation (PI)
A technique to effectively extend the usable size of a context window. [Link](https://arxiv.org/abs/2306.15595)

#### Prompt
A prompt is the user’s input that kicks off the model’s text generation. It guides the model to produce relevant and coherent responses based on the context or question. Prompts can be simple or detailed, shaping the quality and direction of the output.

    * #### System Prompt
    A system prompt is a set of instructions or guidelines given to a language model to set its behavior, tone, and limits during a conversation.

#### Prompt Engineering
(1) This term implies much more than simply improving results by improving the text sent into a GenAI model. The full scope of prompt engineering includes things like understanding the state and history of a user in order to feed the important information into the model. It also would include the document retrieval techniques popular in the RAG architecture. 

(2) Prompt engineering is the practice of designing and refining prompts to optimize a language model’s performance and output. It involves crafting specific inputs that guide the model to produce the desired responses, improving accuracy, relevance, and coherence.

#### Prompt Injection
Prompt injection is a type of cyberattack on large language models (LLMs), where malicious inputs are disguised as normal prompts to manipulate the model’s behavior or output. These attacks can make the model ignore safeguards, reveal sensitive information, or carry out unauthorized actions.

#### Retrieval Augmented GenAI (RAG)
(1) This popular architecture allows for the realtime injection of knowledge into a model by finding information that may be helpful to the model as it generates content and including this information as input. This is different from a traditional model / fine-tuning approach where new information is added into a model itself via a training process. (2) Retrieval-Augmented Generation (RAG) is a system that uses a vector database to store ingested data, such as documents, web pages, and other sources. When a question is asked, relevant data is retrieved and combined with the question before being sent to a language model (LLM). The LLM itself doesn’t change, but it “sees” the retrieved information, allowing it to answer based on this additional context. (3) RAG stands for Retrieval-Augmented Generation. RAG is a framework for implementing generative AI using a curated set of trusted content as the basis of the generative output. It's a way for organizations to implement generative AI with confidence, because the large language models (LLMs) that create the output are grounded in trusted content — rather than whatever content a consumer-grade tool, like ChatGPT, might find somewhere on the Internet.

#### Rotary Positional Embedding (RoPE)
A type of embedding model that leads to better results around computing distances by looking at calculated distances from several vantage points.

#### Quantized LoRA (QLoRA)
This is a LoRA (see above) which uses the additional technique of quantization which essentially means further reducing GPU memory needs by reducing the precision of the math involved in the training process.

#### Scaffolding
This is the behavior-defining layer around the model. It consists of the system prompt, tool descriptions, how the model's responses get parsed, what it remembers across steps (context management) and so on. It shapes how the model sees the world and acts in it, whether during training or at inference. Products like Claude Code, Codex, and Antigravity CLI call the whole thing a harness. Claude Code's [own docs](https://code.claude.com/docs/en/how-claude-code-works) say it directly: "Claude Code serves as the agentic harness around Claude." That's the broad use: harness means everything that isn't the model. The scaffold/harness distinction matters most when you need to reason about them separately, as in a training pipeline. You'll also hear "scaffold" used more broadly to cover any infrastructure the harness relies on: hooks, runtime configuration, even directory structure. Some products like Claude Code and Codex are tightly coupled to their provider's models. Others like Antigravity CLI and Hermes Agent let you plug in any model. -- [Source](https://huggingface.co/blog/agent-glossary#scaffolding)

#### Shot; One-Shot; Zero-Shot; N-Shot
A _shot_ in this context means the number of examples of expected results given in as part of the prompt.

#### Skills
Reusable, structured packages of knowledge that enable multi-step tasks. Where a **tool** is an action ("run this command"), a **skill** bundles everything needed to accomplish a goal ("investigate this bug, form a hypothesis, write a fix"). They are portable across agents and loaded on demand. The line between tool, skill, and sub-agent shifts across frameworks. The [HF Context Engineering Course](https://huggingface.co/learn/context-course/en/unit1/introduction) covers skills in depth. --[Source](https://huggingface.co/blog/agent-glossary#skills)

#### Small Language Model (SLM)
Like large language models (LLMs), SLMs are what provide the responses that generative AI application users receive. The difference is that unlike LLMs, which are built for general purpose use, SLMs are built for specific purposes. For instance, an LLM might be capable of everything from writing a poem to penning an academic dissertation, but an SLM might be trained specifically to answer questions posed by users (instead of generating original content). Because SLMs aren’t built for as many use cases as LLMs, they’re smaller in size, which is not only beneficial from a performance standpoint but also makes them far more energy-efficient.

#### Step-back Prompting (STP)
A prompt engineering technique in which you start an answer by first asking an LLM to consider fundamentals behind a question before trying to answer the question itself.

#### Sub-Agents
An agent called by another agent to handle a specific subtask. It has its own model and scaffold, reasons independently, and returns a result. The calling agent doesn't need to know how it works internally. This is what separates a **sub-agent** from a **tool** (a function call) or a **skill** (packaged knowledge): a sub-agent can itself reason, use tools, and call further sub-agents. The calling agent is sometimes called an **orchestrator**.

#### Token
(1) How LLMs break down amount of text. While not strictly accurate, a decent way to think about tokens is as syllables. Tokens are used to measure input and output from LLMs and are often used to bill usage of LLM APIs.

(2) In Generative AI, a token is the smallest unit of information a language model processes. Depending on the language and the model’s design, a token can represent a whole word, part of a word, or even a single character. Tokens are the building blocks that language models use to understand and generate text.

(3) In natural language processing (NLP), a token is a fundamental building block of text. Tokens are the smallest unit into which a piece of text, such as a sentence or document, can be divided. This process of converting text to tokens is called tokenization. Tokens are typically words, where each word in a sentence is considered a separate token. For example, in the sentence "I love NLP," there are three words and therefore three tokens: "I," "love," and "NLP." However, tokenization can also involve subword, character, or even sentence-level units, depending on the specific task and the tokenization approach used. Tokens are the basic units of data processed by LLMs, so the more tokens an LLM can process, the more powerful the LLM. (It’s like cellular organisms; the more cells an organism has, the more complex that organism is.)

#### Tool Use
With tool use, an agent reaches outside itself (APIs, code interpreters, databases, web search, file systems). The model expresses the intent to use a tool in a structured format. Modern inference APIs surface this as a first-class object where the harness receives the call directly and routes it to the right function. The result gets fed back into context and the loop continues. --[Source](https://huggingface.co/blog/agent-glossary#tool-use)

#### Training
(1) The process of creating or fine-tuning a model by using the model to perform a task based on training data, measuring the result based on expected outcomes, and adjusting the weights in the model to try to improve results.

(2) Every RL training system for LLMs is built around the same pipeline:

[![RL training pipeline showing RL Environment, Trainer, and Reward connected by rollout and updated policy](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/agent-glossary/rl-pipeline.png)](https://huggingface.co/datasets/huggingface/documentation-images/resolve/main/blog/agent-glossary/rl-pipeline.png)

##### [RL Environment](https://huggingface.co/blog/agent-glossary#rl-environment)
The environment is anything you can interact with: a stateful object that takes an action as input, updates its internal state, and returns an observation. In the LLM context, actions are typically tool calls. A filesystem is a simple example: the action `touch foo.txt` updates the state by creating the file, and the observation might be the updated file listing. Definitions vary across frameworks.

We recently published a dedicated guide on this, so rather than compress it here, see [The Ultimate Guide to RL Environments](https://huggingface.co/spaces/AdithyaSK/rl-environments-guide) for a complete breakdown of types, frameworks, and examples.

##### [Trainer](https://huggingface.co/blog/agent-glossary#trainer)
The trainer is what makes the agent better: it runs many agent episodes, scores the results and uses them to update the inner model's weights. [TRL's GRPOTrainer](https://huggingface.co/docs/trl/main/en/grpo_trainer) is a concrete example: a single class that handles episode generation, reward scoring, and weight updates.

##### [Rollout](https://huggingface.co/blog/agent-glossary#rollout)
A rollout is one full agent run from start to finish: what the agent saw, what it did, and what reward it got at each step. It's also called a _trajectory_ or a _trace_, depending on the context. This is the raw data RL algorithms learn from.

#### [Reward](https://huggingface.co/blog/agent-glossary#reward)
The score that tells the training algorithm whether the model is getting better. It can be _verifiable_ (tests pass/fail, answer matches), or _learned_ (human preferences, LLM-as-judge), _sparse_ (one score at the end of an episode), or _dense_ (a score at each step). This is what the trainer uses to actually update the inner model's weights. For a thorough breakdown of each type, see the [Reward Architecture](https://huggingface.co/spaces/AdithyaSK/rl-environments-guide#dimension-4-reward-architecture) section in [Adithya](https://huggingface.co/AdithyaSK)'s guide.

**Rubrics** break the reward into explicit dimensions with weights, rather than a single number. [OpenEnv](https://github.com/openenv/OpenEnv) and [Verifiers](https://github.com/willccbb/verifiers) implement rubrics as objects you can combine (`WeightedSum`, `Sequential`, `Gate`).

#### Transformers
Transformers are a kind of deep learning architecture designed to process natural language and other data. The transformer-based architecture was first described in a Google whitepaper in 2017 and gave rise to the modern LLM-based AI applications many of us are familiar with, such as ChatGPT. (Unrelated to the toys or Michael Bay films.)

#### Vector Database
(1) A special kind of datastore that allows for storage of embeddings which are really just a list of numbers. This allows the retrieval of stored text which is deemed to be relevant to a search text based on similarity of their embeddings. (2) Unlike traditional databases that store structured data in tables, vector databases are optimized for operations like similarity search, allowing efficient retrieval of data points that are mathematically close to a given query vector. This capability is essential for applications such as recommendation systems, image recognition, natural language processing, and other AI-driven tasks where data is represented as vectors. For a common implementation, see RAG (Retrieval-Augmented Generation).

#### Video RAM (VRAM)
The amount of memory available on board on a GPU. Often the most important limiting factor for training / using a model because the models must fit into memory.

#### Weights
The values in a model that numerically represent the strength of relationships and features. These values are what changes over time when a model is trained or fine-tuned.

### Sources

- https://byronsalty.medium.com/my-growing-list-of-ai-and-llm-terminology-26d8b109a14f
- https://shiftmag.dev/the-glossary-you-must-read-if-you-wanna-talk-about-ai-8413/
- https://www.pryon.com/landing/rag-definition-and-llm-glossary
- https://huggingface.co/blog/agent-glossary

## Reading

### Articles, Blogs, Essays

* [How Anthropic Thinks About Agents, Workflows, and Tasks](https://shellypalmer.com/2026/04/how-anthropic-thinks-about-agents-workflows-and-tasks/): Anthropic thinks of an agent as the environment it operates in, the tools it can call, and the system prompt that defines its goals and constraints. Everything else (caching, parallelization, trajectory inspection) is downstream optimization. You must nail the first three first.

    * Task – A single model call: Summarize this. Classify that. Extract these fields. Two years ago this felt like magic. Today it is table stakes. The cost is predictable and the failure modes are bounded.

    * Workflow – Multiple model calls in a predefined control flow. You decide the steps, the model fills them in. Route the customer email to the right queue, draft a response, check the response against policy, then send. The control flow is yours. The intelligence happens at each node.

    * Agent – A model using tools in a loop, deciding its own trajectory. You give it a goal, a set of tools, and a system prompt. It decides what to do next based on what just happened. The control flow belongs to the model.

    With a workflow, you own the plumbing. With an agent, the model owns the plumbing. Every other tradeoff is based on that single structural choice.

    Is the task ambiguous enough that you cannot pre-map the decision tree? If you can map it, build it. Optimize each node. You will get more accuracy, more control, and lower cost than any agent will give you.

    Is the task valuable enough to justify the token spend? Agents explore, and exploration costs money. Zhang’s rule of thumb: a 10-cent per task budget buys you roughly 30,000 to 50,000 tokens. That is workflow territory. A customer support operation processing one million tickets a month at 5x the necessary token spend burns roughly $1.5M in unnecessary cost per year. Choose wisely.

    Are the bottleneck capabilities solid? If the model cannot reliably write code, debug code, and recover from its own errors, do not build a coding agent. Errors compound. Each loop iteration multiplies the failure rate of the weakest link.

    What is the cost of error? If a mistake is high-stakes and hard to detect, autonomy becomes a liability. Read-only access and human-in-the-loop are real mitigations. But they also cap how far you can scale.

    Coding is a great agent use case because it satisfies these conditions. The task is ambiguous. The output has obvious value. Frontier models are good at it. Unit tests verify the work. That is why agentic coding tools work today and why most other categories are still figuring it out.

* "Learn More" from [Hugging Face Agent Glossary page](https://huggingface.co/blog/agent-glossary):

    -   [@Vtrivedy10: The Anatomy of an Agent Harness](https://x.com/Vtrivedy10/status/2031408954517971368): detailed breakdown of harness components and why each exists
    -   [Agent Harness Engineering](https://www.oreilly.com/radar/agent-harness-engineering/): convergent framing on Agent = Model + Harness, with coding agent examples
    -   [Harness Engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/): real-world account of building a product entirely with Codex agents, covering scaffolding, feedback loops, and context management at inference
    -   [Tool Schema Rendering Atlas](https://huggingface.co/spaces/evalstate/tool-research) (evalstate): how tool schemas become prompt text across models, showing what each model actually sees after provider templates are applied
    -   [Simon Willison's How coding agents work blog](https://simonwillison.net/guides/agentic-engineering-patterns/how-coding-agents-work/): how a coding agent works as a harness
    -   [AI Engineer talks like Harnesses in AI: A Deep Dive](https://www.youtube.com/watch?v=C_GG5g38vLU): what a harness is and how to build one.
    -   [The Ultimate Guide to RL Environments](https://huggingface.co/spaces/AdithyaSK/rl-environments-guide): framework-by-framework comparison and vocabulary translation
    -   [Continually improving our agent harness](https://cursor.com/blog/continually-improving-agent-harness): how Cursor iterates on its harness as a product.
    -   [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness): the canonical eval harness
