# ReVISE Verify — Polyglot AST/CPG, Concurrency & EVM Gas Guard (`Rust` • `Solidity` • `Go`)

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-ReVISE%20Verify%20v1-10b981?logo=githubactions&logoColor=white)](https://github.com/marketplace/actions/revise-verify-polyglot-ast-cpg-evm-gas-guard)
[![Languages](https://img.shields.io/badge/Stacks-Rust%20%7C%20Solidity%20%7C%20Go-38bdf8)](https://reviseverify.com)
[![Posture](https://img.shields.io/badge/Isolation-Zero--Retention%20RAM%20%2B%20SHA--256-f59e0b)](https://reviseverify.com/dashboard/developer)

> **Free Sandbox CI Key Included (`$0` — No Credit Card Required):**
> Sign in once with GitHub at **[reviseverify.com/dashboard/developer](https://reviseverify.com/dashboard/developer)** to mint an OIDC-bound `rv_live_...` CI key — **free up to `10,000` Fair Production LOC** (`target/`, `node_modules/`, `lib/`, `vendor/`, `tests/`, and `benches/` are automatically excluded).
>
> **One Key Forever (Zero Secret Rotation):** When your codebase grows past `10,000 LOC` or you enable AST-verified remediation patches (`deep-verify: "true"`), upgrading to **Core Team (`$149/mo` — `40k LOC`)**, **Polyglot Pro (`$599/mo` — `350k LOC`)**, or **Protocol Enterprise (`$1,999/mo` — `1.5M LOC`)** unlocks your full monorepo on **the exact same `REVISE_API_KEY`**.

---

## Why Engineering Teams Run ReVISE Verify Alongside `clippy`, `foundry`, and `golangci-lint`

Single-file linters inspect local syntax well, but production incidents in **Rust** nodes, **Solidity** contracts, and **Go** services happen **across module and crate boundaries**. ReVISE Verify builds an inter-procedural **Ultrametric Berkovich-Forest Code Property Graph (CPG)** paired with **read-only RAM ONNX GNN hotspot scoring** to catch:

| Language Stack | Cross-Module & Architecture Invariants Verified |
| :--- | :--- |
| **Rust (`Tokio` / `Reth` / Consensus / P2P)** | Synchronous `Mutex`/`RwLock` guards held across `.await` suspension boundaries; missing precondition checks across polymorphic `impl Trait` implementations; unvalidated P2P/RPC inputs reaching `redb`/`rocksdb` state sinks. |
| **Solidity (`Foundry` / `Hardhat`)** | 3-hop cross-contract state updates after external value calls; unprotected UUPS/Transparent proxy upgrade & initializer paths (with full C3 inheritance modifier & inline Yul slot resolution); EIP-170 `24,576 B` deploy-gas bloat guards. |
| **Go (`Consensus` / `gRPC` / Services)** | Unbounded goroutine lifecycle spawns, `defer Unlock()` / lock-order concurrency hazards, and cross-package state validation gaps. |

---

## What Appears Automatically on Your Pull Request

Every pull request receives an idempotent, SHA-256 attested engineering comment (updated in place on new commits — zero comment spam):

> ### ReVISE Verify — Polyglot AST/CPG & EVM Gas Guard
> - **Gate Status:** **ACTION REQUIRED (1 finding >= HIGH)**
> - **Scan Layer:** `Layer 2 — Verified Patch & EVM Deploy-Gas Proof` | **Stacks:** `rust, solidity` | **Fair Production LOC:** `28,410 LOC`
> - **SHA-256 Report Attestation:** `8f4c2e9a...d9103b`
>
> | # | Severity | Location | Plain-Language Issue & 3-Hop Trace | Business-Logic Proof | Execution / EVM Deploy-Gas Scorecard |
> |---|---|---|---|---|---|
> | 1 | **HIGH** | `crates/rpc/src/signer.rs:84..109` | Synchronous MutexGuard Held Across Async `.await` Boundary (`handle_sign_req -> acquire_slot -> broadcast_tx.await`) | `VERIFIED_PRESERVED` (0 residual CPG) | `Native Zero-Overhead (Rust/Go)` |
> | 2 | **HIGH** | `contracts/VaultBridge.sol:112..136` | External Value Call Executes Before Balance State Update (`settleWithdrawal -> _dispatchNative -> userBalances`) | `VERIFIED_PRESERVED` (0 residual CPG) | `-4,380 gas` (`18,410/24,576 B` EIP-170) |

When `deep-verify: "true"` is enabled on paid or 7-day B2B trial plans, collapsible **`Verified Unified Diff Fix`** blocks are attached directly below the table after passing AST type/symbol soundness and post-patch CPG re-verification (`0` residual graph violations).

---

## 60-Second Setup (3 Steps)

### Step 1 — Mint Your OIDC-Bound `rv_live_...` Key (`$0` Free Sandbox or Paid Team Plan)
1. Sign in with GitHub at **[https://reviseverify.com/dashboard/developer](https://reviseverify.com/dashboard/developer)**.
2. Click **Create Free Sandbox Key** (binds cryptographically to your verified GitHub user or organization slug).
3. In your GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret** and save it as **`REVISE_API_KEY`**.

### Step 2 — Add `.github/workflows/revise-verify.yml`

```yaml
name: ReVISE Verify — Polyglot AST/CPG & EVM Gas Guard

on:
  pull_request:
    branches: [main, master]
  push:
    branches: [main]

permissions:
  id-token: write       # Required: requests RS256 GitHub OIDC JWT bound to your org
  contents: read        # Required: checks out tracked production source files
  pull-requests: write  # Required: posts/updates the 4-Part Remediation PR comment

jobs:
  revise-verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run ReVISE Verify AST/CPG & Gas Guard
        uses: Thinmath/revise-verify-action@v1
        with:
          api-key: ${{ secrets.REVISE_API_KEY }}
          deep-verify: "false"       # "false" = $0 Layer-1 static CPG + ONNX GNN gate
                                     # "true"  = Layer-2 Verified Unified Diff + EVM Gas Proof (1 Carbon)
          fail-on-severity: "HIGH"   # CRITICAL | HIGH | MEDIUM | LOW | NONE
```

### Step 3 — Open a Pull Request
Push a branch and open a PR. ReVISE Verify verifies the live RS256 OIDC signature from `token.actions.githubusercontent.com`, runs asynchronous `HTTP 202` ticket verification (immune to proxy timeouts even on `1,500,000 LOC` monorepos), and posts the 4-Part Remediation report directly on your PR.

---

## Automatic Third-Party & Test Pruning (Fair Production LOC Only)

You never pay LOC quota for dependencies, build artifacts, or test suites. The action automatically excludes:
- **Build & Dependency Trees:** `target/`, `node_modules/`, `lib/`, `libs/`, `dependencies/`, `vendor/`, `third_party/`, `submodules/`, `out/`, `cache/`, `artifacts/`, `dist/`, `.git/`
- **Tests, Mocks & Generated Bindings:** `test/`, `tests/`, `benches/`, `fuzz/`, `examples/`, `mocks/`, `script/`, `scripts/`, `abi-bindings/`, `abigen/`, `generated/`, `proto/`, `*.t.sol`, `*.s.sol`, `*_test.go`, `*_tests.rs`, and `#[cfg(test)]` modules.

Only genuine `.rs`, `.sol`, and `.go` production source files (plus build manifests like `Cargo.toml`, `foundry.toml`, `remappings.txt`, `go.mod`, and `.rgpolicy.json`) are packaged.

---

## Action Inputs & Outputs

### Inputs

| Input | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `api-key` | **Yes** | — | Workspace-scoped `rv_live_...` key from [`/dashboard/developer`](https://reviseverify.com/dashboard/developer) (`$0` Free Sandbox up to `10k LOC`, or Core Team / Pro / Enterprise up to `1.5M LOC`). |
| `deep-verify` | No | `"false"` | `"false"` runs Layer-1 Static AST/CPG + RAM ONNX GNN (`0` Carbon). `"true"` consumes `1` Carbon session on paid/trial plans to synthesize AST-verified Unified Diffs & EVM Deploy-Gas Scorecards. |
| `fail-on-severity` | No | `"HIGH"` | Minimum severity that exits non-zero to block PR merge (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, or `NONE` for advisory-only comments). |
| `github-token` | No | `${{ github.token }}` | Standard workflow token used to post/update the PR summary comment. |
| `api-url` | No | `"https://reviseverify.com"` | ReVISE Verify API Gateway origin. |

### Outputs

| Output | Description |
| :--- | :--- |
| `job-id` | UUID of the verification run. |
| `total-findings` | Total findings detected across tracked production files. |
| `blocking-findings` | Count of findings meeting or exceeding `fail-on-severity`. |
| `report-url` | Link to the interactive 4-Part Engineering Remediation Cockpit report. |
| `attestation-sha256` | Deterministic `SHA-256` digest attesting the verified source & report state. |

---

## Local Folder Verification in VS Code, Cursor & CLI / MCP

Prefer verifying local uncommitted changes directly inside **VS Code**, **Cursor**, or your terminal without creating `.zip` files?
Use the same `rv_live_...` API key from [`/dashboard/developer`](https://reviseverify.com/dashboard/developer) with the companion **ReVISE Verify VS Code / Cursor Extension** or `@revise-verify/cli` (`scan` & `mcp` modes) documented in your API Gateway console.

---

## Security & Zero-Retention RAM Guarantee

1. **Dual-Factor Cryptographic Binding:** Even if a `REVISE_API_KEY` were leaked, attackers cannot use it on unauthorized GitHub repositories because every CI request requires a live **RS256-signed GitHub Actions OIDC JWT** whose `repository_owner` claim matches your key's allowlist.
2. **Ephemeral Zero-Retention RAM Execution:** Source archives are extracted into an isolated ephemeral directory, analyzed in memory, and cryptographically wiped (`zero_wipe_directory_tree`) in a guaranteed `finally` block immediately upon job completion. Bounded report metadata (`<= 256 KB`) auto-purges after 24 hours.

---

## Plan Tiers

| Tier | Fair Production LOC Cap | Layer-1 Static PR Checks | Layer-2 Verified Patch & Gas Sessions |
| :--- | :--- | :--- | :--- |
| **Free Sandbox** (`$0`) | **10,000 LOC** | 5 CI checks / 24h (Top 2 preview) | Upgrade on same key to unlock |
| **Core Team** (`$149/mo`) | **40,000 LOC** *(single stack)* | **Unlimited** (`$0` / PR) | **15** Carbon sessions / month (3 seats) |
| **Polyglot Pro** (`$599/mo`) | **350,000 LOC** *(polyglot)* | **Unlimited** (`$0` / PR) | **100** Carbon sessions / month (10 seats) |
| **Protocol Enterprise** (`$1,999/mo`) | **1,500,000 LOC** *(mega-repo)* | **Unlimited** (`$0` / PR) | **300** Carbon sessions / month (30 seats) |

## License

MIT License — Copyright (c) 2026–2027 ReVISE Verify.
