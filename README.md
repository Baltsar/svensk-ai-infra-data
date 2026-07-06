# Svensk AI-Infra — öppen evidensdata

Datat bakom [infra.opensverige.se](https://infra.opensverige.se): en granskande
evidensdatabas över svensk och europeisk AI-infrastruktur. **Varje uppgift bär
källa, status och datum** — `confirmed` betyder verifierat mot publikt bevis,
`claimed` betyder att vi bara sett leverantörens eget påstående.

Speglas automatiskt från huvudpipelinen efter varje veckokörning
(måndagar ~05:00 UTC). Ändringshistoriken är append-only.

## Filer

| Fil | Innehåll |
|---|---|
| `normalized/providers.json` | **Merged truth** — det sajten visar (seed + veckoskördens korroborering) |
| `data/providers.seed.json` | Manuellt verifierad bas |
| `history/changelog.json` + `CHANGELOG.md` | Varje ändrat fält, med datum — ingen tyst redigering |
| `schema.json` | JSON Schema (draft-07) för en leverantörspost |
| `data/fx.json` | ECB-kurser (frankfurter.dev) som SEK-omräkningen använder |
| `data/popularity.json` | HuggingFace-nedladdningar (efterfrågesignal) |

Levande API: `https://infra.opensverige.se/api/data` (allt) ·
`/api/data/{id}` (en leverantör) · `/llms-full.txt` (för svarsmotorer) ·
`/feed.xml` (Atom-flöde över ändringar).

## Licens — läs avgränsningen

**CC-BY-4.0** för datasetet: vårt urval, struktur, statusmodell och berikning.
Bygg vidare fritt, med attribution ("OpenSverige AI-Infra, infra.opensverige.se").

Två viktiga avgränsningar:
1. **Enskilda fakta** (ett pris, en ort, ett org.nr) är fria och behöver ingen licens.
2. **Evidens-citaten** (`note`-/`span`-fält med korta utdrag från leverantörssidor)
   återges med stöd av citaträtten (22 § upphovsrättslagen) och omfattas **inte**
   av vår licens — de tillhör sina upphovsmän. Återanvänd dem inte fristående.

Personuppgifter (namn i ägarfält) omfattas inte av licensen som sådana;
se [integritetssidan](https://infra.opensverige.se/integritet).

## Citera

> OpenSverige AI-Infra, "{uppgift}", hämtad {datum}, https://infra.opensverige.se/leverantor/{id}#{fält}. Data: CC-BY-4.0.

Citera alltid **status och datum** tillsammans med värdet — "påstått" är inte "bekräftat".

## Rätta ett fel

Öppna ett issue här, eller posta i [Discord](https://discord.gg/ZbV4qB34um) med källa.
Principer, neutralitet och rättelsepolicy: [infra.opensverige.se/principer](https://infra.opensverige.se/principer).
