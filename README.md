[README.md](https://github.com/user-attachments/files/36614324/README.md)
# Universal Minecraft Launcher (UMC)

**A Rust-based Minecraft launcher and experimental game-engine workspace targeting Minecraft Java Edition 1.21.1 compatibility.**

UMC is an in-progress project exploring launcher/runtime management, Minecraft data formats, world storage, asset handling, rendering, and gameplay systems in Rust.

> **Project status: Experimental / PARTIAL.** This repository is not a complete Minecraft replacement and does not claim full vanilla compatibility.

## Project scope

The root Cargo workspace contains the launcher and core data/engine crates:

| Crate | Responsibility |
|---|---|
| `umc-core` | Shared core types and utilities |
| `umc-nbt` | NBT data handling |
| `umc-storage` | Storage and persistence |
| `umc-world` | World data and related logic |
| `umc-java` | Java runtime and integration |
| `umc-launcher` | Launcher functionality |
| `umc-engine-core` | Engine foundations |
| `umc-engine-world` | Engine world systems |
| `umc-engine-assets` | Asset loading and resolution |
| `umc-engine-renderer` | Rendering systems |
| `umc-engine-app` | Application and gameplay integration |
| `umc-engine-audio` | Audio systems |
| `umc-engine-inventory` | Inventory and item systems |

An isolated `phase4_1` Cargo workspace contains additional engine components for lighting, collision, audio devices, HUD, and Phase 4.1 integration.

## Current implementation status

The project has substantial implemented code, but completion varies by subsystem.

| Area | Current status |
|---|---|
| Rust launcher and Java integration | Implemented components; ongoing integration |
| NBT and Anvil storage | Implemented; compatibility needs reproducible regression runs |
| World and block systems | In active development |
| Asset loading | In active development |
| Rendering | Renderer and several rendering paths implemented; vanilla parity incomplete |
| Inventory and durability | Implemented components; gameplay integration is being validated |
| Audio | Engine and device components exist; coverage varies |
| Item models | Incomplete; some paths still use simplified geometry |
| Entity models and animation | Incomplete |
| Vanilla world-generation parity | Incomplete |
| Multiplayer | Not implemented as a complete system |

### Compatibility and test evidence

Some project reports describe a successful Minecraft Java 1.21.1 Phase 9 Anvil interoperability run. Other saved test artifacts record that external interoperability was blocked because a server JAR or template world was unavailable.

For that reason, **external Phase 9 interoperability should be treated as unverified until the test is reproduced from a clean checkout with the required inputs**. A test that prints `SKIPPED` is not a passing interoperability test.

## Requirements

- Rust toolchain with Cargo.
- Git.
- Windows is the primary development environment used for this workspace.
- Additional native build prerequisites may be required by platform-specific renderer/audio dependencies.

Check the installed toolchain:

```powershell
rustc --version
cargo --version
```

## Build and test

Run commands from the repository root.

### Main workspace

```powershell
cargo fmt --all -- --check
cargo check --workspace
cargo build --workspace
cargo build --workspace --release
cargo test --workspace
cargo clippy --workspace --all-targets
```

### Isolated Phase 4.1 workspace

```powershell
Push-Location .\phase4_1
cargo fmt --all -- --check
cargo check --workspace
cargo build --workspace
cargo build --workspace --release
cargo test --workspace
cargo clippy --workspace --all-targets
Pop-Location
```

### Phase 9 external Anvil interoperability

The integration test is:

```powershell
cargo test -p umc-engine-world --test phase9_anvil_interop -- --nocapture
```

It uses external inputs supplied through environment variables:

```powershell
$env:UMC_MC_SERVER_JAR = "C:\path\to\minecraft-server-1.21.1.jar"
$env:UMC_MC_TEMPLATE_WORLD = "C:\path\to\valid-template-world"
cargo test -p umc-engine-world --test phase9_anvil_interop -- --nocapture
```

Use a valid Minecraft Java Edition 1.21.1 server JAR and a compatible template world. Do not commit proprietary game/server assets or personal worlds to this repository unless their redistribution rights are clear.

## Repository layout

```text
.
├── Cargo.toml
├── Cargo.lock
├── crates/
│   ├── umc-core/
│   ├── umc-nbt/
│   ├── umc-storage/
│   ├── umc-world/
│   ├── umc-java/
│   ├── umc-launcher/
│   └── umc-engine-*/
├── phase4_1/
│   ├── Cargo.toml
│   └── crates/
└── project/
    ├── phase6_*/
    ├── complete_engine_milestone/
    └── screenshots/
```

Generated build output, local launcher instances, logs, worlds, credentials, and local environment files should remain outside version control.

## Development principles

- Preserve working behavior and existing public interfaces where practical.
- Prefer real implementations over placeholders or demonstration-only code.
- Keep collision, outline, and occlusion semantics separate.
- Keep Minecraft-version-specific behavior explicit.
- Add regression tests for every meaningful behavior change.
- Record external verification inputs and results.
- Mark incomplete or unverified behavior honestly.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance and [PUBLISH_CHECKLIST.md](PUBLISH_CHECKLIST.md) before making the repository public.

## Licensing

No license is included in this starter kit. The repository owner must choose a license and confirm the redistribution rights for all bundled assets and generated reference data before publishing.

Until a license is added, do not assume that the public can reuse, modify, or redistribute the code.
