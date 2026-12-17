# Testing the PDF extraction boundary

```mermaid
flowchart TD
  A["PDF buffer"] --> B["Stream decoding"]
  B["Stream decoding"] --> C["Expansion budget"]
  C["Expansion budget"] --> D["Text operators"]
```

[server/index.js](server/index.js) · [server/pdf-extractor.js](server/pdf-extractor.js) · [tests/pdf-extractor.test.mjs](tests/pdf-extractor.test.mjs)

Follow extractPdfText through extractFromStream and inflateStream. Check both the individual stream cap and the cumulative output budget. An image-only document needs a separate OCR path.

## Reproduce the check

Run from the repository root after installing the project dependencies.

```sh
npm ci
npm run build
npm test
```

The TypeScript and Vite build completed and the Node test runner reported 65 passes on Node 24. The PDF tests include malformed input, image-only files and decompression limits. A passing local run does not establish live model quality or remote database isolation.
