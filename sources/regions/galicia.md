# Galicia (Austrian partition)

The Austrian share of the partitions, 1772–1918: today southern Poland (Kraków, Tarnów, Rzeszów, Przemyśl) and western
Ukraine (Lviv, Ternopil, Ivano-Frankivsk). This guide is mostly about **Eastern Galicia**, the part that lies in Ukraine.
Its parish books were divided after 1945 between Warsaw, Kraków, Przemyśl and the Ukrainian archives, but many are online
without a login, and a line can often be followed on scans from the 1880s back to the 1780s.

For the western part start with [Geneteka](../geneteka.md) (`06mp` Małopolska, `09pk` Podkarpacie) and the diocesan
archives. See also docs/research-guide.md, "What survived where".

## Administration over time

| Period | Unit | What it means for records |
|---|---|---|
| until 1772 | Poland | Latin parish books in running text, kept that way until about 1784: the child, the father's name and surname, the mother's given name, the godparents |
| 1772–1918 | Austria: Kingdom of Galicia and Lodomeria (Kraków only from 1846) | from 1784 Latin tables with house numbers, usually a section or a book of its own for each village; the parish priests act as registrars and send yearly copies to the consistory |
| 1918–1939 | Poland: the voivodeships of Lwów, Stanisławów, Tarnopol and Kraków | the clergy still keep the registers |
| from 1945 | the east belongs to Soviet Ukraine, the west to Poland | Polish families are moved west in 1944–1946; part of their parish books goes to Poland, part stays |

## Where the books are (checked 2026-12)

| Where | What | Access |
|---|---|---|
| **AGAD**, Warsaw | about 8,500 books of all denominations from today's Ukraine, a few from Belarus | inventories and scans online, no login |
| **Central State Historical Archive in Lviv** (ЦДІАЛ) | the yearly copies sent to the consistories, Latin and Greek Catholic; about 1816 to the 1860s in the parishes seen so far | scans online, no login |
| **Civil registry office of Warsaw** (USC m.st. Warszawy), "księgi zabużańskie" | books too young for AGAD: births until 100 years, marriages and deaths until 80 years after the book was closed | list of books online; copies of records for the family |
| **Archiwum Abpa Eugeniusza Baziaka**, Kraków | about 3,000 Latin books of the Lviv archdiocese, 16th–20th century, and name indexes of some parishes | inventory as a PDF; questions by e-mail; microfilms in the reading room |
| **State Archive in Przemyśl** | books from places that are in Poland today, and copies from parishes of the Lviv archdiocese (fonds 56/2436, 138 units) | [Szukaj w Archiwach](../szukajwarchiwach.md), scans without a login |
| **Archdiocesan archive in Przemyśl** | the Latin diocese of Przemyśl | by e-mail |
| **State Archive of Ternopil Oblast** (ДАТО) | the village books kept in the parishes until 1939: Latin and Greek Catholic, often from 1784, exactly the years missing in AGAD and Lviv | inventories online; a few books scanned; the rest by request or on FamilySearch films |
| **State archives in Ivano-Frankivsk, Lutsk, Rivne** | possibly the years missing everywhere else | not used yet |
| **CAAK**, Kraków | scans from church archives: old registers of some Kraków parishes, about 40 parishes of the Bielsko-Żywiec diocese | online, no login |

AGAD's [leaflet](https://agad.gov.pl/wp-content/uploads/2020/12/ulotka_metrykalne.pdf) gives the addresses and adds that
the 20th-century books of the Lviv civil registry are reached only through the Polish consulate. For Volhynia it names
[wolyn-metryki.pl](https://wolyn-metryki.pl).

**The years of one village are often spread over several archives**: marriages from 1784 in AGAD, everything from the 1820s to
the 1850s in the Lviv copies, later births in AGAD again, births after about 1910 in the Warsaw registry office. Before you search,
write down for each village which archive has which years, and keep the gaps in that table.

## Order of work

1. **Village, parish, rite.** The Słownik geograficzny ([gazetteers.md](../gazetteers.md)) names the Latin and the Greek
   Catholic parish of a village; they are often in different places.
2. **Geneteka, region `21uk`**: which years are indexed (births, marriages and deaths have separate parish IDs), then the
   family. The remarks say where the book is, and some rows link to the scan. The scan number can be one too high: look at
   the neighbouring scan too.
3. **AGAD's place index**: every unit that contains the village.
4. **The Lviv inventories**: copies for the years that are missing.
5. **Births after about 1910**: the list of the Warsaw registry office.

## AGAD

- **Start page**: `http://www.agad.gov.pl/inwentarze/testy.html` (plain http) lists the fonds with their inventories. The
  registers are 298 (Greek Catholic), 299 (Protestant), 300 (Jewish), 301 (Roman Catholic, Lviv archdiocese), 437 (Roman
  Catholic, Przemyśl diocese) and 456 (Armenians, Baptists and others); for the former Russian lands 302 (Orthodox), 436
  (Roman Catholic, Volhynia) and 439 (Protestant).
- An inventory is one large page (3 MB for fonds 301). Fetch it once and search the saved copy.
- **The place index of all fonds**, `http://www.agad.gov.pl/inwentarze/indexmet.xml`, gives each village with the fonds in
  brackets and the unit numbers: "Przykładowo, wś [301] 21, 34, 870-872". The numbers include books filed under other
  parishes, such as the copies of a whole deanery. It can miss units added later, so search the inventory for the village too.
- **Read the description of the unit**, not only its title: it names the villages, the missing years, copies, and what is
  bound in at the end (a list of parishioners, see below).
- **Scans**: the unit links to its gallery ("galeria ze skanami"). In older galleries the image is
  `http://agadd2.home.net.pl/metrykalia/301/sygn.%20<unit>/images/PL_1_301_<unit>_<scan, 4 digits>.jpg`, in newer ones
  (`…/album/index.html`) `…/sygn.%20<unit>/album/slides/1_301_0_0_<unit>_<scan>.jpg`. The hosts `agadd` and `agadd2` serve the
  same files; when one is slow, use the other.
- **Parish files** (303 Roman Catholic, 461 Greek Catholic, 433 and 434 for other dioceses): banns, pre-marriage protocols,
  death notices, letters. The inventory names the people in many of these documents, so a text search for a surname works
  although nothing is indexed.

## The archive in Lviv (ARCHIUM)

- **Viewer**: `https://archium.tsdial.archives.gov.ua/file-viewer/<file id>`; the description is at `/files/<file id>/`. The
  images are plain JPEGs (`/static/files/<nnn>/<id>.jpg`), listed in the source of the viewer page in page order.
- **Inventories of the copies**: Latin parishes, fonds 618, inventory 2 = `/inventories/1446`; Greek Catholic parishes, fonds
  201, inventory 4а = `/inventories/666`. `/api/v1/fonds?Limit=1000&Page=1&SortField=FondNumber&SortOrder=asc`
  lists all 765 fonds, among them the Latin consistories of Przemyśl and Tarnów and the Armenian one of Lviv.
- **The site's search shows only some of the hits.** For a complete answer read the whole inventory and filter it:

  ```python
  import html, json, re, time, urllib.request

  def units(inventory, word):
      page = 1
      while True:
          url = f"https://archium.tsdial.archives.gov.ua/api/v1/inventories/{inventory}?Limit=500&Page={page}"
          with urllib.request.urlopen(url, timeout=60) as reply:
              view = json.load(reply)["View"]
          rows = re.findall(r'<a href="/files/(\d+)/">\s*([^<]+?)\s*</a>', view)
          if not rows:
              return
          for file_id, title in rows:
              if word in html.unescape(title):
                  yield file_id, html.unescape(title)
          page += 1
          time.sleep(1)

  for file_id, title in units(1446, "Зразков"):   # the stem of the Ukrainian name
      print(file_id, title)
  ```

  Titles are in Ukrainian and list only some villages, then "та ін." (and others): search for the parish seat as well.
- **One unit binds several years and all the villages of the parish.** The first time you page through it, write down which
  image starts which year, village and type of record; everyone who comes back later needs that map.
- The image numbers that some Geneteka rows give for FamilySearch films are not the image numbers of this viewer.

## The archive in Ternopil (ДАТО)

Державний архів Тернопільської області holds the parish books that stayed in the eastern part of the old Tarnopol voivodeship:
village books of the Latin and the Greek Catholic parishes, many of them from 1784, i.e. the originals whose yearly copies are
in Lviv and whose other years are in AGAD. When a village has a gap in both, look here.

- **Inventories on Wikimedia Commons.** The archive uploads inventories and some books as PDFs to Commons, category
  "Funds of State Archive of Ternopil Oblast". Fonds 485 (Roman Catholic deanery offices, 1784–1943) and 487 (Greek Catholic
  offices) are the parish registers of Galicia; 484, 486 and 426 are Orthodox and Latin books of the former Volhynian
  district of Kremenets. The inventory of a fonds is "ДАТО фонд 485 опис 1.pdf" and so on; each unit is described as
  "Метрична книга про народження/шлюб/смерть … с. <village> за <years> рр. <old county> – <today's raion>".
- **Search the inventory as text.** `pdftotext -layout` gives a usable text; search for the Ukrainian stem of the village
  (Przykładowo → Прикладов) and of the parish seat, because a unit often binds the books of several villages. One unit can be
  a single village's births and deaths over a hundred years — the whole gap at once.
- **Which books are scanned.** Commons lists files by name: `action=query&list=allimages&aiprefix=ДАТО_485&ailimit=500` on
  `https://commons.wikimedia.org/w/api.php` gives every file of fonds 485. In 2026 only a few dozen books of fonds 485 and 487
  were online; the file name starts with the signature ("ДАТО 485-1-22 …"). Keep the requests few and slow: the API answers
  429 to bursts.
- **FamilySearch filmed much of the archive.** A list of the villages filmed in the oblast (torugg.org, "Villages Filmed by
  the LDS in The Ternopil Oblast") names the deanery registers it used. The catalogue needs a signed-in account; look there
  first, before you write to the archive.
- **Writing to the archive.** The address in older directories (te.archives.gov.ua) no longer resolves (2026). The postal
  address is in the EHRI directory. Ask in Ukrainian, name fonds, inventory and unit, the persons and years, and ask for the
  cost and for digital copies.

## Civil registry office of Warsaw: the younger books

- The [list of books](https://um.warszawa.pl/waw/usc/-/nasze-ksiegi) gives the parish, the years and a number such as
  "ZB-123/2". The [rules](https://warszawa19115.pl/-/ksiegi-aktow-stanu-cywilnego-znajdujace-sie-w-usc-m-st-warszawy-ksiegi-zabuzanskie)
  name who may ask: parents, siblings, children, grandchildren and great-grandchildren of the person. The request can be
  filed at any registry office or online.
- **The closing year of the book counts**, not the year of the record: a birth of 1912 in a book closed in 1928 stays there
  until 2028.
- **Look for the village under the parish of the interwar years.** The list says when a parish was split off from another;
  a village can have moved to the new one.
- **Ask for a copy of the page in the register as well.** The modern full copy may leave out the grandparents, the godparents
  and the house number, and these are what links the person to the older books.

## Archives in Kraków and Przemyśl

- **[Baziak archive](https://upjp2.edu.pl/uniwersytet/jednostki-poza--i-miedzywydzialowe/archiwum-abpa-eugeniusza-baziaka-w-krakowie)**:
  the inventory of the registers (PDF, 2019) is linked from its page. Search it for the village and for parishes with similar
  names: entries of one parish can be filed under another that only sounds alike. Name indexes that cover 1784–1944 are worth
  a question by e-mail even when the books themselves are lost.
- **CAAK** (<https://caak.upjp2.edu.pl/>): the catalogue answers `POST /api/catalogue/search` with the JSON
  `{"simpleSearchFilter": "<text>", "sortBy": {"field": "signature", "direction": 1}, "offset": 0}`, 50 records at a time; a unit
  opens at `/j/<id>/s/0/f`.
- **Przemyśl, fonds 56/2436** on Szukaj w Archiwach: single years of copies, from the 1820s to 1860 in the parishes
  seen. The unit IDs can follow the signatures sorted as text (1, 10, 100, 2 …): take the ID from the list
  instead of counting.

## What the records give

- **Baptisms name the grandparents** once the form has room for them: the 1830s in the village books seen so far, 1820 in some
  Latin copies, 1835 to about 1844 in Greek Catholic ones. "Joannes Kowalski, filius Adalberti et Annæ Nowak" beside a similar
  entry for the mother gives two generations at once. Read the baptisms of *all* the children: where one priest wrote a wrong
  maiden name, four others wrote the right one.
- **Marriages**: ages, house numbers, widowhood with the name of the late spouse. Parents are usually missing before about
  1815–1820. Records of the late 19th century add where each party was baptised.
- **Deaths**: house, age, cause; the parents of a child, the husband of a wife, seldom the parents of an adult.
- **House numbers** hold a family together. The same number over decades, with changing spellings of the surname, is better
  evidence than the spelling.

## Two rites in one village

- In mixed marriages the sons usually followed the father's rite and the daughters the mother's: look for the siblings in
  both books.
- **One person, two names.** Two priests can give one person two different given names for years, each choosing his own Latin
  form, and a family can alternate between two surnames, with or without "alias". Compare the house, the parents and the
  children before you create a second person.
- A child of Latin parents baptised by the Greek Catholic priest can be entered in the Latin book years later, when the notice
  arrived. Read the late entries at the end of the book.

## Lists of parishioners (status animarum)

A census that the priest made before a visitation: every house with the names, ages and relations of the people in it, also
servants and lodgers. It can be bound into a baptism book of another period, and only the unit's description mentions it.

- It shows who was a widow, whose child lived with a stepfather, and where an orphan served, years before the marriage record.
- People of the other rite are left out, except for mixed couples (marked e.g. "RG" for *ritus graeci*).
- **Dating an undated list**: compare it with the deaths of the same years. Anna Kowalska, who died in house 12 in June 1809,
  is missing, and Jan Nowak, who died in house 40 in February 1810, is still there: the list was made in between.

## Traps

- **A mother named differently at one wedding** can be a stepmother, or she is the mother and the father is a stepfather. Do
  not decide from one record. Compare the parents in the baptisms of all the children, the marriages of the siblings, the
  godparents and a list of parishioners. Keep the second version in `notes` and the link at `probable`.
- **A father's consent does not prove that he was alive.** The consent to a minor's wedding can be a formula: one priest wrote it
  also for fathers whose wives he had listed as widows.
- **A parent without a death mark can be dead too.** Marriage records put "p.d." (*pie defunctus*, the late) or a cross before
  some late parents and leave it out for others, even for the father and mother of one groom. The mark proves the death; a
  missing mark does not prove that the person was alive.
- **The last year of a village's own book is not the last year online.** The yearly copies of the parish have a section for each
  village and can run 20 years longer, in other units of the same fonds. Before you write "no deaths after 1880", open every unit
  that the place index gives for the village.
- **An index entry without an age can belong to another generation.** "Piotr Kowalski, son of Jan and Anna Nowak, married 1855"
  looks like a young man; the record may show a widower of 68. Read it before you build on it.
- **Ages are approximate**, at second marriages by as much as ten years.
- **Two page numberings** (ink and pencil) run through many books: say in `signature` or `notes` which one you cite, and give the
  scan number too.
- **Faded pages** become readable when you divide the image by a strongly blurred copy of itself and darken the result (gamma).
  Read every page enlarged: names overlooked on a small image are the usual cause of a false "not found".
