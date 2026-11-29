# Metryki GenBaza

[metryki.genbaza.pl](https://metryki.genbaza.pl), now served as `genbaza.pl/metryki/…` (Fundacja Cyfrowa Genealogia): photos
of parish books and civil registers from Polish state archives, among them many from the former German eastern provinces,
taken by volunteers. It is an alternative to [Szukaj w Archiwach](szukajwarchiwach.md) with a different coverage: offices
and years that have no scans there are often here. Not the same as [Metryki](https://metryki.genealodzy.pl) (scans of
books, open without a login). (Checked 2026-11.)

## Access: the user signs in, the agent only reads

- Viewing the photos needs a free account, and the entrance shows a Cloudflare check with a box to tick. The agent never
  ticks the box and never types the user's login or password.
- In a browser the agent runs on its own, the check may not pass even when the user ticks the box: the page stays on
  "Przeprowadzanie weryfikacji zabezpieczeń". Do not try to work around it.
- What works best, when the user asks for it: the user's own browser, already signed in, driven through a browser
  extension the user has connected (e.g. Claude in Chrome). There the pages open without the check. The agent opens the
  folder and the photo in a tab of its own, reads them in the site's photo viewer and closes the tab at the end. Only
  reading: no downloads without asking, no changes to the account, one record at a time. A check, a login form or a 403
  page means: stop and tell the user.
- Without that, the user opens the photo and saves it (or a sharp screenshot of the record) into the workspace (e.g. a
  `research/scans/` folder, the file named after the photo number), or pastes it into the chat; the agent reads the image
  from there, transcribes it and records the file name in the source's `notes`.
- Read every photo of a record in one go: a marriage record usually takes two.
- The duplicate registers ("Neben-Register") often have no name index — only the cover, the title page and the records.
  Use the complete year list from PomGenBaza instead (see [pomgenbaza.md](pomgenbaza.md)).

## Finding a book and a photo

- Old links `https://metryki.genbaza.pl/genbaza,list,<folder id>,1` redirect to
  `https://genbaza.pl/metryki/<code>/<archive>/<fonds>`. The fonds page lists the book folders as `NNNN_<year>_<type>` with
  the number of photos (e.g. `0012_1880_sl 16`): `NNNN` is the unit, i.e. the last part of the archive signature; the
  type is `ur` (births), `sl` (marriages), `zg` (deaths), `_ind` (name indexes). Each book folder has its own address.
- The quickest way to the folder of a fonds is GenWiki: the pages whose titles start with "Metryki.GenBaza/" list, per
  archive and kind of record, every office or parish with a "Link" to its folder (the parent page "Metryki.GenBaza" lists
  the archives). Fonds folders are titled "<office>_<fonds number>", e.g. "Przykładowo_1234".
- A PomGenBaza "Nr zdjęcia" such as `10_1234_0_56_0007` reads: archive 10, fonds 1234, series 0, unit 56, photo 0007.
  Open the book folder `0056_…`; photo 0007 is number 8 in the viewer (the viewer counts from 1, the photos from 0000).
  Photo file names may carry the year (`…_0007_1888.JPG`). In a book that spans decades (e.g. marriages 1825–1905 in one
  folder) every name ends with the year or years of its page (`…_0127_1860_1861`), and the folder page's HTML holds the
  names of all photos: search it for the year (`document.documentElement.innerHTML.match(/_\d{4}_1861\b/g)`) and open the
  first photo of that year instead of paging through hundreds.
- Small duplicate registers of civil deaths (one book per year) often hold two records per double page after a cover and
  a title page: record N is then near viewer number 3 + N/2. Check the record number printed on the page.
- **Every book folder of a fonds at once**: in the signed-in tab, `fetch` the fonds page and read its links with
  `DOMParser` (`a[href*="/<fonds slug>/0"]`): one request gives the address code of each folder. Keep the codes of the
  family's offices in the workspace — they spare a page view per book later.
- **Every fonds of an archive at once**: the archive's own page (`/metryki/<code>/<archive>`) lists all its fonds with
  the number of photos and their address codes, so one `fetch` shows which offices are there at all. "No scans online" on
  another site (e.g. Szukaj w Archiwach) says nothing about genbaza: check both. Leave out links with a query string
  (`?ref=…`); they duplicate the folder links.
- In many civil registry fonds the units run year by year as births, marriages, deaths (unit = first unit + 3 × years
  since the first year, + 1 for marriages, + 2 for deaths), so the unit of another year can be predicted. A year with an
  extra book breaks the pattern: check against the folder list.

- **The photo number can be a record number.** In some civil death books the index's photo field simply repeats the record
  number (photo 0035 for record 35) although the folder holds only 19 photos. When the number is larger than the photo
  count, treat it as the record number: two records per double page after a cover and a title page put record N near viewer
  number 3 + N/2 (check the "Nr." printed at the top of both pages and step by one spread). In other books the photo number
  is exact (viewer number = photo + 1); a record can also lie one spread further.
- **A death book often ends with an alphabetical register** ("Kowalski, Jan … No. 24"), one page per initial. Open the
  last page of the folder: it gives the record number of a person the name index of PomGenBaza has missed, and with the
  rule above you land on the right spread at once. If the register is absent, read the first lines of every second spread
  (zoom 0.9–1.0, region screenshots) and step forward by the dates.
- **Parish duplicates (fonds "…kat_1254"): the index photo can be one too low.** In tabular baptism books of the early 19th century
  the PomGenBaza photo number of an entry pointed to the double page before the one holding it (index "photo 0102" for record
  48; the page showed records 25–39, record 48 was on photo 0103). If the record numbers on the page stop short of yours, open
  the next photo first. In other duplicates the index photo was one too **high** (index "0112", entry on 0111): when the next
  photo does not have it either, open the one before. Photo names often carry the years (`…_0150_1840_1841_ur`); read them
  from the viewer's HTML to find the photos of a year before paging.
- **A parish's civil-status duplicate may sit in a fonds of its own**, apart from the collection of the parish books (a
  separate "duplikat ksiąg" fonds of the parish). For the 1840s–1870s such a duplicate can hold baptisms with godparents,
  marriages, and deaths with columns for the heirs ("Erben") and the informant. The informant column often names the widow
  with her maiden name ("die Frau Maria geb. Nowak"): the death of Jan Kowalski of Przykładowo gave no parents, but this
  column gave the maiden name of his widow, and with it the mother of his daughter. Look for such a fonds under the parish's
  name before deciding that a year is lost.
- **A death missing from the index of the parish seat's office**: villages of one parish often belonged to two or three civil
  offices. Search the death over the whole database (no parish filter) by given name and surname prefix — the hit names the
  office whose district held the village (a Jan Kowalski of Przykładowo, parish Wzorcowo, was registered by the office of a
  neighbouring estate, not by "USC Wzorcowo"). The seat of one office can also move while the fonds stays the same: a year
  headed "Wzorcowo Stare" and later years headed "Wzorcowo" may sit in one fonds.
- **An unindexed civil year, found through the parish index.** When the office's year is missing from PomGenBaza but the
  parish deaths of that year are indexed, line up the parish entries around the one you need with civil records you can
  recognise (a stillborn child, an infant with a rare name, two children of one family): if parish entry 51 is civil record
  22 of 3 June, parish entry 54 is record 23 or 24. With two records per double page, one or two photos settle it.

## Saving a photo (verified 2026-11)

"Pobierz ten skan" fetches `/pobierz/info/skan/<id>` (answer: `{"ok":true,"scans":1,"remaining":N}` — the site allows
50 downloads a day) and then clicks a link to `/pobierz/skan/<id>`. The `<id>` is the `data-file-id` of that button, and it
is also in the viewer page's HTML (`podglad/<id>.jpg`), so the ids of several photos can be read with `fetch` of their viewer
addresses in the signed-in tab. Browsers block the second automatic download that a page triggers, so open
`/pobierz/skan/<id>` itself in a second tab, a few seconds apart. The file is named
`_10_<fonds>_0_<unit>_<photo>[_<years>].jpg` (leading underscore, a book's years at the end); drop both so the name is the
PTG photo number. Look at the image before you attach it to the source: the viewer number is photo + 1.

## Reading a photo

- The viewer address is `<book folder>/<number>#zoom=<z>&x=<x>&y=<y>`: x and y are the centre of the view as fractions
  of the photo (0–1). Zoom 0.5 shows a whole double page; 1.2–1.3 makes the handwriting readable in a window about 1500 px
  wide. Change the hash to move over the page and take region screenshots.
- Thumbnails are IIIF images (`…/full/!400,400/0/default.jpg`); larger sizes requested directly answer 403. Use the
  site's viewer, not a workaround.
- **The viewer can show a photo from another book.** The header names the right file, but the image is a page of a
  different register, for example a Latin parish book of another decade in the middle of a civil death book. The grid view
  (`#grid`) still shows the right thumbnails, too small to read. Check the "Nr." and the dates of every page you open against
  the run of the book. When the image does not fit, try once more after a long break, not over and over, and never work
  around it by downloading or requesting the image file directly. Log those photos as unread, so that a negative result
  does not claim to cover them.
- **A struck-through form with a note in the margin** in a Prussian civil death register is a short record: a stillbirth
  reported by the midwife ("… ein Kind männlichen Geschlechts geboren … in der Geburt verstorben"), or a death written
  from an official notice, such as a body found. The header lines of the form are empty, so a reader who checks only the
  headers misses the surname: read the margin of every struck-through form.
- Record the viewer address (book folder and number) in the source's `url` and the photo number in `notes`.
- Interwar Polish civil forms (1920s–1930s) say a lot: a marriage record gives each party's exact date and place of
  birth, residence and religion, and the parents as *zmarły* or *żyjący* (deceased or living) with their residence. A death
  record names the birthplace and the parents, but the declarant may not know them well ("syn Kowalskiego (imię mu
  niewiadome) i Katarzyny" for a man whose own marriage record names his mother Józefina).
- Read the margins of marriage records too: later births and deaths of the couple's children were noted there. Notes
  added under the German occupation (1939–1945) are in German and use the occupation names of the places and offices
  ("1. Kind Maria Kowalski den 3. Mai 1941 in Musterwalde geboren, Geburtenbuch 51/41, Standesamt Bergfelde"). These
  names often differ from the pre-1920 German ones; German Wikipedia articles on the commune ("Gmina …") list each
  village's German names with their years ("1939–45 Musterwalde"), and a search for the name there finds the village.
- Post-war Polish offices noted a person's death on that person's own birth and marriage records, often decades later:
  "Zmarł 12 marca 1958 r. w Przykładowie, U.S.C. Przykładowo Nr 31/1958" in the margin, or "Żona zmarła dnia …" under a
  marriage record. Such a note gives the date, the place and the number of a death record from the 1950s–1970s, which is
  neither online nor in most indexes (they often end around 1970). Read the margins and the space under every birth and
  marriage record of the person, a first marriage of a widower included.
- Tabular 19th-century parish marriage registers (German or Latin headings) give ages, residences and the bride's
  status, but the columns after the wedding date name the **witnesses**, not the parents: "der Käthner Jan Nowak zu Abbau
  Przykładowo" there is a witness. A witness with the bride's surname is often her brother.
- A margin note "Ein Wort gestrichen" (one word struck out) belongs to a correction in the record. When a name was struck
  and rewritten, the signature line shows the form the clerk kept ("+++ Handzeichen der Marianna Kowalski").
- A record from a civil register can settle a guess made from a parish index: a widower's remarriage names his birthplace,
  his parents and their last residence, so a candidate baptism and a candidate death found by year alone become facts.
- **Kurrent traps in the parents' line of a marriage record.** "Sohn des noch lebenden … und seiner noch lebenden Ehefrau
  …" (the parents are alive) and "des verstorbenen … und der verstorbenen …" look alike at low magnification: "noch" is
  written like "nof" and is a short word, "verstorbenen" is long and begins with "ver". Read the word at zoom 2 or more
  before you decide whether the parents were alive. If they were, search for **their** death records after that year:
  a civil death record of the 1890s–1910s names the birthplace and the deceased's own parents ("Sohn des … und der …
  geb. …"), which is exactly the generation the marriage record leaves out.
- **A death entered "nach amtlicher Mitteilung"** (from a prosecutor's or a police notice, for an accident far from home,
  e.g. a forest worker killed by a felled tree) has the whole printed form struck through and a handwritten narrative in
  the margin or across the form. It has no declarant, but the narrative gives the birth date and place, the parents and
  the wife's maiden name. The record is in the register of the office where the person died, not where he lived, and the
  name index of PomGenBaza may lack it although the parish index has the death.
- **Place names in Latin script inside a Kurrent record**: clerks often wrote the place of birth in Latin letters, and the
  long s (ſ) in the middle of a word looks like a t or an l — "Kowalſken" read as "Kowaltken" matches no village. Try the
  reading with s and compare it with the places in the parish's own books: the baptism's godparents "beide aus Kowalsken"
  settled one such name, and with it the birthplace.
- **Two men of the same name and age** (a Jan Kowalski aged 48 who died in 1889, another aged 71 who died in 1912): do not
  choose by name and age. Read the record — wife's name, birthplace, occupation, the declarant's relation — and compare it
  with the facts already known (the marriage record said "mason"; the 1889 record said "railway guard" and a wife with
  another name, so it was another man).
