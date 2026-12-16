### Can Matik

Creator of **[ValMatik](https://github.com/valmatik/valmatik)** ([valmatik.com](https://valmatik.com)). Based in Istanbul.

I build zero-dependency Rust and WebAssembly validation engines for electronic invoicing (EN 16931, Peppol BIS 3.0 / 3.1, W3C XSD 1.0, ISO Schematron) and deterministic document diagnostics.

#### Projects

- **[valmatik/valmatik](https://github.com/valmatik/valmatik)** — Zero-dependency Rust 2024 and WebAssembly validation engine (#![forbid(unsafe_code)] via --features safe-only). Compiles ISO Schematron (xslt2 / xslt3 XPath 3.1 core) to a 16-byte bytecode VM (96.21% lowering, 6,787.58 docs/s at 16T / 24.0 MiB RAM; 376.25 docs/s / 10.1 MiB on single-core Linux EPYC vs. 66.24 docs/s / 256.9 MiB on Saxon-HE 13.1), with exact 128-bit base-10 arithmetic, .vmt wire format, static rule reachability prover (almatik prove), X-Ray Reasoner inspector, and XML Language Server (LSP).
- **[valmatik/homebrew-tap](https://github.com/valmatik/homebrew-tap)** & **[valmatik/validate-action](https://github.com/valmatik/validate-action)** — Official Homebrew formula and GitHub Action for ValMatik CLI releases.
- **[cannmatik/e-invoicing-test-fixtures](https://github.com/cannmatik/e-invoicing-test-fixtures)** — Synthetic XML and PDF/A-3 invoice test corpus for cross-border validation testing.

#### Standards Work

- **Static Reachability & Standards Reporting:** Running almatik prove across official EN 16931, France FNFE-MPE, and Peppol PINT rule sets surfaced shadowed rules and tautologies reported upstream (pending maintainer review), including ConnectingEurope/eInvoicing-EN16931#559, nfempe/France_RFE#130 / #131, and phax/phive-rules#117 (OpenPeppol PEPPOL-27445).

Stack: Rust, WebAssembly, TypeScript, C ABI, W3C XSD, XPath 2.0 / 3.1, ISO Schematron.