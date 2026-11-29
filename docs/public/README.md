# Public handbook authoring contract

The Fountain repository owns this public user handbook; the Soda OS website publishes a pinned snapshot under `/docs/fountain`.

## Publication boundary

Only numbered Markdown pages inside this directory are handbook content. This README describes the export contract and is not a published page. Release engineering, qualification records, testing notes and the rest of `docs/` stay outside the public export.

The handbook describes the shipped product. Keep implementation gaps, qualification status and internal task identifiers out of it; record them in the repository's engineering documents instead.

Use `NN-Section/NN-slug.md` paths. Section and page numbers set the reading order. Every page slug is unique across sections; exactly one `NN-index.md` is the handbook landing page, published at `/docs/fountain`; other pages use `/docs/fountain/slug`.

## Page structure

Follow the shared contract in the Soda OS website repository, `docs/handbook-page-templates.md`. In short: start each page with one H1 title and one plain description paragraph of 140 to 220 characters. Use H2 and H3 for content, fenced code blocks with language labels, ordinary Markdown links, tables and lists. No front matter, raw HTML, custom components or hidden metadata. Link to other pages with relative `.md` links; external links use HTTPS. Use Mermaid fences with `accTitle` and `accDescr` for diagrams, `doc-visual` for screenshots and `doc-pending` only for genuinely missing facts.

## Accuracy

Every command, configuration key, manifest field, capability, route, limit and path must match the code at the commit being published. When the code changes, update the affected page in the same change. Where prose elsewhere in the repository disagrees with the code, the code is authoritative.

## Wording

Call the product "Fountain" and its upstream "Forgejo". Mention Soda OS only on the index page, as a downstream product. Do not document downstream-specific endpoints, configuration or commands. Use the interface's own labels for pages and controls.

## Planned visuals

| Page | Visual |
| --- | --- |
| `03-Manage-extensions/02-install-and-manage-packages.md` | Screenshot of the Extensions administration page, described in its `doc-visual` block. |

The handbook currently has no `doc-pending` notices. When adding one, record its ID, owning page and task here.
