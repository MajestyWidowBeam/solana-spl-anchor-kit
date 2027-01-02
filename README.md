# Solana Spl Anchor Kit

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-MajestyWidowBeam%2Fsolana-spl-anchor-kit-0A66C2?logo=github)](https://skills.sh/MajestyWidowBeam/solana-spl-anchor-kit)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/MajestyWidowBeam/solana-spl-anchor-kit)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/MajestyWidowBeam/solana-spl-anchor-kit)

Production-ready AI coding agent skills for **Solana Spl Anchor Kit** (`anchor`, `solana`, `rust`, `web3`, `crypto`, `security-kit`, `oauth`, `ci-cd-pipeline`, `webgpu`, `video-scene-detection`, `trpc-nextjs`, `webgl`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@anchor -y && node .agents/skills/anchor/scripts/check-anchor.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit -y && node .agents/skills/anchor/scripts/check-anchor.mjs --json
npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit --skill anchor --skill solana -y && node .agents/skills/anchor/scripts/check-anchor.mjs --json
```

## Included Skills (12)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`anchor`](./skills/anchor/SKILL.md)** | Web3 And Blockchain | [`check-anchor.mjs`](./skills/anchor/scripts/check-anchor.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@anchor -y && node .agents/skills/anchor/scripts/check-anchor.mjs --json` | Production Solana Anchor program engineering covering canonical PDA derivation, strict `#[derive(Accounts)]` constr... |
| 2 | **[`solana`](./skills/solana/SKILL.md)** | Web3 And Blockchain | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@solana -y && node .agents/skills/solana/scripts/check-solana.mjs --json` | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump de... |
| 3 | **[`rust`](./skills/rust/SKILL.md)** | Memory-Safe Systems Backend Languages | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@rust -y && node .agents/skills/rust/scripts/check-rust.mjs --json` | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, chec... |
| 4 | **[`web3`](./skills/web3/SKILL.md)** | Web3 And Blockchain | [`check-web3.mjs`](./skills/web3/scripts/check-web3.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@web3 -y && node .agents/skills/web3/scripts/check-web3.mjs --json` | Production EVM Web3 client and indexing architecture using viem fallback RPC transports, strict bigint wei arithmet... |
| 5 | **[`crypto`](./skills/crypto/SKILL.md)** | Web3 And Blockchain | [`check-crypto.mjs`](./skills/crypto/scripts/check-crypto.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@crypto -y && node .agents/skills/crypto/scripts/check-crypto.mjs --json` | Production cryptocurrency market-data and execution engineering enforcing fixed-point Decimal accounting, L2 orderb... |
| 6 | **[`security-kit`](./skills/security-kit/SKILL.md)** | Application Security & Hardening | [`check-security-kit.mjs`](./skills/security-kit/scripts/check-security-kit.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@security-kit -y && node .agents/skills/security-kit/scripts/check-security-kit.mjs --json` | Production application security kit implementing DNS-resolved SSRF egress filtering (`is_global`), constant-time `h... |
| 7 | **[`oauth`](./skills/oauth/SKILL.md)** | Auth Identity And Security | [`check-oauth.mjs`](./skills/oauth/scripts/check-oauth.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@oauth -y && node .agents/skills/oauth/scripts/check-oauth.mjs --json` | Production OAuth 2.1 and OpenID Connect authentication patterns covering mandatory PKCE (S256), constant-time CSRF ... |
| 8 | **[`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md)** | CI CD Automation | [`check-ci-cd-pipeline.mjs`](./skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@ci-cd-pipeline -y && node .agents/skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs --json` | Production CI/CD pipeline design in GitHub Actions enforcing commit-SHA pinned actions, least-privilege permissions... |
| 9 | **[`webgpu`](./skills/webgpu/SKILL.md)** | Web 3d And Shaders | [`check-webgpu.mjs`](./skills/webgpu/scripts/check-webgpu.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@webgpu -y && node .agents/skills/webgpu/scripts/check-webgpu.mjs --json` | Production WebGPU and WGSL compute/render pipeline patterns covering workgroup shared memory, uniform-control-flow ... |
| 10 | **[`video-scene-detection`](./skills/video-scene-detection/SKILL.md)** | Video Analysis And Editing | [`check-video-scene-detection.mjs`](./skills/video-scene-detection/scripts/check-video-scene-detection.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@video-scene-detection -y && node .agents/skills/video-scene-detection/scripts/check-video-scene-detection.mjs --json` | Production video shot-boundary and scene-cut detection using streaming FFmpeg `select=gt(scene)` filters, rational ... |
| 11 | **[`trpc-nextjs`](./skills/trpc-nextjs/SKILL.md)** | Fullstack Typescript Web | [`check-trpc-nextjs.mjs`](./skills/trpc-nextjs/scripts/check-trpc-nextjs.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@trpc-nextjs -y && node .agents/skills/trpc-nextjs/scripts/check-trpc-nextjs.mjs --json` | Production end-to-end type-safe API architecture with tRPC v11 and Next.js App Router covering per-request context ... |
| 12 | **[`webgl`](./skills/webgl/SKILL.md)** | Web 3d And Shaders | [`check-webgl.mjs`](./skills/webgl/scripts/check-webgl.mjs) | `npx -y skills add MajestyWidowBeam/solana-spl-anchor-kit@webgl -y && node .agents/skills/webgl/scripts/check-webgl.mjs --json` | Production WebGL2 and GLSL ES 3.00 rendering patterns covering `std140` Uniform Buffer Objects, hardware instancing... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/anchor/scripts/check-anchor.mjs --json
node skills/anchor/scripts/check-anchor.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
