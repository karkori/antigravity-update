# antigravity-update

Linux script to keep **Antigravity Desktop**, **Antigravity IDE**, and the **`agy` CLI** up to date from their official channels. If a component is missing, it warns and offers to install it.

> Unofficial project. Not affiliated with Google.

## Features

- Updates Antigravity Desktop, Antigravity IDE, and the `agy` CLI.
- Detects missing components and asks which ones to install.
- Downloads official artifacts, validates them, and replaces the installation atomically.
- Asks for confirmation before closing apps and warns when an agent or task may be running.
- Keeps one backup per app and rolls back automatically if verification fails.
- Leaves no temporary files or stray downloads.
- Never downgrades an installed version that is newer than the published one.
- `--check` to inspect everything without changing anything.

## Requirements

- Linux x86_64 or ARM64.
- `bash`, `curl`, `jq`, `tar`, `python3`, `flock`, and `sudo`.
- Network access to `antigravity.google`, `storage.googleapis.com`, `edgedl.me.gvt1.com`, and the `*.run.app` update services.

## Installation

### Clone (recommended for updates)

```bash
git clone https://github.com/karkori/antigravity-update.git
cd antigravity-update
install -m 755 antigravity-update ~/.local/bin/antigravity-update
```

Make sure `~/.local/bin` is in your `PATH`.

### Quick install without cloning

The repository is public, so you can download the script directly:

```bash
mkdir -p ~/.local/bin
curl -fsSL https://raw.githubusercontent.com/karkori/antigravity-update/main/antigravity-update -o ~/.local/bin/antigravity-update
chmod +x ~/.local/bin/antigravity-update
antigravity-update --check
```

This URL tracks the `main` branch. For a pinned version, use a tag or commit hash instead of `main`.

### Alternative: unlisted gist

A mirrored copy is also available as an unlisted gist:

```bash
mkdir -p ~/.local/bin
curl -fsSL https://gist.githubusercontent.com/karkori/ec5683bef1c182cda24288ffc564bdd5/raw/antigravity-update -o ~/.local/bin/antigravity-update
chmod +x ~/.local/bin/antigravity-update
antigravity-update --check
```

The gist is unlisted, but anyone with the link can download it. The repository remains the canonical, versioned source.

## Usage

```bash
# Check for updates and missing components
antigravity-update --check

# Update interactively
antigravity-update

# Install anything missing and update the rest without asking
antigravity-update --install-missing --yes

# Update only what is installed, without asking
antigravity-update --skip-missing --yes
```

### Options

| Option | Description |
|---|---|
| `-c`, `--check` | Check only. Exits with code `10` if there is anything to update or install. |
| `-i`, `--install-missing` | Install missing components without asking. |
| `--skip-missing` | Skip missing components without asking. |
| `-y`, `--yes` | Do not ask for confirmation. Missing components are skipped unless `--install-missing` is also used. |
| `-f`, `--force` | Reinstall the apps and force the `agy` check. |
| `--clean` | Remove backups when done. |
| `-h`, `--help` | Show help. |

When more than one component is missing, interactive mode shows a menu like this:

```text
Missing components:
  1) Antigravity Desktop
  2) Antigravity IDE
  3) agy CLI
What do you want to install? Space-separated numbers, "all", or "none" [none]:
```

## What it does

1. Queries the official version feeds for each component.
2. Compares the published version with the installed one.
3. If something is missing, warns and asks whether to install it.
4. Downloads the artifact into a temporary directory and validates its contents and version.
5. Asks for confirmation before closing any running applications.
6. Installs or updates, fixes ownership and permissions, and creates launchers and icons if needed.
7. Verifies the result; if anything fails, restores the previous version.
8. Removes temporary files and prints a summary.

## Paths

| Component | Installation | Backup |
|---|---|---|
| Antigravity Desktop | `/opt/Antigravity` | `/opt/Antigravity.bak` |
| Antigravity IDE | `/opt/AntigravityIDE` | `/opt/AntigravityIDE.bak` |
| `agy` CLI | `~/.local/bin/agy` or `~/.gemini/bin/agy` | — |

The script prefers `~/.local/bin/agy` (the copy in `PATH`) and falls back to the one managed by Antigravity in `~/.gemini/bin/agy`.

## Notes

- The IDE is updated from its live update feed, not from the static HTML on the download page.
- If the installed IDE version is newer than the published one, the script does not downgrade it; it only reports it.
- Apps are closed only after confirmation unless `--yes` is used.
- The script modifies paths under `/opt`, so installing and updating the apps requires `sudo`.

## Troubleshooting

- **`Missing required command`**: install the corresponding package (`jq`, `curl`, `python3`, etc.).
- **A component is not detected**: check that it is installed in the expected path (`/opt/Antigravity`, `/opt/AntigravityIDE`, or `~/.local/bin/agy`).
- **The IDE shows “Update Available”**: run `antigravity-update --check`. The live channel may be offering a version older than yours.
- **`chrome-sandbox` error**: the script sets it to `root:root` mode `4755`; make sure `/opt` is not on a `nosuid` filesystem.

## Disclaimer

Use at your own risk. The script moves installations under `/opt` and may close running applications.
