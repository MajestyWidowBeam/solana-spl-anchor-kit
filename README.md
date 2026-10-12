# Solana Program Library (SPL), Anchor IDL Generation & Rust On-Chain Rules

Solana Program Library (SPL), Anchor IDL Generation & Rust On-Chain Rules — production Agent Skills (anchor, solana, rust, web3, crypto) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `MajestyWidowBeam/solana-spl-anchor-kit`
- **Skills**: 12 domain-native Agent Skills
- **Stacks**: GLSL ES 3.00 / WebGL2 Instanced Draw Calls, UBOs & Context-Loss Recovery (1), GitHub Actions YAML / OIDC, SHA-Pinned Supply Chain & Digest Promotion (1), Python / Decimal Orderbook Risk Engine, Slippage Bounds & HMAC-SHA256 Exchange Signing (1), Python / SSRF DNS-Pinning Egress Guard, Constant-Time HMAC & Replay Protection (1), Python 3.12 / FFmpeg (`showinfo` + `ffprobe`) Streaming Shot-Boundary Detection (1), Rust / Anchor (Solana Programs, PDAs & SPL Token-2022 CPI) (1), Rust / Solana Program SDK, PDA Derivation, Compute Budgets & SPL Token-2022 (1), Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math (1), TypeScript / OAuth 2.1 Authorization Code + PKCE (S256) & OIDC (1), TypeScript / tRPC v11 + Next.js App Router (`fetchRequestHandler`, Zod & SuperJSON) (1), TypeScript / viem, EIP-1193 Multi-Provider RPC Failover, SIWE Auth & Reorg-Safe Indexing (1), WGSL / WebGPU Compute Pipelines, Workgroup Shared Memory & Uniform Alignment (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add MajestyWidowBeam/solana-spl-anchor-kit
```

List available skills or install specific skills selectively:

```bash
npx skills add MajestyWidowBeam/solana-spl-anchor-kit --list
npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill anchor
npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill anchor --skill solana
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`anchor`](./skills/anchor/SKILL.md) | Anchor | Web3 And Blockchain | Rust / Anchor (Solana Programs, PDAs & SPL Token-2022 CPI) | [`check-anchor.mjs`](./skills/anchor/scripts/check-anchor.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill anchor` |
| 2 | [`solana`](./skills/solana/SKILL.md) | Solana | Web3 And Blockchain | Rust / Solana Program SDK, PDA Derivation, Compute Budgets & SPL Token-2022 | [`check-solana.mjs`](./skills/solana/scripts/check-solana.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill solana` |
| 3 | [`rust`](./skills/rust/SKILL.md) | Rust | Memory-Safe Systems Backend Languages | Rust 2021+ / Ownership Architecture, Validated Newtypes, Typed Errors & Checked Math | [`check-rust.mjs`](./skills/rust/scripts/check-rust.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill rust` |
| 4 | [`web3`](./skills/web3/SKILL.md) | Web3 | Web3 And Blockchain | TypeScript / viem, EIP-1193 Multi-Provider RPC Failover, SIWE Auth & Reorg-Safe Indexing | [`check-web3.mjs`](./skills/web3/scripts/check-web3.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill web3` |
| 5 | [`crypto`](./skills/crypto/SKILL.md) | Crypto | Web3 And Blockchain | Python / Decimal Orderbook Risk Engine, Slippage Bounds & HMAC-SHA256 Exchange Signing | [`check-crypto.mjs`](./skills/crypto/scripts/check-crypto.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill crypto` |
| 6 | [`security-kit`](./skills/security-kit/SKILL.md) | Security Kit | Application Security & Hardening | Python / SSRF DNS-Pinning Egress Guard, Constant-Time HMAC & Replay Protection | [`check-security-kit.mjs`](./skills/security-kit/scripts/check-security-kit.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill security-kit` |
| 7 | [`oauth`](./skills/oauth/SKILL.md) | OAuth | Auth Identity And Security | TypeScript / OAuth 2.1 Authorization Code + PKCE (S256) & OIDC | [`check-oauth.mjs`](./skills/oauth/scripts/check-oauth.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill oauth` |
| 8 | [`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md) | CI CD Pipeline | CI CD Automation | GitHub Actions YAML / OIDC, SHA-Pinned Supply Chain & Digest Promotion | [`check-ci-cd-pipeline.mjs`](./skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill ci-cd-pipeline` |
| 9 | [`webgpu`](./skills/webgpu/SKILL.md) | WebGPU | Web 3d And Shaders | WGSL / WebGPU Compute Pipelines, Workgroup Shared Memory & Uniform Alignment | [`check-webgpu.mjs`](./skills/webgpu/scripts/check-webgpu.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill webgpu` |
| 10 | [`video-scene-detection`](./skills/video-scene-detection/SKILL.md) | Video Scene Detection | Video Analysis And Editing | Python 3.12 / FFmpeg (`showinfo` + `ffprobe`) Streaming Shot-Boundary Detection | [`check-video-scene-detection.mjs`](./skills/video-scene-detection/scripts/check-video-scene-detection.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill video-scene-detection` |
| 11 | [`trpc-nextjs`](./skills/trpc-nextjs/SKILL.md) | tRPC Next.js | Fullstack Typescript Web | TypeScript / tRPC v11 + Next.js App Router (`fetchRequestHandler`, Zod & SuperJSON) | [`check-trpc-nextjs.mjs`](./skills/trpc-nextjs/scripts/check-trpc-nextjs.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill trpc-nextjs` |
| 12 | [`webgl`](./skills/webgl/SKILL.md) | WebGL | Web 3d And Shaders | GLSL ES 3.00 / WebGL2 Instanced Draw Calls, UBOs & Context-Loss Recovery | [`check-webgl.mjs`](./skills/webgl/scripts/check-webgl.mjs) | `npx skills add MajestyWidowBeam/solana-spl-anchor-kit --skill webgl` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`anchor`](./skills/anchor/SKILL.md) | Production Solana Anchor program engineering covering canonical PDA derivation, strict `#[derive(Accounts)]` constraints, checked arithmetic, rent-safe closure, and SPL `transfer_checked` CPIs. | [Architecture](./skills/anchor/references/architecture-rules.md) · [Checklist](./skills/anchor/references/verification-checklist.md) |
| [`solana`](./skills/solana/SKILL.md) | Production native Solana program engineering covering strict account-owner/signer validation, canonical PDA bump derivation, checked u64 lamport arithmetic, SPL Token2022 CPIs, and compute-unit discipline. | [Architecture](./skills/solana/references/architecture-rules.md) · [Checklist](./skills/solana/references/verification-checklist.md) |
| [`rust`](./skills/rust/SKILL.md) | Production Rust backend engineering covering panic-free boundary parsing, validated newtype domain invariants, checked integer arithmetic, structured `Error` enums, and clippy lint hygiene. | [Architecture](./skills/rust/references/architecture-rules.md) · [Checklist](./skills/rust/references/verification-checklist.md) |
| [`web3`](./skills/web3/SKILL.md) | Production EVM Web3 client and indexing architecture using viem fallback RPC transports, strict bigint wei arithmetic, confirmation-depth finality buffers, parent-hash reorg rollback, and EIP-4361 SIWE authentication. | [Architecture](./skills/web3/references/architecture-rules.md) · [Checklist](./skills/web3/references/verification-checklist.md) |
| [`crypto`](./skills/crypto/SKILL.md) | Production cryptocurrency market-data and execution engineering enforcing fixed-point Decimal accounting, L2 orderbook slippage bounds, stale-quote circuit breakers, and recvWindow-guarded HMAC-SHA256 API signing. | [Architecture](./skills/crypto/references/architecture-rules.md) · [Checklist](./skills/crypto/references/verification-checklist.md) |
| [`security-kit`](./skills/security-kit/SKILL.md) | Production application security kit implementing DNS-resolved SSRF egress filtering (`is_global`), constant-time `hmac.compare_digest` webhook verification, and bounded timestamp replay windows. | [Architecture](./skills/security-kit/references/architecture-rules.md) · [Checklist](./skills/security-kit/references/verification-checklist.md) |
| [`oauth`](./skills/oauth/SKILL.md) | Production OAuth 2.1 and OpenID Connect authentication patterns covering mandatory PKCE (S256), constant-time CSRF state validation, RFC 9207 issuer checks, and refresh-token rotation. | [Architecture](./skills/oauth/references/architecture-rules.md) · [Checklist](./skills/oauth/references/verification-checklist.md) |
| [`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md) | Production CI/CD pipeline design in GitHub Actions enforcing commit-SHA pinned actions, least-privilege permissions, deterministic builds, SLSA provenance attestations, and digest promotion. | [Architecture](./skills/ci-cd-pipeline/references/architecture-rules.md) · [Checklist](./skills/ci-cd-pipeline/references/verification-checklist.md) |
| [`webgpu`](./skills/webgpu/SKILL.md) | Production WebGPU and WGSL compute/render pipeline patterns covering workgroup shared memory, uniform-control-flow barriers, 16-byte struct alignment, and device-loss recovery. | [Architecture](./skills/webgpu/references/architecture-rules.md) · [Checklist](./skills/webgpu/references/verification-checklist.md) |
| [`video-scene-detection`](./skills/video-scene-detection/SKILL.md) | Production video shot-boundary and scene-cut detection using streaming FFmpeg `select=gt(scene)` filters, rational `ffprobe` timebases, minimum shot-length debouncing, and bounded subprocess hygiene. | [Architecture](./skills/video-scene-detection/references/architecture-rules.md) · [Checklist](./skills/video-scene-detection/references/verification-checklist.md) |
| [`trpc-nextjs`](./skills/trpc-nextjs/SKILL.md) | Production end-to-end type-safe API architecture with tRPC v11 and Next.js App Router covering per-request context factories, middleware auth/tenant guards, Zod schemas, and server hydration. | [Architecture](./skills/trpc-nextjs/references/architecture-rules.md) · [Checklist](./skills/trpc-nextjs/references/verification-checklist.md) |
| [`webgl`](./skills/webgl/SKILL.md) | Production WebGL2 and GLSL ES 3.00 rendering patterns covering `std140` Uniform Buffer Objects, hardware instancing via VAOs, linear-to-sRGB pipelines, and `webglcontextlost` resource recovery. | [Architecture](./skills/webgl/references/architecture-rules.md) · [Checklist](./skills/webgl/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
solana-spl-anchor-kit/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── anchor/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-anchor.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/anchor/scripts/check-anchor.mjs
node skills/anchor/scripts/check-anchor.mjs --json --cwd .
node skills/anchor/scripts/check-anchor.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Majesty Widow Beam. See [LICENSE](./LICENSE).
