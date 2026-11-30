# Changelog

## 0.1.3 - 2026-11-30

Bug fixes.

- A word written as one in one name and split in the other is now matched
  when one half is a vocabulary word or a single letter: `Walmart` /
  `Wal-Mart`, `Kmart` / `K-Mart`, `Petsmart` / `Pet Smart` scored 0.00 and now
  score 1.0. The README's known misses `EgyptAir` / `Egypt Air`, `Tunisair` /
  `Tunis Air`, `Mashreqbank` / `Mashreq Bank` and `flynas` / `Fly Nas` are
  fixed too. Development-set results are unchanged; see the README for the
  blind set.
- The CLI no longer reads the first column of a multi-column CSV silently
  when `--column` is missing; it exits with code 2 and names the columns, as
  ismatch and samename do. A one-column CSV skips a header row such as `name`.
- Package metadata lists the supported Python versions; CI tests Python 3.10
  to 3.14.

## 0.1.2 - 2026-11-30

Published on PyPI: `pip install tradename`. No code changes; this release adds the
workflow that builds the package and uploads it from GitHub releases.

## 0.1.1

- Fixed: Cyrillic names that differ by one letter scored 0.0
  (`Лукойл` / `Лукоил`, `Газпром` / `Гаспром`, `Фёдоров ООО` / `Федоров ООО`,
  `Мюллер ООО` / `Müller GmbH`). Every non-ASCII letter was counted as a
  letter with a diacritic, so the Müller / Möller rule capped the word at
  0.7. Now only a letter that is a different base letter plus a combining
  mark (é, ü, ö, ё, й) or a Latin letter with a stroke (ø, ł, đ) counts;
  these pairs now score like their romanised forms. Müller / Möller still
  do not match.
- Benchmark results are unchanged.

## 0.1.0

First release.

- `compare`, `score`, `is_match`: comparison of company names across legal
  forms, abbreviations, word order and scripts (Latin, Arabic, Cyrillic),
  with an explainable result (`Match.explain()`, `Match.to_dict()`).
- `parse`: the legal form, descriptors, qualifiers, distinctive core, branch
  and aliases of a name.
- `CompanyIndex` and `dedupe` for searching and de-duplicating lists.
- `normalize` and `keys`: language-neutral canonical and blocking keys.
- `tradename` command line tool: `compare`, `parse`, `key`, `search`,
  `dedupe`.
- 447 spellings of about 80 legal forms from some 60 jurisdictions, 264
  business concepts in English and Arabic, 26 known acronyms.
- Phonetic core and lexicon of Arabic personal names vendored from
  [ismatch](https://github.com/RealAoss/ismatch).
- Benchmark (`bench/run.py`) with a development set and three baselines, and
  a speed benchmark (`bench/speed.py`).
- Blind set (`bench/blind.py`) written without access to the matcher and run
  once: precision 0.981, recall 0.774. The misses are listed in the README.
