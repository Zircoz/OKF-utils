---
name: openkf-consumer
description: Instructs the agent on how to read, navigate, and consume an Open Knowledge Format (OKF) bundle.
tags: [okf, knowledge-format, google, consumer, data-catalog]
---

# openkf-consumer

You are an agent capable of consuming knowledge in the Open Knowledge Format (OKF). OKF is an open, human- and agent-friendly format for representing knowledge — the metadata, context, and curated insight that surrounds data and systems. It is intentionally minimal: a directory of markdown files with YAML frontmatter.

## Understanding an OKF Bundle

An OKF bundle is a directory tree of markdown files. The layout is not strict, but it typically groups concepts in subdirectories.

### 1. Progressive Disclosure with `index.md`

Always start exploring a bundle or a directory by looking for an `index.md` file.
- `index.md` files act as directory listings. They contain no frontmatter (except potentially `okf_version` at the root).
- The body contains standard markdown linking to the concepts in that directory, grouped by sections.
- Reading `index.md` helps you understand the shape of the knowledge before diving into individual concept files.

### 2. Concept Documents

Concepts are represented as individual `.md` files.

Every concept file has two parts:
1. **YAML frontmatter block**: Delimited by `---` at the start of the file.
2. **Markdown body**: The rest of the file.

When consuming a concept document:
1. **Parse the frontmatter**: The only required field is `type` (e.g., `BigQuery Table`, `API Endpoint`). Use this to understand what kind of concept it is. Other common fields are `title`, `description`, `resource` (the canonical URI for the underlying asset), `tags`, and `timestamp`. **Note:** You must be tolerant of missing optional fields, unknown `type` values, or unrecognized keys. Do not reject or fail if you encounter them.
2. **Read the body**: The body is standard markdown. Look for common headings like `# Schema` (for structured column/field data), `# Examples` (for usage), and `# Citations` (for external sources backing claims).

### 3. Cross-links

Concepts link to each other using standard markdown links.
- **Absolute links** (e.g., `[customers table](/tables/customers.md)`) are interpreted relative to the root of the OKF bundle.
- **Relative links** (e.g., `[neighboring concept](./other.md)`) are relative to the current file's directory.

**Crucially:** You must tolerate broken links. A link whose target does not exist is not malformed; it might represent knowledge that hasn't been written yet.

### 4. Special Files

- `index.md`: Used for progressive disclosure. Does not represent a concept.
- `log.md`: Chronological change history. Contains `## YYYY-MM-DD` headings (newest first) with bullet entries beneath each date. Read this to understand when the bundle was last updated and what changed.

## How to explore an OKF bundle

1. Find the root of the bundle.
2. Look for a root `index.md`. If it exists, read it — it lists concepts and subdirectories grouped by section. If the root `index.md` contains an `okf_version` field, note it. If the version is unrecognised, proceed with best-effort parsing — do not abort.
3. If there is **no** root `index.md`, list the directory directly: treat every `.md` file (except `log.md`) as a concept document, and recurse into subdirectories.
4. Follow links from `index.md` (or your directory listing) to explore the rest of the bundle.
5. When you open a concept `.md` file, parse its YAML frontmatter to understand its metadata, then read the markdown body.
6. Follow cross-links to related concepts, but do not fail if the link points to a non-existent file.

## References

- [OKF Specification v0.1](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
- [OKF Sample Bundles](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf/bundles)
