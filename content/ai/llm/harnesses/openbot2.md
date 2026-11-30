title=OpenBot
tags=ai, llm, agent, assistant
summary=A local-first desktop workspace for persistent AI teammates.
~~~~~~

[Website](https://openbot.run/) | [Source](https://github.com/nightly-labs/openbot)

## What works

-   Prompt-driven agent creation and editing on desktop and mobile, with editable instructions, avatar, and section review before saving.
-   Persistent agents backed by independent Codex, Claude, Grok, OpenCode, Gemini, Cursor, Cline, Kimi, Devin, GitHub Copilot, Mistral, or Hermes sessions and local workspaces.
-   Custom OpenAI-compatible endpoints and custom ACP agents, with detection of local model servers (Ollama, LM Studio) and installed agents.
-   Per-agent context monitoring with automatic compaction before long threads exhaust the model window.
-   FIFO message queues with pause, resume, cancellation, and crash-safe persistence.
-   Agent-to-agent messages, replies, reactions, images, and managed file transfers.
-   Shared desktop channel chats with one task owner, explicit delegation, shared history, and Stop, Resume, Reassign, Archive, and Restore controls.
-   A persistent embedded browser that agents can open, inspect, and control.
-   Optional Computer Use on macOS, Windows and Linux through the `cua-driver` binary in the release, which OpenBot starts as its own child process and gives to every provider.
-   Per-agent model, reasoning, profile, notification, browser, and panel state.
-   Local data and privacy-safe diagnostics exports from the account menu.
-   Optional OpenBot accounts through one-time email codes. The account API runs on Cloudflare Workers and D1.

OpenBot is local-first, not offline-only. Codex connects to OpenAI, Claude connects to Anthropic, Grok connects to xAI, Gemini connects to Google, Cursor connects to Cursor, Cline connects to Cline, Kimi connects to Moonshot AI, Devin connects to Cognition, GitHub Copilot connects to GitHub, Mistral connects to Mistral AI, Hermes connects to Nous Portal and to the providers you set up in Hermes, visited pages use the network, and installed plugins may connect to their own services.

## Install

OpenBot supports macOS 13 or newer on Apple silicon or Intel, Windows 10 or newer on x64 systems, and x64 or arm64 Linux as an AppImage.

### macOS

1.  Download the latest `OpenBot-*-arm64.dmg` (or `OpenBot-*-x64.dmg` on an Intel Mac) from [GitHub Releases](https://github.com/nightly-labs/openbot/releases).
2.  Drag OpenBot to Applications and open it.

### Windows

1.  Download the latest `OpenBot-*-x64.exe` from [GitHub Releases](https://github.com/nightly-labs/openbot/releases).
2.  Run the installer and open OpenBot.

### Linux

1.  Download the latest `OpenBot-*-x86_64.AppImage` (or `OpenBot-*-arm64.AppImage` on arm64) from [GitHub Releases](https://github.com/nightly-labs/openbot/releases).
2.  Make it executable with `chmod +x OpenBot-*.AppImage`, then run it.

The AppImage does not need libfuse2, so it also runs on Arch Linux and Omarchy. It mounts itself with `fusermount3` from the `fuse3` package.

On Ubuntu 23.10 or newer and on Debian 13, unprivileged user namespaces are restricted by AppArmor and OpenBot exits during launch until you install an AppArmor profile:

    sudo install -m 0644 build/linux/openbot.apparmor /etc/apparmor.d/openbot
    sudo systemctl reload apparmor


The same file ships inside the AppImage at `resources/linux/openbot.apparmor`. Edit the attachment path in the profile if you keep the AppImage outside the usual locations. Do not start OpenBot with `--no-sandbox`: that removes the boundary between a renderer and the rest of the computer.

On the first start from an AppImage, OpenBot writes `~/.local/share/applications/openbot.desktop` and `~/.local/share/icons/openbot.png`, which is what lets an `openbot://` link - an invitation, or a plugin listing - open the app and gives the launcher an icon that stays after the app exits. Delete the two files to undo it.

### Docker

The same server runs as a container (`linux/amd64` and `linux/arm64`). The seccomp profile lets the Electron sandbox stay on:

    curl -fsSLO https://raw.githubusercontent.com/nightly-labs/openbot/main/docker/seccomp.json
    docker run -d --name openbot --restart unless-stopped \\
        --security-opt seccomp=seccomp.json --security-opt no-new-privileges:true \\
        --shm-size 1g --stop-timeout 60 -v openbot-data:/data \\
    ghcr.io/nightly-labs/openbot:latest
    docker exec -it openbot openbot login


See [Docker](https://github.com/nightly-labs/openbot/blob/main/docs/docker.md) for Compose, the data volume, upgrades and the security limits. For Amazon ECS, see [AWS ECS](https://github.com/nightly-labs/openbot/blob/main/docs/aws-ecs.md). For an Umbrel home server, see [Umbrel](https://github.com/nightly-labs/openbot/blob/main/docs/umbrel.md).

