### Can Matik

Developer based in Istanbul working on Rust and WebAssembly compilers for structured XML validation (W3C XSD 1.0, ISO Schematron, and XPath 2.0) in electronic invoicing.

#### Projects

- [valmatik/valmatik](https://github.com/valmatik/valmatik): Zero-dependency Rust 2024 and WebAssembly validation engine for EN 16931 and Peppol BIS 3.0/3.1 invoices. Compiles Schematron assertions to a 16-byte bytecode VM (`376 docs/s`, `10.1 MiB` peak RSS on single-core benchmarks vs. `66 docs/s` and `257 MiB` on Saxon-HE 13.1), includes a binary `.vmt` wire format, static rule prover (`valmatik prove`), read-only X-Ray source inspector, and XML Language Server (`LSP`).
- [cannmatik/e-invoicing-test-fixtures](https://github.com/cannmatik/e-invoicing-test-fixtures): Synthetic XML and PDF/A-3 invoice test corpus for cross-border validation testing.
- [cannmatik/einvoice-action](https://github.com/cannmatik/einvoice-action): GitHub Action for checking e-invoices in pull requests.

#### Notes

Most of my time goes into replacing JVM-heavy validation pipelines (`Saxon-HE`, `KoSIT`, `PHIVE`) with small, deterministic native and WebAssembly binaries that run offline using exact 128-bit base-10 arithmetic. I also track specification bugs in official European and Peppol Schematron releases, such as shadowed rules under ISO/IEC 19757-3 section 6.5 and CEN EN 16931 Issue #526 floating-point drift.

Stack: Rust, WebAssembly, C ABI / Node-API, TypeScript, XSD, XPath 2.0, ISO Schematron.
