title=Linger
tags=ai, llm, agent
summary=An Open-Source Personal Agent That Runs Fully on Your PC.
~~~~~~

[Website](https://heylinger.com/) | [Source](https://github.com/simplexai-labs/linger)

## Getting Started
Desktop app w/installer is in Beta (as of 17 Dec 2026).

Docker Compose:
```
git clone https://github.com/simplexai-labs/linger.git
cd linger
cp .env.example .env
docker compose up --build --detach --wait
```

Create the owner account. As written, it signs in as `owner@linger.local` with the test password `test1234`; replace either one to use your own:

        printf '%s\\n' 'test1234' | docker compose exec -T teamhub \\
        teamhub-account create-owner --email owner@linger.local --password-stdin

Change the test password in **Settings › Account** before other people can reach the server.

Open [http://localhost:3000](http://localhost:3000/) and sign in. The app then shows the commands that connect your computer. See [Install with Docker Compose](https://docs.heylinger.com/install/docker-compose) to serve other computers on your network and to turn on voice.

#### Local models

The Compose containers run only the Linger server; models and agents run on the computer you connect. Run the guided installer on that computer:

        # macOS (Apple silicon) or Linux
        ./scripts/install/install.sh

        # Windows (x64, ordinary non-elevated PowerShell)
        powershell \-ExecutionPolicy Bypass \-File .\\scripts\\install\\install.ps1

It checks your hardware, installs and verifies a local model after your approval, and connects `linger-computer` to your Linger server. Pass `--help` for day-2 commands (`--status`, `--up`, `--remove`), or see [Bring your own runtime](https://github.com/simplexai-labs/linger/blob/main/docs/local-inference.md) for other model setups.

If Compose ports are busy, the installer offers to select free ports. It saves LiveKit's port mappings and matching RTC startup arguments in `.local/compose.ports.yml` and enables the override through `.env`. This requires Docker Compose 2.24.4 or later. Rerunning the installer reuses those ports.

