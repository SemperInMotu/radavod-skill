# Evidence protocol, DNA, privacy, and request drafts

---

## 1. Evidence grading and working with conflicts

Under NIAB method and S. A. Rybchonak, sources divide into **direct** (metrics, revisions, family lists, civil registry) and **indirect** (inventories, GDL act books, judicial/land/military files). No document is taken on trust without criticism — especially nobility proofs of the 1820s–1860s, where forgeries are known.

Marks [H] (`канон · гипотеза · ДНК`) together with the statuses below:

| Status                       | Criterion                                                                                                                                             | How to record in the report                                                                                       |     |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | --- |
| **`канон` (`corroborated`)** | Confirmed by ≥2 independent primary sources (e.g. a birth metric + a revision list or a marriage record) with no unresolved contradictions | Included in the main generation-by-generation pedigree with links to all shelfmarks and quotations                                   |     |
| **`single-source`**          | Confirmed by one primary document (archive act, metric, household book, OBD card)                                            | Included in the pedigree with an explicit note of how to recheck further                                       |     |
| **`гипотеза`**               | Family legend, someone else’s online tree without sources, an indirect lead, an incomplete match                                                              | Strictly separated from the canon; name a specific archive test to confirm or refute                    |     |
| **`ДНК-гипотеза`**           | Autosomal cluster, shared segment (cM), Y-DNA/mtDNA match without a completed paper chain                                                      | Name the platform, shared-segment size (cM / number of segments), shared matches, and the geographic hypothesis |     |
| **`конфликт`**               | Sources contradict each other (different birth years, different patronymics/surnames, two namesakes)                                                         | Record both versions, analyse the probable cause of the error, and propose a decisive check                  |     |
| **`опровергнуто`**           | The hypothesis is excluded by a document                                                                                                                        | Keep the entry in the log so it is not checked again                                                         |     |

**Source-citation requirements:** for every primary fact keep: `Archive → fond → inventory → file → folio (or act number) → document date → short verbatim quotation in the original language` (or URL + access date + card ID for online databases).

**An index, OCR, an aggregator card, and a scan of one record** are one chain, not two independent sources. Zhnivo + Geneteka + FamilySearch + Skarb for the same metric do not yield `канон`. Independence appears when the information was created separately: for example a birth metric and a revision list, or parish and consistory copies if they were not copied from each other without checking. Give each artefact an `independence_group`; do not raise status inside a group.

**An index ≠ a read document.** Until a scan or at least an archive card with a shelfmark is opened, the record remains a lead (`гипотеза` or an unverified lead), even if the index looks complete.

**Namesakes.** Different candidates — different `person_id`. Merge only when distinguishing traits line up (household, spouse, children, estate, godparents). Record the basis of a merge/split in the register.

**Search log (including negative results):** keep in the case folder `search-log.csv` (template `assets/search-log.template.csv`). Record the date, database/archive, shelfmark/URL, exact query, scope viewed, and status (`0 записей`, `найдено N`, `недоступно (403/таймаут/логин)`, `не проверено`, `ошибка запроса`). A miss in one index does not close a book, a parish, or a person.

---

## 2. Genetic genealogy (DNA as a reconnaissance tool)

**Principle [H]:** DNA **does not replace the archive**, and ethnicity percentages (“DNA pie”) **prove nothing** about specific ancestors. DNA is used to narrow geography and to test kinship hypotheses when paper search has hit a dead end.

### Choice of tests [H]
- **Autosomal test** (AncestryDNA, MyHeritage, FTDNA Family Finder, 23andMe) — a working tool to a depth of ~5–7 generations on all lines.
- **Y-DNA** (FTDNA) — direct male line (testing kinship of same-surname people and deep branches, including szlachta families).
- **mtDNA** (FTDNA) — direct female line (mutates slowly; more useful for excluding kinship than for exact search in the 19th c.).

### Algorithm [H]: DNA → Geni → archives
1. Take a significant DNA match (on MyHeritage, FTDNA, Ancestry, or GEDmatch).
2. Look at **shared matches** (Shared Matches) and assemble a **DNA cluster** (a group of people linked through one or several common ancestors).
3. If the cluster members’ trees on DNA sites are closed — find those people on **Geni.com** (`https://www.geni.com/`).
4. Check whether there is **blood kinship** between two cluster members in a shared Geni tree, and through which ancestors they connect.
5. Extract the **geography** of those common ancestors (narrow the search region to a specific “triangle” of villages/parishes).
6. Move to archive documents (confession lists, family lists, metrics, revisions) for the parishes found and neighbouring ones.
### Do not automatically transfer a link from matches’ trees onto the researcher

That two DNA matches have a common ancestor in their trees does not by itself confirm that this ancestor is also the user’s ancestor. The matches may be linked to each other on another branch, and published trees may contain unconfirmed links.

For a hypothesis about the user’s line, check separately:
- whether the user has their own DNA match with cluster members, and what the size and number of segments are;
- whether the cluster is confirmed by shared matches; do not treat one Shared Matches list as proof of triangulation;
- whether a documentary chain links each participant to the supposed common ancestor;
- whether the expected degree of kinship and geography agree, and whether there are alternative kinship paths.

Until the paper chain is closed and the genetic link is assessed with segments and alternatives taken into account, record this as `ДНК-гипотеза`. Do not tell the user that a found common ancestor is “definitely their ancestor” only from the tree of two matches.

### GEDmatch and Ancestor Projects [H]
1. Download the raw file (Raw DNA) from the testing platform and upload it to `https://www.gedmatch.com/`.
2. Set up the profile and visibility, and attach an **anonymised GEDCOM** (without data on living people!).
3. Join the relevant **Ancestor Projects** (`Free Tools → Ancestor Projects → Search Project`), including **`Grand Duchy of Lithuania`** (for ancestors from GDL territory of the 13th–18th c.) and Belarusian/regional projects [H]. In the application to the administrator, give ancestors’ surnames and settlements.
4. Analyse matches by segment length (cM) and triangulation, and when contacting a match — prepare a polite, specific letter (surnames, region, shared segment) — **only the user sends it**.

---

## 3. Privacy and safe boundaries

0. **Legal basis of the Republic of Belarus:** Law of the Republic of Belarus of 18.04.2022 No. 163-Z (**100 years** of civil-registry record storage, **75 years** — household books and notarial records, **55 years** — personnel records) and Law of the Republic of Belarus of 07.05.2021 No. 99-Z “On Personal Data Protection”.
1. **Living people:** do not search current addresses, phones, social networks, workplaces, or contacts of living persons. Use data on living relatives only as a minimal “bridge” to deceased ancestors and **delete/anonymise** (replace with `[Живое лицо]`) in any report and GEDCOM versions meant for sharing or publication.
2. **Minors:** do not include personal data of minors in reports and requests.
3. **Sensitive findings** (illegitimate birth, adoption, DNA mismatch of biological paternity, criminal records, repression): present neutrally, strictly factually, without moral judgements, and only for the user themselves.
4. **Forbidden methods:** do not bypass authorisation, captchas, paywalls (`hryc.by`, `db.poiskpredkov.by`, and others), do not bulk-download databases contrary to site rules (including `Zhnivo`).
5. **Unavailable route:** record `недоступно`, if needed open a tab and ask the user to sign in. Continue with the other open sources. Do not declare the research finished because of one login or 403.

---

## 4. Rules for preparing requests to archives, the civil registry, and village councils

- The agent **NEVER sends** letters, electronic appeals, or forms itself — it only prepares ready draft text from the template `assets/archive-request.template.md` and names the addressee + the list of documents the user needs to attach (for example, a chain of kinship certificates for the civil registry/MVD).
- **Electronic-appeal channel of the Republic of Belarus:** `https://обращения.бел/` (from 02.01.2023, Law No. 300-Z). Appeals to state bodies, executive committees, village executive committees, archives, and the civil registry go here **within competence**: where books are held, where a fond was transferred, explanation of procedure. Full name, address, substance, and e-mail are required; language — Russian or Belarusian. The term is usually 15 days, up to 1 month. The agent only prepares the text; the user files it.
- **Do not confuse with a document request.** An archive certificate, extract, copy, or information letter is **not** treated as an appeal under Law No. 300-Z and is not fulfilled via `обращения.бел`. They are filed under the rules of the particular archive: services section / e-mail (`archives.gov.by`, `niab@niab.by`, and the like). A civil-registry certificate is an administrative procedure, not an electronic appeal; many offices do not send certificates to a home address or by e-mail. Before drafting, check the office’s current page.
- **Civil-registry terminology of the Republic of Belarus:** under Council of Ministers of the Republic of Belarus Resolution No. 1454 of 14.12.2005, request a **“certificate containing information from a civil-status record”** (and a certificate of absence of a record if there is none).
- **Before composing a request, check `references/status-snapshot.md` and the archive’s current page.**
- For household books [H] always build into the question text the clarification: *if the books have been transferred for storage — please state to which archive exactly and for which years*.
