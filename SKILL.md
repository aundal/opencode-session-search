---
name: opencode-session-search
description: Lister og søger i ALLE opencode-sessioner. Brug når brugeren vil se eller finde tidligere opencode-sessioner, fx "vis 10 seneste sessioner", "søg i sessioner", eller "find sessioner med java/python/sql kode". Returnerer en tabel med Titel, Seneste prompt (tidsstempel) og en "opencode -s <id>" genoptag-kommando.
license: MIT
compatibility: opencode
---

# opencode Session Search

**Description:** Viser og søger i alle opencode-sessioner ved at læse sessionsdatabasen via `opencode db`. Resultatet er altid en markdown-tabel med kolonnerne `Titel | Seneste prompt | Session`, hvor `Session` er en færdig `opencode -s <id>` kommando til at genoptage sessionen.

## Datakilde

Brug ALTID kommandoen `opencode db "<SQL>" --format tsv` til at hente data. Den finder selv databasestien og virker på tværs af OS — brug ALDRIG hardcodede filstier til `.db`-filer.

Relevant skema:
- `session(id, title, parent_id, time_updated, ...)` — `parent_id IS NULL` = top-niveau (genoptagelige) sessioner.
- `message(session_id, time_created, data)` — `json_extract(data,'$.role')='user'` finder bruger-prompts.
- `part(session_id, data)` — `data LIKE '%...%'` søger i indhold/kode.

Kun top-niveau sessioner vises (`parent_id IS NULL`). "Seneste prompt" = tidsstempel for den seneste bruger-prompt, formateret med `datetime(... /1000,'unixepoch','localtime')`.

## Instruktioner

Når brugeren beder om at se eller søge i sessioner:

1. **Parse forespørgslen:**
   - `N` = antal rækker (default `10`, hvis intet tal nævnes).
   - `term` = valgfri søgeterm/sprog (fx "java kode", "databricks", "lottosimulator").

2. **Vælg query:**
   - Ingen term → brug **Query A**.
   - Med term → brug **Query B**, og oversæt termen til et LIKE-mønster via tabellen nedenfor.

3. **Escape:** Fordobl enkelt-anførselstegn (`'` → `''`) i brugerens term før den indsættes i SQL.

4. **Kør** via shell-toolet: `opencode db "<SQL>" --format tsv`. Sæt altid `LIMIT N`.

5. **Render** TSV-outputtet som en markdown-tabel med headers nøjagtigt: `Titel | Seneste prompt | Session`. Drop SQL-header-rækken.

6. **Ingen hits** → skriv: `Ingen sessioner fundet for "<term>".`

### Sprog/term → LIKE-mønster

| Forespørgsel | Mønster (`p.data LIKE`) |
| --- | --- |
| java | `'%.java%'` (undgår "javascript") |
| python | `'%.py%'` |
| typescript | `'%.ts%'` |
| javascript | `'%.js%'` |
| c# / dotnet | `'%.cs%'` |
| go / golang | `'%.go%'` |
| rust | `'%.rs%'` |
| sql | `'%.sql%'` |
| frit nøgleord | `'%<term>%'` |

Ved et frit nøgleord søges også i titlen (`s.title LIKE '%<term>%'`).

### Query A — seneste N sessioner

```sql
SELECT s.title AS Titel,
       (SELECT datetime(max(m.time_created)/1000,'unixepoch','localtime')
          FROM message m
         WHERE m.session_id=s.id AND json_extract(m.data,'$.role')='user') AS Prompt,
       'opencode -s '||s.id AS Session
FROM session s
WHERE s.parent_id IS NULL
ORDER BY s.time_updated DESC
LIMIT 10;
```

### Query B — seneste N sessioner med <term>

Eksempel for `java` (udskift `%.java%` med mønsteret fra tabellen, og `%java%` med termen):

```sql
SELECT s.title AS Titel,
       (SELECT datetime(max(m.time_created)/1000,'unixepoch','localtime')
          FROM message m
         WHERE m.session_id=s.id AND json_extract(m.data,'$.role')='user') AS Prompt,
       'opencode -s '||s.id AS Session
FROM session s
WHERE s.parent_id IS NULL
  AND (s.title LIKE '%java%'
       OR EXISTS(SELECT 1 FROM part p
                  WHERE p.session_id=s.id AND p.data LIKE '%.java%'))
ORDER BY s.time_updated DESC
LIMIT 10;
```

## Output-eksempel

| Titel | Seneste prompt | Session |
| --- | --- | --- |
| Lottosimulator | 2026-06-12 12:00 | opencode -s ses_XXXXX |
| Dimsedut | 2026-06-11 11:05 | opencode -s ses_YYYYY |

## Noter

- `opencode db` kan køre selvom en anden opencode-session er aktiv.
- LIKE er case-insensitivt for ASCII i SQLite.
- Indholdssøgning scanner alle message-parts (tekst, tool-kald, fil-indhold) og er typisk under ~1-2 sekunder.
