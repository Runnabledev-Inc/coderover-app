# CodeRover

CodeRover is a free, local-first AI coding agent desktop app for developers working on new or existing projects. Describe a task in plain language and it can search and edit your code, run commands, and help you build and test on Windows, macOS, or Linux.

**[Download the latest release](../../releases/latest)**

## Why CodeRover?

- **Local-first execution:** CodeRover runs on your machine, as do the commands it executes. See [Data and Telemetry](#data-and-telemetry) for how AI provider requests work.
- **Bring your own AI provider:** Connect Anthropic, OpenAI, an OpenAI-compatible provider, or a local model via [Ollama](https://ollama.com). CodeRover also supports GitHub Copilot subscriptions.
- **Built-in code review:** Review changes in the Changes tab before committing them. CodeRover does not commit unless you ask it to.

## Getting started

1. [Download](../../releases/latest) and install the build for your platform using the instructions below.
2. Open CodeRover and configure an AI provider in settings, or connect a local model through Ollama.
3. Attach a project folder in the composer, describe a task, and review the resulting changes in the Changes tab.

For provider setup, app usage, and troubleshooting, see the [CodeRover documentation](https://coderover.dev/docs).

### Prerequisites

- A modern 64-bit OS: Windows 10/11, macOS 11 (Big Sur) or later, or a Debian/Ubuntu-based Linux distribution.
- An AI provider API key (Anthropic, OpenAI, or an OpenAI-compatible provider), a GitHub Copilot subscription, or a local model through [Ollama](https://ollama.com). CodeRover itself does not require an account.

Everything else - including the Java runtime and database CodeRover uses - is bundled in the installer. No extra setup required.

### Install

Download the latest build for your platform from the [**Releases**](../../releases/latest) page, or use the auto-detecting download button at [coderover.dev](https://coderover.dev):

| Platform | Installer |
| --- | --- |
| Windows 10/11 (x64) | `CodeRover_<version>_x64-setup.exe` |
| macOS (Apple Silicon) | `CodeRover_<version>_aarch64.dmg` |
| macOS (Intel) | `CodeRover_<version>_x64.dmg` |
| Linux (Debian/Ubuntu) | `CodeRover_<version>_amd64.deb` |

On Linux, install the package with `sudo apt install ./CodeRover_<version>_amd64.deb`.

> **Heads up:** Windows or macOS may warn about an unrecognized or unknown publisher. See [Why the "unknown publisher" warning?](#why-the-unknown-publisher-warning) for platform-specific guidance.

### Verifying your download

When a release includes a `SHA256SUMS.txt` file, compare the hash of your download against the matching line in that file:

```powershell
# Windows (PowerShell)
Get-FileHash .\CodeRover_<version>_x64-setup.exe -Algorithm SHA256
```

```bash
# macOS / Linux
shasum -a 256 CodeRover_<version>_*.dmg   # macOS
sha256sum CodeRover_<version>_amd64.deb    # Linux
```

### Updates

CodeRover on **Windows and macOS** updates itself automatically via the built-in updater. On **Linux**, download and reinstall the latest `.deb` to upgrade. You can always grab the newest build from the [Releases](../../releases/latest) page.

## Why the "unknown publisher" warning?

Windows and macOS may show a caution dialog if they cannot verify the publisher. Download from the official [Releases](../../releases/latest) page and check the release information before proceeding. A checksum can help detect a mismatched download, but it does not independently verify the publisher (see [Verifying your download](#verifying-your-download)).

If you decide to continue, here are the platform-specific steps:

**Windows (Defender SmartScreen)**

1. Run the downloaded `CodeRover_<version>_x64-setup.exe`.
2. When the blue **"Windows protected your PC"** dialog appears, click **More info**.
3. Click **Run anyway**, then continue through the installer.

> If you don't see a **Run anyway** button (only **Don't run**), SmartScreen is set to *Block* mode on your machine. Either set **Windows Security → App & browser control → Reputation-based protection → Check apps and files** to **Warn**, or clear the download's "from the internet" flag first with PowerShell:
> ```powershell
> Unblock-File -Path "$HOME\Downloads\CodeRover_<version>_x64-setup.exe"
> ```

**macOS (Gatekeeper)**

1. Open the downloaded `.dmg` and drag **CodeRover** into **Applications**.
2. In **Applications**, **right-click** (or Control-click) **CodeRover** and choose **Open**.
3. Confirm in the dialog. After this first launch, it opens normally like any other app.

**Linux** — the `.deb` package is not affected; install it normally with `sudo apt install ./CodeRover_<version>_amd64.deb`.

## This repository

This repository is the public download, auto-update, and feedback hub for the CodeRover desktop app. It does not contain the application source code. Use it to:

- Download releases from the [Releases](../../releases) page
- File bugs and feature requests

Releases provide platform installers and may also include updater bundles, an updater manifest, and checksums for verifying downloads.

## Feedback

Report problems or feature requests in the [Issues](../../issues) tab. When filing an issue, please include:

- The app version
- Your operating system and version
- Steps to reproduce
- Expected vs. actual behavior
- Screenshots or videos

## License

© Runnable, Inc. All rights reserved.

## Data and Telemetry

CodeRover and the commands it runs execute locally. When you use a cloud AI provider, your prompts and relevant context, which may include code, are sent to that provider to process your requests. You can also configure a local model through Ollama.

The [coderover.dev](https://coderover.dev) website uses Google Analytics to measure page visits and download clicks to improve the product.
