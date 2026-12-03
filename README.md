# Banned Books — Open Censorship Core

The open, citeable core of the Banned Books catalogue (https://www.banned-books.org),
released under **CC-BY-4.0** for research and reuse.

This is the *verifiable censorship core*: structured facts about who banned what,
where, when, why, and on whose authority — with the reason taxonomy and source
citations that let you check each one. It is deliberately **not** the same as the
commercial dataset, which additionally contains editorial prose, convenience
formats (SQLite/JSON), and enrichment (ISBNs, covers, descriptions, author bios).

- Books:                       29,377
- Ban events (raw rows):       49,497
- Distinct books with a ban:   29,373
- Distinct countries with a ban: 119
- Source citations:            59,283
- Register titles:             1,023 (official-list entries, separate files, NOT counted as books)

## Files

| File | Grain | Join key |
|------|-------|----------|
| books.csv | one per work | slug (PK) |
| authors.csv | one per author | slug (PK) |
| bans.csv | one per ban EVENT | ban_id (PK), book_slug → books.slug |
| ban_reasons.csv | many per ban | ban_id → bans.ban_id |
| ban_sources.csv | many per ban | ban_id → bans.ban_id |
| countries.csv | one per country | code (PK) |
| register_lists.csv | one per official list | slug (PK) |
| register_entries.csv | one per list entry | entry_id (PK), list_slug → register_lists.slug |

Arrays (`books.author_slugs`) are pipe-separated (`|`). NULLs are empty strings.
See `schema.json` for the machine-readable column types and the full join map.

`authors.is_placeholder` is `true` for aggregate / non-attributable bucket
entries ("Anonymous", "Various Authors"). Filter these out before computing
per-author statistics so a bucket isn't mistaken for a single writer.

`books.is_blanket_works` is `true` for a pseudo-book that stands in for a ban on
ALL works of an author. Exclude these when counting titles.

## Register lists (register_lists.csv / register_entries.csv)

Some official ban lists are too large to document book by book. Their entries
are kept as a *register*: the title and author as printed, the edition, and a
pointer to the original source — no description, ISBN, cover or author record.

**Register entries are not books in this dataset and are not included in the
book, ban or country counts above. Do not add the two figures together.**

- Index of Prohibited Books (1877 edition) (VA, 1877): 1,118 entries, 1,023 of them book titles without a record in books.csv

- `register_entries.kind` is `book`, `blanket` (all works of an author),
  `group` (a whole category), `periodical` or `rescission` (a ban lifted).
- `register_entries.matched_book_id` (`matched_book_slug` in the open
  export) points at the book record when the same work is also documented as
  a book; empty otherwise.
- `printed_author` / `title` are as printed in the list (historical
  spelling, Latin forms, OCR); `author_display` is a normalised name where
  we have one.
- Lists whose source terms are not yet settled are browsable on the site
  (https://www.banned-books.org/registers) but not part of this file.

## How to count (important)

Rank on **distinct books** or **distinct countries**, never on raw ban rows.
`bans.csv` holds one row per *event*: a single US title banned across many school
districts produces many rows, inflating raw counts ~2-3x relative to distinct
titles. The full distinct-books-vs-raw-events explanation is in the data
descriptor that accompanies the Zenodo deposit.

## Coverage caveats

The catalogue is heavily biased toward English-language reporting. Bans in
authoritarian states (China, Russia, Iran, Saudi Arabia, North Korea) are far
more common than the data shows — they are simply less documented. The United
States appears prominently because it has systematic reporting infrastructure
(PEN America, ALA), not because it uniquely censors. The data descriptor's
"Known gaps and limitations" section covers this in full.

## License & citation

Released under CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/). You may
share and adapt the data for any purpose, including commercially, provided you
give attribution. See LICENSE.txt.

Cite the **concept DOI** (resolves to the latest version) — see the data
descriptor and the Zenodo record for the DOI once published. Suggested attribution:
"Banned Books — Open Censorship Core, banned-books.org, CC-BY-4.0."

Editorial prose and enrichment are not in this open release; they are available
in the commercial dataset at https://www.banned-books.org/dataset.
