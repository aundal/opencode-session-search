---
description: Søg i alle opencode-sessioner efter et topic og vis resultatet som tabel
---

Søger efter sessioner med: $ARGUMENTS

Find alle top-level opencode-sessioner som indeholder søgeordet `$ARGUMENTS`. Søg ikke i den aktive session.

Brug `opencode db "<SQL>" --format json` til søgningen. Brug dette faste mønster-map for kode-søgninger:

| Søgeord | Part-søgning |
| --- | --- |
| java | `%.java%` |
| python | `%.py%` |
| typescript | `%.ts%` |
| javascript | `%.js%` |
| c# | `%.cs%` |
| dotnet | `%.cs%` |
| go | `%.go%` |
| golang | `%.go%` |
| rust | `%.rs%` |
| sql | `%.sql%` |

For andre søgeord brug `%$ARGUMENTS%`, men filtrer resultaterne efterfølgende så almindelige søgeord kun matcher som selvstændigt ord/term. Eksempel: `allan` må ikke matche `allanchor` eller `originalLanguage`.

Escape `'` i søgeordet som `''` før SQL.

SQL-skabelon:

```sql
WITH current_session AS (
  SELECT id
  FROM session
  WHERE parent_id IS NULL
  ORDER BY time_updated DESC
  LIMIT 1
),
part_text AS (
  SELECT p.session_id,
         p.time_created,
         CASE
           WHEN json_extract(p.data,'$.type')='text' THEN json_extract(p.data,'$.text')
           WHEN json_extract(p.data,'$.type')='tool' THEN coalesce(json_extract(p.data,'$.state.metadata.output'), json_extract(p.data,'$.state.output'))
         END AS text
  FROM part p
  WHERE json_extract(p.data,'$.type') IN ('text','tool')
),
candidate AS (
  SELECT s.id,
         s.title,
         s.time_updated,
         s.title AS hit,
         0 AS source_order,
         s.time_updated AS hit_time
  FROM session s
  WHERE s.parent_id IS NULL
    AND s.id NOT IN (SELECT id FROM current_session)
    AND s.title LIKE '<TITLE_PATTERN>'

  UNION ALL

  SELECT s.id,
         s.title,
         s.time_updated,
         pt.text AS hit,
         1 AS source_order,
         pt.time_created AS hit_time
  FROM session s
  JOIN part_text pt ON pt.session_id=s.id
  WHERE s.parent_id IS NULL
    AND s.id NOT IN (SELECT id FROM current_session)
    AND pt.text IS NOT NULL
    AND pt.text LIKE '<CONTENT_PATTERN>'
)
SELECT f.id AS Id,
       f.title AS Titel,
       (SELECT datetime(max(m.time_created)/1000,'unixepoch','localtime')
          FROM message m
         WHERE m.session_id=f.id AND json_extract(m.data,'$.role')='user') AS Prompt,
       f.hit AS Hit,
       'opencode -s '||f.id AS Session
FROM candidate f
ORDER BY f.time_updated DESC, f.source_order ASC, f.hit_time DESC;
```

Byg output sådan:

1. Deduplicer på `Id`, behold første gyldige hit.
2. `Tekst`: vis ca. 55 tegn før og 55 tegn efter match, erstat linjeskift/tabs med mellemrum, brug `...` ved afkortning, og fremhæv match med `**...**`.
3. Timestamp og session-kommando skal stå i backticks.
4. Escape `|` som `\|` i tabelceller.

Returnér kun denne tabel plus antal. Ingen forklaring.

| Titel | Seneste prompt | Tekst | Session |
| --- | --- | --- | --- |

Hvis ingen gyldige resultater findes, returnér kun:

Ingen sessioner fundet for "$ARGUMENTS".
