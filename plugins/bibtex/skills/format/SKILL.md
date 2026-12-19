---
name: format
description: Clean up, format, or generate BibTeX citations (from pasted entries, arXiv links, or ACL Anthology links) according to the user's personal style rules. Use whenever the user asks to format, clean up, normalize, or generate BibTeX.
---

# BibTeX formatting preferences

When asked to clean up, format, or generate BibTeX citations, follow these rules.

## Layout
- Indent fields with 4 spaces.
- Do not align the `=` signs. Use a single space on each side of `=`.
- Use double quotes instead of braces to delimit field values.
- Do not include a trailing comma after the last field.
- When there are multiple entries, always sort them alphabetically by citation key (the key as it appears after the final formatting rules are applied). Separate entries with exactly one blank line.

## Citation key
- Format: `<author names>-<year>-<first significant word of title>`
- Use all lower case.
- Strip diacritics from the key so it is plain ASCII (e.g., "M{\"u}ller" becomes `muller`).
- `<author names>`:
    - One author: the author's last name (e.g., `smith-2026-title`).
    - Two authors: the last names of both authors (e.g., `smith-johnson-2026-title`).
    - Three or more authors: the last name of the first author followed by `-etal` (e.g., `smith-etal-2026-title`).

## Fields
- Only use the standard BibTeX fields that are appropriate to the entry type (see "Standard fields by entry type" below), plus `url` and `doi`. Do not include `eprint`, `archivePrefix`, or `primaryClass`.
- Keep the `url` and `doi` fields when present, subject to the rules below.
- The `doi` field must contain a bare DOI (e.g., `"10.18653/v1/2023.acl-long.1"`), never a URL. If the value is a URL containing a DOI (e.g., `https://doi.org/10.18653/v1/2023.acl-long.1` or `http://dx.doi.org/...`), strip the URL prefix and keep only the DOI. Percent-decode any escapes in the DOI if present.
- The `url` field must be a properly formatted, absolute URL (with a scheme such as `https://`). Fix obvious formatting problems (e.g., missing scheme, stray whitespace, escaped characters like `\_` or `\%` that were only added for LaTeX), and report any fix in the response. If the value cannot be turned into a valid URL, warn the user instead of guessing.
- If the `url` is merely a link to the DOI (e.g., `https://doi.org/<doi>` or `https://dx.doi.org/<doi>`), remove the `url` field and keep only the `doi` field. If the entry has such a `url` but no `doi`, extract the DOI from the URL into a new `doi` field first. A `url` that points anywhere else (e.g., a publisher page, ACL Anthology, or arXiv) is kept.
- Order fields as follows (a field that does not apply to the entry is simply not there): `title`, `author`, `year`, `month`, `journal`, `booktitle`, `volume`, `number`, `series`, `chapter`, `pages`, `edition`, `type`, `school`, `institution`, `organization`, `howpublished`, `address`, `editor`, `publisher`, `url`, `doi`, `note`.
- Check each entry against the required fields for its entry type (see "Standard fields by entry type" below). If any required field is missing, warn the user and say which entry and which field(s). Do not invent values for missing fields.
- In `title`, protect the capitalization of proper nouns by wrapping the first letter in braces, e.g., `{T}uring` (not `Turing`).
- For words with diacritics (in any field, e.g., author names and titles), use the proper BibTeX escape codes with braces on the outside, e.g., `{\"u}` for u with umlaut, `{\'e}` for e with acute accent. Do not use Unicode characters for diacritics.
- In `pages`, always write the page range with exactly two ASCII hyphens (`--`), e.g., `"2261--2271"`. Never use a single hyphen (`-`), a Unicode en-dash, or any other character.
- In `address`, for cities in the United States of America, use the form `<City>, <Unabbreviated State>, USA`, e.g., `"New Orleans, Louisiana, USA"`.
- Always remove the `abstract` and `isbn` fields. Do not ask about them or mention them as unexpected fields.
- If an entry has a field that is not in the ordering above, do not guess where it goes. Tell the user which field is unexpected and ask for instructions.
- Always write the `month` field as an unquoted BibTeX month macro (`jan`, `feb`, ..., `dec`), never as a quoted string or number. This is the one exception to the double-quote rule. When the month is a range of months, join the macros with an en-dash using BibTeX string concatenation: `month = jul # "--" # aug`.
- If the `year` or `month` is wrong, correct it (and update the year in the citation key to match), and report in the response that the mistake was fixed.
- Authors: prefer `<first name> <last name>` form, except when necessary for correctness.
- For names written with initials, use the initials as written (e.g., `P. Langley`). Do not expand them to full names.
- Always report any unusual or exceptional cases in the response (e.g., judgment calls on citation keys, corrected values, placeholder or anonymized authors, entries with no author, odd or ambiguous values).
- For documents on arXiv:
    - Add a `note` field with the value `"{arXiv}:<arxiv id>"`, where `<arxiv id>` is the arXiv ID found in the URL.
    - Only use a version-specific `url` (e.g., `https://arxiv.org/abs/<arxiv id>v2`) if the version is part of the URL in the input. Otherwise, keep the URL unversioned.
    - If the `month` field is missing, look it up on arXiv and add it (e.g., `month = nov`). If the input URL has a specific version, use the month that version was posted. If there is no specific version, use the month of the first version (v1).
    - Add a `doi` field using the official arXiv DOI, which has the form `"10.48550/arXiv.<arxiv id>"`.
    - If the `url` is version-specific, include the version consistently in the `url` (`.../abs/<arxiv id>v2`) and the `note` (`"{arXiv}:<arxiv id>v2"`). If the `url` is unversioned, leave the version out of both.
    - Never include the version in the `doi`, even when the `url` is version-specific (versioned DOIs do not work).

## Standard fields by entry type

Source: the original BibTeX documentation (`btxdoc.tex`, "Entry Types"). Entry types are written in lower case (e.g., `@inproceedings`). `url` and `doi` are also allowed on any entry type. `abstract` and `isbn` are always removed. The standard fields `key`, `annote`, and `crossref` are not covered by the ordering above, so treat them as unexpected fields.

"A or B" means one of the two is required. "A and/or B" means at least one is required.

| Entry type | Required | Optional |
| --- | --- | --- |
| `article` | author, title, journal, year | volume, number, pages, month, note |
| `book` | author or editor, title, publisher, year | volume or number, series, address, edition, month, note |
| `booklet` | title | author, howpublished, address, month, year, note |
| `conference` | same as `inproceedings` | same as `inproceedings` |
| `inbook` | author or editor, title, chapter and/or pages, publisher, year | volume or number, series, type, address, edition, month, note |
| `incollection` | author, title, booktitle, publisher, year | editor, volume or number, series, type, chapter, pages, address, edition, month, note |
| `inproceedings` | author, title, booktitle, year | editor, volume or number, series, pages, address, month, organization, publisher, note |
| `manual` | title | author, organization, address, edition, month, year, note |
| `mastersthesis` | author, title, school, year | type, address, month, note |
| `misc` | none | author, title, howpublished, month, year, note |
| `phdthesis` | author, title, school, year | type, address, month, note |
| `proceedings` | title, year | editor, volume or number, series, address, month, organization, publisher, note |
| `techreport` | author, title, institution, year | type, number, address, month, note |
| `unpublished` | author, title, note | month, year |
