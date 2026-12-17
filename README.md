# Glassbox

**Glassbox** is a premium developer toolset for the Stellar network, designed to provide high-fidelity "glass-box" debugging and simulation for Soroban smart contracts.

> **Status**: Active Development (Phase 4: Advanced Diagnostics)
> **Documentation**: [https://dotandev-glassbox-75.mintlify.app/](https://dotandev-glassbox-75.mintlify.app/)
> **Focus**: High-Fidelity Simulation, Auth Tracing, and Security Auditing

## Scope & Objective

The primary goal of `Glassbox` is to eliminate the opaque "black box" experience of failed Stellar smart contract transactions. By providing local-first, high-fidelity replay and tracing, `Glassbox` maps generic network errors back to human-readable diagnostic events and source code.

**Core Features:**

1.  **Transaction Replay**: Fetch a failed transaction's envelope and ledger state from an RPC provider.
2.  **Local Simulation**: Re-execute the transaction logically in a local environment.
3.  **Trace decoding**: Map execution steps and failures back to readable instructions or Rust source lines.
4.  **Source Mapping**: Map WASM instruction failures to specific Rust source code lines using debug symbols.
5.  **GitHub Source Links**: Automatically generate clickable GitHub links to source code locations in traces (when in a Git repository).
6.  **Error Suggestions**: Heuristic-based engine that suggests potential fixes for common Soroban errors.

## Usage

### Debugging a Transaction

Fetches a transaction envelope from the Stellar network and simulates it locally.

```bash
# Debug on testnet (Stellar public testnet RPC endpoint)
# Assumes: GLASSBOX_NETWORK or --network not set defaults to testnet per glassbox.example.toml
glassbox debug --network testnet <transaction-hash>

# Debug with the explicit public testnet RPC URL
glassbox debug --network testnet \
  --rpc-url https://soroban-testnet.stellar.org \
  <transaction-hash>

# Debug on mainnet (Stellar public network)
# Assumes: a mainnet RPC URL is configured via GLASSBOX_RPC_URL or rpc_url in Glassbox.toml
glassbox debug --network mainnet <transaction-hash>
```

> **Configuration precedence:** CLI flags win over environment variables, which win over the
> config file (`Glassbox.toml`), which win over built-in defaults. See
> [docs/environment-variables.md](docs/environment-variables.md#configuration-precedence)
> for the full order.

Debug an offline envelope from a local XDR file (no RPC required):

```bash
glassbox debug --xdr-file tx.xdr
```

Or from a JSON envelope file:

```bash
glassbox debug --json-file tx.json
```

Expected output (testnet success):

```
Debugging transaction: 5c0a...
Network: testnet
Transaction fetched successfully. Envelope size: 312 bytes

  ────────────────────────────────────────────────────────────
  Result for  testnet

  ✓  Status: success
  ℹ  Snapshot: complete
  ── Resource Usage
    CPU Instructions: 12345 / 100000000  (0.01%)
    Memory Bytes:     1024 / 41943040    (0.00%)
    Operations:       1

Session created: sess_abc123
Run 'glassbox session save' to persist this session.
```

After debugging, clean up cached RPC entries to reclaim disk space:

```bash
# Remove all cached testnet RPC entries
glassbox cache rpc --network testnet

# Or clear the full cache (all networks)
glassbox cache clear --force
```

> **Sensitive data notice:** Traces and sessions record transaction envelopes, ledger
> state snapshots, and execution events. This data may include contract inputs, storage
> values, and account identifiers from the replayed transaction. Do not share raw trace
> files or session exports with untrusted parties without reviewing their contents first.
> Use `glassbox session share --redact strict` to strip identifying fields before export.
> Audit bundles carry the same caution — see [Audit Bundle: Pack and Verify](#audit-bundle-pack-and-verify).

### Local WASM Replay

Test a contract locally without any network connection:

```bash
glassbox debug --wasm ./target/wasm32-unknown-unknown/release/my_contract.wasm
```

Pass mock arguments:

```bash
glassbox debug --wasm ./contract.wasm --args "arg1" --args "arg2"
```

Enable hot-reload to automatically re-run when the WASM binary changes:

```bash
glassbox debug --wasm ./contract.wasm --hot-reload
```

### Demo Mode

Print sample output to test color detection without any network or WASM:

```bash
glassbox debug --demo
```

### Performance Profiling

Generate interactive flamegraphs to visualize CPU and memory consumption during contract execution.
The `--profile` flag is a global (root-level) flag:

```bash
glassbox --profile debug <transaction-hash>
```

Export format options:

```bash
# Interactive HTML (default)
glassbox --profile --profile-format html debug <transaction-hash>

# Raw SVG
glassbox --profile --profile-format svg debug <transaction-hash>
```

The flamegraph is written to `<tx-hash-prefix>.flamegraph.html` (or `.svg`) in the current directory.

See [docs/trace-profiling.md](docs/trace-profiling.md) for detailed documentation and [docs/examples/sample_flamegraph.html](docs/examples/sample_flamegraph.html) for a live demo.

### Dry-Run Validation

Validate all inputs and check the environment without running a simulation:

```bash
glassbox debug --dry-run --network testnet <transaction-hash>
```

This checks the transaction hash format, network validity, RPC reachability, and simulator
binary presence — no simulation is executed.

### Advanced Debug Options

Select a specific operation:

```bash
glassbox debug --op 0 <transaction-hash>
```

Replay against the current validated ledger state:

```bash
glassbox debug --live <transaction-hash>
```

Override the Soroban protocol version:

```bash
glassbox debug --protocol-version 20 <transaction-hash>
```

Control trace detail level:

```bash
glassbox debug --trace-verbosity verbose <transaction-hash>
```

### Comparing Networks

Run the same transaction through two networks and diff the results:

```bash
glassbox debug --network testnet --compare-network mainnet <transaction-hash>
```

### Watch Mode

Poll for a pending transaction and debug it once it lands on-chain:

```bash
glassbox debug --watch --watch-timeout 60 --network testnet <transaction-hash>
```

### Snapshot-Based Offline Replay

Save ledger state during a debug run for later offline replay:

```bash
# Save snapshot registry while debugging
glassbox debug --save-snapshots ./snapshots/my-tx.json --network testnet <transaction-hash>

# Replay later without any network connection
glassbox debug --load-snapshots ./snapshots/my-tx.json
```

Load pre-captured ledger state from a JSON snapshot during debugging:

```bash
glassbox debug --snapshot ./state.json --network testnet <transaction-hash>
```

### Replaying XDR and Snapshot Inputs Without RPC

All three input modes below work fully offline — no Stellar RPC endpoint, credentials, or
network passphrase are required. The only prerequisite is a built `glassbox-sim` binary
(see [Getting Started](#getting-started)).

**From a raw base64 XDR envelope file** (`TransactionEnvelope`):

```bash
# Assumes: local file tx.xdr contains a base64-encoded TransactionEnvelope
glassbox debug --xdr-file tx.xdr
```

**From a structured JSON envelope file**:

```bash
# Assumes: local file tx.json contains a JSON-serialized transaction envelope
glassbox debug --json-file tx.json
```

**From a snapshot registry** (ledger entries saved by a previous `--save-snapshots` run):

```bash
# Assumes: snapshots/my-tx.json exists and was produced by --save-snapshots
glassbox debug --load-snapshots ./snapshots/my-tx.json
```

Optionally decode a raw XDR value to JSON before replaying it:

```bash
# Decode a base64 ledger entry to inspect its content
glassbox xdr --data <base64-xdr> --format json --type ledger-entry
```

To generate a large benchmark snapshot file offline (for regression or performance
testing), use the `generate-xdr-snapshot` utility binary:

```bash
# Assumes: Go toolchain available; builds to ./bin/generate-xdr-snapshot
go build -o ./bin/generate-xdr-snapshot ./cmd/generate-xdr-snapshot

# Generate 1 000 000 XDR entries (default) to snapshot_1m.json
./bin/generate-xdr-snapshot -output snapshot_1m.json

# Reproducible run with an explicit random seed
./bin/generate-xdr-snapshot -output snapshot_1m.json -seed 42

# Diff two snapshots to identify changes
./bin/generate-xdr-snapshot -diff base.json -diff-target target.json
```

The snapshot format is soroban-cli compatible:
`{"ledgerEntries": [["<BASE64_KEY>", "<BASE64_VALUE>"], ...]}`

See [docs/snapshot-deduplication.md](docs/snapshot-deduplication.md) for how duplicate
ledger entries are handled during replay, and [docs/sandboxed-replay.md](docs/sandboxed-replay.md)
for isolating replay in a sandbox environment.

### Audit Log Signing (software / HSM)

`Glassbox` can generate a deterministic, signed audit log from a JSON payload.

#### Software signing (Ed25519 private key)

Provide a PKCS#8 PEM Ed25519 private key via environment variable or flag:

- Env: `GLASSBOX_AUDIT_PRIVATE_KEY_PEM`
- Flag: `--software-private-key <pem-or-path>`

Example:

```bash
glassbox audit:sign \
  --payload '{"input":{},"state":{},"events":[],"timestamp":"2026-01-01T00:00:00.000Z"}' \
  --software-private-key "$(cat ./ed25519-private-key.pem)"
```

Read the payload from a file:

```bash
glassbox audit:sign --payload-file payload.json \
  --software-private-key ./ed25519-private-key.pem
```

#### PKCS#11 HSM signing

Select the PKCS#11 provider with `--signing-provider pkcs11` and configure the module,
token, and key via flags or environment variables.

Required:

- `--pkcs11-module` / `GLASSBOX_PKCS11_MODULE` — path to the PKCS#11 `.so`/`.dylib`/`.dll`
- `--pkcs11-pin` / `GLASSBOX_PKCS11_PIN` — user PIN
- `--pkcs11-key-label` / `GLASSBOX_PKCS11_KEY_LABEL` **or** `--pkcs11-key-id` / `GLASSBOX_PKCS11_KEY_ID` (hex)

Optional:

- `GLASSBOX_PKCS11_SLOT` — numeric slot index (default `0`; must be a non-negative integer)
- `GLASSBOX_PKCS11_TOKEN_LABEL` — select token by label
- `GLASSBOX_PKCS11_PUBLIC_KEY_PEM` — SPKI PEM public key embedded in the signed audit log

The PKCS#11 signer keeps the module, session, and key handle alive for the lifetime of
the signer instance. Stale sessions are retried once automatically before returning an
error.

Example:

```bash
export GLASSBOX_PKCS11_MODULE=/usr/lib/softhsm/libsofthsm2.so
export GLASSBOX_PKCS11_PIN=1234
export GLASSBOX_PKCS11_KEY_LABEL=glassbox-audit-key

glassbox audit:sign \
  --signing-provider pkcs11 \
  --payload '{"input":{},"state":{},"events":[],"timestamp":"2026-01-01T00:00:00.000Z"}'
```

#### Validating PKCS#11 configuration

Run a preflight check before signing to surface configuration errors with actionable hints:

```bash
glassbox audit:sign --signing-provider pkcs11 --validate-only \
  --pkcs11-module /usr/lib/softhsm/libsofthsm2.so --pkcs11-pin 1234
```

This verifies module loading, slot enumeration, PIN authentication, key lookup, and a test
signing operation — without touching any payload.

The command prints the signed audit log JSON to stdout so it can be redirected to a file.

For platform-specific module paths, YubiKey setup, and troubleshooting, see [docs/audit-signing.md](docs/audit-signing.md).

### Installation and Configuration

#### Installing Glassbox

Download a pre-built release binary for your platform from the
[Releases](https://github.com/dotandev/glassbox/releases) page and place it on your
`PATH`, **or** build from source (requires Go 1.26+ and Rust 1.86.0+):

```bash
# Build the Go CLI
go build -o glassbox ./cmd/glassbox

# Build the Rust simulator (required for local simulation)
cd simulator && cargo build --release && cd ..
```

Verify the installation and confirm both components are present:

```bash
glassbox version
glassbox doctor
```

`glassbox doctor --fix` builds and installs the simulator binary automatically if it is
missing.

#### Initializing a project

Run the setup wizard in a contract directory to generate a `Glassbox.toml` config file,
`.glassbox/` cache layout, and an `overrides/` directory:

```bash
# Interactive setup (default)
glassbox init

# Non-interactive: testnet, pre-filled RPC URL
glassbox init --network testnet --rpc-url https://soroban-testnet.stellar.org
```

`glassbox init` creates these paths (all relative to the project root):

| Path | Purpose |
|------|---------|
| `Glassbox.toml` | Project config: network, RPC URL, network passphrase |
| `.glassbox/cache/` | Transaction and ledger cache |
| `.glassbox/snapshots/` | Saved ledger state snapshots |
| `.glassbox/traces/` | Exported trace files |
| `overrides/` | Mock ledger entry overrides |
| `wasm/` | Local WASM contract binaries |

Pass `--force` to overwrite an existing `Glassbox.toml` without prompting.

#### Global flags

These flags are accepted by every subcommand:

| Flag | Env variable | Description |
|------|-------------|-------------|
| `--log-level` | — | `trace`, `debug`, `info`, `warn`, `error` |
| `--verbose` | — | Equivalent to `--log-level=debug` |
| `--no-color` | `NO_COLOR` / `GLASSBOX_NO_COLOR` | Disable ANSI color output |
| `--non-interactive` | — | Disable prompts and spinners (auto-detected in CI) |
| `--rpc-url` | — | Custom RPC endpoint URL |
| `--rpc-token` | `GLASSBOX_RPC_TOKEN` | RPC authentication token |
| `--profile` | — | Enable CPU/memory profiling and write a flamegraph |
| `--json` / `--format json` | — | Machine-readable JSON output for automation |

**When the same setting appears in more than one place, the first non-empty source wins:**
CLI flag → environment variable → config file (`Glassbox.toml`) → built-in default.
See [docs/environment-variables.md](docs/environment-variables.md#configuration-precedence)
for the full reference and [docs/config-show.md](docs/config-show.md) for `glassbox config show`
which reports the active value and its source for every setting.

See also [docs/environment-variables.md](docs/environment-variables.md) for the full list of
environment variables and [docs/exit-codes.md](docs/exit-codes.md) for all exit codes.

### Source Mapping

Source mapping resolves a WASM instruction address to the Rust source file and line
number that produced it, using DWARF debug information embedded in the WASM binary.
It activates automatically during `glassbox debug` when the binary contains debug
sections.

#### Controlling source mapping in `glassbox debug`

| Flag | Description |
|------|-------------|
| `--contract-source <dir>` | Path to the Rust source directory for path resolution |
| `--build-manifest <path>` | Path to `glassbox-build-manifest.json` for reproducible mapping |
| `--source-alias <json-file>` | JSON file mapping embedded source paths to local filesystem paths |
| `--skip-source-mapping` | Disable source mapping entirely for this run |

The build manifest path can also be set via `GLASSBOX_BUILD_MANIFEST` or the
`build_manifest_path` key in `Glassbox.toml`.

#### Auditing a single address with `sourcemap explain`

`sourcemap explain` traces every resolution stage so you can see exactly why an address
resolved (or failed to resolve):

```bash
# Assumes: contract.wasm is a debug build containing DWARF sections
glassbox sourcemap explain --wasm ./contract.wasm --addr 0x1234

# JSON output for tooling
glassbox sourcemap explain --wasm ./contract.wasm --addr 0x1234 --format json

# Resolve via contract ID (source-discovery mode; requires network)
glassbox sourcemap explain --contract-id CABC...XYZ --addr 0x1234

# Override the project root used for relative path resolution
glassbox sourcemap explain --wasm ./contract.wasm --addr 0x1234 \
  --project-root /home/user/my-contract
```

Output fields: `stage`, `accepted`, `reason`, `location`, `quality`
(`full | partial | heuristic | unknown`), and `confidence` (0–100).

#### Building a WASM binary with debug symbols

```bash
# Cargo: preserve DWARF sections in the release WASM
cargo build --target wasm32-unknown-unknown --release \
  -- -C debuginfo=2

# Or set in Cargo.toml:
# [profile.release]
# debug = true
```

For troubleshooting missing source links, stripped binaries, and path alias
configuration see [docs/source-mapping-troubleshooting.md](docs/source-mapping-troubleshooting.md).
For the classification of resolved source origins see
[docs/source-origin-classification.md](docs/source-origin-classification.md).

### Protocol Handler

Glassbox registers a custom `glassbox://` URI scheme, allowing external tools (browsers,
dashboards) to deep-link directly into a debug session.

Register the protocol handler:

```bash
glassbox protocol:register
```

Preview what registration would do without writing any OS state:

```bash
glassbox protocol:register --dry-run
```

Open a debug session via URI:

```bash
glassbox protocol:handle "glassbox://debug/<transaction-hash>?network=testnet"
```

With an optional operation index and view mode:

```bash
glassbox protocol:handle "glassbox://debug/<transaction-hash>?network=mainnet&op=0&view=flamegraph"
```

Verify the registration is working:

```bash
glassbox protocol:verify
```

Diagnose registration issues:

```bash
glassbox protocol:diagnose
```

Repair a broken registration:

```bash
glassbox protocol:repair
```

Check current registration status:

```bash
glassbox protocol:status
```

Unregister the handler when no longer needed:

```bash
glassbox protocol:unregister
```

### Audit Bundle: Pack and Verify

An audit bundle is a `.auditbundle` ZIP archive that groups one or more signed audit log
files with a public key catalog and a SHA-256 integrity manifest. It is the portable
artifact for sharing, archiving, or reviewing a set of signed simulation records.

> **Sensitive data notice:** Audit bundles contain signed simulation payloads. Those
> payloads may include transaction data, contract state, and execution events captured
> during a debug session. Treat `.auditbundle` files as confidential and restrict
> access to them accordingly. The signing key (private PEM or HSM key object) must be
> kept outside version control at all times.

#### Generating a signing key pair

```bash
# Writes audit-signing-key.private.pem and audit-signing-key.public.pem to ./keys/
glassbox audit:keygen --output-dir ./keys

# Custom base filename
glassbox audit:keygen --output-dir ./keys --key-name project-audit-key
```

Keep the private key outside version control. The public key is embedded in every bundle
and is the only artifact needed to verify signatures.

#### Signing a payload (producing a signed audit log)

```bash
# Sign from an inline JSON payload
glassbox audit:sign \
  --payload '{"input":{},"state":{},"events":[],"timestamp":"2026-01-01T00:00:00.000Z"}' \
  --software-private-key ./keys/audit-signing-key.private.pem \
  > signed-run-1.json

# Sign from a file; wrap output in a schema-versioned envelope
glassbox audit:sign \
  --payload-file payload.json \
  --software-private-key ./keys/audit-signing-key.private.pem \
  --json \
  > signed-run-2.json
```

#### Packing a bundle

```bash
# Pack two signed logs into a bundle
# Assumes: signed-run-1.json and signed-run-2.json exist
glassbox bundle:pack signed-run-1.json signed-run-2.json \
  --output ./bundles/sprint-42 \
  --desc "Sprint 42 audit bundle"
# Writes ./bundles/sprint-42.auditbundle
```

#### Verifying a bundle

```bash
# Full three-phase verification: bundle integrity → signature validity → trust policy
glassbox bundle:verify ./bundles/sprint-42.auditbundle

# Machine-readable output for CI
glassbox bundle:verify ./bundles/sprint-42.auditbundle --json

# Restrict which key IDs are trusted
glassbox bundle:verify ./bundles/sprint-42.auditbundle \
  --allowed-keys project-audit-key

# Fail if any log entry is unsigned
glassbox bundle:verify ./bundles/sprint-42.auditbundle --require-all-signed

# Strict mode: fail if any ZIP member is absent from the bundle manifest
glassbox bundle:verify ./bundles/sprint-42.auditbundle --strict
```

#### Verifying a single signed log

```bash
# Verify a standalone signed audit log
# Assumes: audit-signing-key.public.pem exists and matches the key used to sign
glassbox audit:verify \
  --audit-log signed-run-1.json \
  --public-key "$(cat ./keys/audit-signing-key.public.pem)"

# Chain verification: confirm this log follows a known previous log
glassbox audit:verify \
  --audit-log signed-run-2.json \
  --previous-signature-hash <hex-sha256-of-signed-run-1>

# Apply a trust policy from a JSON config
glassbox audit:verify \
  --audit-log signed-run-1.json \
  --policy-config ./trust-policy.json
```

For the full flag reference, chain-linking protocol, and trust policy schema see
[docs/audit-verify-command.md](docs/audit-verify-command.md),
[docs/audit-bundle-contents.md](docs/audit-bundle-contents.md), and
[docs/audit-verify-policy.md](docs/audit-verify-policy.md).

### Session Management

A session is a persisted debug context stored in `~/.Glassbox/sessions.db`. It records
the transaction hash or input envelope, simulation results, network, and any named
bookmark so you can pause work and pick it back up later.

#### Saving a session

```bash
# Debug a transaction, then save the session that was created
glassbox debug --network testnet <transaction-hash>
glassbox session save

# Save with a human-readable bookmark name (max 128 characters)
glassbox session save --name payroll-bug

# Assign a custom session ID and pin an RPC endpoint to this session
glassbox session save --id my-session-001 --pin-endpoint https://soroban-testnet.stellar.org

# Preview what would be saved (DB path, session ID) without writing anything
glassbox session save --plan
```

#### Listing and inspecting sessions

```bash
# List all saved sessions (shows ID, name, network, last accessed, tx hash)
glassbox session list

# Check the advisory lock state for a specific session
glassbox session lock:status <session-id>
```

#### Resuming a session

```bash
# Resume by session ID or bookmark name
glassbox session resume <session-id-or-name>

# Open read-only: skip schema migrations, warn if schema is stale
glassbox session resume <session-id-or-name> --read-only
```

#### Recovering an interrupted session

If the process was killed or crashed mid-run, an orphaned checkpoint may remain at
`~/.Glassbox/active_session.json`:

```bash
# Detect the orphaned checkpoint, validate it, remove stale advisory locks,
# and restore the session — no flags required
glassbox session recover
```

`session recover` checks for a live process holding the lock before removing it. If
another Glassbox process is actively running, recovery is refused.

#### Maintenance

```bash
# Run diagnostics on all sessions; remove stale temp and lock files
glassbox session doctor

# Preview pending schema migration steps without touching the database
glassbox session migrate --dry-run

# Limit the dry-run to a single session
glassbox session migrate --dry-run --id <session-id>

# Delete a session permanently
glassbox session delete <session-id>
```

#### Session encryption

Sensitive session fields can be encrypted at rest:

```bash
# Encrypt with a passphrase (prompted interactively)
export GLASSBOX_SESSION_ENCRYPTION=true
export GLASSBOX_SESSION_KEY_PASSPHRASE=my-passphrase
glassbox session save --name encrypted-session

# Use the env key provider (reads passphrase from GLASSBOX_SESSION_KEY_PASSPHRASE)
export GLASSBOX_SESSION_KEY_PROVIDER=env
```

Sessions are stored in `~/.Glassbox/sessions.db`. Advisory lock files live in
`~/.Glassbox/locks/`. See [docs/session-reference.md](docs/session-reference.md) for the
complete flag reference, [docs/session-recovery-decision.md](docs/session-recovery-decision.md)
for the recovery decision flowchart, and [docs/session-locking.md](docs/session-locking.md)
for concurrent-write conflict behaviour.

### Cache Management

```bash
# Check cache usage
glassbox cache status

# Include RPC cache statistics
glassbox cache status --rpc

# Clean old entries (LRU)
glassbox cache clean

# Clean without confirmation prompt
glassbox cache clean --force

# Remove RPC cache entries older than 7 days
glassbox cache rpc --older-than 7

# Remove all testnet RPC cache entries
glassbox cache rpc --network testnet

# Clear all cached data
glassbox cache clear --force
```

### Telemetry

```bash
# Show current telemetry state and how to disable it
glassbox telemetry
```

Telemetry is **opt-in only** and is disabled by default. To opt in, set `telemetry_enabled = true`
in `~/.Glassbox/config.json` or run with `--telemetry`. To disable for the current shell session:

```bash
export GLASSBOX_TELEMETRY=false
```

No secrets are exported — transaction hashes, contract IDs, and file paths are sanitized
client-side before any data leaves the machine.

### Version Information

```bash
# Human-readable output
glassbox version

# Machine-readable JSON
glassbox version --json
```

## Documentation

- **[Navigation Map](docs/navigation-map.md)**: Goal-oriented journey index — find the right document for debugging, session management, signing, automation, observability, and security review without searching every guide.
- **[Session Subcommand Reference](docs/session-reference.md)**: Single-page reference for every `glassbox session` subcommand: flags, examples, exit codes, and conflict policies.
- **[Session Recovery Decision](docs/session-recovery-decision.md)**: Decision flowchart for `session recover`: when recovery proceeds, when it refuses, and what to do when both paths fail.
- **[Session Locking](docs/session-locking.md)**: Advisory lock protocol, concurrent-write conflict behaviour, and `SESSION_WRITE_CONFLICT` resolution.
- **[Session Doctor Examples](docs/session-doctor-examples.md)**: Annotated examples of `session doctor` output with remediation steps.
- **[Troubleshooting Index](docs/troubleshooting-index.md)**: Symptom-oriented index that routes common setup, RPC, source-map, session, and signing symptoms to the right existing troubleshooting page without duplicating procedures.
- **[Observability Troubleshooting](docs/observability-troubleshooting.md)**: Practical guide to logs, Prometheus metrics, OpenTelemetry traces, telemetry events, correlation IDs, and collection failure diagnosis.
- **[Source Mapping](docs/source-mapping.md)**: Implementation details for mapping WASM failures to Rust source code.
- **[Source Mapping Troubleshooting](docs/source-mapping-troubleshooting.md)**: Diagnosing missing source links, stripped binaries, and path alias mismatches.
- **[Source Origin Classification](docs/source-origin-classification.md)**: How resolved source origins are classified (`full`, `partial`, `heuristic`, `unknown`) and what each quality level means.
- **[JSON CLI Output](docs/json-output.md)**: Machine-readable `--json` / `--format json` options for automation.
- **[Audit Log Signing](docs/audit-signing.md)**: Software and HSM signing for audit logs.
- **[Audit KMS Signing](docs/audit-kms-signing.md)**: AWS KMS signing integration.
- **[Audit Verify Command](docs/audit-verify-command.md)**: Flag reference, verification steps, and expected output for `audit:verify`.
- **[Audit Bundle Contents](docs/audit-bundle-contents.md)**: `.auditbundle` ZIP format, manifest schema, and public key catalog.
- **[Audit Verify Policy](docs/audit-verify-policy.md)**: Trust policy configuration for `audit:verify` and `bundle:verify`.
- **[Canonicalization](docs/audit-canonicalization.md)**: Deterministic JSON serialization for audit log hashing.
- **[Trace Profiling](docs/trace-profiling.md)**: CPU/memory flamegraph generation from contract traces.
- **[Trace Export Validation](docs/trace-export-validation.md)**: Validated `--trace-output` and format options.
- **[Incremental Trace Refresh](docs/incremental-trace-refresh.md)**: Incremental trace viewer state persistence.
- **[Snapshot Deduplication](docs/snapshot-deduplication.md)**: How ledger snapshots are deduplicated.
- **[Snapshot Integrity](docs/snapshot-integrity.md)**: Integrity checks run on snapshot files at load time.
- **[Sandboxed Replay](docs/sandboxed-replay.md)**: Isolated WASM replay in a sandboxed environment.
- **[Deterministic Replay](docs/deterministic-replay.md)**: Using `--deterministic` and `--deterministic-seed` for reproducible results.
- **[Environment Variables](docs/environment-variables.md)**: Full reference for every `GLASSBOX_*` environment variable.
- **[Exit Codes](docs/exit-codes.md)**: Stable exit code reference for scripting and CI.
- **[Binding Validation](docs/binding-validation.md)**: ABI binding generation and validation.
- **[Runtime Binding Validation](docs/runtime-binding-validation.md)**: Runtime validators for command inputs, trace payloads, audit records, and session envelopes.
- **[Session Bookmarking](docs/session-bookmarking.md)**: Persistent session management and bookmarks.
- **[Security Warnings](docs/security-warnings.md)**: Deprecated host functions and security findings.
- **[Telemetry Metadata](docs/telemetry-metadata.md)**: What telemetry data is collected and how.
- **[Telemetry Sampling](docs/telemetry-sampling.md)**: Sampling strategy for telemetry events.
- **[Watch Mode](docs/WATCH_MODE.md)**: `--watch` and `--watch-files` polling modes.
- **[Regression Test Guide](docs/regression-test-guide.md)**: How to write structured regression tests.
- **[Interactive Trace Showcase](docs/showcase/README.md)**: Try out the interactive trace explorer online.

## Technical Analysis

### The Challenge

Stellar's `soroban-env-host` executes WASM. When it traps (crashes), the specific reason is often sanitized or lost in the XDR result to keep the ledger size small.

### The Solution Architecture

`Glassbox` operates by:

1.  **Fetching Data**: Using the Stellar RPC to get the `TransactionEnvelope` and `LedgerFootprint` (read/write set) for the block where the tx failed.
2.  **Simulation Environment**: A Rust binary (`glassbox-sim`) that integrates with `soroban-env-host` to replay transactions.
3.  **Execution**: Feeding the inputs into the VM and capturing `diagnostic_events`.

## How to Contribute

We are building this open-source to help the entire Stellar community. All contributions, from bug reports to new features, are welcome. Please follow our guidelines to ensure code quality and consistency.

### Prerequisites

| Tool | Minimum version | Purpose | Version pin source |
|------|----------------|---------|--------------------|
| Go | 1.26 | CLI build and tests | `go.mod` |
| Rust | 1.86.0 | Simulator binary | `rust-toolchain.toml` |
| Node.js | 20 | TypeScript build and tests | `package.json` `engines` |
| Stellar CLI | latest stable | Comparing simulation results | — |
| `make` | any GNU Make | Standard development tasks | — |

Verify your installed versions before building:

```bash
go version          # must report go1.26 or later
rustc --version     # must report 1.86.0 or later
node --version      # must report v20 or later
```

The Rust toolchain is pinned in `rust-toolchain.toml`. Running any `cargo` command inside the
`simulator/` directory will prompt `rustup` to install the exact pinned version (`1.86.0`) if it
is not already present — no manual `rustup install` step is required.

> **Windows note**: `make` is not installed by default on Windows. Install it via
> [Chocolatey](https://chocolatey.org/) (`choco install make`) or
> [Scoop](https://scoop.sh/) (`scoop install make`), or run the underlying
> `go build` / `cargo build` commands directly (see [Building for a specific OS](#building-for-a-specific-os)).

### Platform Support

Glassbox is tested and supported on the following platforms:

| Platform | Architectures | Status |
|----------|---------------|--------|
| Linux | amd64, arm64 | ✅ Fully supported |
| macOS | amd64, arm64 (Apple Silicon) | ✅ Fully supported |
| Windows | amd64 | ✅ Fully supported |

Cross-compilation targets are available via Makefile:
```bash
make release-linux    # Linux amd64 + arm64
make release-darwin   # macOS amd64 + arm64
make release-windows  # Windows amd64
```

### Getting Started

1.  Clone the repo:
    ```bash
    git clone https://github.com/dotandev/glassbox.git
    cd glassbox
    ```

    **Setting PATH and GLASSBOX variables**

    After building, add the binary to your PATH so you can call `glassbox` from any directory.
    Choose the block that matches your shell.

    *Bash / zsh (Linux and macOS):*
    ```bash
    # Add the repo's bin/ directory to PATH for the current shell session
    export PATH="$PWD/bin:$PATH"

    # Persist across sessions — append to ~/.bashrc or ~/.zshrc
    echo 'export PATH="$HOME/glassbox/bin:$PATH"' >> ~/.bashrc

    # Optional: point Glassbox at a custom RPC endpoint for the session
    export GLASSBOX_RPC_URL="https://soroban-testnet.stellar.org"
    export GLASSBOX_NETWORK="testnet"
    ```

    *PowerShell (Windows):*
    ```powershell
    # Add the repo's bin\ directory to PATH for the current session
    $env:PATH = "$PWD\bin;$env:PATH"

    # Persist across sessions (writes to your PowerShell profile)
    Add-Content $PROFILE "`n`$env:PATH = `"$HOME\glassbox\bin;`$env:PATH`""

    # Optional: point Glassbox at a custom RPC endpoint for the session
    $env:GLASSBOX_RPC_URL  = "https://soroban-testnet.stellar.org"
    $env:GLASSBOX_NETWORK  = "testnet"
    ```

    All `GLASSBOX_*` environment variables listed in
    [`docs/environment-variables.md`](docs/environment-variables.md) follow the same
    `export VAR=value` / `$env:VAR = "value"` pattern. CLI flags always take precedence
    over environment variables; environment variables take precedence over the config
    file (`~/.Glassbox/config.toml`). See
    [Configuration Precedence](docs/environment-variables.md#configuration-precedence)
    for the full order.

2.  Install dependencies:
    ```bash
    go mod download
    cd simulator && cargo fetch && cd ..
    ```

3.  Install the wasm32 target (required for Soroban contracts):
    ```bash
    rustup target add wasm32-unknown-unknown
    ```

4.  Build the Rust simulator:
    ```bash
    # Using Make (recommended)
    make rust-build

    # Or manually
    cd simulator && cargo build --release && cd ..
    ```

    **Alternative**: Use `glassbox doctor --fix` to automatically build and install the simulator binary after building the Go CLI.

5.  Run tests:
    ```bash
    go test ./...
    make rust-test
    ```

## Development

### Code Quality & Linting

This project enforces strict linting rules to maintain code quality.

Quick commands:

```bash
# Run all strict linting (Go + Rust)
make lint-all-strict

# Go linting only
make lint-strict

# Rust linting only
make rust-lint-strict

# Install pre-commit hooks
pip install pre-commit && pre-commit install
```

The CI pipeline fails immediately on:
- Unused variables, imports, or functions
- Dead code
- Any linting warnings

### Pre-commit Hooks

The repository ships a [`.pre-commit-config.yaml`](.pre-commit-config.yaml) that runs the same
formatting and lint checks locally before a commit is created. The hook definitions are the
source of truth; the commands below mirror them.

1.  Install the `pre-commit` framework and register the git hook:

    ```bash
    pip install pre-commit
    pre-commit install
    ```

    Expected output:

    ```
    pre-commit installed at .git/hooks/pre-commit
    ```

2.  Run every hook against the whole tree (useful before opening a PR or after changing the
    config):

    ```bash
    pre-commit run --all-files
    ```

    Expected output when everything passes (exit code `0`):

    ```
    go fmt...............................................................Passed
    go vet...............................................................Passed
    golangci-lint........................................................Passed
    cargo fmt............................................................Passed
    cargo clippy.........................................................Passed
    ```

    A failing hook prints `Failed` for that hook, shows the diff or error, and exits non-zero
    (`1`). Fix the reported issue and re-run; `pre-commit` re-stages files it rewrote
    automatically.

3.  Bypass the hooks when you intentionally need to commit without running them:

    ```bash
    # Skip every hook for a single commit
    git commit --no-verify -m "wip: scratch commit"

    # Skip only specific hooks by id (comma-separated)
    SKIP=golangci-lint,cargo-clippy git commit -m "docs: fix typo"
    ```

    `--no-verify` and `SKIP` only affect the local commit; CI still runs the full lint suite, so
    bypassed commits must pass `make lint-all-strict` before merge.

Hook ids used with `SKIP` are the `id:` values in [`.pre-commit-config.yaml`](.pre-commit-config.yaml).
Run `pre-commit run --all-files` after editing that file to confirm the hooks still pass.

### Telemetry and Privacy

Glassbox includes optional telemetry to help diagnose runtime issues. Privacy-preserving defaults and explicit opt-in are enforced:

- **Opt-in by default**: Telemetry is disabled unless explicitly enabled via config or environment.
- **Config options**: Set `telemetry_enabled` and `telemetry_endpoint` in your Glassbox config (`~/.Glassbox/config.json`), or use the environment variables `GLASSBOX_TELEMETRY` and `GLASSBOX_TELEMETRY_ENDPOINT`.
- **No secrets**: Identifiers such as transaction hashes, contract IDs, and file paths are sanitized or fingerprinted client-side before export.
- **Session control**: Run `glassbox telemetry` to view the current state and follow the printed instructions to disable telemetry for your shell session.

If you have additional privacy concerns, file an issue and we will work with you to provide stricter controls.

### Code Standards

#### Go Code Style

- **Formatting**: Run `go fmt ./...` before committing
- **Linting**: Must pass `golangci-lint` without errors:
  ```bash
  golangci-lint run ./...
  ```
- **Naming Conventions**:
  - Use `PascalCase` for exported identifiers (types, functions, constants)
  - Use `camelCase` for unexported identifiers
  - Use `UPPER_SNAKE_CASE` for constants
  - Interface names should end with `-er`: `Reader`, `Writer`, `Logger`
- **Error Handling**:
  - Always check and handle errors explicitly
  - Wrap errors with context using `fmt.Errorf`: `fmt.Errorf("operation failed: %w", err)`
  - Never use bare `panic()` in production code
- **Documentation**:
  - All exported functions and types must have documentation comments
  - Comments should be complete sentences starting with the name
  - Example: `// Logger provides structured logging for diagnostic events.`

#### Rust Code Style

- **Formatting**: Run `cargo fmt --all` before committing
- **Linting**: Must pass `cargo clippy`:
  ```bash
  cargo clippy --all-targets --release -- -D warnings
  ```
- **Naming Conventions**:
  - Use `snake_case` for functions and variables
  - Use `PascalCase` for types and traits
  - Use `UPPER_SNAKE_CASE` for constants
- **Error Handling**:
  - Prefer `Result<T, E>` over panics
  - Use custom error types for domain-specific errors
  - Avoid unwrapping in production code except for obvious invariants
- **Documentation**:
  - Document all public functions with doc comments (`///`)
  - Include examples for complex functions
  - Use `cargo doc --open` to review generated documentation

### Commit Message Convention

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: A new feature
- `fix`: A bug fix
- `test`: Adding or improving tests
- `docs`: Documentation changes
- `refactor`: Code refactoring without feature changes
- `perf`: Performance improvements
- `chore`: Build, CI, or dependency updates
- `ci`: CI/CD configuration changes

**Scopes**: Use specific areas like `sim`, `cli`, `updater`, `trace`, `analyzer`, etc.

**Examples**:
```
feat(sim): Add protocol version spoofing for harness
test(sim): Add 1000+ transaction regression suite
fix(updater): Handle network timeouts gracefully
docs: Add comprehensive contribution guidelines
```

**Rules**:
- Keep subject line under 50 characters
- Use imperative mood ("add", not "added" or "adds")
- No period at the end of the subject
- Provide detailed explanation in the body if the change is non-obvious
- Reference related issues: `Closes #350, refs #343`

### Pull Request Structure

1. **Title**: Follow commit message convention (this becomes the squashed commit)
2. **Description**:
   - Brief summary of changes
   - Link to related issues: `Closes #XXX`
   - Explain the "why" behind the changes
   - Highlight any breaking changes
3. **PR Checks**:
   - All CI checks must pass
   - Code coverage must not decrease
   - All tests must pass locally before submitting
4. **Format**:
   ```markdown
   ## Description
   Brief explanation of the changes.

   ## Related Issues
   Closes #350, relates to #343

   ## Testing
   How was this tested? Include specific test cases.

   ## Checklist
   - [ ] Code follows style guidelines
   - [ ] Tests added/updated
   - [ ] Documentation updated
   - [ ] No new warnings or errors
   ```

### Testing Requirements

- **Unit Tests**: All new functions must have unit tests
- **Coverage**: Aim for 80%+ coverage. Critical paths should have 90%+ coverage
- **Integration Tests**: Include tests that verify feature interactions
- **Regression Tests**: See [docs/regression-test-guide.md](docs/regression-test-guide.md) for the structured regression template
- **Running Tests**:
  ```bash
  # Go tests
  go test -v -race ./...
  go test -v -race -cover ./...

  # Rust tests
  cargo test --all
  cargo test --all --release
  ```
- **Bench Tests**: For performance-critical code, include benchmarks:
  ```bash
  go test -bench=. -benchmem ./...
  ```

#### Focused test commands

Use these narrower commands when iterating on a specific area. They run from the
repository root on a clean checkout and require the Go toolchain version declared in
`go.mod` (currently `go 1.26`). No Rust build is needed for any of them.

```bash
# Canonical JSON conformance (audit log hashing)
go test ./internal/cmd -run TestCanonicalConformance -v

# Plugin execution path
go test ./internal/cmd -run TestRunPlugin -v

# Decoder package (all tests)
go test ./internal/decoder/...

# Full Go test suite via Make
make test

# Verify README command references match the CLI surface
./scripts/check-readme-commands.sh
```

Expected outcomes:

| Command | Expected result |
|---------|-----------------|
| `go test ./internal/cmd -run TestCanonicalConformance -v` | `PASS` (`ok` for the package) |
| `go test ./internal/cmd -run TestRunPlugin -v` | `PASS` (`ok` for the package) |
| `go test ./internal/decoder/...` | `PASS` for every package under `internal/decoder` |
| `make test` | Exits `0`; all Go packages pass |
| `./scripts/check-readme-commands.sh` | Exits `0` with no unknown command references |

**Documentation checks**

Run these before opening a PR that touches `README.md` or any docs file:

```bash
# Validate docs: determinism, internal links, and flag cross-references
make validate-docs

# Run only the broken-link check
make validate-docs-links

# Run only the flag smoke-check (confirms CLI flags in docs exist on the binary)
make validate-docs-flags
```

On Windows, invoke the underlying script directly if `make` is not available:

```powershell
bash scripts/validate-docs.sh          # full check (requires Git Bash or WSL)
bash scripts/validate-docs.sh --links  # links only
bash scripts/validate-docs.sh --flags  # flags only
```

| Check | What it verifies |
|-------|-----------------|
| `validate-docs` (full) | Deterministic output, no broken relative links, all documented flags present on the built binary |
| `validate-docs-links` | Every `[text](path)` relative link in `docs/` resolves to an existing file |
| `validate-docs-flags` | Every flag mentioned in docs exists in `glassbox --help` output |
| `check-readme-commands.sh` | Every `glassbox <subcommand>` reference in `README.md` matches the live CLI surface |

If `validate-docs-flags` requires the binary, build it first with `go build -o bin/glassbox ./cmd/glassbox` (or `go build -o bin\glassbox.exe .\cmd\glassbox` on Windows) before running the check.

If a focused command fails, re-run it on an unmodified checkout to confirm whether the
failure is pre-existing before attributing it to your change. Record any pre-existing
failure separately rather than mixing it into an unrelated PR.

### Development Workflow

1. **Create a branch**:
   ```bash
   git checkout -b feat/my-feature
   # or for bug fixes:
   git checkout -b fix/issue-description
   ```

2. **Make changes** and test locally:
   ```bash
   go test ./...
   go fmt ./...
   golangci-lint run ./...
   cargo clippy --all-targets -- -D warnings
   cargo fmt --all
   ```

3. **Commit with conventional messages**:
   ```bash
   git add .
   git commit -m "feat(scope): description"
   ```

4. **Push and create PR**:
   ```bash
   git push origin feat/my-feature
   # Then create PR on GitHub with detailed description
   ```

5. **Address feedback**:
   - Make requested changes
   - Commit with descriptive messages

### Linting and Formatting

Run the provided scripts before submitting:

```bash
# Format Go code
go fmt ./...

# Run linters
golangci-lint run ./...

# Format Rust code
cargo fmt --all

# Check Rust with clippy
cargo clippy --all-targets --release -- -D warnings

# Run all checks
make lint
make format
```

### Documentation Check

A script is provided to verify that all command invocations in the README match the
actual CLI surface:

```bash
scripts/check-readme-commands.sh
```

Run it before submitting a PR that touches README.md or any `internal/cmd/*.go` file.
It exits non-zero and prints each unknown command reference if any are found.

### Binary Size Tracking

To prevent regressions in artifact sizes, Glassbox tracks the compiled sizes of both the Go CLI and Rust simulator.

- **Configuring Thresholds**: Adjust maximum size thresholds (in bytes) inside the `size_thresholds.conf` file at the root of the repository.
- **Local Checks**: After building, run `make size-check` to measure your artifacts against the configured limits.
- **CI Pipeline**: Size checks automatically run on all Pull Requests and pushes to `main` or `develop` via the `size-check.yml` GitHub workflow. Builds will fail if size thresholds are exceeded.

### Development Roadmap

1.  [x] **Phase 1**: Research RPC endpoints for fetching historical ledger keys.
2.  [x] **Phase 2**: Build a basic "Replay Harness" that can execute a loaded WASM file.
3.  [x] **Phase 3**: Connect the harness to live mainnet data.
4.  [ ] **Phase 4**: Advanced Diagnostics & Source Mapping (Current Focus).

### Common Development Tasks

#### Running a single test
```bash
go test -run TestName ./package/...
```

#### Profiling a test
```bash
go test -cpuprofile=cpu.prof -memprofile=mem.prof ./...
go tool pprof cpu.prof
```

#### Building for a specific OS

**Bash / zsh (Linux and macOS):**

```bash
# Linux amd64
GOOS=linux GOARCH=amd64 go build -o glassbox-linux-amd64 ./cmd/glassbox

# Linux arm64
GOOS=linux GOARCH=arm64 go build -o glassbox-linux-arm64 ./cmd/glassbox

# macOS amd64
GOOS=darwin GOARCH=amd64 go build -o glassbox-darwin-amd64 ./cmd/glassbox

# macOS arm64 (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o glassbox-darwin-arm64 ./cmd/glassbox

# Windows amd64 (cross-compile from Linux/macOS)
GOOS=windows GOARCH=amd64 go build -o glassbox-windows-amd64.exe ./cmd/glassbox
```

**PowerShell (Windows — native build):**

On Windows, environment variables are set per-statement with `$env:` rather than as
inline prefixes. `CGO_ENABLED=0` is recommended to avoid a C compiler dependency:

```powershell
# Native Windows amd64 build
$env:GOOS = "windows"; $env:GOARCH = "amd64"; $env:CGO_ENABLED = "0"
go build -o bin\glassbox.exe .\cmd\glassbox

# Cross-compile for Linux from Windows (requires Go cross-compilation support)
$env:GOOS = "linux"; $env:GOARCH = "amd64"; $env:CGO_ENABLED = "0"
go build -o bin\glassbox-linux-amd64 .\cmd\glassbox

# Reset to native defaults after cross-compiling
Remove-Item Env:\GOOS, Env:\GOARCH
```

> `CGO_ENABLED=0` produces a fully static binary and removes the dependency on a C
> toolchain (`gcc`/`cc`). This matches the flags used by the CI release pipeline
> (`release-windows` Makefile target). If you intentionally need CGO, omit the flag
> and ensure a compatible C compiler is on your PATH.

#### Cleaning build artifacts
```bash
go clean
cargo clean
make clean
```

### Code Review Checklist

When reviewing PRs, ensure:
- [ ] Code follows naming and style conventions
- [ ] Error handling is appropriate
- [ ] Tests are adequate and pass
- [ ] Documentation is clear and complete
- [ ] No unnecessary dependencies added
- [ ] Performance implications considered
- [ ] Security implications reviewed
- [ ] Commit messages follow convention

### Getting Help

- **Questions?** Open a GitHub Discussion
- **Found a bug?** Create an Issue with reproduction steps
- **Have an idea?** Start a Discussion before implementing
- **Documentation issue?** Create an Issue with details

### Important Guidelines

- **No Emojis**: Commit messages and PR titles should not contain emojis
- **No "Slops"**: Avoid vague language like "fixes stuff" or "updates things"
- **Clear Messages**: Every commit should have a clear, descriptive message
- **Lint-Free**: Only suppress linting errors if they are objectively false positives. Always explain suppression with `// nolint:rule-name` comments
- **Assume Bad Faith in Code**: Write code defensively, validate inputs, handle edge cases

## Contributors

Thanks goes to these wonderful people:

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/dotandev"><img src="https://avatars.githubusercontent.com/u/105521093?v=4" width="100px;" alt="dotdev."/><br /><sub><b>dotdev.</b></sub></a><br /><a href="#code-dotandev" title="Code">Code</a> <a href="#doc-dotandev" title="Documentation">Documentation</a> <a href="#ideas-dotandev" title="Ideas & Planning">Ideas & Planning</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

This project follows the [all-contributors](https://github.com/all-contributors/all-contributors) specification. Contributions of any kind welcome!

---

_Glassbox is an open-source initiative. Contributions, PRs, and Issues are welcome._
