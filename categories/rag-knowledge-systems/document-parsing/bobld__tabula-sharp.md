---
repository: bobld/tabula-sharp
url: https://github.com/BobLd/tabula-sharp
category: rag-knowledge-systems
subcategory: document-parsing
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, Tabula.csproj and MIT LICENSE inspected
---

# bobld/tabula-sharp

**GitHub:** [https://github.com/BobLd/tabula-sharp](https://github.com/BobLd/tabula-sharp)  
**Category:** RAG and knowledge systems / PDF table extraction for .NET  
**Default branch:** `master`  
**Audit status:** Manual static review of the .NET library, target frameworks, PdfPig dependency, extraction algorithms and license. No PDF corpus or extraction-quality test was run.

## Technology stack

- **Language/runtime:** C# and .NET.
- **Package/build:** NuGet packages `Tabula`, `Tabula.Json` and `Tabula.Csv`; project version 1.0.1 in the inspected `Tabula.csproj`.
- **Supported target frameworks:** .NET Standard 2.0/2.1, .NET Framework 4.6.2/4.7.1 and .NET 6/8/9.
- **PDF engine:** PdfPig 0.1.14, replacing the Apache PDFBox dependency used by the original Java Tabula implementation.
- **Extraction algorithms:** BasicExtractionAlgorithm (stream-style extraction) and SpreadsheetExtractionAlgorithm (lattice-style extraction), with a SimpleNurminenDetectionAlgorithm for candidate table regions.
- **License:** MIT.

## Core features

- Extracts tables from PDF files in .NET applications without Java bindings.
- Provides stream-style extraction for tables represented through text layout and spreadsheet/lattice-style extraction for tables with ruling lines.
- Detects candidate table regions and returns table rows/cells to the calling application.
- Offers NuGet packages for the core library and JSON/CSV output helpers.
- Provides examples for opening PDF files, selecting page areas and running extraction algorithms.

## Why and how it is useful

Tabula-Sharp is useful for .NET applications that need to turn PDF tables into structured data before search, analytics or RAG ingestion. It can be integrated directly into C# services without invoking the Java Tabula runtime, making it suitable for document-processing pipelines built on .NET.

## Evidence and verification status

- [Upstream README](https://github.com/BobLd/tabula-sharp/blob/master/README.md)
- [Tabula project file](https://github.com/BobLd/tabula-sharp/blob/master/Tabula/Tabula.csproj)
- [LICENSE](https://github.com/BobLd/tabula-sharp/blob/master/LICENSE)
- Verified: project purpose, target frameworks, NuGet package/version, PdfPig dependency, extraction algorithm names and MIT license.
- **Output-difference caveat:** The README documents behavioral differences from tabula-java: PdfPig replaces PDFBox, the coordinate system differs, and bounding-box differences can yield different table results. Treat it as a port with implementation differences, not byte-for-byte equivalent output.
- **Document caveat:** PDF table extraction is layout-sensitive. Validate results for scanned PDFs, multi-line cells, merged cells, borderless tables and rotated pages before using them as a source of truth.
- Not verified: extraction accuracy, PDF edge cases, package compatibility, output fidelity or performance on real documents.
