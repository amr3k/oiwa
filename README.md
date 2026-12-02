# Open in WhatsApp

> [!WARNING]
> **This repository is deprecated and archived. It is no longer maintained.**
>
> The bot has been rewritten in Rust. Use
> **[amr3k/OiWA-rs](https://github.com/amr3k/OiWA-rs)** instead — that is the
> maintained implementation, and it publishes multi-arch container images at
> `ghcr.io/amr3k/oiwa-rs` for both `linux/amd64` and `linux/arm64`.
>
> This Python code stays online for reference only. Its dependencies are frozen
> and no bug fixes, dependency updates or security patches will be applied. Open
> issues and pull requests here will not be triaged.

![LICENSE](https://img.shields.io/github/license/amr3k/oiwa?style=flat&color=ff0000)
![GitHub issues](https://img.shields.io/github/issues/amr3k/oiwa?color=fdf629)
![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/amr3k/oiwa?color=c4fff9&label=Repo%20size)
![Lines of code](https://img.shields.io/tokei/lines/github/amr3k/oiwa?color=e63977)
[![Hits-of-Code](https://hitsofcode.com/github/amr3k/oiwa?branch=main)](https://hitsofcode.com/github/amr3k/oiwa/view?branch=main)


<div align="center" width="100%">
<img width=200 src="logo.png">
</div>

> I was using a great [app](https://github.com/subhamtyagi/openinwa/) to open a whatsapp chat with a given number directly without saving that number in my contact list, but I felt it was overkill and uninstalled it, then searched telegram for a bot doint the same job but couldn't find so decided to make a new one.

## [See it in action](https://t.me/OiWA_bot)

The bot itself is still up, but it now runs the Rust port rather than the code
in this repository.

# Deploy

> The deployment instructions below are historical. They describe how this
> Python implementation was run; use the
> [Rust port's README](https://github.com/amr3k/OiWA-rs#docker) for a
> supported setup.

> If you want to deploy to vercel, you'll find the relevant code in `vercel` branch, just select it from top left branches menu, or locally by running `git checkout vercel`.
## Using docker

### Requirements

- [docker-compose](https://github.com/docker/compose)

### Steps

- Add your bot token to `docker-compose.yml` file
- Run `docker-compose up -d`

## Development
**Make sure you have Python `>=3.14` and [uv](https://docs.astral.sh/uv/) installed.**

- Clone this repo
  - `git clone https://github.com/amr3k/oiwa`
  - `cd oiwa`
- Run
  - `uv sync`
  - `uv run python main.py`
- Lint
  - `uv run ruff check .`
- Format
  - `uv run ruff format .`
- Build
  - `docker buildx build --platform linux/amd64,linux/arm64 --load -t oiwa:<version> .`
- Run a docker container from the built image
  - `docker run -d --name oiwa -e BOT_TOKEN=you_bot_token oiwa`


###### Logo was designed by [dtafalonso](https://iconarchive.com/artist/dtafalonso.html) - [deviantart](https://www.deviantart.com/dtafalonso)
