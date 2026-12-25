# Name and place-name variants, palaeography, calendars, namesakes, and workaround for lost metrics

---

## 1. Multilingual variability of surnames, given names, and place-names

On the territory of Belarus and the GDL the same person could be recorded in 3–4 languages and different orthographies over a lifetime. The agent must build a **variant matrix** before search begins:

| Language / tradition | When it occurs | Typical transformations of surnames and given names |
|---|---|---|
| **Russian (pre-revolutionary and Soviet)** | Metrics and revisions of the Russian Empire (19th – early 20th c.), BSSR documents | Suffixes `-ич/-евич/-ович`, `-ский/-цкий`, `-ук/-юк/-чук`, `-ко/-енко`; before 1918 `ѣ` (yat), `і`, `ъ`, `ѳ`; replacement `ў → в/у`, `дз → д`, `ц → т`; alternations `о/а` (akanie: Ковалёв/Кавалёў), `г/х/к`, `в/ф`. |
| **Belarusian (Cyrillic / Latin)** | BSSR documents of the 1920s–1930s, modern databases (`Zhnivo`), ethnography | `Важнік / Waznik`, `Кавалевіч / Kawalevič`, `Будрым / Бутрым / Бовтримович`, `Доўмат / Довмат / Долмат`. |
| **Polish** | GDL documents of the 17th–18th c., church metrics, Second Polish Republic (1921–1939) | `cz = ч`, `sz = ш`, `rz/ż = ж`, `w = в`, `ł = л`, `ó = у`, `ch = х`, `ia/ie/io/iu = я/е/ё/ю`. Female endings: `-ska / -cka`, `-owa` (wife), `-ówna / -anka` (daughter) — e.g. `Kowalska`, `Nowakowa`, `Nowakówna`! |
| **Latin** | Catholic and some Uniate metrics of the 17th–19th c. | Names in the genitive/accusative (`filius Joannis et Annae`, `natus`, `baptisatus`, `patrini` — godparents, `laboriosus` — peasant, `nobilis / generosus` — szlachcic, `honestus` — townsman/free person). Name variants: `Joannes` (Jan/Ivan), `Georgius` (Yury/Jerzy/Georgy), `Matthaeus / Matthias` (Matvey/Macej), `Casimirus`, `Hedvigis` (Jadwiga). |
| **Lithuanian** | Documents of the Vilna/Kaunas region, `ePaveldas` / `EAIS` | Male endings `-as/-is/-us/-ys`, female: `-ienė` (wife), `-aitė/-ytė/-utė` (daughter), e.g. `Vaitkevičius / Vaitkevičienė / Vaitkevičiūtė`. |
| **Yiddish / Hebrew (in transliteration)** | Rabbinic metrics, revisions, `JewishGen` | Double names (religious + everyday: `Авраам-Ицхак`, `Мовша/Моисей`, `Хая-Сара`, `Гирш/Григорий`, `Лейба/Лев`); surname recording with vowel variation (`Гольдберг/Гольберг`, `Рабинович/Рубинович`). |

**Handbooks for reading names and GDL acts:** the name handbook **“Янка | Janka”**; for Old Belarusian/Polish/Latin acts — the chain **Sprogis → Gorbachevsky dictionary → translation table**.

**Place-names:** one settlement could have a Belarusian, Polish, and Russian name, and also be renamed in Soviet times (e.g. `Погост-Загородский / Pohost Zahorodzki`, `Юржишки / Jurzyszki`). Always check the old form at `zhnivo.com/atd/` and `radzima.net`.

---

## 2. How to read a metric entry, manuscript scans, and GEDCOM

### Transcription protocol for handwritten scans/photos from the user
1. Decipher strictly line by line in the original language, keeping the scribe’s orthography.
2. Mark illegible places `[неразборчиво]` / `[утрачено]`, doubtful ones — `[?]`; it is **forbidden** to invent a surname or a date.
3. If a letter is doubtful, compare it with a “primer” of the same scribe on neighbouring folios.
4. Always recheck HTR/OCR results (`Яндекс.Архивы`, `hryc.by`) against the original scan before including them in `канон`.

### Working with GEDCOM files (`.ged`)
- Delete/anonymise data on living persons in versions meant for sharing; branches and facts without attached primary sources (`SOUR` with a shelfmark) automatically mark as `гипотеза`.

### Structure of an Orthodox metric baptism entry of the 19th – early 20th c. [H]
The standard form includes **6 main columns** (plus the clergy’s signature and the literate person’s signature on behalf of an illiterate party):
1. **Serial number** (separate columns for boys and for girls for the year).
2. **Month and day of birth** (the month name may stand once higher up the column!).
3. **Day of baptism.**
4. **Name of the newborn.**
5. **Rank (estate), given name, patronymic, and surname of the parents and their confession** — here too the **settlement** is named (village/shtetl/okolitsa) and the status (estate peasant, state peasant, townsman, noble, odnodvorets, retired soldier).
6. **Rank, given name, patronymic, and surname of the godparents (крёстных / кумовьёв)** — **must be extracted!** Godparents often turn out to be siblings of the parents, uncles, or future in-laws and lead to a neighbouring village or the mother’s maiden name.

### Polish and Latin metrics (churches and Uniate churches)
- Pay attention to estate terms (`nobilis / szlachetny / urodzony` — szlachta; `laboriosus / pracowity` — peasant; `famosus / sławetny` — townsman), marriage status (`legitimi tori` — lawful marriage, `naturalis / illegitimus` — illegitimate), the mother’s maiden name (`de domo ...`, `z domu ...`, `urodzona ...`).
- In **Orthodox metrics of the 1930s in Western Belarus (Second Polish Republic)** check the parents’ column: the **mother’s maiden name and age** were often recorded there [H].

---

## 3. Calendars and dating

- **Julian (Old Style) vs Gregorian (New Style):**
  - In the GDL/Polish–Lithuanian Commonwealth the Gregorian calendar was introduced in **1582** (in church books — New Style; in Orthodox and some Uniate books — Old Style!).
  - In the Russian Empire the **Julian calendar** was in force (difference from New Style: **+11 days** in the 18th c., **+12 days** in the 19th c., **+13 days** in the 20th c.).
  - The switch to the Gregorian calendar happened in **1918** (in the Soviet part — from 1/14 February 1918; in Western Belarus as part of the Second Polish Republic the civil calendar was New Style, but Orthodox parishes often continued to give Old Style or a double date!).
- **Recording rule:** always record the date **as in the document** with a style mark (`ст. ст.` / `н. ст.`), and give the conversion in parentheses. When comparing ages from revisions and confession lists, allow an error of **±2–5 years** (especially for peasants and the elderly).

---

## 4. The female line

A maiden name is rarely recovered by searching “by the husband’s surname”. Working order:

1. The marriage record of the woman herself or of her parents; look at the bride’s parish, not only the groom’s.
2. Marriage investigations / `egzaminy przedślubne` / premarital examinations.
3. Children’s baptisms: mother, godmothers, age, and place.
4. For Western Belarus of the 1930s — Orthodox metrics, where the mother’s maiden name and age are often present.
5. A widow’s death, a confession list, a revision, a household — family composition after the marriage.
6. Until the maiden name is read in a document, the female line above the marriage remains `гипотеза`.

## 5. Namesakes and indirect search

In Belarusian villages and szlachta okolitsas dozens of families with one surname and the same given names could live in one parish (for example three `Ивана Ивановича` in one village).

**How to separate namesakes:**
1. Never merge two records only on a match of `full name + uyezd`. Give different candidates different IDs. Check a **bundle of traits**: village/okolitsa + estate + wife’s name (with maiden name) + children’s names and birth intervals + godparent set.
2. **Indirect search [H]:** if there is no direct record of the ancestor, extract **all brothers and sisters**, their marriages, military cards, household yards, and godparents. Often it is a brother’s card or a nephew’s baptism record that names the father’s exact name, the mother’s maiden name, or the place from which the family moved.
3. In revision lists and inventories check the **household / family number** and the **neighbours** on the list — they help trace the same family across a change of generations or nicknames.

---

## 6. What to do if metric books did not survive [H]

**Stage A. Make sure the source is really lost:**
1. “No record in the index” ≠ “no document”. The book may be undigitised, not described in the catalogue, or sitting in another fond/archive.
2. Check the **second copy** (consistory vs parish), **neighbouring parishes** (where people might have gone to baptise or marry), a change of diocesan/administrative boundary, and documents outside state archives (`https://zhnivo.com/`).

**Stage B. If the gap is confirmed — switch to 6 classes of indirect sources:**
1. **Family and nationwide lists** (confession lists, 1897 census, agricultural censuses 1916/1917, 1926 census, voter lists 1928–1938, household books from 1944).
2. **Revision lists (1782–1858) and estate inventories** — they close 18th–19th-c. gaps and show the whole family.
3. **Land and property files** (redemption files, Peasant Land Bank, mortgage books, allotment divisions).
4. **Judicial and civil files** (volost courts, uyezd/circuit courts, GDL castle and land court books).
5. **Military and conscription documents** (recruit lists, conscription lists after 1874, GWAR, WWII and partisan databases).
6. **Inheritance, guardianship, and notarial documents** (wills, entry into possession, guardianship of orphans).
