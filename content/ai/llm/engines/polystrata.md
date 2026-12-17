title=PolyStrata
tags=ai, llm, inference engine
summary=Runs large AI models on a normal PC, locally; they chat, write code and work with your apps and coding agents.
~~~~~~

[Website](https://heylinger.com/docs/models/polystrata) | [Source](https://github.com/simplexai-labs/PolyStrata)

PolyStrata runs large AI models on a normal PC, models that usually need a server. They chat, write code and work with your apps and coding agents. Nothing leaves your PC.

It runs fourteen models, on two engines:

-   **[Qwen3.8-Flash-Next](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)** on an NVIDIA or AMD graphics card with 12 GB or more, on Windows or Linux. It also reads pictures. Its engine is the Strata project's, unchanged.

The other thirteen run on an engine written for PolyStrata, with one NVIDIA card or [two](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/MULTI_GPU.md#the-strata-poly-models): on Linux, and all but GLM 5.3 Flash and DeepSeek V4 Flash on Windows too. They are experimental: they have run on one PC with a 32 GB card, nine of the smaller ones on a laptop with an 8 GB card as well, and Groot on a PC with an 8 GB RTX 5060.

-   **[GLM 5.3 Flash](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/glm.md)**, the largest: a file of 79 to 114 GB, most of which stays in RAM.
-   **[DeepSeek V4 Flash](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/deepseek.md)**, a file of 91 GB, most of which stays in RAM too. Its memory of a conversation is small: a 128K context takes 0.7 GB more VRAM than 32K.
-   **[LFM2.5-24B-A2B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/lfm25.md)** by Liquid AI, a file of 11 to 25 GB. Most of its layers have no attention, so a long conversation takes little VRAM: a 128K context takes 2 GB more than 32K. Its license allows commercial use only to companies with less than 10 million dollars of yearly revenue.
-   **[Flint 40B-A2.5B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/flint.md)** by Recursive, made for coding agents: a file of 18 to 42 GB. Most of its layers look back only 513 tokens, so a long conversation takes little VRAM: a 128K context takes 2.6 GB more than 32K.
-   **[Qwen3.6-35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/qwen36.md)**, a file of 13 to 23 GB. It also reads pictures.
-   **[Groot 19B-A3B 261023](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/groot.md)**, experimental setup integration for three of Bartowski's quantizations, Q4\_K\_M, Q6\_K and Q8\_0 (12.5 to 20.2 GB), with MTP and an optional image projector. Q4\_K\_M text has run on an 8 GB RTX 5060 and on an RTX 5090 under Linux; images, Q6\_K and Q8\_0 are still pending.
-   **[Inkling 2 Mini](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/inkling.md)** by Thinking Machines, experimental: a file of 9 to 18 GB. It has run on Linux with a 32 GB NVIDIA card and on Windows with an 8 GB laptop card. It reads pictures too, one request at a time.
-   **[Clover-35B-A3B-Preview](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/clover.md)** by DiffuSpace, Qwen3.6-35B-A3B trained further to also write a block of tokens at once: a file of 13 to 21 GB. It reads text only.
-   **[Ornith 1.5](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/ornith.md)**, which has Qwen3.6-35B-A3B's architecture and other weights: a file of 14 to 24 GB. It also reads pictures.
-   **[Gemma 4 26B-A4B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/gemma4.md)**, a file of 11 to 17 GB. It also reads pictures.
-   **[Tiel Coder 35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/tiel.md)**, Ornith 1.5 quantized for coding agents by peculiar-ragdoll: a file of 14 to 23 GB. It also reads pictures.
-   **[MiniCPM-V 4.7 35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/minicpmv.md)** by OpenBMB, which has Qwen3.6-35B-A3B's architecture and weights of its own, made to read pictures: a file of 16 to 29 GB.
-   **[Kolibri 1](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/kolibri.md)** by Aleph Alpha, which writes German as well as English: a file of 29 to 48 GB, most of which stays in RAM beside a small card.
-   **[Hy4-Flash](https://github.com/Niko1221/Strata/releases/tag/v0.2.18)** by Tencent, 220B-A12B, on the Strata project's own engine (`strata-hy4`): a file of 130 to 181 GB, from 64 GB of RAM with an 8 GB card. It also reads pictures.
-   **[Qwen4-35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/qwen4.md)** by Qwen, 35B-A3B (40 layers + PLE n-gram table), on `strata-poly` (`--family qwen4`, Windows/Linux CUDA & HIP, and macOS Apple Silicon Metal): 24.5 to 62.3 GB across Unsloth's Dynamic GGUFs (16 to 48 GB RAM), with compact thinking, tool calling, vision, embedded MTP and DFlash2 (measured up to 305 tokens/s on RTX PRO 6000 Blackwell `UD-Q4_K_XL`, 314 tokens/s on RTX 4090 D `UD-IQ2_XS`, 72 tokens/s on RTX 5060 Laptop 8 GB, and 158 tokens/s on Apple M5 Ultra Metal; AMD HIP source-portable, hardware run pending). ISTA-DASLab's 2-3 bit GSQ-RCO builds of the same model are `--family qwen4-gsq` (IQ2\_S, Q2\_K\_XL, IQ3\_XXS, IQ3\_S; their sizes are read from the pinned headers and not yet measured on our hardware). UkisAI's Swift fine-tune of the same model, in the same 2-3 bit builds, is `--family qwen4-gsq-swift` (IQ2\_S, Q2\_K\_XL, IQ3\_XXS, IQ3\_S; their sizes are read from the pinned headers and not yet measured on our hardware).

## What you need

[](https://github.com/simplexai-labs/PolyStrata#what-you-need)

| Model | Graphics card | RAM (the installer's size) | Disk | System |
| --- | --- | --- | --- | --- |
| [Qwen3.8-Flash-Next](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/qwen38.md) | NVIDIA RTX 20 to 50 series, or AMD RX 6800 / 6900, RX 7700 XT / 7800 XT / 7900 XT / XTX, RX 9060 XT / 9070 / 9070 XT, Radeon AI PRO R9700; 12 GB or more | 32 GB or more; 64 GB runs every size | about 80 GB | Windows, Linux |
| [GLM 5.3 Flash](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/glm.md) | NVIDIA RTX 20 series or newer; only run on a 32 GB card | 96 GB beside a 32 GB card | 79 to 114 GB, on an SSD | Linux |
| [DeepSeek V4 Flash](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/deepseek.md) | same as above | 72 GB beside a 32 GB card | 91 GB, on an SSD | Linux |
| [LFM2.5-24B-A2B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/lfm25.md) | NVIDIA RTX 20 series or newer, 8 GB or more | about 20 GB beside an 8 GB card | 11 to 25 GB | Windows, Linux, Mac (beta) |
| [Flint 40B-A2.5B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/flint.md) | same as above | about 22 GB beside an 8 GB card | 18 to 42 GB | Windows, Linux |
| [Qwen3.6-35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/qwen36.md) | same as above; AMD as a beta | about 21 GB beside an 8 GB card | 13 to 23 GB | Windows, Linux, Mac (beta) |
| [Clover-35B-A3B-Preview](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/clover.md) | NVIDIA RTX 20 series or newer, 8 GB or more | about 20 GB beside an 8 GB card | 13 to 21 GB | Windows, Linux |
| [Ornith 1.5](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/ornith.md) | same as above; AMD as a beta | about 22 GB beside an 8 GB card | 14 to 24 GB | Windows, Linux |
| [Gemma 4 26B-A4B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/gemma4.md) | same as above; AMD as a beta | about 18 GB beside an 8 GB card | 11 to 17 GB | Windows, Linux |
| [Tiel Coder 35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/tiel.md) | same as above; AMD as a beta | about 21 GB beside an 8 GB card | 14 to 23 GB | Windows, Linux |
| [MiniCPM-V 4.7 35B-A3B](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/minicpmv.md) | same as above; AMD as a beta | about 25 GB beside an 8 GB card | 16 to 29 GB | Windows, Linux |
| [Kolibri 1](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/kolibri.md) | NVIDIA RTX 20 series or newer, 8 GB or more | about 33 GB beside an 8 GB card | 29 to 48 GB | Windows, Linux |
| [Groot 19B-A3B 261023](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/groot.md) (experimental) | shared CUDA/HIP backends; Q4\\_K\\_M text run on an 8 GB RTX 5060 (measured peak 7.05 GiB VRAM, 21.8 GiB RAM) | about 17 GB beside an 8 GB card for Q4\\_K\\_M, setup's fit estimate | 12.5 to 20.2 GB; images add 0.9 GB | Windows, Linux; images, Q6\\_K and Q8\\_0 untested |
| [Inkling 2 Mini](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/inkling.md) (experimental) | NVIDIA, 8 GB or more; it has run on an RTX 4090 D and on an RTX 4070 Laptop (8 GB, UD-Q3\\_K\\_XL) | about 21 GB beside an 8 GB card for UD-Q4\\_K\\_XL, setup's estimate | 9 to 18 GB | Windows, Linux, Mac (beta) |
| [Hy4-Flash](https://github.com/Niko1221/Strata/releases/tag/v0.2.18) (the Strata project's engine) | NVIDIA V100 to RTX 50, 8 GB or more; AMD RX 6000 to 9000 and Strix Halo; Intel Arc | 64 GB or more for SQ-64, 96 GB for SQ-96, 128 GB for SQ-128 | 130 to 181 GB, on an SSD | Windows, Linux, Mac |

RAM is the installer's estimate; a larger card needs less. The installer sets up everything else: on Windows it downloads the engine ready-made, and compiles it on your PC only on a processor without AVX2, for PolyStrata's own models on an AMD card, or when your copy's engine is newer than the latest release, offering to install the tools. Two or three cards can share a model ([multi-GPU](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/MULTI_GPU.md)). Older graphics cards, Intel Arc, Apple Silicon Macs (Qwen3.8-Flash-Next, and Qwen3.6, LFM2.5 and Inkling 2 Mini as a beta), Strix Halo and older processors without AVX2: [the full list](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/INSTALL.md#what-you-need). Each model's card, RAM and sizes in detail are on its page.

What Qwen3.6, Clover, Ornith 1.5, Gemma 4, Tiel Coder and MiniCPM-V each need and how it was checked: [docs/BACKENDS.md](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/BACKENDS.md#install).

