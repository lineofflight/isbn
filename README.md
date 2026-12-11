# isbn.io

A free, keyless lookup for any ISBN: hyphenated and checked by the International ISBN Agency's current ranges, joined to open bibliographic records across national and union catalogues, with per-field provenance, citations, barcodes, and links to libraries and [Near Fine](https://nearfine.com) for copies.

This repository holds the public documentation, MCP configuration, and issue tracker for [isbn.io](https://isbn.io).

- [isbn.io](https://isbn.io)
- [About and API](https://isbn.io/about)
- [MCP server](https://isbn.io/about#mcp) (`https://isbn.io/mcp`)
- [llms.txt](https://isbn.io/llms.txt)

## API

No key, no sign-up. JSON allows any origin (CORS) and is cached for a day. Requests are rate-limited by address.

- `GET https://isbn.io/<isbn13>.json`: decoded ISBN, group, inferred registrant, reconciled edition, work, identifiers, and links ([example](https://isbn.io/9780141439518.json)).
- `GET https://isbn.io/<isbn13>.json?claims=1`: includes the public claims behind the edition ([example](https://isbn.io/9780141439518.json?claims=1)).
- `GET https://isbn.io/lookup?isbn=a,b,c`: batch lookup of up to 100 ISBNs in one JSON array.
- `GET https://isbn.io/<isbn13>.bib` and `.ris`: BibTeX and RIS citations.
- `GET https://isbn.io/<isbn13>.svg`: Bookland EAN-13 barcode as SVG.

Any ISBN-10 or hyphenated ISBN redirects (301) to `/<isbn13>`.

```bash
curl -s https://isbn.io/9780141439518.json
```

## MCP server

isbn.io runs a stateless Streamable HTTP MCP server at `https://isbn.io/mcp`. It needs no account or API key and exposes one read-only tool, `lookup_isbn`, taking up to 20 ISBNs at once.

### Claude Code

```bash
claude mcp add --transport http isbnio https://isbn.io/mcp
```

### Claude Desktop and claude.ai

1. Open **Customize** > **Connectors**, then **+ Add** > **Add custom connector**.
2. Name it `isbn.io`, enter `https://isbn.io/mcp`, and choose **Continue**.
3. Leave authentication off and choose **Add**.

### ChatGPT

1. Open **Settings** > **Apps** and add a custom MCP server.
2. Name it `isbn.io`, enter `https://isbn.io/mcp`, with no authentication.

## Sources

Records are reconciled across open catalogues with per-field provenance and a confidence score:

- Open Library (CC0)
- Library of Congress (public domain)
- Deutsche Nationalbibliothek (CC0)
- Biblioteka Narodowa, Poland (CC0)
- Live fallback lookups against national catalogues (DNB, BnF, LoC, LIBRIS, Open Library) for ISBNs not yet in the dumps
- ISBN ranges from the International ISBN Agency

Run by [Line of Flight B.V.](https://lineofflig.ht) in Amsterdam, alongside [Near Fine](https://nearfine.com).
