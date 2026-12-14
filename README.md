### Can Matik

**Principal Systems Architect · Creator of [ValMatik](https://github.com/valmatik)**

Engineering zero-dependency, memory-safe **Rust & WebAssembly** infrastructure for global regulatory electronic invoicing, W3C XSD 1.0, ISO Schematron (`queryBinding="xslt2"`), and structured financial messaging (**EN 16931, Peppol BIS 3.1, XRechnung, Factur-X / ZUGFeRD, Polish KSeF, PINT, and ISO 20022**).

#### Current Focus
- **[ValMatik](https://github.com/valmatik/valmatik)** — Zero-dependency Rust 2024 & `wasm32` validation engine with a 16-byte aligned XPath 2.0 bytecode VM (`5.68×` faster than Saxon-HE 13.1 at `10.1 MiB` peak RSS), lossless `.vmt` (`VMT\x04`) binary wire transcoding, and interactive **ValMatik X-Ray** source-to-invoice diagnostics.
- **Standards & Static Verification** — Compile-time ISO Schematron rule proving (`valmatik prove`), dual `ExactDecimal` (128-bit Base-10) / `StrictXPath20` numeric semantics (CEN EN 16931 Issue #526), and privacy-safe `CC0-1.0` synthetic conformance corpora.
- **Developer & Agent Tooling** — Zero-JVM XML/Schematron Language Server (`LSP`) for VS Code and local Model Context Protocol (`MCP`) servers for deterministic financial verification.

#### Technical Stack
`Rust (2024)` · `WebAssembly` · `SIMD (AVX-512 / AVX2 / NEON / WASM128)` · `W3C XSD & XPath 2.0` · `ISO Schematron` · `ISO 19005-3 PDF/A-3B` · `Enterprise EDI & SAP Integration`
