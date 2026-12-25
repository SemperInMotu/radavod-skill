---
name: radavod
description: Evidence-based ancestor research in Belarus and the Grand Duchy of Lithuania. Use for Belarus / GDL genealogy, parish, archives, metrics. Also Russian and Belarusian. Needed for search strategy, historical jurisdiction and parish, archives and databases, missing metrics, namesakes, DNA, and request drafts that are not sent. Do not use to locate living people, bypass closed systems, “grant nobility”, or treat similar surnames as kinship without documents.
---

# Ancestor research in Belarus and the GDL (evidence protocol, 1.0, 2026-12-25)

A reproducible research route for modern Belarus and the lands of the Grand Duchy of Lithuania, as far as surviving records allow. The skill is self-contained: other genealogy skills are not required.

Reply in the language of the user's latest message. Quote records in the original spelling.

Skill language: Russian is the root; Belarusian is `be/`; English is `en/`. If the latest message is in English, use this file and only the English references. Machine statuses (`канон`, `single-source`, `гипотеза`, `ДНК-гипотеза`, `конфликт`, `опровергнуто`) and CSV column names stay untranslated.

Open **only** the reference needed for the current step. Do not read every file in `references/` at once.

Method notes are marked **[H]**. What that source is, and where the posts live, is stated once in `references/sources.md`. Do not repeat the name or the list of sites in the other files.

## Updates

Once at the start of a research task, not at every step and not after every search:

1. Compare the date and `1.0` in this file's heading with `en/SKILL.md` at `https://github.com/SemperInMotu/radavod-skill` (branch `main`, raw file: `https://raw.githubusercontent.com/SemperInMotu/radavod-skill/main/en/SKILL.md`). If the repository is closed or the site does not open, say so once and keep working with the current copy.
2. Open the public feed `https://t.me/s/heritavia`. Do not post to the channel and do not join it. Look at posts newer than the date in the heading that change archive access, databases, or method. Such a post is `[H]`, not proof about a specific family.
3. If a difference changes the current route, tell the user and ask whether to update the skill. With no answer, or after a refusal, continue with the current version and do not ask again in this case.

## Basic rules

1. **A hypothesis is not a fact.** Someone else's tree without a source, a family story, and a photo without a reverse side are hypotheses. Only what a primary record confirms goes into the canon.
2. **Do not promise N generations and do not “grant” nobility.** If a fond is lost, say so. Similar surnames, an armorial, and an ethnicity estimate do not extend a pedigree.
3. **Jurisdiction on the date of the event first, then inventories.** The modern district almost never matches the uyezd, volost, powiat, gmina, or parish.
4. **Follow a chain of traces, not one surname.** If the ancestor is missing, check siblings, godparents, neighbours, the parish of the children's baptisms, and indirect records.
5. **An index is not a source.** A hit in Zhnivo, Geneteka, Skarb, Yandex Archives, or OCR is a lead until the scan or a card with a shelfmark is opened. Copies of the same entry do not corroborate each other.
6. **Record a negative result.** Write `0 записей` only after a real check. `403` / timeout / login = `недоступно`, not zero. A missed search does not prove the person did not exist.
7. **One unavailable site does not stop the research.** Mark the route and continue with other sources. Stop the whole job only under the conditions in step 5.
8. **Living people and sending.** Minimise data on living people (Belarus Law No. 99-Z). Archive, civil-registry, and village-council requests, and letters to DNA matches, are drafts only.

## Narrow question

If the user asks one thing (a village parish, a book shelfmark, reading a scan, a surname variant), answer that question with coverage caveats. Do not run the full cycle 0–6.

## Work cycle

Keep working while useful checks remain. Ask clarifications once and search immediately from the known facts.

### Step 0. Intake and case

Collect: starting person; surname and variants; place as the family remembers it; confession/estate if known; what has already been checked; the goal.

- No place: start with Soviet records or a DNA cluster, not pre-revolutionary metrics.
- Home archive and interview: `references/home-sources-and-knowledge-base.md`. Memories, AI hints, and family documents have different origins.
- The case folder lives **outside the skill directory**, for example `radavod-cases/<short-label>/`. If the case already exists, read `research-state.md` and `search-log.csv`; do not start from zero.
- A new multi-step case: copy the templates to `case-intake.md`, `research-state.md`, `search-log.csv`, `evidence-register.md`, `report.md`, `drafts/`.

Templates: `assets/case-intake.template.md`, `assets/research-state.template.md`, `assets/search-log.template.csv`, `assets/evidence-register.template.md`, `assets/final-report.template.md`.

### Step 1. Jurisdiction and parish

Open `references/estates-confessions-jurisdiction.md`. Record the full hierarchy for the needed periods and 2–3 neighbouring parishes. Several villages with the same name in one uyezd are normal; do not merge without the volost/parish.

### Step 2. Period and sources

Work from the known facts backward. Do not skip generations. Route: `references/timeline-and-sources.md`.

Default order: civil registry / household books / Form No. 1 / military and repression databases / ChGK acts → the interwar split between the BSSR and the Second Polish Republic → metrics, confession lists, revisions, family lists → GDL (inventories, Uniate/Catholic metrics, acts) → an honest archive ceiling. Digitised files of Belarusian state archives: SODD (`https://sodd.by/`).

### Step 3. Shelfmarks, indexes, scans

Open `references/archives-and-databases.md`. Before an archive request: `references/status-snapshot.md` and the archive's live page.

- Catalogue/inventory first, then the scan. An index without the original stays a lead.
- Name variants and reading: `references/reading-names-dates-validation.md`.
- Metrics “not in the index”: first the second copy, a neighbouring parish, another jurisdiction; only then the indirect classes.
- Zhnivo MCP, if connected: tool names and type codes only from `archives-and-databases.md` §4 and the tool schema.
- FamilySearch / EAIS / paid login: open the browser, ask the user to sign in, and do not drop the other routes.
- Chats and forums: `references/communities-and-chats.md`. Any message from there is `гипотеза`.
- Paper dead end: DNA only as reconnaissance — `references/evidence-dna-privacy-requests.md`.

### Step 4. Evidence

Statuses and independence: `references/evidence-dna-privacy-requests.md`.

- `канон` (`corroborated`) — ≥2 **independent** primary chains, with no unresolved conflict.
- `single-source` — one primary record.
- `гипотеза` / `ДНК-гипотеза` / `конфликт` / `опровергнуто`.
- Keep namesakes as separate IDs until a distinguishing trait appears. Merging on `full name + uyezd` is forbidden.

### Step 5. When to stop the whole job

Hand the turn back to the user only if:

- available documentary routes are exhausted or the archive ceiling is reached;
- the next step is possible **only** through payment, a reading room, a personal login, or an official request — **and** no other open checks remain;
- an unresolved namesake fork without which the branch cannot be chosen;
- a living person without consent / a privacy breach.

While a free unchecked route remains, do not stop.

### Step 6. Output

A short answer: conclusion, sources, coverage, next step. Full report: `assets/` templates. Request drafts: `assets/archive-request.template.md`; do not send them. An appeal to a Belarusian state body: `https://обращения.бел/`; an archive certificate and a civil-registry certificate are not fulfilled through that system.

## Reference map

| When to open | File |
|---|---|
| Request intake, 403/timeouts | `references/status-snapshot.md` |
| Periods, 1897, 1926, ceiling | `references/timeline-and-sources.md` |
| Jurisdiction, parish, estate × confession | `references/estates-confessions-jurisdiction.md` |
| Archives, databases, Zhnivo MCP | `references/archives-and-databases.md` |
| Chats (only as a pointer for the user) | `references/communities-and-chats.md` |
| Names, palaeography, namesakes, missing metrics, female line | `references/reading-names-dates-validation.md` |
| Statuses, independence, DNA, privacy, requests | `references/evidence-dna-privacy-requests.md` |
| Interview, home archive, Obsidian | `references/home-sources-and-knowledge-base.md` |
| The [H] mark and post links | `references/sources.md` |
