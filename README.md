# Solana Post-Quantum Readiness Index

[![Verify scanner decisions](https://github.com/0xNyk/solana-pq-readiness/actions/workflows/verify-scanners.yml/badge.svg?branch=main)](https://github.com/0xNyk/solana-pq-readiness/actions/workflows/verify-scanners.yml)

[Dashboard](https://solpq.xyz/) · [Developer guide](https://solpq.xyz/developers/) · [JSON feed](https://solpq.xyz/data.json) · [Audit summary](AUDIT_SUMMARY.md) · [Contributing](#contributing)

SolPQ helps Solana maintainers find code that may need to change for post-quantum transactions. Each report links source findings to a Git commit and lists any V2 parser tests by package version. The scanner uses Solana Edgenet `5.0.0-alpha.2` as its baseline.

**Source checks alone can earn at most 70/100.** A score describes the evidence collected for a project. It cannot certify that a wallet, program or validator is quantum-safe.

## Quick start

With Git and Python 3.11 or newer, read a bundled report without installing packages or connecting a wallet.

```sh
git clone https://github.com/0xNyk/solana-pq-readiness.git
cd solana-pq-readiness
python3 solpq.py report anza-xyz/agave
```

Look for the scanned commit, published score and V2 status. If the status is `UNTESTED`, the index has no comparable runtime result for that repository. The `no_reader` or `untested_reason` field says why.

| I want to… | Start here |
| --- | --- |
| Check a patch before opening a PR | [Compare a working tree with its base](#check-your-branch) |
| Run the Next.js dashboard | [Local development](#local-development) |
| Understand a score | [Scoring rules](#how-readiness-is-scored) and [Lean verification](#verify-the-published-scores) |
| Reproduce a finding | [Replay the pinned checkout](#reproduce-a-source-check) |
| Check the 12 KiB target | [Signed SDK probes](#test-the-12-kib-target) and [size simulator](https://solpq.xyz/transactions/#simulator) |
| Inspect transaction measurements | [Transaction tests](https://solpq.xyz/transactions/) and [data sources](#data-and-reports) |
| Integrate the CLI into CI | [Agent and maintainer guide](AGENTS.md) |

## Contributing

To raise a score, follow the steps in the repository’s report or the [developer guide](https://solpq.xyz/developers/#raise-your-score), then [ask for a new score](https://github.com/0xNyk/solana-pq-readiness/issues/new?template=rescore.yml).

For a questionable score, [open an issue](https://github.com/0xNyk/solana-pq-readiness/issues/new) with the report URL, scanned commit, check name and a link to the relevant source lines. For a runtime discrepancy, include the package version, fixture and observed result. Remove credentials and private paths from logs.

For a code change, fork the repository, create a branch and open a pull request against `main`. Describe the behavior before and after the change and list the checks you ran. Small reproductions are especially useful for scanner false positives.

| Change | Files and checks |
| --- | --- |
| CLI | Edit [solpq.py](solpq.py) and run `python3 -m unittest tests.test_cli`. |
| Scanner or scoring | Add a regression case in [tests/](tests/), update the matching [Lean rules](verification/) and [verify both snapshots](#verify-the-published-scores). |
| Dashboard | Edit [app/](app/) or [lib/](lib/), then run the [web checks](#local-development). |
| Runtime compatibility | Include the tested version and fixture in [compat/](compat/). Follow the [refresh procedure](#data-and-reports) when changing recorded outcomes. |

Keep local experiments in `.scratch/`. Commit any fixtures and lockfile changes your patch needs. A documentation or UI change can use the existing snapshots.

## How readiness is scored

[Read the 8 and 12 KiB score review and performance test plan](PQ_PERFORMANCE.md). The wire check flags legacy limits. Validators receive partial credit when size handling and an unresolved cap appear together. The scored V2 fixtures stop at 8,192 B. Even a perfect score cannot certify network acceptance at 12 KiB.

The scanner checks off-curve account handling, transaction size limits, signature formats, TxV2 compute budgets and priority fees, and SDK compatibility.

The five source checks contribute **up to 70 points**. A pass contributes 14, partial evidence 7 and a failure 0. A pass can mean the scanner found nothing to flag. The CLI and JSON preserve the raw source subtotal out of 100 for branch comparisons.

**30 points require a complete V2 test pass.** The [runtime check](verification/runtime.py) selects the highest stable version tested for each mapped parser, using the [saved outcomes](compat/results.json) and [valid V2 fixtures](compat/wires.json). It never combines results from different builds. The [suite manifest](compat/runtime-suite.json) pins every mapped build and the SHA-256 digest of each decoded V2 fixture. A missing build, changed wire, unknown fixture or duplicate result stops the refresh. When updating a probe, review the new build and wire IDs against the lockfiles and original transaction bytes before updating the manifest. Run `python3 compat/run.py --check` to reproduce the saved results.

| V2 status | Evidence | Overall score |
| --- | --- | --- |
| PASSED | The selected build passed every fixture | Source points + 30 |
| PARTIAL | The build read at least one fixture but did not pass the full suite | Source points |
| FAILED | The build read none of the fixtures | Source points, capped at 40 |
| UNTESTED, with `library_test` | The library that handles its transactions read none of the fixtures | Source points, capped at 40 |
| UNTESTED, with `no_reader` | No transaction reader to test | Source points out of 70, left out of the average |
| UNTESTED | No comparable test yet | Source points |

SDK probes require an exact byte round trip. The Firedancer, Harmonic, FireBAM and Ledger probes test their source-built parsers. Agave SDK is tested through its published `agave-transaction-view` crate. Validator parsers only read, so they have no round trip to check. A decode-only result earns no runtime points. Experimental builds, transitive dependency lists, stream conversions and unrelated benchmarks earn no points. [compat/no-reader.json](compat/no-reader.json) lists repositories where we found no shipped code that decodes a raw transaction, with the commit we read. The site shows them as “No transaction reader” and the feed adds `no_reader`. [compat/untested.json](compat/untested.json) gives the reason for every other untested repository, and the feed adds `untested_reason`. Some of those projects rely on a library to read transactions. We run that library version on the same fixtures, and the feed adds `library_test`. If it reads no V2 fixture, the site answers No and the score is capped at 40. A library that reads V2 would earn no points, because the project’s own code did not run. Both apply only to the commit we read. Untested means the index lacks evidence, and does not imply a failed test. A tested build can differ from the scanned commit.

Some projects are tested through the function they use to decode raw transaction bytes. [compat/projects.json](compat/projects.json) names each function and its build. The code must ship with the project and turn raw bytes into a transaction. If it takes the bytes from a server or a wallet, [compat/callers](compat/callers/probe.mjs) supplies the saved transactions through a local stand-in. The function must decode the legacy and v0 controls, which shows that the test reaches the decoder. BitGo’s function refuses v0, so legacy is its only control. We leave out functions that would never receive V2, such as v1-only helpers, private methods, requests that cap the transaction version and wallet SDKs that only decode their caller’s own signed transaction. Some functions decode without returning the transaction. They can fail but cannot earn a pass. Validators are tested with the exact `agave-transaction-view` version in their lockfile. `apfitzge/agave` earns its runtime points because the index follows that Edgenet branch and the branch patches its parser to read V2. The manifest pins the source file or lock entry of every reader. A refresh stops if the scanned commit carries a different one, and saved results are rejected after a pin changes until `compat/run.py` runs again.

Readiness is broad (80-100), moderate (50-79), limited (25-49) or minimal (0-24). Repositories with no transaction reader get the grade `SOURCE`, shown as “Source checks only”, and `max_score` is 70. The feed exposes `source_score` (raw), `source_points`, `runtime_points`, `runtime_status`, `score` and `grade`. Tested rows include `runtime_evidence` with the selected version, date and fixture counts. Each `outcomes` entry includes the transaction ID, byte length and result. The optional `experimental` list shows how preview versions performed on the same fixtures. Use `python3 solpq.py report anza-xyz/kit` to compare builds. Failed rows retain `v2_failure` for existing consumers.

## Check your branch

Use Python 3.11+ and Git from this repository. The [developer guide](https://solpq.xyz/developers/) generates project-specific commands. [AGENTS.md](AGENTS.md) covers the JSON fields, CI setup and review checklist.

```sh
python3 solpq.py report anza-xyz/agave
python3 solpq.py check ../agave --repo anza-xyz/agave --base HEAD
python3 solpq.py check ../agave --repo anza-xyz/agave --base origin/main --fail-on-regression --json
```

Use a full target checkout. Replace `origin/main` with the actual base ref or commit available locally. The first command reads the bundled report. The next two compare source checks against the working tree, including non-ignored new files. A point loss on any individual check triggers exit 1 with the gate enabled. Exit 2 means the scan failed. Local checks leave both repositories unchanged and compare only source subtotals. Add `--lean` to cross-check the local scan after installing Lean.

To let coding agents run these checks in your own repository, copy the [AGENTS.md block](https://solpq.xyz/#add-to-your-repo).

To run this gate on every pull request, copy [public/solpq.yml](public/solpq.yml) to `.github/workflows/solpq.yml`.

## Which branches and releases count?

The scanner scores one commit per repository. It follows the GitHub default branch unless the index pins a different branch. Each report names the branch and commit. Runtime tests use pinned releases, which may differ from that commit.

Run `python3 scripts/upstream.py` with an authenticated GitHub CLI to check public branch names, open PR titles and head names, and open issue titles. Add `--repo anza-xyz/kit` to check one project. The command paginates through each list and reports topic matches, counts and branch drift. It does not read discussion bodies, execute branch code or change scores. The separate PR history covers selected work and can include closed PRs.

The Jito packet codec and Wallet Standard bridge tests use signed bytes without broadcasting. The bridge’s local adapter returns its input unchanged. The Solana Pay probe uses a local merchant response. It decodes the legacy and v0 controls and then stops at signature verification, so its V2 decode failure counts toward the score. Programs that consume instructions need an execution test with a V2 client. A dependency’s parser result cannot establish that the program works.

## Verify the published scores

Install [Elan](https://lean-lang.org/install/) before refreshing either index or running the Python tests. To check both snapshots without cloning any repositories, run

```sh
elan toolchain install leanprover/lean4:v4.36.0
python3 verification/check.py
```

[Scores.lean](verification/Scores.lean) independently derives all five verdicts from each row’s `scanner_inputs`. The PQ scanner records flags and counts. Constellation records the distinct combinations of matches in individual code blocks. A price in one block and a limit in another cannot earn full credit together. Lean recounts the per-fixture results, checks the points, total and grade and proves that a perfect PQ score requires both a perfect source subtotal and a complete runtime pass.

### Reproduce a source check

Run either command at the dashboard revision containing the snapshot. You need Git, network access to GitHub and the pinned Lean toolchain with `leanc`.

```sh
python3 -m verification.replay pyth-network/pyth-crosschain
python3 -m verification.replay anza-xyz/agave --index constellation
```

Replay fetches the published commit into a temporary directory, runs both extractors and compares the input digest, recorded matches, evidence, scores and grades with the snapshot. Each `source_check.sha256` hashes a compact, sorted JSON map from relative paths to SHA-256 digests of the original file bytes. The offline check above validates the receipt format and source count. Only a source replay can recompute the digest.

On every fresh scan, [Lean](verification/Source.lean) independently walks the checkout and masks comments and strings. Python compares the selected source paths and masked bytes and checks each evidence snippet against its line. [Constellation](verification/Scopes.lean) compares matches within each code block for all five checks. [PQ](verification/PQ.lean) and [dependency extraction](verification/Dependencies.lean) cover eight of 20 PQ inputs, including signer abstractions, PQ references, compute budgets and SDK dependencies.

These are two implementations of static rules. Both can miss code or agree on a false match. They share Python preprocessing for Rust test blocks and quoted RPC methods. Twelve PQ inputs still rely on Python, including off-curve handling, wire limits and transaction headers. The checks cannot establish runtime compatibility. Switchboard’s two archived rows at `2121341f` predate source receipts. The verifier pins their historical verdicts and checks the arithmetic and grades.

Both scanners and the PR refresh scripts check the staged JSON before replacing a report. A mismatch, timeout or missing Lean installation stops the write. GitHub Actions repeats the checks on pull requests and pushes to `main`.

## Constellation readiness

Use the same CLI for Constellation. Choose a repository from the [index](https://solpq.xyz/constellation/) for a bundled report or scan a local checkout. The report URL points to the Constellation section.

```sh
python3 solpq.py report anza-xyz/kit --index constellation
python3 solpq.py check ../kit --repo anza-xyz/kit --index constellation --base HEAD --lean --fail-on-regression --json
```

A limit set before an estimate earns no adjustment credit. A confirmation check must follow a bundle signal in the same scope. The CLI reports a regression if any check loses points. On the dashboard, select a check and evidence level to export just the matching rows.

The [Constellation index](https://solpq.xyz/constellation/) scores all 116 repositories separately against client patterns relevant to the [New Constellation proposal](https://acrux.computer/paper/new-constellation-v1.0.pdf#page=26). It leaves the post-quantum score unchanged. Each check contributes up to 20 points.

| Check | 10 points | 20 points |
| --- | --- | --- |
| Fee efficiency | Sets a priority fee or compute limit | Sets both |
| Dynamic compute | Estimates or reads compute usage | Also sets a limit after the estimate |
| Expiry and retries | References blockhash lifetime or sends with retry controls | Shows both |
| Routing | Sends to multiple leaders | Calls a multi-proposer submission method |
| Bundle handling | Simulates a bundle or observes its status | Also checks transaction confirmation afterward |

The scanner looks for matching source patterns in the same brace-delimited block or at the top level of one file. It skips folders that only answer RPC requests or define their response types. It can miss delegated behavior or match operations on different transactions. A zero means the scanner found no matching evidence. Programs that rely on a wallet for submission may score zero. We found no released Solana SDK with a multi-proposer call on December 23, 2026, so no project earns more than 10 points for routing yet. This rubric measures source coverage, without testing actual delivery, ordering or network support.

Run `python3 constellation.py` to scan every repository in the PQ snapshot. After adding repositories, run `audit.py --missing` first. Repositories that cover many chains are limited to their Solana folders in both indexes and are always cloned, even with `--checkouts`. A confirmed GitHub 404 keeps the previous result with a visible note. To reuse clean Git checkouts stored as `<root>/<owner>/<repo>`, run `python3 constellation.py --checkouts <root>`. A failed run preserves the previous snapshot. The [JSON export](https://solpq.xyz/constellation.json) records the scan time, scanner hash, commit revisions and evidence. Each repository report shows the two snapshots independently.

## Local development

Use Node.js 22 and pnpm 9.15.9 from [package.json](package.json). The site builds from the checked-in snapshot without RPC credentials or GitHub access.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:3000](http://localhost:3000). Next.js generates a static export in `out/` with `pnpm build`. Vercel runs the same command and uses its Next.js preset to locate the build manifests and serve the export.

```sh
pnpm typecheck
pnpm exec playwright install chromium --only-shell
pnpm build
pnpm exec playwright test
```

Playwright uses Python 3.11+ to serve the static export on port 4189. For the combined Python, build and browser suite, [install Lean](#verify-the-published-scores) and run `pnpm test`. The block replay tests skip when NumPy or Requests is missing. To include them in an isolated environment, run `uv run --no-project --with numpy --with requests pnpm test`. To preview that build, run `python3 -m http.server 3000 --bind 127.0.0.1 --directory out`.

## Test the 12 KiB target

[SIMD-0742](https://github.com/solana-foundation/solana-improvement-documents/pull/742) sets an 8,192-byte limit. We model the [roadmap’s 12 KB target](https://solana.com/news/solana-accelerates-post-quantum-roadmap-to-february-including-consensus) as 12,288 bytes. The [simulator](https://solpq.xyz/transactions/#simulator) shows the space left at both sizes. The default SDK serializer still enforces 8,192 bytes.

Run the [signed wire checks](https://solpq.xyz/transactions/#wire-boundaries) from the project root using Node.js 22, pnpm 9 and Python 3.11+. Once the packages are installed the probe runs offline.

```sh
pnpm install --frozen-lockfile
npm ci --prefix compat/js --ignore-scripts --no-audit --no-fund
python3 compat/run.py --boundaries
```

Seven JavaScript builds each receive 15 synthetic transactions. One and two ML-DSA-44 signers cover both limits at −1, 0 and +1 byte. Three signers cover the same three sizes around 12 KiB. The [generator](compat/js/boundaries.mjs) verifies each signature locally. It uses public test seeds and a dummy blockhash. Never fund those addresses.

An exact result requires V2 recognition, any available size check and a byte-for-byte round trip. [Saved outcomes](compat/boundaries.json) distinguish read errors, wrong versions, size refusals and serialization failures. Refusal above 8 KiB is consistent with the Edgenet limit. The full compatibility run checks these outcomes on each PQ refresh. The synthetic probes do not establish network acceptance or earn runtime points. For tested builds, `runtime_evidence.size_probes.exact_at_limit` reports the number of signer counts that round-trip at each exact limit. Preview builds carry their own results under `experimental`. Missing size probes mean untested. Solana Explorer’s reader gets the five transactions of exactly 8,192 and 12,288 bytes, saved in [compat/sizes.json](compat/sizes.json).

### Edgenet validator compatibility

Run `pnpm -s edgenet --expect baseline` before an upgrade and save the JSON report. After the rollout, run the stricter check.

```sh
pnpm -s edgenet --expect upgraded
```

The check compares five finalized [Edgenet](https://edgenet.solana.com/) transactions with the RPC format proposed in [Agave block-production #131](https://github.com/anza-xyz/agave-block-production/pull/131) at `6f54b24`. It covers a single ML-DSA-44 signer, mixed signers, an 8,192-byte transaction, a second transaction in a block and a legacy transfer. It checks wire signatures, fees, address history and the base64, JSON and parsed JSON responses. The upgrade also requires ordered block IDs, transaction IDs and structured v2 signatures.

With no flags, `pnpm -s edgenet` accepts either consistent format. Read `observed` in the report. Mixed formats, missing receipts and RPC errors fail the check. If the genesis hash changes or history expires, verify the cluster and refresh the fixtures before drawing conclusions.

To replay the same responses through Kit, append `--kit /path/to/kit/packages/kit/dist/index.node.cjs`. Use a trusted local build of [Kit with TxV2 support](https://github.com/anza-xyz/kit/pull/2298). To include Kit in the offline replay, run `EDGENET_TEST_KIT=/path/to/kit/packages/kit/dist/index.node.cjs pnpm test`. Both commands load that file as code.

The probe only reads public data. It requires no wallet and cannot establish whether a new transaction would land. `pnpm test` replays the captured wires in `tests/fixtures/edgenet/wires.json` offline with modeled RPC responses.

## Data and reports

The [refresh log](REFRESH.md) lists the latest scores, changes to scanned commits and any repositories whose branch tips we could not verify.

- [data/scoreboard.json](data/scoreboard.json) supplies the index and the public `/data.json` download. The build writes evidence to `/evidence/<commit>.json`. Opening a row loads only that repository’s details. The dashboard reuses successful responses while the page remains open.
- [audit.py](audit.py) refreshes the scoreboard and [AUDIT_SUMMARY.md](AUDIT_SUMMARY.md). Run `python3 audit.py` with Git, an authenticated GitHub CLI and the [compatibility toolchains](compat/run.py). Before scanning, it runs `python3 compat/run.py --check` and `python3 compat/matrix.py`. A mismatch stops publication. When updating pinned packages, regenerate the saved outcomes with `python3 compat/run.py` and review the matrix before refreshing the index. CI checks the saved fixtures and scoring rules offline. Every day [a workflow](.github/workflows/rescan.yml) runs [scripts/rescan.py](scripts/rescan.py), which rescans repositories with new commits and looks for newer releases of the npm packages, two Rust crates and six tagged projects that we tested. Other tested builds are pinned to a commit or lockfile, so a change there is noticed when the repository moves. It also reports when a project upgrades the library behind its `library_test`. It opens one pull request when a result changes or a V2 test needs repeating, and a person merges it. A row keeps its commit while its results stay the same. A row whose limit comes from `library_test` or `no_reader` keeps its commit until a new review, library test or V2 test covers the newer one. The refresh script clones the configured branches into temporary directories and retains the previous snapshot if a repository fails. A repository that GitHub no longer serves keeps its last verified result and a note. After adding entries to `REPOS`, `python3 audit.py --missing` scans only those and keeps the commits of the others. For repositories that cover many chains, `SOLANA_PATHS` limits the scan to their Solana folders. `REVIEWED_LIMITS` lists the size limits that a person traced to the legacy format or found unused. It matches exact lines, so an edited line counts again. The PR list and its verification date are maintained separately in the JSON file.
- [replay/blocks.py](replay/blocks.py) measures which mainnet transactions fit TxV2 with post-quantum signers. It samples whole blocks at random over seven days, then writes the site's figures to `blocks.json` and one row per transaction to `blocks.csv.gz`. A row's block and index locate the transaction. Rows that exceed 8,192 bytes also carry the signature. The older per-protocol sample from `replay.py` covers only seconds of traffic for some programs, so the site no longer quotes it. [replay/program.py](replay/program.py) samples one rarely used program across the same span. [replay/edgenet_shapes.mjs](replay/edgenet_shapes.mjs) signs rebuilt mainnet messages with real ML-DSA-44 keys and simulates them on Edgenet. [mainnet.py](mainnet.py) reads the program table, the deployed bytecode of each program and the facts under “Beyond signatures” from mainnet, and writes [public/mainnet-exposure.json](public/mainnet-exposure.json) and [public/mainnet-cryptography.json](public/mainnet-cryptography.json). The other dated reports live in [app/reports/](app/reports/). A scoreboard refresh leaves these studies unchanged.
- [replay/capacity.py](replay/capacity.py) models how much block data post-quantum signatures need as the compute limit rises. It adds 900 random blocks to the same seven days, saves one row per transaction in `capacity.csv.gz` and writes `capacity.json`. `--check` recomputes everything except the shred counts. Those use Agave 4.5.2’s own shredder. Run `cargo build --release` in [replay/shred-count](replay/shred-count), which needs `libclang`, then add `--shreds replay/shred-count/target/release/shred-count`. `--collect` fetches the same blocks again.
- [replay/fees.py](replay/fees.py) models what a post-quantum transaction must pay to keep its rank once Agave 5.0 prices size. It reads fees, compute limits and sizes from the 240 random blocks in `blocks.json` and from every nearly full block in the capacity study, saves one row per transaction in `fees.csv.gz` and writes `fees.json`. Collection stops if a fee differs from what the chain charged, or if the charged cost leaves a remainder that is not whole pages of loaded accounts. The [inspector](https://solpq.xyz/transactions/#inspector) repeats the calculation in the browser, and `tests/fixtures/requested-costs.json` keeps both in step. `--check` recomputes the summary and `--collect` fetches the blocks again. [replay/fee_estimates.py](replay/fee_estimates.py) asks Helius to price two unsigned transactions that differ only in size and saves the answers. It needs `HELIUS_API_KEY`.
- [replay/inclusion.py](replay/inclusion.py) models who gets into a block when more transactions are waiting than fit. It mixes transactions from the nearly full blocks in `fees.csv.gz`, fills one block with a simplified copy of the Agave 5.0 scheduler and compares the share of switched transactions that get in before and after, with today’s compute request and with a tighter one. `inclusion.csv.gz` numbers each fee payer and the accounts busy enough to hit the per-account limit. Results are in `inclusion.json`. `--check` repeats every trial and `--collect` fetches the accounts again. It leaves out later blocks, lock conflicts, bundles and tips.
- [compat/](compat/) runs finalized transactions through published SDK releases in TypeScript, Rust, Go, Python, Java, Kotlin and C#, through the crate that Agave uses to read transactions, and through the parsers of Firedancer, two of its forks and the Ledger Solana app, built from pinned source. It also calls the transaction readers of the projects in `compat/projects.json`. `python3 compat/run.py --check` repeats the tests with the locked versions and compares them with `compat/results.json`. The same run gives every SDK the transactions in `compat/invalid.json`: 34 that each break one rule and 12 valid ones, most at a limit. `compat/providers/resolve.py` records which Solana library a fresh install of each provider SDK brings in. `compat/invalid.mjs` builds and signs them and records the answer of an Edgenet node. `python3 compat/matrix.py` fetches every line of code cited in `compat/matrix.json` at its pinned version and checks the test results it refers to.
- [data/clients.json](data/clients.json) compares the index with the registry of validator client IDs and the stake each client reports on mainnet. [data/benchmarks.json](data/benchmarks.json) lists each benchmark with its raw file, commit and digest. `python3 scripts/coverage.py` checks the registry and every benchmark figure. Add `--record` to update the stake shares.
- [data/migration.json](data/migration.json) holds the migration time estimate. `python3 scripts/migration.py` recomputes it from the saved inputs, and `--record` reads the block limits, costs and traffic again.
- [lib/inspect.ts](lib/inspect.ts) sizes a transaction as V2 for the [inspector](https://solpq.xyz/transactions/#inspector). [public/replay-examples.json](public/replay-examples.json) keeps the raw bytes of the linked examples, because public RPC nodes drop old transactions. After collecting a new block sample, run `replay/blocks.py --examples`.
- The Dec 22, 2026 receipts record five primary-source runs: Jito bundle breakage, Falcon-512 differential fuzzing, Firedancer QUIC and Rotor fanout, STARK vote aggregation (a step Quantumglow avoids), and the SIMD-0772 ML-DSA-44 QUIC datagram verifier (`0xNyk/simd-0772-verifier` at `008d6ffe`). Measured results and modeled results are labeled separately. They do not change repository scores. Jito-Solana, Firedancer, Squads v4, and both Agave rows link to the matching receipt. The SIMD-0772 verifier is also listed under Community and Research Prototypes as an unscored conformance suite.

### Tracked pull requests

`data/scoreboard.json` and `data/constellation.json` also store the pull requests used in past research. The site and its public JSON files leave them out. Pull requests never change a score. `scripts/refresh_prs.py` and `scripts/measure_prs.py` maintain the lists.

Use the following commands to refresh the curated pull requests, recheck public deployment records and benchmark receipts, and validate the saved replay offline. The PR refresh requires an authenticated GitHub CLI. The program check stops if deployment metadata has changed.

```sh
python3 scripts/refresh_prs.py data/scoreboard.json
python3 scripts/refresh_prs.py data/constellation.json
python3 scripts/measure_prs.py data/scoreboard.json data/constellation.json
python3 scripts/verify_snapshot.py --record
uv run --with requests --with numpy replay/blocks.py --check
uv run --with requests --with numpy replay/capacity.py --check
uv run --with requests --with numpy replay/fees.py --check
uv run --with requests --with numpy replay/inclusion.py --check
python3 scripts/migration.py
uv run --with requests --with numpy replay/replay.py --check
```

Run the measurement command after a PR or repository refresh. It reads source files from temporary Git repositories without running upstream code. The files in `data/` store the commit IDs and both scores for each measurement. A changed baseline or PR revision clears the previous measurement.

To collect a new sample, run `replay/blocks.py` without `--check`. The collector uses read-only public RPC calls. Run `pnpm test` after refreshing the data to verify the generated reports and rebuild the site.

## Browser workbench

The demo creates temporary keys in the tab and uses the current host for its sign-in message. It signs and verifies locally with a random transaction blockhash and never broadcasts. Keep funds out of demo addresses.

The TypeScript modules in [lib/sdk/](lib/sdk/) come from the original demo source map, with local imports and the missing [wallet type declarations](https://github.com/0xNyk/solana-pq-sdk-stack/blob/aa0e180b6f0dfa5d4057e4b7b74f4ce47fab1940/packages/wallet-standard-pq/src/types.ts) from the upstream SDK. The demo loads its signing libraries when you first generate a wallet.

## Search and analytics

Each repository has a shareable HTML report at `/repositories/<owner>/<name>/` using the lowercase GitHub path. The build generates the sitemap, robots file, structured data and social cards from the same snapshot. To host a fork, set `NEXT_PUBLIC_SITE_URL` to its public origin before building. The default is `https://solpq.xyz`. This variable is visible to browsers. Never put credentials in it.

The official site uses [Vercel Web Analytics](https://vercel.com/docs/analytics) for page views on both indexes and the repository reports. It sends the canonical page URL without query parameters or fragments. The app records no custom events, search terms or simulator inputs. `pq.vardek.xyz` redirects to `solpq.xyz` with HTTP 308. The wallet demo, local builds served on localhost, other hosts and visitors with Do Not Track or Global Privacy Control enabled do not load the analytics script. No analytics keys or project IDs are needed.
Solana Wallet: 566CYvo8jmqD3Ty7rE8mNLg4mWHh6EkvxN8yTDSQTqsj
