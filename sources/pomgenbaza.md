# PomGenBaza

[PomGenBaza](https://www.ptg.gda.pl/language/pl/pomgenbaza/przeszukiwanie-rejestrow-metrykalnych/)
of the Pomeranian Genealogical Society (PTG): indexes of Catholic and Protestant parish books and of
civil registry offices (Standesamt, from 1874) of Pomerania, Kashubia and the former West Prussia,
plus cemetery indexes. **Many books in it are not in Geneteka** — for this region always search
both. See also [regions/pomerania.md](regions/pomerania.md).

## The search form

Field ids: `textInput_firstName`, `textInput_lastName`, `textInput_spouseFirstName`,
`textInput_spouseLastName`, `textInput_fatherFirstName`, `textInput_motherFirstName`,
`textInput_motherMaidenName`, `textInput_yearFrom`, `textInput_yearTo`, and `selectParish`
(0 = all parishes). The default mode is "Dopasuj początek" — **prefix matching**. The modes
"fragment", "Soundex DM" and "±5 years" are for members only (🔒).

Results load by AJAX into three tabs: `divAjaxFindInner_births` / `_marriages` / `_deaths`. The
button `btn_findTab_*` shows the total, e.g. "Urodzenia (173)", but **the table shows only the first
50 rows** — narrow the years, the parish, or add the mother's maiden name. Do not rely on URLs with
parameters: fill the form and click "Szukaj". Helper: [pomgenbaza.js](pomgenbaza.js) (`pgSearch`,
verified 2026-11), which also takes `extra.parish` (sets `selectParish`).

**Parish IDs**: the `value` of `selectParish` options; the same number is the `parishId` of the parish
page. `pgParishes()` in the helper lists all of them — keep the ones you use in the workspace.

**Coverage per parish**: the parish page `https://www.ptg.gda.pl/language/pl/ptg-resource-parish/?parishId=N`
lists the address, deanery, the books with years (births/marriages/deaths separately) and where they
are kept. Coverage often has gaps (births only from a later year, a missing year): no hit in a
year outside the coverage means nothing.

**Which tab a filter applies to** (checked 2026-11): `fatherFirstName`, `motherFirstName` and
`motherMaidenName` filter only the births tab; `spouseFirstName` and `spouseLastName` only the marriages
tab. The other tabs then show the unfiltered results for the surname — read only the tab the filter
applies to (`pgQ` in the helper takes `types` for that, and a regex to keep only matching rows).

## Techniques that work

- **All children of a couple in one query**: prefix of the father's surname + prefix of the mother's
  maiden name (`motherMaidenName`), no given name, over a range of years
  (`pgSearch('', 'Kowal', 1880, 1912, {motherMaidenName: 'Nowa'})`). The mother's maiden name alone
  returns far too much.
- **Children of a daughter**: her husband's surname + her maiden name as `motherMaidenName`.
- **Backwards to the parents' marriage**: surname + `spouseLastName` (both prefixes) finds the
  marriage of the parents once the children have given you the mother's maiden name.
- **A husband from the wife's given name**: when the family remembers only "Teofila Kowalska, mother of
  Jan", the surname + `spouseFirstName` ("Kowal" + "Teof"; Latin books also "Theoph") lists the marriages
  of Kowalski men to a Teofila. A rare given name often leaves a single marriage — a strong candidate for the
  parents, to be checked against the parish and the years.
- **Siblings by the father's given name**: surname + `fatherFirstName` collects the children of one man
  across parishes when the mother's maiden name is still unknown; the result then gives the maiden name.
- **A couple under a surname no prefix catches**: leave both name fields empty and give only the parents'
  given names, one parish and the years of the children
  (`pgSearch('', '', 1750, 1775, {parish: '<id>', fatherFirstName: 'Jan', motherFirstName: 'Mar'})`). The surname column
  then shows how the indexer read the name each time — the Latin entries of one German Protestant family in a Catholic
  book came out in four different forms. Birth years known from elsewhere (ages at later weddings, an online tree)
  pick out the right rows; other couples with the same given names stay in the list, so check the years.
- **Short prefixes catch variants** ("Kowal" → Kowalski/Kowalsky/Kowalska); clerks of civil offices
  often misspelled Polish names.
- **Polish letters in German spelling**: civil registrars wrote ę and ą as en/em and on/om (Wąsowicz → Wonsowicz,
  Zięba → Ziemba), cz as z and -yk as -ik (Kowalczyk → Kowalzik, Kowalczik), and the index keeps the record's spelling.
  A prefix with the Polish letter ("Wąs") then misses the civil record that "Wons" finds. When a parish entry has no
  civil counterpart in the index, repeat the search in the German spelling, or with the spouse's surname alone
  (`spouseLastName`) and no surname for the person sought.
- **Language of names**: Catholic books are in Latin (Sophia, Joannes, Maximilianus), the Standesamt
  in German (Sophie, Johann, Max). A search for "Zof" misses "Sophia" — search without a given name
  or in both forms.
- **One event after 1874 usually has two entries**, in the parish and in the Standesamt, with different
  record numbers. The Standesamt entry leads to a scan (see the "Księga" column).
- **A record missing under the known spelling**: query the **given name alone** (no surname) in the civil
  office and the parish of the event, over two or three years. The short list of every "Jan" who died there
  shows the person under a spelling no prefix would have guessed: clerks of the 1920s–1930s often wrote
  German-looking surnames the Polish way, and the reverse happened in German records (Kowalski / Kowalsky).
  Then search the new spelling everywhere — it also finds relatives indexed under it.
- **Survey a rare surname office by office**: run the same prefix with `extra.parish` set to each civil
  office and parish of the district in turn. A whole-database query shows only 50 rows per tab, so a record
  from the right office can stay hidden under hits from elsewhere. Keep the office ids of the district in
  the workspace.
- **The parish of the birthplace, not of the wedding**: a baptism missing from the index is often a coverage
  gap. Find the parish of the village independently — the [Meyers Gazetteer](german-sources.md) gives the
  Catholic and the Protestant parish — and check that parish's coverage: births may be indexed only from a
  later year than marriages and deaths. A wedding was usually held in the bride's parish.
- **A whole year of one office**: leave both name fields empty, choose the office and one year. Rows beyond 50 are on the
  next pages (buttons "2", "Następna" under the table). When the number of rows equals the number of the last record, the
  year is indexed completely — a list of every adult woman without a maiden name, say, then finds a person under any
  spelling. Use it where the books themselves have no name index.
- **A woman known only by her given name and her date of birth** (from a gravestone: "Maria Kowalska, 14.03.1922",
  maiden name unknown): query the given name alone (prefix, no surname) for that one year in the parish where the family
  lived, then the neighbouring parishes. The result lists every girl of that name baptised there, with father, mother
  and mother's maiden name — the candidates for her maiden name. **The index has no dates of birth or baptism**, so
  place the baptism by its record number: run the same year once more with both name fields empty — the total (e.g.
  "Urodzenia (180)") gives about 15 baptisms a month, so a birth in mid-March falls around records 35–45 (baptism
  usually within one to three weeks of birth). This gives a short list, not an answer; the maiden name from the family,
  the marriage record or the gravestone then picks one row. In the 1920s the Catholic books of the former Prussian
  partition are in Polish: "Mar" finds "Maria", while the German or Latin form of a name may return nothing (a query
  "Hedw" for the 1920s can find none where "Jadw" lists several girls). (Checked 2026-11.)
- **Coverage of many parishes at once**: `fetch` each parish page in the console and read its `table tr`
  rows — the last three cells of a row are the years indexed for births, marriages and deaths.
- **The coverage table is not complete.** It lists only books with a signature. Entries indexed from another copy, with no
  signature and no photo number, can still be found by a search but are missing from the table. When the table shows no
  births for the years you need, run the search anyway before you call it a coverage gap.
- **An illegitimate child may have no surname in the index**: only the given name and the mother's name. A search by surname
  then misses him. Query the given name alone with the parish and the year, or the mother's surname as `motherMaidenName`.
  The mother's surname can be misread as well; in old German hand *St* is easily read as *Śl* or *Sl*. The same baptism in
  another index (e.g. FamilySearch) may carry a father and a different surname. Compare the record numbers: the two indexes
  may attach the father to neighbouring entries (see [familysearch.md](familysearch.md)).
- **…or the indexer left out the surname of a married couple's first child.** A baptism with only the given name and the
  mother's maiden name can belong to a couple married a few weeks earlier. Query the mother's maiden name as `spouseLastName`
  in the same parish for the years just before the baptism. Example: the marriage Jan Kowalski × Anna Nowak is entry 5 of a year,
  and the baptism "Józef", with no surname and the mother Anna Nowak, is entry 31 of the same year. If the later children of the
  marriage carry the husband's surname with the same mother, the child is probably theirs. Without the scan this stays at
  `probable`: the child could also have been born before the marriage, to another father. A later death record that says
  "parents unknown" does not rule it out either; a son or daughter who reports a death decades later often does not know
  them.

- **A person under several spellings in one family**: the index keeps each spelling of the record, so the baptisms of
  one man's nine children read Kowalski, Kowalsky, Kowolski, Kowolsky. A search by the child's surname then finds only
  some of them. When a baptism is missing, leave the surname empty and give the **father's given name**, the **mother's
  maiden name** (prefix) and the parish: the row of the person sought appears under whatever form the clerk used.
  The marriage of the parents is found the same way (`spouseLastName` = the wife's maiden name, surname empty).
- **The "age" column of a civil death entry may hold a full date of birth** (`12.03.1850.`) instead of years. That date
  finds the baptism in the parish of the birthplace at once (the late-December act numbers fit a late-December birth) and
  tells you whether two candidates of the same year can be told apart.
- **Civil and parish indexes of one death do not always agree.** A death present in the parish index (age only) can be
  missing from the civil index of the office. Read the civil register itself (see
  [metryki-genbaza.md](metryki-genbaza.md): alphabetical register at the end of the book) before you conclude that the
  person died elsewhere.
- **Is the year fully indexed?** Before concluding that a baptism is absent, list one parish-year with both name fields
  empty. Forty to fifty baptisms in a year of a village parish mean the year is complete, so a missing entry is real; a
  handful means the year is indexed only in part.
- **The first letter of a maiden name is often misread** ("Rowalska" or "Bowalska" for Kowalska): match a candidate on
  the father's name and the place, not on the mother's maiden name.
- **Sisters who married in the town of origin** and then baptised their children in the new parish show when and where a
  family moved; their marriages are often the quickest way to the parents' old parish.
- **A prefix never crosses a Polish letter**: "Przyklad" does not match "Przykładowska", and "Ges" or "Gas" miss "Gęsiak". Query
  every form ("Przyklad" and "Przykład"; "Ges", "Gas", "Gęs").
- **A widow's remarriage**: search marriages with `spouseLastName` set to her maiden name and the surname empty. "Jan Nowak ×
  Anna Kowalska, widow" may stand only under her first husband's name, "Anna Przykładowa"; a child of the first marriage
  indexed with the mother "Kowalska" confirms that she is the same woman.

## The "Księga" (book) column

- `10/XXXX/0/YY` — the State Archive in Gdańsk (fonds / series / unit): civil registry books, often with
  scans on [Szukaj w Archiwach](szukajwarchiwach.md), and also duplicates of parish registers (e.g. a Protestant parish's
  books of the first half of the 19th century). On Metryki GenBaza the fonds appears as "<parish> ew_XXXX" or
  "<parish> kat_XXXX", with one folder per unit.
- `ADP/W…` — the Diocesan Archive in Pelplin; no scans online.
- A plain number (e.g. `831`) — a book kept in the parish; its PomGenBaza page gives no archive signature.
- "Nr zdjęcia" is PTG's photo number; on Szukaj w Archiwach it is **not** the scan number. Many of these
  photos — also of years and offices with no scans on Szukaj w Archiwach — can be viewed on Metryki GenBaza
  with a free account (see [metryki-genbaza.md](metryki-genbaza.md)).

## Cemetery indexes

`/pomgenbaza/indeksy-cmentarzy-i-pomnikow/` — about 190 cemeteries (2026-11); many rural cemeteries
are not included.
- Form fields: `selectCemetery` (0 = all cemeteries, otherwise the cemetery id from the list), `textInput_firstName`,
  `textInput_lastName`; the results (`divAjaxFindInner_cemeteries`) carry the dates of birth and death. The table has a
  "maiden name" column — for a woman known only from her husband's surname it gives the family name without a record
  (e.g. "Nowak née Kowalska"); the data are sometimes shifted by a column. Most indexed cemeteries end around 2010.
- The coverage table of a parish does not list every year: a parish whose table shows births 1848–1875 and two single
  years may still have births of 1908–1921 in the index. Run a search with `selectParish` before treating years as
  not indexed.
