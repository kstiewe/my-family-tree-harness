# straty.pl

[straty.pl](https://straty.pl/szukaj-osoby.php) is the IPN's database of people who were killed or persecuted under the
German occupation of 1939–1945. For family research its best part is the **forced labourers**: many of their cards come
from the compensation claims of the 1990s and 2000s and give the **date and place of birth and the parents' given names**.
That makes it one of the few online sources for the parents of people born in the 1910s and 1920s, whose records are still
closed. Free, no account, no bot check.

## Searching (checked 2026-12)

- The form `szukaj-osoby.php` has the fields surname (`nazwisko`), given name (`imie`), maiden name (`panienskie`), father's and
  mother's given name (`imie_o`, `imie_m`), place and date of birth (`ur_miejsce`, `ur_dzien`, `ur_miesiac`, `ur_rok`), residence,
  occupation and date of death.
- **Add the year of birth.** A common surname alone ends in "Za dużo wyników wyszukiwania - uściślij kryteria" (too many
  results). Surname, given name and year give a short, complete list; the line under the table tells the number of records.
- Names match loosely: "Jan" also finds Janina, the surname field also finds maiden names, and l/ł are treated alike. A card can
  have the German spelling (Josef) or no parents: try once without the given name.
- **Read the cells, not the page text.** Every cell of the result is a button (`<input type="submit" name="id123456"
  value="Kowalski">`), so the text of the page shows an empty table. Collect the `value`s by `name`, or take a screenshot.
- Clicking a cell opens the card.

## The card

- Name, maiden name, parents, birth, sometimes the date of death; the kind of persecution, the place (often with the district in
  brackets) and the months from–to.
- **The source of the entry**: for forced labourers usually the fonds 2680 "Fundacja Polsko-Niemieckie Pojednanie" in the Archiwum
  Akt Nowych (AAN) with the number of the claim, sometimes also a number of the Office for Veterans (Urząd do Spraw Kombatantów).
- The card has no address of its own. Note the claim number, save a screenshot or the PDF in the workspace and attach it with
  `file`.
- The data were given by the person or the family, so the parents' names deserve trust. It is still a derivative source: link the
  parents as `probable` until a record confirms them.

## Techniques

- **Match on the full date of birth**, e.g. from the gravestone. The same day, month and year with the right married name is a
  safe identification; the birthplace and the parents are then new.
- **Brothers and sisters**: search the surname with both parents' given names. Siblings were often taken to the same farm or
  town, and one of them may have the birthplace that the others lack. For a married sister put the family's surname into
  `panienskie`. Example: the card of Anna Nowak née Kowalska names only her parents, Jan and Ewa; the card of her brother Piotr
  Kowalski, with the same parents and the same place of work, adds the village of Przykładowo.
- **A hypothesis can fall here**: if the candidate parents from an index are Jan and Maria and the card says Jan and Ewa, drop the
  candidates.
- **The claim itself** usually holds a short account of the person's life, witnesses and wartime documents. Copies are ordered
  from the AAN by e-mail: fonds, number, "the whole file" ([rules](https://aan.gov.pl/wp/zamawianie-skanow/),
  [prices](https://aan.gov.pl/wp/cennik/)). Not tried yet: whether the number from the card is enough, and what proof of kinship
  the archive wants for such recent files.
- **The same claim often left a T/D case in Arolsen** ([arolsen.md](arolsen.md)): its title confirms the date of birth and the
  maiden name.

## Limits

- Only people who filed a claim or stand on a surviving list are here. No hit proves nothing.
- The database contains people who are still alive. Search only for those who are confirmed dead or were born more than 100
  years ago (AGENTS.md, section 1), and do not write other people's rows into the workspace.
- A hamlet in Germany or Austria can have several namesakes; the card does not say which one it is.
