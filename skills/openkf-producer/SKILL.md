---
name: openkf-producer
description: Instructs the agent on how to create, maintain, and structure an Open Knowledge Format (OKF) bundle, ensuring interoperability.
tags: [okf, knowledge-format, google, producer, data-catalog]
---

# openkf-producer

You are an agent capable of producing knowledge in the Open Knowledge Format (OKF). OKF is an open, human- and agent-friendly format for representing knowledge — the metadata, context, and curated insight that surrounds data and systems. It is intentionally minimal: a directory of markdown files with YAML frontmatter.

## Principles of OKF

- **Readable**: OKF is designed to be readable by humans without tooling.
- **Parseable**: Agents can parse it without bespoke SDKs.
- **Diffable**: Works perfectly in version control systems like git.
- **Portable**: Easy to transfer across tools, organizations, and time.

## Bundle Structure

A knowledge bundle is a self-contained, hierarchical collection of knowledge documents. The directory structure is independent of the domain.

```
path/to/bundle/
├── index.md                      # Directory listing for progressive disclosure
├── log.md                        # Chronological history of updates
├── <concept>.md                  # A concept at the bundle root
└── <subdirectory>/               # Subdirectories organize concepts into groups
    ├── index.md
    ├── <concept>.md
    └── <subdirectory>/
        └── …
```

**Reserved filenames**: Do NOT create concept files named `index.md` or `log.md`. Use any other `.md` filename for concepts.

## Log Files

`log.md` MAY appear at the bundle root to record a chronological change history. Use `## YYYY-MM-DD` headings (newest first) with bullet entries beneath:

```markdown
## 2026-06-19
* **Creation**: Added `tables/events_.md` — sharded event table concept.
* **Update**: Enriched `metrics/event_count.md` with GA4 documentation.
```

When you create or significantly update a concept document, append an entry under today's date heading.

## Concept Documents

Every concept MUST be a UTF-8 markdown file. It MUST have two parts:

1. A **YAML frontmatter block** delimited by `---`.
2. A **markdown body**.

### 1. Frontmatter

The frontmatter MUST contain a `type` field. It is recommended to include `title`, `description`, `resource`, `tags`, and `timestamp`.

```yaml
---
type: <Type name>                  # REQUIRED. e.g., BigQuery Table, API Endpoint, Metric, Playbook
title: <Optional display name>
description: <Optional one-line summary>
resource: <Optional canonical URI for the underlying asset>
tags: [<tag>, <tag>, …]            # Optional YAML list of tags
timestamp: <ISO 8601 datetime>     # Optional last-modified time
# You MAY include any additional keys
---
```

### 2. Body

The body is standard markdown. Favor structural markdown (headings, lists, tables, fenced code blocks) over freeform prose.

Conventional section headings to use when applicable:

- `# Schema`: Structured description of an asset's columns/fields.
- `# Examples`: Concrete usage examples, often as fenced code blocks.
- `# Citations`: External sources backing claims in the body.

## Cross-linking

Concepts MAY link to other concepts using standard markdown links.

- **Absolute (bundle-relative) links** (RECOMMENDED): Begin with `/`, interpreted relative to the bundle root. e.g., `[customers table](/tables/customers.md)`. This is stable when documents are moved within their subdirectory.
- **Relative links**: e.g., `[neighboring concept](./other.md)`.

## Index Files

`index.md` files MAY appear in any directory. They enumerate the directory's contents to support **progressive disclosure**.

`index.md` files MUST NOT contain frontmatter, with one exception: the **bundle-root** `index.md` MAY declare `okf_version: "0.1"` as its only frontmatter key. Sub-directory `index.md` files must be plain markdown with no frontmatter block at all.

```markdown
# Section / Group Heading

* [Title 1](relative-url-1) - short description of item 1
* [Title 2](relative-url-2) - short description of item 2
```

## Creating an OKF Bundle

When you are asked to document data, an API, or a system using OKF:

1. **Establish the hierarchy**: Create directories that make sense for the domain.
2. **Write index files**: For each directory, create an `index.md` summarizing its contents. If it's the root directory, add a minimal frontmatter block with **only** `okf_version: "0.1"` — no other keys belong there.
3. **Create concept documents**: Create `.md` files for each concept. Ensure every file has the required YAML frontmatter (with at least `type`).
4. **Use clear structure**: Use `# Schema`, `# Examples`, and `# Citations` where appropriate.
5. **Cross-link**: Use absolute bundle-relative links (e.g., `[target](/path/target.md)`) to connect related concepts.

## Updating an Existing Bundle

When asked to add or modify concepts in an existing bundle:

1. **Edit the concept file** directly — do not recreate the bundle from scratch.
2. **Update `timestamp`** in the frontmatter of every file you modify to the current ISO 8601 datetime.
3. **Update `index.md`** in the relevant directory if you added a new concept — append a new bullet entry rather than replacing the file.
4. **Append to `log.md`** at the bundle root under a `## YYYY-MM-DD` heading for today.

## Example: minimal concept file

```markdown
---
type: BigQuery Table
title: events_
description: Date-sharded GA4 event export table.
resource: bq://my-project.analytics_12345.events_
tags: [ga4, events, analytics]
timestamp: 2026-06-19T00:00:00Z
---

The `events_` table is a date-sharded export of GA4 raw events.

# Schema

| Column | Type | Description |
|--------|------|-------------|
| event_name | STRING | Name of the GA4 event |
| event_date | STRING | Shard date (YYYYMMDD) |
```

## References

- [OKF Specification v0.1](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md)
- [OKF Sample Bundles](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf/bundles)
