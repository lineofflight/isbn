# isbn.io

An open ISBN database, built from national, university and bibliographic catalogues worldwide. Every ISBN is checked and hyphenated by the International ISBN Agency's current ranges, joined to reconciled records with per-field provenance, confidence scores, citations and barcodes.

This repository holds the public documentation, MCP configuration (`server.json`) and issue tracker for [isbn.io](https://isbn.io).

- [isbn.io](https://isbn.io)
- [API](https://isbn.io/api) ([OpenAPI](https://isbn.io/openapi.json))
- [MCP server](https://isbn.io/docs/mcp) (`https://isbn.io/mcp`)
- [Sources](https://isbn.io/sources)
- [Stats](https://isbn.io/stats)
- [Guides](https://isbn.io/guides)
- [Pricing](https://isbn.io/pricing)
- [llms.txt](https://isbn.io/llms.txt)

## API

Single-ISBN lookups need no key or sign-up. JSON responses allow any origin (CORS), are cached for a day, and include the International ISBN Agency range check, hyphens, group, inferred registrant publisher, reconciled edition, work, identifiers and per-field provenance.

- `GET https://isbn.io/<isbn13>.json`: full JSON record ([example](https://isbn.io/9781567921236.json)).
- `GET https://isbn.io/<isbn13>.json?claims=1`: includes every public source claim behind the edition ([example](https://isbn.io/9781567921236.json?claims=1)).
- `GET https://isbn.io/lookup?isbn=a,b,c`: batch lookup with an API key (Pro, Bulk or free Research).
- `GET https://isbn.io/search.json?q=<words>`: books by words of a title or an author's name, each an edition with its ISBN, with an API key (free or paid). A search counts as one lookup.
- `GET https://isbn.io/<isbn13>.bib`, `.ris` and `.csl.json`: BibTeX, RIS and CSL-JSON citations.
- `GET https://isbn.io/<isbn13>.svg`: Bookland EAN-13 barcode as SVG.

Any ISBN-10 or hyphenated ISBN redirects (301) to `/<isbn13>`.

```bash
curl -s https://isbn.io/9781567921236.json
```

See the [API documentation](https://isbn.io/api) for rate limits, batch keys and response schemas.

## MCP server

isbn.io runs a Streamable HTTP MCP server at `https://isbn.io/mcp`, with two read-only tools: `search_books` finds a book's ISBN by title or author, and `lookup_isbn` looks one up. Anyone may list them; calling one takes a free isbn.io account (sign in on the connector) or an API key. A search counts as one lookup.

See the [MCP documentation](https://isbn.io/docs/mcp) for connecting Claude, ChatGPT and other clients.

## Data and licences

Records are reconciled across open national, university and bibliographic catalogues worldwide, alongside live lookups for ISBNs not yet in the dumps and ISBN ranges from the International ISBN Agency. Each record keeps its sources' licences and names them per field; what isbn.io adds is under CC0.

See [Sources](https://isbn.io/sources) for every source, its licence and its date, [Stats](https://isbn.io/stats) for coverage figures, and [Pricing](https://isbn.io/pricing) for monthly SQLite and JSONL data files, without the per-source claims (free for students and researchers).

Run by [Line of Flight B.V.](https://lineofflig.ht) in Amsterdam.
