# go-afp-line

[![CI](https://github.com/pratik-saptarshi/go-afp-line/actions/workflows/ci.yml/badge.svg)](https://github.com/pratik-saptarshi/go-afp-line/actions/workflows/ci.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/pratik-saptarshi/go-afp-line.svg)](https://pkg.go.dev/github.com/pratik-saptarshi/go-afp-line)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

A native Go library that reduces **AFP (MO:DCA)** print streams to an intermediate
**line-data** model and renders **untagged PDF** from it — with byte-identical
round-trip fidelity for a contracted AFP subset.

> **Honest status, up front:** go-afp-line is **pre-1.0**. Its only release is
> **v0.1.0-beta.1** (2026-10-21); "v1" in this README names the **subset contract**,
> not a library version. Output is untagged PDF only — the library makes no
> accessibility claims. See [Status & honesty](#status--honesty).

The core idea is *reduce-first*: instead of converting AFP structures directly to
PDF drawing operations, the library first reduces AFP content to a simple,
well-defined line-data model (pages → positioned text runs), then renders PDF from
that model. Reduction loses information by design; anything outside the contracted
subset fails loudly with a diagnostic — never silently.

## Why this exists

AFP (MO:DCA) print streams are opaque binary data, and the usual way to convert
them — straight from structured fields to PDF drawing operations — entangles
parsing with rendering, so fidelity questions ("did anything get lost, changed, or
silently dropped?") have no clean place to be answered. This library replaces that
with a pipeline where every stage can be checked on its own:

- **A well-defined intermediate model** — pages → positioned text runs — that
  humans and tests can inspect, instead of a one-way conversion.
- **Byte-identical round-trip as a gate:** a stream either provably survives
  parse → re-encode unchanged, or it isn't clean.
- **Nothing silently dropped:** out-of-subset content becomes named diagnostics;
  malformed input aborts with typed errors.
- **Independent verification:** PDF geometry is read back with poppler, a reader
  that shares no code with the pdfcpu writer that produced it.

## Features

- **Streaming MO:DCA structured-field decoder** — 8-byte introducer codec, `5A`-wrapped
  and naked record framing, table-driven field registry, triplet codec.
- **Byte-identical round-trip** — `afp.RoundTrip` proves parse → re-encode fidelity;
  unknown-but-well-formed fields pass through verbatim via `RawField`.
- **Explicit exclusion policy** — known-but-out-of-subset fields (GOCA, BCOCA, IOCA,
  overlays, …) become `line.Exclusion` diagnostics; malformed input aborts with a
  typed `DecodeError`. Nothing is silently dropped.
- **PTOCA control-sequence state machine** — 19 control sequences with per-sequence
  unit tests; wire formats per the AFP subset contract (`docs/subset-contract.md`).
- **Dual code-page support** — EBCDIC 037 and 500 registries with full decode tables.
- **Conservation law** — every PTOCA text byte is accounted for as placed,
  suppressed-with-reason, or excluded-with-diagnostic.
- **Untagged PDF output** — rendered with pdfcpu, verified geometry via an
  independent reader (poppler), producer stamped "untagged; not accessible".
- **Fuzz-tested parsers** — `FuzzDecodeIntroducer` / `FuzzDecodeField` (`afp`) and
  `FuzzDecodePTOCA` / `FuzzReduce` (`afptoline`) seed corpora;
  fuzzing caught real bugs before release.
- **Permissive dependency tree** — Apache-2.0/MIT/BSD/ISC only; no GPL/AGPL anywhere.

## Surfaces / who it's for

| Surface | Who it's for | What it does |
|---|---|---|
| `afp` + `afptoline` packages | Go developers converting AFP statements and reports | Decode MO:DCA, gate on round-trip fidelity, and reduce to line data with exclusions surfaced |
| `line` model | Developers inspecting or transforming converted output | A simple `Document`/`Page`/`TextRun` model with pinned font metrics and named exclusions |
| `linetopdf` package | Developers who need a PDF rendering of the model | Renders the line-data model to untagged PDF via pdfcpu |
| Fixtures + fuzz corpora | Contributors and verifiers | Hand-authored `.afp` fixtures and fuzz seed corpora that pin decoder behaviour |

## Architecture at a glance

```mermaid
flowchart LR
    IN["AFP bytes<br/>MO:DCA stream"] --> AFP["afp<br/>decode + round-trip gate"]
    AFP --> RED["afptoline<br/>PTOCA state machine<br/>+ reduction walk"]
    RED --> LINE["line<br/>Document · Page · TextRun"]
    LINE --> PDF["linetopdf<br/>pdfcpu rendering"]
    PDF --> OUT["PDF bytes<br/>untagged"]
    AFP -. "out-of-subset fields" .-> EXC["Exclusion diagnostics<br/>line.Exclusion"]
    RED -. "excluded content" .-> EXC
```

AFP bytes flow left to right: `afp` decodes and proves the stream round-trips
byte-identically, `afptoline` reduces it to the `line` model, and `linetopdf`
renders that model. At both decode and reduction, content outside the contracted
subset leaves the pipeline as a named `line.Exclusion` diagnostic — it is never
silently dropped.

| Package | Responsibility |
|---|---|
| `afp` | Streaming structured-field decoder: introducer codec, framing splitter, field registry, triplets, code pages, `RoundTrip` gate |
| `line` | Intermediate line-data model: `Document`/`Page`/`TextRun`, pinned `FontMetrics`, `Exclusion` diagnostics |
| `afptoline` | AFP → line-data reduction: PTOCA state machine, medium resolution, reduction walk with conservation law, fixture generator |
| `linetopdf` | Line-data → untagged PDF rendering via pdfcpu |

## Key design decisions

| Decision | Position | Why |
|---|---|---|
| Reduce-first pipeline | AFP → line-data model → PDF, never AFP → PDF directly | Each stage is independently checkable; fidelity questions have a place to be answered |
| Contracted subset | Support a tight, named subset of MO:DCA; everything else is a loud diagnostic | A small contract can be proven; silent partial support cannot |
| Test-first | No implementation code before a failing test | Ground rule 1 of `CONTRIBUTING.md`; the parsers are hostile-input code |
| Independent verification | PDF geometry is read back with poppler, not the writer; fixtures are hand-authored hex, not library output | The writer cannot grade its own output |
| PDF writer | pdfcpu, chosen over gofpdf in a recorded spike evaluation | `docs/writer-spike.md` |
| `context.Context` support | Dropped (ADR 0001) | No caller scenario justified the breaking change — `docs/decisions/0001-drop-context-support.md` |
| License hygiene | No GPL/AGPL in the dependency tree, ever | The library must stay embeddable anywhere; see Policies |

## Excerpts from the subset contract

> **On the use case** — "visual comparison of regenerated statements against reference renderings by a human reviewer at 100% zoom."

> **On conflicting sources** — "Where IBM is inaccessible, a TypeID enters the contract only with two corroborating open sources."

> **On this document's status** — "This document is the Phase 0 deliverable; Tasks 1–9 are blocked on its acceptance by review."

*Full contract: [`docs/subset-contract.md`](docs/subset-contract.md) — the Phase 0
decision record the library implements. The contract document itself carries the
status line "Proposed decision record (Task 0, plan rev 3)"; the released beta
implements it, and where the two disagree the contract governs the subset.*

## Component portfolio

| Component | Role | Posture |
|---|---|---|
| pdfcpu v0.16.4 | PDF writer used by `linetopdf` | Core dependency (`go.mod`) |
| poppler (`pdftotext`) | Independent PDF reader in the geometry tests | Test-only tool — shares no code with the writer |
| afplib (Java, Apache-2.0) | Structured-field, triplet, and PTOCA tables | Reference only — no code copied |
| openafp (Haskell, CC0) | Record, triplet, and PTOCA tables | Reference only — no code copied |
| parse-afp (Perl, CC0) | Dispatch tables and round-trip model | Reference only — no code copied |

## The contracted subset (contract v1)

The library deliberately supports a tight subset of MO:DCA. The full contract lives
in [`docs/subset-contract.md`](docs/subset-contract.md); the distilled file-format
reference is [`docs/afp-file-format-spec.md`](docs/afp-file-format-spec.md).

**In scope:** BDT/EDT, BPG/EPG, BNG/ENG, BAG/EAG, BPT/EPT, PTX (PTOCA text),
MCF, PTD; 45 triplets; code pages 037 and 500; naked and `5A`-wrapped framing.

**Excluded (loud diagnostics):** GOCA vector graphics, BCOCA barcodes, IOCA images,
CMOCA color management, FOCA fonts, overlays, FormDef/PageDef carriers, DBCS.

**Output is untagged PDF only.** This library makes no accessibility claims; the
producer metadata states "untagged; not accessible".

## Policies

- **Dependency policy.** Apache-2.0/MIT/BSD/ISC only — no GPL/AGPL in the
  dependency tree, ever. Check with `go list -m all` and verify licenses before
  adopting a dependency (`CONTRIBUTING.md`, ground rule 4).
- **Fixture policy.** Synthetic fixtures only. Never commit production AFP data,
  even "anonymized" (`CONTRIBUTING.md`, ground rule 5).
- **Subset policy.** Widening the contracted subset requires updating
  `docs/subset-contract.md` *first*; code that silently accepts out-of-subset
  content is rejected (`CONTRIBUTING.md`, ground rule 2).

## Roadmap

```mermaid
flowchart LR
    B["v0.1.0-beta.1<br/>released 2026-10-21"] --> U["Unreleased<br/>MCF font mapping · lenient decode<br/>OEG scope guard"]
    U --> G["Phase 4 fidelity gate<br/>oracle comparison"]
    G --> D["Deferred<br/>font embedding · IOCA subset"]
    style D fill:#999,color:#fff,stroke-dasharray: 5 5
```

| Release / Milestone | Outcome | Exit criteria (flavour) |
|---|---|---|
| v0.1.0-beta.1 (2026-10-21) | First beta: contracted-subset decode → line-data → untagged PDF | Shipped — see `CHANGELOG.md` |
| Unreleased (in progress) | MCF/SCFL font mapping, opt-in lenient decode, OEG scope guard, SFI padding/segmentation handling | Each entry lands under `CHANGELOG.md` `[Unreleased]`, tests first |
| Phase 4 fidelity gate | Fidelity proven against an external oracle | Criteria in `docs/subset-contract.md`; the Alpheus oracle comparison is pending license review |
| Deferred | Real font embedding; an IOCA image subset | No dates claimed; they follow the fidelity gate |

## How this was built

The library was built test-first and reviewed adversarially. The `CHANGELOG.md`
records four rounds of adversarial panel findings — a Round 1 P0 batch and Round 2
Phases A/B and C (PRs #1–#7) — fixed forward before the beta. The PDF writer was
chosen by a recorded spike evaluation (`docs/writer-spike.md`, pdfcpu over
gofpdf). Reference implementations are credited under References; per the subset
contract's conflict rule, no code is copied from them.

## Status & honesty

| | |
|---|---|
| **Real today** | The contracted-subset pipeline at v0.1.0-beta.1: streaming MO:DCA decode with the byte-identical round-trip gate, PTOCA reduction under the conservation law, untagged PDF rendering, fuzz-tested parsers, and CI with a 90% coverage floor. |
| **In progress** | The `CHANGELOG.md` `[Unreleased]` set: MCF/SCFL font mapping, opt-in lenient decode (`afp.DecodeFieldLenient`), the OEG scope guard, PTOCA SEC recording, and SFI padding/segmentation handling. |
| **Planned (design targets)** | The Phase 4 fidelity gate, including the Alpheus oracle comparison (pending license review). |
| **Not authorized** | Committing production AFP data as fixtures — synthetic fixtures only; widening the contracted subset without updating the contract first. |
| **Not claimed** | Accessibility — output is untagged PDF only, producer-stamped "untagged; not accessible". Performance — benchmarks are deliberately deferred and no performance target exists. A v1.0 library release — none exists; "v1" names the subset contract. |

If a feature isn't listed as real today, assume it doesn't exist yet — and if you
find a place where this README implies otherwise, that's a bug; please file it.

## Getting started

### Installation

Requires Go 1.27+.

```bash
go get github.com/pratik-saptarshi/go-afp-line@latest
```

### Quick start

```go
package main

import (
	"fmt"
	"os"

	"github.com/pratik-saptarshi/go-afp-line/afp"
	"github.com/pratik-saptarshi/go-afp-line/afptoline"
	"github.com/pratik-saptarshi/go-afp-line/linetopdf"
)

func main() {
	f, err := os.Open("statement.afp")
	if err != nil {
		panic(err)
	}
	defer f.Close()

	// Tier 1 gate: the stream must round-trip byte-identically.
	if err := afp.RoundTrip(f); err != nil {
		panic(fmt.Sprintf("not a clean AFP stream: %v", err))
	}
	if _, err := f.Seek(0, 0); err != nil {
		panic(err)
	}

	// Reduce AFP to line data. Out-of-subset content arrives
	// as exclusions — inspect them, don't ignore them.
	doc, exclusions, err := afptoline.Reduce(f)
	if err != nil {
		panic(err)
	}
	for _, x := range exclusions {
		fmt.Println("excluded:", x.Diagnostic())
	}

	// Render untagged PDF.
	out, err := os.Create("statement.pdf")
	if err != nil {
		panic(err)
	}
	defer out.Close()
	if err := linetopdf.Render(doc, out); err != nil {
		panic(err)
	}
}
```

### Testing

```bash
go test ./...            # full suite
go test -race ./...      # with race detector
go vet ./...             # static analysis
gofmt -l .               # formatting (must be empty)

# Fuzz the binary parsers (AFP decoders are classic fuzz targets):
go test -fuzz=FuzzDecodeIntroducer -fuzztime=60s ./afp/
go test -fuzz=FuzzDecodeField -fuzztime=60s ./afp/
```

#### Test dependency: poppler (`pdftotext`)

The PDF geometry tests in `linetopdf` (`TestRender_Positions`,
`TestRender_WidthMatchesMetrics`, `TestRender_Untagged`) call the
poppler-gated `renderFixtureToPDF` helper: the first two read back the word
positions with `pdftotext -bbox` — poppler acts as the
independent reader (it shares no code with the pdfcpu writer) — while
`TestRender_Untagged` re-renders and greps the raw bytes. You need
`pdftotext` on your PATH before running the full suite.

Install it:

```bash
sudo apt-get update && sudo apt-get install -y poppler-utils   # Debian/Ubuntu
brew install poppler                                            # macOS
```

This mirrors CI: `.github/workflows/ci.yml` installs `poppler-utils` via
`sudo apt-get update && sudo apt-get install -y poppler-utils` on
`ubuntu-latest` before running `go test -race -shuffle=on ./...`.

If `pdftotext` is missing, the tests that need it **skip** locally. With
`CI=true` in the environment, they **fail fast** instead (`t.Fatal`), so CI
never silently passes with the independent-reader checks disabled.

CI runs three jobs on every push and pull request: `build` (`gofmt`,
`go mod tidy -diff`, `go vet`, poppler install, `go test -race -shuffle=on ./...`,
and a 90% total-coverage floor measured with `-race`), `vuln` (pinned
`govulncheck`), and `fuzz-smoke` (30s per fuzz target).

## Repository layout

```
.
├── afp/                  # MO:DCA decoder (sfi, field registry, triplets, code pages)
├── line/                 # line-data model + font metrics + exclusions
├── afptoline/            # PTOCA state machine, medium resolution, reduction walk
│   ├── fixtures/         # generated .afp fixture corpus (statement, exclusion, medium reference)
│   ├── genfixture/       # assembles the fixtures from hand-written byte slices, persists them to ../fixtures
│   └── testdata/fuzz/    # fuzz seed corpora
├── linetopdf/            # untagged PDF renderer (pdfcpu)
├── docs/
│   ├── afp-file-format-spec.md   # distilled MO:DCA + MOCA file-format reference
│   ├── ptoca-data-dictionary.md  # PTOCA function-type mappings, with sources and handling
│   ├── subset-contract.md        # Phase 0 decision record: the contracted subset
│   ├── decisions/                # ADRs (0001: context.Context support dropped)
│   └── writer-spike.md           # pdfcpu-vs-gofpdf evaluation (pdfcpu won)
└── .github/workflows/ci.yml
```

## References

- [MO:DCA Reference (AFP Consortium)](https://afpcinc.org/wp-content/uploads/2017/12/MODCA-Reference-09.pdf)
- [MOCA Reference (AFPC-0013-01)](https://afpcinc.org/wp-content/uploads/2016/08/MOCA-Reference-Metadata-Object-Content-Architecture-Reference.pdf)
- [afplib](https://github.com/yan74/afplib) (Java, Apache-2.0) — parsing reference
- [openafp](https://github.com/audreyt/openafp) (Haskell, CC0) — field tables
- [parse-afp](https://github.com/audreyt/parse-afp) (Perl, CC0) — round-trip model

## Contributing

Contributions follow [`CONTRIBUTING.md`](CONTRIBUTING.md). The short version:

- **Test-first.** Write the failing test before the implementation; a pull
  request without tests is incomplete.
- **Keep the subset honest.** Widening the contracted subset requires updating
  `docs/subset-contract.md` first; code that silently accepts out-of-subset
  content will be rejected.
- **Loud failures.** New parsers return typed `afp.DecodeError`s — never panic,
  never silently skip.
- **Checks (must all pass):** `test -z "$(gofmt -l .)"`, `go mod tidy -diff`,
  `go vet ./...`, `go test -race ./...`. If you touch `afp/` parsing code, run
  the fuzzers before opening a PR.
- **Commit style:** Conventional Commits (`feat(afp): …`, `fix(line): …`,
  `docs: …`, `test: …`). PRs are squash-merged after independent review with
  green exact-head CI (see `AGENTS.md`).

## Security

Only the latest revision of `main` receives security fixes. Report
vulnerabilities through GitHub's private vulnerability reporting — the
repository's **Security** tab → **Report a vulnerability**
(https://github.com/pratik-saptarshi/go-afp-line/security/advisories/new) —
never as a public issue. The full policy, including what to include in a report
and the acknowledgement target (within 5 business days), is in
[`SECURITY.md`](SECURITY.md).

## License

Apache License 2.0 — see [LICENSE](LICENSE).

The reference implementations and specifications credited under References keep
their own licenses; no code is copied from them.
