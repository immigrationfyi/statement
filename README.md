# statement.immigration.fyi

A standalone, installable **Witness Statement** builder: write a witness
statement for a UK immigration or asylum matter and save it as a paginated
**PDF**, ready to go into an appeal bundle.

Two modes:

- **Plain** (default) walks through the plain-English structure recommended by
  the [Right to Remain Toolkit](https://righttoremain.org.uk/toolkit/evidence/#witnessstatement):
  who you are, what happened (with the "when / where / who / what / what
  happened next" prompts), why it matters, and the most important thing you
  want the decision-maker to understand.
- **Formal** lays the statement out for the tribunal, following the
  [EIN Best Practice Guide](https://www.ein.org.uk/bpg/chapter/12) and the
  First-tier Tribunal Practice Direction: a court heading, the required
  opening paragraph (name, address, occupation, what the statement is in
  support of, how it was prepared), numbered paragraphs, and the full
  statement-of-truth wording.

It can write either **your own statement** (first person) or a **supporting
witness's statement** about someone else's case. There is an optional
**interpreter's declaration**, a **save / load draft** (JSON) so you can come
back to a long statement, and a **worked example** to show the shape.

**Public + self-contained by design.** Everything runs in your browser. The
statement you type is held in the page and printed straight into the PDF (or a
JSON file you choose to save); it is never uploaded or cached. A witness
statement is sensitive personal data, so this matters. Single self-contained
page (`index.html`) + a PWA shell (`manifest.webmanifest`, `sw.js`, `icons/`);
jsPDF loads from CDN and is cached by the service worker.

It is a drafting aid, not legal advice. If you have a representative, work with
them. If you do not, think carefully before sending evidence to the Home
Office, because sometimes evidence can weaken a case.

## Build / source

`index.html` is the source of truth, with no build step. Bump `CACHE_VERSION`
in `sw.js` when the shell changes.

## Deploy (Codeberg Pages)

- Codeberg org `immigrationfyi`, repo `statement`, branch `pages` (public).
- Domain via `.domains` → `statement.immigration.fyi`.
- DNS (Porkbun, immigration.fyi), same pattern as `dates` / `country` /
  `bundle`:
  - `A` `statement` → `217.197.84.141`
  - `AAAA` `statement` → `2a0a:4580:103f:c0de::2`
  - `TXT` `statement` → `statement.immigrationfyi.codeberg.page`
