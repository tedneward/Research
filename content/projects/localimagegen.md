title=R&D: Local Image Generation
tags=project, ai, llm, harness, image, video
summary=What does a local-first/local-only LLM stack for image generation look like?
~~~~~~

# ChatGPT notes

> If I have a MacBookPro M3 w/128 GB of unified memory, what's the easiest LLM stack (inference engine, harness, etc) to allow me to generate images and artwork?

Yes. With an **M3 MacBook Pro and 128 GB unified memory**, I would build the stack around **ComfyUI**, rather than trying to make Ollama/OpenWebUI the center of image generation.

Your machine is unusually well suited to local image generation: 128 GB gives you enough headroom for large image models, multiple models/encoders, upscalers, ControlNet, and even some video-generation workflows. Current Mac-specific testing puts 128 GB machines in the range where models such as FLUX.2 Dev can actually be run locally. [HEISS UI](https://heiss-ui.vercel.app/hardware/mac-apple-silicon/?utm_source=chatgpt.com)

### My recommended stack

```text
                       ┌──────────────────────┐
                       │     You / Agent       │
                       │ OpenCode / terminal    │
                       └──────────┬───────────┘
                                  │
                         prompts / images
                                  │
                       ┌──────────▼───────────┐
                       │       ComfyUI         │
                       │ workflow + API + UI   │
                       └──────────┬───────────┘
                                  │
                    ┌─────────────┼──────────────┐
                    │             │              │
              ┌─────▼─────┐ ┌────▼─────┐ ┌─────▼──────┐
              │ FLUX /     │ │ Qwen      │ │ Z-Image / │
              │ FLUX.2     │ │ Image     │ │ other     │
              └───────────┘ └──────────┘ └────────────┘
                                  │
                       ┌──────────▼───────────┐
                       │ Metal / PyTorch MPS  │
                       │       Apple M3       │
                       └──────────────────────┘
```

**Specifically:**

| Layer | I'd use | Why |
|---|---|---|
| OS acceleration | **Metal / MPS** | Native Apple GPU acceleration |
| Image inference | **ComfyUI** | Most flexible ecosystem |
| Workflow | **ComfyUI graphs** | Reproducible, composable pipelines |
| Models | **FLUX.2 / Z-Image / Qwen Image** | Modern image generation |
| Upscaling | ComfyUI upscalers / dedicated models | High-res artwork |
| Control | ControlNet / reference-image workflows | Pose, composition, style |
| Automation | **ComfyUI API** | Very easy for scripts/agents |
| Coding agent | **OpenCode** | Particularly interesting given your existing setup |
| Simple GUI alternative | **Draw Things** | Easiest Mac-native experience |

ComfyUI officially supports Apple Silicon M1–M4 using PyTorch's MPS backend, and ComfyUI Desktop now manages its own Python environment, which makes installation considerably less painful than the old manual setup. [GitHub](https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md?utm_source=chatgpt.com)

## Why I'd pick ComfyUI over Ollama

Interestingly, **Ollama now does image generation on macOS**, including Z-Image Turbo. So you *could* do:

```bash
ollama run x/z-image-turbo \
  "a hobgoblin monk wearing white robes"
```

and get an image. [Ollama](https://ollama.com/blog/image-generation?utm_source=chatgpt.com)

That's wonderfully simple.

But I wouldn't make it your **primary image-generation stack**.

Ollama is great when your mental model is:

> "Give me a model and a prompt."

ComfyUI is better when your mental model becomes:

> "Take this reference image, preserve the character, change the clothing, use this pose, apply this LoRA, generate at 1024×1024, upscale it, then inpaint the face."

That's where ComfyUI becomes dramatically more powerful.

And given the kinds of artwork you've been generating recently—character artwork, consistent RPG creatures, monks, etc.—I'd expect you to want the latter fairly quickly.

---

# Your 128 GB is the important part

I'd actually **take advantage of the memory rather than treating this as a normal Mac image-generation setup**.

Current model memory estimates show, for example:

- FLUX.2 Klein 4B — ~13 GB VRAM at the manufacturer's full-size configuration
- Z-Image Turbo — ~16 GB
- 4-bit 12B FLUX models — ~6.7 GB weights
- 4-bit 20B Qwen Image — ~11.5 GB weights [MLX](https://mlx.app/learn/local-image-generation-on-mac?utm_source=chatgpt.com)

And 128 GB systems can move into considerably larger models; one current Mac guide puts FLUX.2 Dev among the models viable at 128 GB. [HEISS UI](https://heiss-ui.vercel.app/hardware/mac-apple-silicon/?utm_source=chatgpt.com)

So you don't need to constrain yourself to the tiny "runs on a 16 GB MacBook" ecosystem.

I'd start experimenting with:

### Fast generation

**Z-Image Turbo**

Great for quickly iterating on prompts.

### General-purpose

**FLUX.2**

This would be one of my primary families to explore.

### High-quality / more demanding

**Qwen Image**

Your 128 GB machine gives you considerably more room for this class of model than ordinary Macs. [MLX](https://mlx.app/learn/local-image-generation-on-mac?utm_source=chatgpt.com)

---

# The interesting part for you: OpenCode + ComfyUI

Given your recent move toward **OpenCode as the center of your local AI development harness**, I'd actually go one step further.

I'd make **ComfyUI an image-generation service**, not the thing you interact with manually all the time.

For example:

```text
my-project/
│
├── AGENTS.md
├── opencode.json
│
├── images/
│   ├── characters/
│   ├── environments/
│   └── assets/
│
├── workflows/
│   ├── character.json
│   ├── concept-art.json
│   ├── inpaint.json
│   └── upscale.json
│
└── scripts/
    └── generate-image.py
```

Then OpenCode can effectively operate it.

You could tell your coding agent:

> Generate three concept images for the hobgoblin monk described in `characters/hobgoblin-monk.md`.

The agent could:

1. Read the character description.
2. Select your `character.json` ComfyUI workflow.
3. Construct the prompt.
4. Submit it through ComfyUI's API.
5. Wait for generation.
6. Save the resulting PNGs.
7. Inspect them.
8. Iterate the prompt.
9. Put the selected image into your project.

That's a **much more interesting architecture** than putting an image model behind OpenWebUI.

And ComfyUI's workflow/API orientation makes it well suited to this sort of automation. [GitHub](https://github.com/Comfy-Org/ComfyUI?spm=5176.8068049.0.0.3e436d19F9YESa\&utm_source=chatgpt.com)

---

## My recommendation for *your* setup

Given your existing interest in **OpenCode as an AI-centric development harness**, I'd build this:

```text
                 ┌──────────────────┐
                 │      OpenCode     │
                 │  agent / harness  │
                 └────────┬─────────┘
                          │
             ┌────────────┴────────────┐
             │                         │
       ┌─────▼─────┐             ┌────▼─────┐
       │   Ollama  │             │ ComfyUI  │
       │   LLMs    │             │  images  │
       └───────────┘             └────┬─────┘
                                      │
                         ┌────────────┼────────────┐
                         │            │            │
                       FLUX.2     Z-Image      Qwen Image
```

That's probably the cleanest architecture for the M3/128 GB machine you described—and it also gives you a path toward the really interesting workflow of **"describe what I want in natural language and have my coding/creative agent construct the artwork pipeline automatically."**

> I already have OpenCode and Ollama on this machine; describe how I can integrate ComfyUI into that stack. Be specific, offer step-by-step instructions, and cite documentation pages where I can get more information if I need it.

Yes. Since you already have **OpenCode + Ollama**, I would integrate ComfyUI as a **separate local image-generation service**, with OpenCode acting as the orchestration layer.

The architecture I'd recommend is:

```text
                         Your MacBook Pro
                    M3 / 128 GB unified memory
                              │
              ┌───────────────┴────────────────┐
              │                                │
        ┌─────▼─────┐                    ┌─────▼──────┐
        │  Ollama   │                    │  ComfyUI   │
        │           │                    │            │
        │ LLMs      │                    │ Image LLMs │
        │ reasoning │                    │ diffusion  │
        └─────▲─────┘                    └─────▲──────┘
              │                                │
              │                                │ HTTP API
              │                                │
              └────────────┬───────────────────┘
                           │
                     ┌─────▼──────┐
                     │  OpenCode  │
                     │            │
                     │ agent      │
                     │ MCP/tools  │
                     │ workflows  │
                     └────────────┘
```

**Don't try to make Ollama run the image model.** Let Ollama continue doing language/reasoning, and let ComfyUI own image generation. ComfyUI has an HTTP/WebSocket API specifically intended for programmatic workflow execution. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)

The particularly nice part is that **OpenCode already has first-class MCP support**, so there are two good integration levels:

1. **Easy:** OpenCode → shell/Python script → ComfyUI HTTP API
2. **Better:** OpenCode → MCP image-generation server → ComfyUI API

I'd start with **#1**, get everything working, and then turn it into MCP once you know which operations you actually want.

---

# 1. Install ComfyUI

On your M3 Mac, I'd use the **ComfyUI Desktop application** rather than manually assembling Python/PyTorch.

The ComfyUI project explicitly describes Desktop as the easiest installation route, while the manual installation path supports Apple Silicon M1–M4. [GitHub](https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md?utm_source=chatgpt.com)

Download it from the official project:

[ComfyUI GitHub / installation documentation](https://github.com/Comfy-Org/ComfyUI?utm_source=chatgpt.com)

Install and launch it.

You should eventually be able to open:

```text
http://127.0.0.1:8188
```

The default ComfyUI server exposes its web interface and API on that local server. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)

### Verify it

From Terminal:

```bash
curl http://127.0.0.1:8188/system_stats
```

You should get JSON describing the ComfyUI system.

That endpoint is particularly useful because it lets an automation layer determine what ComfyUI thinks the available device/memory configuration is. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)

***NOTE:*** *I was able to accomplish the same thing by installing Stability Matrix instead of ComfyUI directly; since I'm a little bit more familiar with that platform as a management tool for ComfyUI and related packages, I'm sticking with it. It also runs on port 8188, so I think we're in good shape that way. But I would like to know how to run it from inside a Docker container at some point.*

---

# 2. Get one image workflow working manually

**Don't integrate OpenCode yet.**

First prove:

> Mac → ComfyUI → model → image

This is important because otherwise you'll have two systems to debug simultaneously.

I'd start with a relatively lightweight image model/workflow rather than immediately throwing the largest possible model at your 128 GB machine.

ComfyUI's workflow system is graph based, and current ComfyUI provides workflow templates and model-specific workflows. [GitHub](https://github.com/Comfy-Org/ComfyUI/blob/master/README.md?plain=1\&utm_source=chatgpt.com)

Once you have a workflow that produces something you like, save it.

The important distinction is:

### Normal workflow

Good for opening/editing in ComfyUI.

### API workflow

Good for OpenCode.

You want the latter.

Your goal is eventually to have something like:

```text
~/AI/comfyui-workflows/
    text-to-image-api.json
    image-to-image-api.json
    character-art-api.json
    inpaint-api.json
```

---

# 3. Understand what OpenCode will actually talk to

ComfyUI's API is pleasantly straightforward.

The important endpoint is:

```text
POST /prompt
```

You give it a workflow and it places the workflow into ComfyUI's execution queue.

ComfyUI returns a `prompt_id`.

You can then inspect:

```text
GET /history/{prompt_id}
```

or use:

```text
WebSocket /ws
```

for execution updates.

The official API documentation describes `/prompt`, `/history`, `/queue`, `/interrupt`, `/view`, `/upload/image`, etc. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)

So conceptually:

```text
OpenCode
   │
   │ POST /prompt
   ▼
ComfyUI
   │
   │ executes graph
   ▼
PNG/JPEG
   │
   │ /history/{prompt_id}
   ▼
OpenCode
```

That's all we need.

---

# 4. Make a tiny ComfyUI client

I'd create something like:

```text
~/bin/comfyui/
    generate.py
```

or, preferably, put it into the project where you're using OpenCode:

```text
my-project/
├── AGENTS.md
├── opencode.jsonc
├── .opencode/
│   ├── agents/
│   └── skills/
│
├── comfyui/
│   ├── workflows/
│   │   ├── text-to-image.json
│   │   └── character.json
│   └── generate.py
│
└── generated/
    └── images/
```

The Python program only needs to do roughly this:

```text
1. Load workflow JSON
2. Replace prompt text
3. Replace seed
4. POST workflow to /prompt
5. Get prompt_id
6. Poll /history/{prompt_id}
7. Find generated image
8. Download it
9. Put it in generated/images/
10. Return filename
```

ComfyUI's API documentation confirms that `/prompt` queues workflows and `/history/{prompt_id}` exposes the resulting execution information. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)

---

# 5. Make the workflow parameterizable

This is the part that makes the integration genuinely useful.

Don't hard-code:

```json
"prompt": "a hobgoblin monk..."
```

Instead, your workflow should have a known node whose prompt can be modified.

For example:

```text
workflow:
    CLIPTextEncode
          │
          ▼
       sampler
          │
          ▼
     VAE Decode
          │
          ▼
      SaveImage
```

Your script knows:

```text
positive-prompt-node = 6
seed-node            = 3
width-node           = ...
height-node          = ...
```

Then:

```bash
python generate.py \
    --workflow comfyui/workflows/character.json \
    --prompt "A hobgoblin monk in light gray robes..." \
    --seed 12345
```

produces:

```text
generated/images/character-2026-11-30-1715.png
```

This is the point at which OpenCode can start controlling it.

---

# 6. First OpenCode integration: use a shell tool

Before introducing MCP, I'd give OpenCode a simple command it can invoke.

For example:

```text
.opencode/
└── skills/
    └── image-generation/
        └── SKILL.md
```

OpenCode supports reusable skills, and its instruction system incorporates project `AGENTS.md` plus skills and MCP guidance into the agent context. [OpenCode](https://opencode.ai/docs/instructions?utm_source=chatgpt.com)

Your `SKILL.md` might explain:

```markdown
# Image Generation

ComfyUI runs locally at:

http://127.0.0.1:8188

Use the image-generation script to generate artwork.

Available workflows:

- comfyui/workflows/character.json
- comfyui/workflows/concept-art.json
- comfyui/workflows/inpaint.json

Generated images go into:

generated/images/

When generating an image:

1. Choose the appropriate workflow.
2. Construct a detailed positive prompt.
3. Generate the image.
4. Inspect the resulting image if possible.
5. Iterate if necessary.
6. Report the generated filename.
```

That gives OpenCode knowledge of the image-generation capability.

---

# 7. Then make ComfyUI an MCP server

This is the part I think you'll eventually want.

OpenCode has first-class MCP support. It can connect to local MCP servers over stdio or remote servers over HTTP. [OpenCode](https://opencode.ai/docs/mcp-servers/?utm_source=chatgpt.com)

So rather than exposing:

```text
shell → python → HTTP → ComfyUI
```

you can eventually expose something like:

```text
OpenCode
   │
   ▼
ComfyUI MCP
   │
   ▼
ComfyUI HTTP API
```

with tools such as:

```text
generate_image
get_generation_status
list_workflows
get_workflow
upscale_image
edit_image
```

Then OpenCode sees something conceptually like:

```text
generate_image(
    workflow="character",
    prompt="...",
    width=1024,
    height=1024,
    seed=12345
)
```

That's vastly nicer than having the LLM construct raw HTTP requests.

---

# 8. You don't necessarily need a third-party ComfyUI MCP server

This is an important recommendation.

There are various community MCP implementations floating around, but **I'd be inclined to write a tiny one yourself**.

You've already been working with MCP server implementation, so this should be a trivial server compared with the MCP work you've been doing.

The server only needs to translate:

```text
generate_image(...)
```

into:

```http
POST http://127.0.0.1:8188/prompt
```

and subsequently:

```http
GET http://127.0.0.1:8188/history/{prompt_id}
```

The ComfyUI API itself is deliberately simple. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)

---

# 9. Configure OpenCode

Once your MCP server exists, your project can contain:

```text
opencode.jsonc
```

with something along these lines:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  "mcp": {
    "servers": {
      "comfyui": {
        "type": "local",
        "command": [
          "python3",
          "./comfyui/mcp_server.py"
        ],
        "cwd": "."
      }
    }
  }
}
```

This is directly aligned with OpenCode's current local-MCP configuration model. [OpenCode](https://opencode.ai/docs/mcp-servers/?utm_source=chatgpt.com)

Then:

```bash
opencode mcp list
```

should show the server.

OpenCode's documentation also explains the `codemode` behavior. By default, MCP tools are exposed through Code Mode; you can set `"codemode": false` if you want the tools directly exposed to the model. [OpenCode](https://opencode.ai/docs/mcp-servers/?utm_source=chatgpt.com)

For this particular server, I'd actually start with:

```jsonc
"comfyui": {
  "type": "local",
  "command": [
    "python3",
    "./comfyui/mcp_server.py"
  ],
  "cwd": ".",
  "codemode": false
}
```

That makes the image-generation tools explicit to the model.

---

# 10. Give the agent a specialized image-generation role

I'd then create:

```text
.opencode/agents/image-generator.md
```

OpenCode supports project-specific agents under `.opencode/agents/`. [OpenCode](https://opencode.ai/docs/agents/?utm_source=chatgpt.com)

Something along these lines:

```markdown
---
description: Generates and iterates artwork using the local ComfyUI server
mode: subagent
---

You are an image-generation specialist.

Use the ComfyUI tools to generate artwork.

Before generating:

1. Determine the desired subject.
2. Determine composition and aspect ratio.
3. Determine artistic style.
4. Determine lighting and environment.
5. Select the appropriate ComfyUI workflow.

Prefer iterative generation over attempting to produce the perfect image
in one request.

When generating multiple candidates, vary the seed.

Always return:
- generated image paths
- workflow used
- seed
- concise description of the result
```

Now you can tell your primary agent:

> Have the image generator create five concept images for the hobgoblin monk.

OpenCode can launch that specialized agent. Custom/subagents have their own model, permissions and instructions. [OpenCode](https://opencode.ai/docs/agents/?utm_source=chatgpt.com)

---

# 11. This is where Ollama becomes useful

Your Ollama model and ComfyUI model have **different jobs**.

Suppose you have:

```text
Ollama
  Qwen / Llama / whatever you're using
       │
       │ reasoning
       ▼
OpenCode
       │
       │ generate_image(...)
       ▼
ComfyUI
       │
       │ image model
       ▼
PNG
```

The Ollama LLM doesn't actually need to know how diffusion works.

It just needs to know:

> "I have a tool called `generate_image`."

That's a very clean division of responsibility.

---

# 12. Take it one step further: image inspection

For your use case, **this is the feature I'd prioritize after basic generation**.

Generation alone gives:

```text
prompt → image
```

But what you really want is:

```text
prompt
   ↓
generate
   ↓
image
   ↓
vision model
   ↓
"Does this actually look like what I asked for?"
   ↓
modify prompt
   ↓
generate again
```

Your 128 GB Mac is particularly interesting here because you can have:

```text
Ollama
├── reasoning model
└── vision model

ComfyUI
└── image model
```

So an OpenCode agent could do:

> Generate a hobgoblin monk wearing white/tan robes, holding no weapons.

ComfyUI generates it.

The agent gets the resulting image.

A vision-capable Ollama model analyzes it:

> The generated character is holding a sword despite the instruction. Regenerate with stronger emphasis on empty hands.

Then:

```text
generate → inspect → correct → generate
```

That's a **much more powerful creative harness** than simply exposing a text-to-image endpoint.

---

# 13. Organize the project around workflows, not models

I'd make this distinction explicit.

Don't have OpenCode think:

> "Use FLUX."

Have it think:

> "Use the `character-art` workflow."

For example:

```text
comfyui/
├── workflows/
│   ├── character-art.json
│   ├── concept-art.json
│   ├── environment-art.json
│   ├── image-edit.json
│   ├── inpaint.json
│   └── upscale.json
│
├── mcp_server.py
└── README.md
```

Then you can change the underlying model later without changing the agent.

Today:

```text
character-art
    ↓
FLUX
```

Later:

```text
character-art
    ↓
Qwen Image
```

OpenCode doesn't care.

That's exactly the sort of abstraction I'd want in your harness.

---

# 14. Don't let OpenCode construct arbitrary ComfyUI graphs

At least initially.

I'd expose a **small semantic API**:

```text
generate_character()
generate_concept()
edit_image()
inpaint()
upscale()
```

rather than:

```text
execute_arbitrary_comfy_workflow(...)
```

The latter gives the model enormous flexibility but also creates a huge tool surface and enormous opportunity for it to make stupid choices.

OpenCode itself recommends being deliberate about MCP tools because MCP tools consume model context. [OpenCode](https://opencode.ai/docs/mcp-servers/?utm_source=chatgpt.com)

So I'd start with perhaps **four tools**:

```text
generate_image
edit_image
upscale_image
list_workflows
```

and add more only when you need them.

---

# 15. Eventually add image assets to your project

This is where I think the architecture gets particularly useful for your development workflow.

For example, imagine your game project contains:

```text
assets/
├── characters/
│   ├── hobgoblin-monk.md
│   ├── hobgoblin-monk.png
│   └── hobgoblin-monk-variants/
│
├── environments/
└── items/
```

Your Markdown might contain:

```markdown
# Hobgoblin Monk

Species: Hobgoblin

Clothing:
- white/tan robes
- simple cloth belt

Weapons:
- none

Pose:
- martial-arts fighting stance

Visual style:
- semi-realistic fantasy illustration
- full body
- neutral background
```

Then you tell OpenCode:

> Generate artwork for `characters/hobgoblin-monk.md`.

The agent reads the specification, creates the prompt, calls ComfyUI, evaluates the image, and writes:

```text
characters/hobgoblin-monk.png
```

Now your **textual project specification and visual assets become part of the same agent workflow**.

That's considerably more interesting than simply having a local Stable Diffusion UI.

---

# 16. The final architecture I'd build

For your machine, I'd eventually end up here:

```text
                         ┌──────────────────────┐
                         │       OpenCode       │
                         │                      │
                         │  primary agent       │
                         │  image agent         │
                         │  coding agents       │
                         └──────────┬───────────┘
                                    │
                         ┌──────────▼───────────┐
                         │         MCP          │
                         │                      │
                         │  comfyui              │
                         │  filesystem           │
                         │  browser/etc.         │
                         └───────┬───────┬───────┘
                                 │       │
                  ┌──────────────┘       └──────────────┐
                  ▼                                     ▼
            ┌──────────┐                         ┌─────────────┐
            │  Ollama  │                         │  ComfyUI    │
            │          │                         │             │
            │ reasoning│                         │ image model │
            │ vision   │                         │ workflows   │
            └──────────┘                         └──────┬──────┘
                                                       │
                                                       ▼
                                                generated assets
```

And critically, **everything remains local**:

```text
OpenCode ──┐
Ollama ────┼── localhost
ComfyUI ───┘
```

No OpenWebUI required.

No cloud inference required.

No separate image-generation machine required.

---

## The implementation order I'd use

Don't try to build the whole thing at once. I'd do it in this order:

**Phase 1 — ~30 minutes**

1. Install ComfyUI Desktop.
2. Confirm `localhost:8188`.
3. Install one image model.
4. Run a stock workflow manually.
5. Save a working workflow.

**Phase 2 — ~30–60 minutes**

6. Export/save the workflow in API form.
7. Write a tiny Python `generate.py`.
8. Make `generate.py --prompt "..."` produce a PNG.
9. Make it return the resulting filename.

**Phase 3 — ~30–60 minutes**

10. Put the script into your OpenCode project.
11. Add an `image-generation/SKILL.md`.
12. Tell OpenCode how to invoke it.
13. Test:

```text
Generate a picture of a hobgoblin monk.
```

**Phase 4 — the worthwhile part**

14. Turn the Python wrapper into an MCP server.
15. Expose only `generate_image`, `edit_image`, `upscale_image`, and `list_workflows`.
16. Add an OpenCode `image-generator` subagent.
17. Add an Ollama vision model.
18. Have the agent **generate → inspect → revise → regenerate**.

That last loop is what I'd consider the real payoff.

### Documentation worth bookmarking

- [ComfyUI installation documentation](https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md?utm_source=chatgpt.com) — including Apple Silicon installation. [GitHub](https://github.com/Comfy-Org/ComfyUI/blob/master/docs/installation.md?utm_source=chatgpt.com)
- [ComfyUI API/server routes](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com) — `/prompt`, `/history`, `/queue`, `/view`, `/upload/image`, WebSockets, etc. [GitHub](https://github.com/Comfy-Org/docs/blob/main/development/comfyui-server/comms_routes.mdx?utm_source=chatgpt.com)
- [ComfyUI project/workflow documentation](https://github.com/Comfy-Org/ComfyUI?utm_source=chatgpt.com) — workflows, model support and local API. [GitHub](https://github.com/Comfy-Org/ComfyUI/blob/master/README.md?plain=1\&utm_source=chatgpt.com)
- [OpenCode MCP documentation](https://opencode.ai/docs/mcp-servers/?utm_source=chatgpt.com) — exactly how to register a local MCP server. [OpenCode](https://opencode.ai/docs/mcp-servers/?utm_source=chatgpt.com)
- [OpenCode agents documentation](https://opencode.ai/docs/agents/?utm_source=chatgpt.com) — useful for creating the specialized image-generation agent. [OpenCode](https://opencode.ai/docs/agents/?utm_source=chatgpt.com)
- [OpenCode configuration documentation](https://opencode.ai/docs/config/) — `opencode.jsonc`, MCP, agents, skills and commands. [OpenCode](https://opencode.ai/docs/config?utm_source=chatgpt.com)

**One thing I'd change from my previous answer:** I would *not* bother installing Draw Things yet. Given that you already have OpenCode and Ollama and are interested in an agent-centric harness, **ComfyUI + a small MCP wrapper is the cleaner foundation**. You can always add a GUI-oriented image application later, but ComfyUI gives you the automation/API boundary you actually need.
