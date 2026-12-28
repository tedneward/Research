title=Language Model Training (How-Tos)
tags=ai, llm, slm, training
summary=Training and fine-tuning language models.
~~~~~~

## Implementation

* [Anatomy of an LLM](https://www.royvanrijn.com/anatomy-of-an-llm/): A visual walk through the machinery inside a large language model: from raw text, to tokens, to vectors, to attention, to the next token.
* [Hackaday: An LLM from "Scratch"](https://hackaday.com/2026/05/07/an-llm-from-scratch/)
* [Train LLM from Scratch](https://fareedkhan-dev.github.io/train-llm-from-scratch/): A straightforward method for training your LLM, from downloading data to generating text. [Source](https://github.com/FareedKhan-dev/train-llm-from-scratch)
* [Train an LLM from Scratch](https://github.com/angelos-p/llm-from-scratch): A hands-on workshop where you write every piece of a GPT training pipeline yourself, understanding what each component does and why.
* [Simple-LLM](https://github.com/naklecha/simple-llm): ~950 line, minimal, extensible LLM inference engine built from scratch.
* [BUILDING AN INTELLIGENT ARCHITECTURE AGENT: LEVERAGING LLMS FOR AUTOMATED DIAGRAM GENERATION AND DOCUMENTATION](https://stal.blogspot.com/2025/09/building-intelligent-architecture-agent.html?m=1)
* ["How to Build a Large Language Model from Scratch Using Python"](https://www.freecodecamp.org/news/how-to-build-a-large-language-model-from-scratch-using-python/)
* ["How to build knowledge graphs using LLMs"](https://www.geeky-gadgets.com/building-knowledge-graphs-using-llms/)
* ["Language Models are Few-Shot Learners"](https://dl.acm.org/doi/pdf/10.5555/3495724.3495883): "We demonstrate that scaling up language models greatly improves task-agnostic, few-shot performance, sometimes even becoming competitive with prior state-ofthe-art fine-tuning approaches. Specifically, we train GPT-3, an autoregressive language model with 175 billion parameters, 10x more than any previous nonsparse language model, and test its performance in the few-shot setting. For all tasks, GPT-3 is applied without any gradient updates or fine-tuning, with tasks and few-shot demonstrations specified purely via text interaction with the model. GPT-3 achieves strong performance on many NLP datasets, including translation, question-answering, and cloze tasks. We also identify some datasets where GPT3’s few-shot learning still struggles, as well as some datasets where GPT-3 faces methodological issues related to training on large web corpora."
* [The Large Language Model Course](https://huggingface.co/blog/mlabonne/llm-course)
* [Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU)
* ["Researchers from Virginia Tech and Microsoft Introduce Algorithm of Thoughts: An AI Approach That Enhances Exploration of Ideas And Power of Reasoning In Large Language Models (LLMs)"](https://www.marktechpost.com/2023/08/31/researchers-from-virginia-tech-and-microsoft-introduce-algorithm-of-thoughts-an-ai-approach-that-enhances-exploration-of-ideas-and-power-of-reasoning-in-large-language-models-llms/)
* [A Survey of Reinforcement Learning for Large Reasoning Models](https://huggingface.co/papers/2509.08827): "In this paper, we survey recent advances in Reinforcement Learning (RL) for reasoning with Large Language Models (LLMs). RL has achieved remarkable success in advancing the frontier of LLM capabilities, particularly in addressing complex logical tasks such as mathematics and coding. As a result, RL has emerged as a foundational methodology for transforming LLMs into LRMs. With the rapid progress of the field, further scaling of RL for LRMs now faces foundational challenges not only in computational resources but also in algorithm design, training data, and infrastructure. To this end, it is timely to revisit the development of this domain, reassess its trajectory, and explore strategies to enhance the scalability of RL toward Artificial SuperIntelligence (ASI). In particular, we examine research applying RL to LLMs and LRMs for reasoning abilities, especially since the release of DeepSeek-R1, including foundational components, core problems, training resources, and downstream applications, to identify future opportunities and directions for this rapidly evolving area. We hope this review will promote future research on RL for broader reasoning models. Github: https://github.com/TsinghuaC3I/Awesome-RL-for-LRMs"
* WebLLM: High-Performance In-Browser LLM Inference Engine [Website](https://webllm.mlc.ai/) | [Source](https://github.com/mlc-ai/web-llm)
* [Build and Train a GLM-5.3-Flash Model From Scratch with Python](https://www.freecodecamp.org/news/build-and-train-a-glm-53-flash-model-from-scratch-with-python/)

## Sources/repos

* `karpathy` GitHub repos: In reverse order of adoption (that is, most recently developed first)

    * [nanochat](https://github.com/karpathy/nanochat)
    * [nanogpt](https://github.com/karpathy/nanogpt)
    * [minGPT](https://github.com/karpathy/minGPT)

* [Building a Small Language Model(SLM) from Scratch](https://github.com/ChaitanyaK77/Building-a-Small-Language-Model-SLM-): This Repository provides a Jupyter Notebook for building a small language model from scratch using 'TinyStories' dataset. Covers data preprocessing, BPE tokenization, binary storage, GPU memory management, and training a Transformer in PyTorch. Generate sample stories to test your model. Ideal for learning NLP and PyTorch.

## Articles/Blogs/Essays

* [How to Build Your Own Large Language Model or Vision-Language Model](https://stal.blogspot.com/2026/05/how-to-build-your-own-large-language.html)
* [Building a Small Language Model from Scratch: A Practical Guide to Domain-Specific AI](https://medium.com/@rajasami408/building-a-small-language-model-from-scratch-a-practical-guide-to-domain-specific-ai-59539131437f)
* [Train your own language model with nanoGPT](https://sophiamyang.medium.com/train-your-own-language-model-with-nanogpt-83d86f26705e)
* [How to Train an LLM on Your Own Data: Beginner’s Guide](https://www.heavybit.com/library/article/train-LLM-on-own-data)
* [Watched Someone Build an LLM in 60 Minutes. It’s Maths All the Way Down.](https://www.dev-craft.be/2026/11/watched-someone-build-an-llm-in-60-minutes-its-maths-all-the-way-down/) [Source](https://github.com/bartdesmet/TinyLLM): "On Thursday evening I sat in Room Eighty at the MAS in Antwerp and watched Bart De Smet build a GPT-style language model from scratch. He used plain C# and the standard .NET libraries, with no PyTorch and no NuGet magic. Within an hour, he had a model trained on Shakespeare’s sonnets that he could talk to. The code is on GitHub as TinyLLM, and it’s worth cloning. Bart wrote it to be clear rather than fast. Every multiply, add, and exponent creates its own heap node, so one forward pass through the default configuration allocates about 280,000 of them. That makes it painfully slow, but it also means you can set a breakpoint anywhere and see exactly where a number came from."

