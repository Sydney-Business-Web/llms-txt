# Sydney Business Web — llms.txt

Engineering design, independent AI review and functional validation of Sydney Business Web's llms.txt implementation.

**Baseline:** Revision 3, 28 November 2026.

**Canonical production source:** https://sydneybusinessweb.com.au/llms.txt

## Purpose

This project documents a curated machine-readable business identity and resource discovery file. It distinguishes retrieval, entity understanding, corroboration and commercial service relationships, with explicit limits on unsupported claims.

## Validation

Google's initial review identified coverage gaps and supplied four simulated customer-query tests. Claude's subsequent review identified structural and semantic ambiguities; six final functional tests passed, including regression testing of the commercial service relationships. These supplied tests demonstrate interpretation of the document, not independent retrieval, indexing, citation, ranking or recommendation.

## Repository contents

- `llms.txt`: tested production baseline.
- `CHANGELOG.md`: revision history.
- Engineering design record (DOCX) and review register (XLSX): supporting evidence.

The live-file cache verification was open at the time of the design record. A standalone Schema Gorilla deliverable description remains an optional refinement.

## Copyright

Copyright Sydney Business Web. All rights reserved. No open-source license is granted by this repository.
