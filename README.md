# Platen

> **Archived proof of concept.** This repository is no longer maintained and is provided "as is", without warranty or support. It shows that PDF inspection, editing, accessibility checks and review can be done locally with open-source software, instead of buying a commercial PDF suite. **Alternatives:** [PdfCraft](https://github.com/storytold/pdfcraft), [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF), [PDF Arranger](https://github.com/pdfarranger/pdfarranger), [veraPDF](https://verapdf.org/), [PAC](https://pac.pdf-accessibility.org/). See [Alternatives](#alternatives).

Platen is a local-first PDF workbench with a browser UI, a CLI, and a
token-authenticated loopback host. It keeps source documents immutable and
produces separately validated derived artifacts. Processing uses fixed local
adapters and optional native helpers; it does not upload documents or download
engines at runtime.

> _Claude was used to polish and proof-read the code and documentation of this repository._

<details>
<summary>Status and limitations</summary>

**Project status: archived proof of concept.** Platen shows that PDF inspection,
editing, accessibility checks and review can be done locally with open-source
software, instead of buying a commercial PDF suite. It is no longer maintained and is
provided "as is", without warranty or support. It remains a prototype, not a
ready-to-use PDF product. [PdfCraft](https://github.com/storytold/pdfcraft) follows
almost the same idea and is a working product; if you need a working tool, use it.
Review and test Platen before reuse; responsibility for any adaptation and use lies
with you.

**Disclaimer.** Review and validate derived documents before relying on them. The
capability and validation limits below still apply, including those for accessibility,
prepress and signatures. You are responsible for judging the output's suitability for
your use.

</details>

Version `0.3.0-alpha.1` was never published as a release. Interfaces, output
contracts, and capability classifications are unstable. Use independent review
before relying on any output in unattended or production work.

## How it works

```mermaid
flowchart LR
    Source[Original PDF remains unchanged] --> Entry[Browser or command line]
    Entry --> Local[Local application services and adapters]
    Local --> Derived[Separate derived document]
    Derived --> Review[Validation report and human review]
```

For what runs where, the request path of a browser or CLI operation, where
session files live, and a code map, see [docs/architecture.md](docs/architecture.md).

## Scope and limits

The workbench supports bounded local inspection, page operations, OCR,
conversion, comparison, review, and source-bound mutation profiles. Exact
availability depends on the capability record and installed local engines.
The catalog separates proven behavior from constrained, planned, and unavailable
work. It is not a claim of commercial-suite parity.

Signed local extension metadata install, selection, and rollback remain
available only behind the explicit local admin policy. Each package is canonical
signed JSON metadata only: it cannot contain code, a runtime, payload files,
permissions, or dependencies. Browser-native PDF preview varies by
browser. Accessibility and prepress results are review evidence, not standards
certification. Signature inspection does not establish identity, revocation,
long-term validation, or trust on another system. See
[capability coverage](docs/capability-coverage.md) and
[SECURITY.md](SECURITY.md) for the declared boundaries.

## Requirements

Required:

- Node.js 20 or newer
- Poppler command-line tools: `pdfinfo`, `pdftotext`, `pdftocairo`, `pdffonts`,
  `pdfimages`, `pdfdetach`, `pdfsig`, `pdfseparate`, and `pdfunite`

Optional engines enable additional operations and report explicit unavailability
when absent:

- Tesseract for OCR
- ImageMagick for raster conversion
- Ghostscript for PostScript/EPS, rewrites, and prepress review
- LibreOffice for Office/OpenDocument conversion
- qpdf for validated fast-web-view linearization
- Swift and Xcode on macOS for the PDFKit helper

The project declares no npm runtime or development dependencies.

## Run locally

```sh
npm run dev
```

Open the printed URL. The host binds to `127.0.0.1` and uses a per-process
session token. To choose a port:

```sh
PLATEN_PORT=4180 npm run dev
```

Use the CLI through the same application graph:

```sh
npm run cli -- --help
npm run cli -- engines
```

CLI output publication does not overwrite an existing path.

On macOS, build the optional PDFKit helper with:

```sh
npm run native:build:pdfkit
```

Restart the host after building it. PDFKit-only operations report unavailable
when the helper is absent; other local adapters remain independent.

## Repository layout

```text
.
├── catalog/       Machine-readable capability and research records
├── schemas/       JSON Schemas for checked-in catalog data
├── docs/          Architecture, decisions, capability, frontend, release, research
├── native/        Optional Swift helper packages
├── src/browser/   Browser API clients, bootstrap, controllers, UI, and styles
├── src/cli/       CLI parser, commands, facade use, and output publication
├── src/contracts/ Neutral runtime contracts and validation
├── src/host/      Layered local host: root, bootstrap, transport, application, platform
├── tests/         Contract and integration tests
├── tools/         Test, verification, reporting, quality, and release utilities
├── index.html
└── package.json
```

## Development and verification

```sh
npm test                 # discover and run tests under tests/
npm run verify           # repository verification and full Node suite
npm run check:professional-clones
npm run report           # summarize the capability catalogs
npm run release:validate # produce a local inventory receipt
```

A passing `release:validate` receipt is local evidence, not authorization to
tag, publish, sign, notarize, or distribute a release.

## Documentation

| Document | Purpose |
| --- | --- |
| [Architecture](docs/architecture.md) | Runtime overview, user journeys, session storage, host layers, code map |
| [ADR 0001](docs/decisions/0001-modular-monolith-contracts-bootstrap.md) | Modular-monolith and composition rationale |
| [ADR 0002](docs/decisions/0002-bounded-runtime-registries.md) | Closed allowlisted dispatch registries |
| [Capability coverage](docs/capability-coverage.md) | Evidence and limits for capability records |
| [Frontend](docs/FRONTEND.md) | Browser UI structure, accessibility, and manual QA |
| [Operations](docs/operations.md) | Source, artifact, engine, and publication behavior |
| [Maintenance checks](docs/maintenance-checks.md) | Routine local verification |
| [Releasing](docs/RELEASING.md) | Candidate and publication procedure |
| [Research sources](docs/research-sources.md) | Capability catalog provenance |
| [Contributing](CONTRIBUTING.md) | Contribution rules |
| [Security](SECURITY.md) | Trust boundaries and private reporting |

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md). Do not include private PDFs, extracted
text, credentials, certificates, or private keys in public issues. Follow the
private reporting process in [SECURITY.md](SECURITY.md) for vulnerabilities.

## Alternatives

These projects are maintained and cover parts of the same ground.

| Project | What it is | Type | Link |
| --- | --- | --- | --- |
| PdfCraft | Open-source PDF reader and editor in Rust; follows almost the same idea as Platen | open source | [GitHub](https://github.com/storytold/pdfcraft) |
| Stirling-PDF | Self-hosted PDF tools | open source | [GitHub](https://github.com/Stirling-Tools/Stirling-PDF) |
| PDF Arranger | Merge, split, rotate and reorder PDF pages | open source | [GitHub](https://github.com/pdfarranger/pdfarranger) |
| veraPDF | PDF/A and PDF/UA validator | open source | [verapdf.org](https://verapdf.org/) |
| PAC | PDF/UA and WCAG checker for Windows | freeware | [pac.pdf-accessibility.org](https://pac.pdf-accessibility.org/) |

## License

[MIT License](LICENSE).
