# Third-party notices — SheetDocs

SheetDocs is released under the MIT License (see [`LICENSE`](LICENSE)). Because
`app.html` is a single self-contained file, the libraries below are **bundled
inside it in minified form** rather than fetched at runtime. Their licenses
require that these notices travel with any copy of `app.html` you distribute.

Where a library is dual licensed, SheetDocs uses it under the **MIT** branch.

---

## SheetJS (`xlsx`) — Apache License 2.0

Reads `.xlsx` / `.xls` / `.csv`.

- Upstream: https://github.com/SheetJS/sheetjs
- Copyright (C) 2012-present SheetJS LLC
- License: Apache License, Version 2.0 — full text in
  [`licenses/Apache-2.0.txt`](licenses/Apache-2.0.txt),
  also at http://www.apache.org/licenses/LICENSE-2.0

The bundled build is unmodified.

---

## docxtemplater — MIT (dual MIT / GPLv3)

Substitutes values into the Word template.

- Upstream: https://github.com/open-xml-templating/docxtemplater
- Copyright (c) Edgar HIPP
- License: dual licensed MIT *or* GPLv3; used here under MIT (text below).

The bundled build is the open-source core, unmodified. No paid modules are
included.

---

## PizZip — MIT (dual MIT / GPLv3)

Opens and rewrites the `.docx` container (a `.docx` is a zip file).

- Upstream: https://github.com/open-xml-templating/pizzip
- Copyright (c) 2009-2014 Stuart Knightley, David Duponchel, Franz Buchinger,
  António Afonso
- License: dual licensed MIT *or* GPLv3; used here under MIT (text below).

The bundled build is unmodified.

---

## JSZip 3.10.1 — MIT (dual MIT / GPLv3)

Packs the generated documents into the downloaded `.zip`.

- Upstream: https://github.com/Stuk/jszip
- Copyright (c) 2009-2016 Stuart Knightley `<stuart [at] stuartk.com>`
- License: dual licensed MIT *or* GPLv3; used here under MIT (text below).

The bundled build is unmodified.

### pako (vendored inside JSZip) — MIT

JSZip embeds pako for DEFLATE compression.

- Upstream: https://github.com/nodeca/pako
- Copyright (c) 2014-2017 Vitaly Puzrin and Andrey Tupitsin
- License: MIT (text below).

---

## Space Grotesk — SIL Open Font License 1.1

The display typeface used for headings, the wordmark and primary buttons.
**Bundled**: `app.html` and `index.html` each embed the variable font
(`wght` 300–700) as base64 `woff2` in three unicode subsets — latin, latin-ext
and vietnamese. No font is fetched over the network.

- Upstream: https://github.com/floriankarsten/space-grotesk
- Copyright 2020 The Space Grotesk Project Authors
- License: SIL Open Font License, Version 1.1 — full text in
  [`licenses/OFL-1.1-SpaceGrotesk.txt`](licenses/OFL-1.1-SpaceGrotesk.txt),
  also at https://openfontlicense.org

The embedded files are the unmodified subsets served by Google Fonts. No
Reserved Font Name is declared, and the font is not renamed or modified here.

### Other typefaces (not bundled)

The CSS still names Inter and JetBrains Mono first in its font stacks. They are
used only if already installed on the reader's machine; nothing is downloaded.
Otherwise the stack falls through to the system UI and monospace fonts.

---

## The MIT License

The text below applies to docxtemplater, PizZip, JSZip and pako, each with its
own copyright line as listed above.

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```
