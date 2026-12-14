### Can Matik

Founder and Product Owner of [Sorgera Services](https://services.sorgera.com), and creator of [ValMatik](https://github.com/valmatik). Based in Istanbul.

I work on electronic invoicing software, Rust and WebAssembly validation engines (W3C XSD 1.0, ISO Schematron, XPath 2.0), and PDF/A-3 document tooling for European and international tax mandates.

#### Projects

- [valmatik/valmatik](https://github.com/valmatik/valmatik): Zero-dependency Rust 2024 and WebAssembly validation engine for EN 16931 and Peppol BIS 3.0/3.1. Compiles Schematron rules to a 16-byte bytecode VM (`376 docs/s`, `10.1 MiB` peak RSS on single-core benchmarks vs. `66 docs/s` and `257 MiB` on Saxon-HE 13.1), with a binary `.vmt` wire format, static rule prover (`valmatik prove`), read-only X-Ray inspector, and XML Language Server (`LSP`).
- [Sorgera Services](https://services.sorgera.com): Cloud, on-premise, and developer platform for Peppol, PINT, XRechnung, ZUGFeRD, Factur-X, and KSeF validation and PDF/A-3B rendering ([sorgera-cli](https://github.com/cannmatik/sorgera-cli), [sorgera-agent-plugins](https://github.com/cannmatik/sorgera-agent-plugins)).
- [cannmatik/e-invoicing-test-fixtures](https://github.com/cannmatik/e-invoicing-test-fixtures): Synthetic XML and PDF/A-3 invoice test corpus for cross-border validation testing.
- [cannmatik/einvoice-action](https://github.com/cannmatik/einvoice-action): GitHub Action for checking e-invoices in pull requests.

#### Notes

Most of my engineering time goes into replacing JVM-heavy validation pipelines (`Saxon-HE`, `KoSIT`, `PHIVE`) with small, deterministic native and WebAssembly binaries that run offline using exact 128-bit base-10 arithmetic. I also track specification bugs in official European and Peppol Schematron releases, such as shadowed rules under ISO/IEC 19757-3 section 6.5 and CEN EN 16931 Issue #526 floating-point drift.

Stack: Rust, WebAssembly, TypeScript, Next.js, C ABI / Node-API, XSD, XPath 2.0, ISO Schematron.
