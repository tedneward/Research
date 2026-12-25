title=Language Model Training (How-Tos)
tags=ai, llm, slm, training, fine-tuning, inference engine
summary=Training and fine-tuning language models.
~~~~~~

## Sources/repos

* `karpathy` GitHub repos: In reverse order of adoption (that is, most recently developed first)

    * [nanochat](https://github.com/karpathy/nanochat)
    * [nanogpt](https://github.com/karpathy/nanogpt)
    * [minGPT](https://github.com/karpathy/minGPT)

* [Building a Small Language Model(SLM) from Scratch](https://github.com/ChaitanyaK77/Building-a-Small-Language-Model-SLM-): This Repository provides a Jupyter Notebook for building a small language model from scratch using 'TinyStories' dataset. Covers data preprocessing, BPE tokenization, binary storage, GPU memory management, and training a Transformer in PyTorch. Generate sample stories to test your model. Ideal for learning NLP and PyTorch.

## Articles/Blogs/Essays

* [Building a Small Language Model from Scratch: A Practical Guide to Domain-Specific AI](https://medium.com/@rajasami408/building-a-small-language-model-from-scratch-a-practical-guide-to-domain-specific-ai-59539131437f)

* [Train your own language model with nanoGPT](https://sophiamyang.medium.com/train-your-own-language-model-with-nanogpt-83d86f26705e)

* [How to Train an LLM on Your Own Data: Beginner’s Guide](https://www.heavybit.com/library/article/train-LLM-on-own-data)

* [Watched Someone Build an LLM in 60 Minutes. It’s Maths All the Way Down.](https://www.dev-craft.be/2026/11/watched-someone-build-an-llm-in-60-minutes-its-maths-all-the-way-down/) [Source](https://github.com/bartdesmet/TinyLLM): "On Thursday evening I sat in Room Eighty at the MAS in Antwerp and watched Bart De Smet build a GPT-style language model from scratch. He used plain C# and the standard .NET libraries, with no PyTorch and no NuGet magic. Within an hour, he had a model trained on Shakespeare’s sonnets that he could talk to. The code is on GitHub as TinyLLM, and it’s worth cloning. Bart wrote it to be clear rather than fast. Every multiply, add, and exponent creates its own heap node, so one forward pass through the default configuration allocates about 280,000 of them. That makes it painfully slow, but it also means you can set a breakpoint anywhere and see exactly where a number came from."

