# Claw Code Rust Fork Notes

This Rust workspace is used in a personal fork that adds multi-provider support and Gemini routing in the CLI/runtime path.

## Original Author / Upstream

- Upstream project: [instructkr/claw-code](https://github.com/instructkr/claw-code)
- This fork keeps credit to original authors and documents fork-only changes.

## Fork Changes in Rust

- Added `ProviderKind::Gemini` and Gemini metadata/model detection.
- Added Gemini OpenAI-compatible config:
  - `GEMINI_API_KEY`
  - `GEMINI_BASE_URL` (default: `https://generativelanguage.googleapis.com/v1beta/openai`)
- Added provider override support:
  - `CLAW_PROVIDER=anthropic|xai|openai|gemini`
- Updated CLI runtime path to use provider-aware client selection.

## Changed Files

- `crates/api/src/providers/mod.rs`
- `crates/api/src/providers/openai_compat.rs`
- `crates/api/src/client.rs`
- `crates/api/src/lib.rs`
- `crates/claw-cli/src/main.rs`

## Build and Run

```bash
cargo build --release -p claw-cli
./target/release/claw --help
```

## Gemini Quick Start

```bash
export GEMINI_API_KEY="your_key"
export GEMINI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"  # optional
export CLAW_PROVIDER="gemini"  # optional for custom model names

./target/release/claw --model gemini "hello"
```

## Global Command (optional)

```bash
mkdir -p "$HOME/.local/bin"
ln -sf "$PWD/target/release/claw" "$HOME/.local/bin/claw"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zshrc"
source "$HOME/.zshrc"
hash -r
```

Then:

```bash
claw --model gemini
```
# Claw Code Rust Fork Notes

This Rust workspace is used in a personal fork that adds multi-provider support and Gemini routing in the CLI/runtime path.

## Original Author / Upstream

- Upstream project: [instructkr/claw-code](https://github.com/instructkr/claw-code)
- This fork keeps credit to original authors and documents fork-only changes.

## Fork Changes in Rust

- Added `ProviderKind::Gemini` and Gemini metadata/model detection.
- Added Gemini OpenAI-compatible config:
  - `GEMINI_API_KEY`
  - `GEMINI_BASE_URL` (default: `https://generativelanguage.googleapis.com/v1beta/openai`)
- Added provider override support:
  - `CLAW_PROVIDER=anthropic|xai|openai|gemini`
- Updated CLI runtime path to use provider-aware client selection.

## Changed Files

- `crates/api/src/providers/mod.rs`
- `crates/api/src/providers/openai_compat.rs`
- `crates/api/src/client.rs`
- `crates/api/src/lib.rs`
- `crates/claw-cli/src/main.rs`

## Build and Run

```bash
cargo build --release -p claw-cli
./target/release/claw --help
```

## Gemini Quick Start

```bash
export GEMINI_API_KEY="your_key"
export GEMINI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"  # optional
export CLAW_PROVIDER="gemini"  # optional for custom model names

./target/release/claw --model gemini "hello"
```

## Global Command (optional)

```bash
mkdir -p "$HOME/.local/bin"
ln -sf "$PWD/target/release/claw" "$HOME/.local/bin/claw"
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zshrc"
source "$HOME/.zshrc"
hash -r
```

Then:

```bash
claw --model gemini
```
# Claw Code

Claw Code is a local coding-agent CLI implemented in safe Rust. It is **Claude Code inspired** and developed as a **clean-room implementation**: it aims for a strong local agent experience, but it is **not** a direct port or copy of Claude Code.

The Rust workspace is the current main product surface. The `claw` binary provides interactive sessions, one-shot prompts, workspace-aware tools, local agent workflows, and plugin-capable operation from a single workspace.

## Current status

- **Version:** `0.1.0`
- **Release stage:** initial public release, source-build distribution
- **Primary implementation:** Rust workspace in this repository
- **Platform focus:** macOS and Linux developer workstations

## Fork customizations (your work)

This fork adds multi-provider runtime support beyond Anthropic and includes Gemini support in the main CLI path.

### What was added

- Provider-aware routing in the runtime chat flow (not only in the low-level API crate)
- Explicit provider override via `CLAW_PROVIDER`
  - supported values: `anthropic`, `xai`, `openai`, `gemini`
- Gemini provider support via OpenAI-compatible endpoint
  - `GEMINI_API_KEY`
  - `GEMINI_BASE_URL` (default: `https://generativelanguage.googleapis.com/v1beta/openai`)
- Gemini model alias handling
  - `gemini` -> `gemini-2.5-pro`
  - `gemini-pro` -> `gemini-2.5-pro`
  - `gemini-flash` -> `gemini-2.5-flash`
- Improved provider detection for non-Anthropic model families (xAI/OpenAI/Gemini)

### Files changed for this fork feature

- `crates/api/src/providers/mod.rs`
- `crates/api/src/providers/openai_compat.rs`
- `crates/api/src/client.rs`
- `crates/api/src/lib.rs`
- `crates/claw-cli/src/main.rs`
- `README.md` (this file)

## Install, build, and run

### Prerequisites

- Rust stable toolchain
- Cargo
- Provider credentials for the model you want to use

### Authentication

Anthropic-compatible models:

```bash
export ANTHROPIC_API_KEY="..."
# Optional when using a compatible endpoint
export ANTHROPIC_BASE_URL="https://api.anthropic.com"
```

Grok models:

```bash
export XAI_API_KEY="..."
# Optional when using a compatible endpoint
export XAI_BASE_URL="https://api.x.ai"
```

OpenAI-compatible models (OpenAI and compatible gateways):

```bash
export OPENAI_API_KEY="..."
# Optional when using a compatible endpoint or local gateway
export OPENAI_BASE_URL="https://api.openai.com/v1"
```

Gemini models:

```bash
export GEMINI_API_KEY="..."
# Optional override for Gemini OpenAI-compatible endpoint
export GEMINI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"
```

Provider selection for custom/unknown model names:

```bash
# Optional override when model family is ambiguous
# accepted values: anthropic, xai, openai, gemini
export CLAW_PROVIDER="openai"
```

OAuth login is also available:

```bash
cargo run --bin claw -- login
```

### Install locally

```bash
cargo install --path crates/claw-cli --locked
```

### Build from source

```bash
cargo build --release -p claw-cli
```

### Run

From the workspace:

```bash
cargo run --bin claw -- --help
cargo run --bin claw --
cargo run --bin claw -- prompt "summarize this workspace"
cargo run --bin claw -- --model sonnet "review the latest changes"
```

From the release build:

```bash
./target/release/claw
./target/release/claw prompt "explain crates/runtime"
```

### Make `claw` available globally (macOS/zsh)

After building, create a user-level symlink:

```bash
mkdir -p "$HOME/.local/bin"
ln -sf "$PWD/target/release/claw" "$HOME/.local/bin/claw"
```

Ensure `~/.local/bin` is in PATH (for zsh):

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> "$HOME/.zshrc"
source "$HOME/.zshrc"
hash -r
```

Then run from any folder:

```bash
claw --help
```

### Gemini quick start

```bash
export GEMINI_API_KEY="your_key"
# optional
export GEMINI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai"
# optional for ambiguous/custom model names
export CLAW_PROVIDER="gemini"

claw --model gemini "say hi in one line"
```

## Supported capabilities

- Interactive REPL and one-shot prompt execution
- Saved-session inspection and resume flows
- Built-in workspace tools for shell, file read/write/edit, search, web fetch/search, todos, and notebook updates
- Slash commands for status, compaction, config inspection, diff, export, session management, and version reporting
- Local agent and skill discovery with `claw agents` and `claw skills`
- Plugin discovery and management through the CLI and slash-command surfaces
- OAuth login/logout plus model/provider selection from the command line
- Workspace-aware instruction/config loading (`CLAW.md`, config files, permissions, plugin settings)

## Current limitations

- Public distribution is **source-build only** today; this workspace is not set up for crates.io publishing
- GitHub CI verifies `cargo check`, `cargo test`, and release builds, but automated release packaging is not yet present
- Current CI targets Ubuntu and macOS; Windows release readiness is still to be established
- Some live-provider integration coverage is opt-in because it requires external credentials and network access
- The command surface may continue to evolve during the `0.x` series

## Implementation

The Rust workspace is the active product implementation. It currently includes these crates:

- `claw-cli` — user-facing binary
- `api` — provider clients and streaming
- `runtime` — sessions, config, permissions, prompts, and runtime loop
- `tools` — built-in tool implementations
- `commands` — slash-command registry and handlers
- `plugins` — plugin discovery, registry, and lifecycle support
- `lsp` — language-server protocol support types and process helpers
- `server` and `compat-harness` — supporting services and compatibility tooling

## Roadmap

- Publish packaged release artifacts for public installs
- Add a repeatable release workflow and longer-lived changelog discipline
- Expand platform verification beyond the current CI matrix
- Add more task-focused examples and operator documentation
- Continue tightening feature coverage and UX polish across the Rust implementation

## Release notes

- Draft 0.1.0 release notes: [`docs/releases/0.1.0.md`](docs/releases/0.1.0.md)

## License

See the repository root for licensing details.

## Attribution note for public forks

If you publish this as your own fork/repo, keep attribution clear:

- Keep the original upstream repository link visible
- Keep original license text and notices intact
- Clearly label your changes as fork-specific modifications
- Avoid implying affiliation or original authorship of upstream work

Suggested attribution snippet:

```text
This repository is a personal fork of the Claw Code project.
Original upstream work and credits belong to the original authors/maintainers.
This fork adds provider-selection improvements and Gemini support in the Rust CLI/runtime flow.
```
