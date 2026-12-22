# FTXS Authors Atlas

**Open the atlas: https://atlas-science.github.io/FTXS_atlas/**

A map of the people of **FTXS, the Workshop on Fault Tolerance for HPC at eXtreme Scale**: a workshop on keeping very large supercomputers and their programs working when parts of them fail.

- Every circle is a person who wrote a paper or gave a talk at FTXS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's FTXS papers and co-authors.
Type a name or a word of a title in the search box.

## A workshop with several hosts

FTXS has its own organizers and programme committee, but it always met together with a bigger
conference (its *host*). It began in 2010 with DSN (also 2012 and 2014), met with HPDC in 2013 and 2015-2017, and with SC from 2018 to 2024.

| Host | Conference | Years |
|---|---|---|
| DSN | The IEEE/IFIP International Conference on Dependable Systems and Networks | 2010, 2012, 2014 |
| HPDC | The ACM International Symposium on High-Performance Parallel and Distributed Computing | 2013, 2015-2017 |
| SC | The International Conference for High Performance Computing, Networking, Storage and Analysis | 2018-2024 |

In the [joint atlas of all conferences](https://zebozebo702.github.io/Atlas_Science/) the FTXS galaxy
lies partly inside each host galaxy that is already in the joint atlas, as much as its share of the editions
held there.

## What is inside

The papers of every edition that could be found (see `data/workshops.yaml`). The exact numbers of the current
build are in [`data/stats.json`](data/stats.json).

- **Papers** come from dblp (the dblp XML dump), from the ACM and IEEE records in Crossref for the books
  that dblp does not list, and from the SC programme pages (https://sc22.supercomputing.org/ and later years).
- **Talks**: keynotes, invited talks and panels are shown with a label and counted apart from the papers.
  A one- or two-page text by one author in the proceedings is a keynote (when it opens the book) or an
  invited talk.
- **Not complete yet**: the papers of 2010, 2012 and 2014 (held with DSN: the DSN workshop book does not say which papers were given at FTXS), the keynotes of 2017-2020, 2023, and the sessions and session chairs of most years.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, record of the proceedings |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
