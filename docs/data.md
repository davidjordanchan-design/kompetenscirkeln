# Data: källor, schema, matchning och kvalitet

## Flöde

```
JobTech-API:er ──(pipeline/hamta.py)──> data/dataset.json (+ data/raw/radata.json.gz, bara lokalt)
data/dataset.json ──(web/build.py)──> web/index.html, web/artifact.html
radata.json.gz ──(pipeline/recompute.py)──> data/dataset.json   # omräkning utan nät
```

Sedan 10 nov 2026 hämtas alla 21 yrkesområden: 400 yrkesgrupper, 2 105 yrken, 6 752 kompetenser och cirka 43 000 annonser.

Den första körningen (9 nov 2026, bara Data/IT) omfattade:

- Data/IT med 12 yrkesgrupper och 67 yrken;
- 2 808 IT-annonser;
- 1 824 annonser i 8 närliggande yrkesgrupper utanför IT, som kom med via utbytbarhet;
- Yrkesbarometern omgång 2026-1 för alla 21 län.

## data/dataset.json (det sidan läser)

| Fält | Innehåll |
|---|---|
| `meta` | `field`, `generated`, `barometerOmgang`, `adsAnalyzed`, `adsInField`, `method`, `sources` (tas bort när sidan byggs; antal och datum skrivs in i sidans text) |
| `fields[]` | `id`, `label` för varje yrkesområde |
| `groups[]` | `id`, `label`, `ssyk` (SSYK-4), `fieldId`, `external` (bara vid hämtning av ett enda område), `adCount`, `adsAnalyzed` |
| `occupations[]` | `id`, `label`, `groupId`, `substitutes[]`, `adCount`, `external` |
| `skills[]` | `id`, `label` (rensat visningsnamn), `headline` (kompetensrubrik). Bara kompetenser som finns i någon profil (cirka 2 200). Egna tillägg har id som börjar på `x_` |
| `groupSkills{groupId: [{skillId, share}]}` | topp 40 kompetenser per yrkesgrupp, andel annonser (≥ 0,02) |
| `occSkills{occId: [{skillId, share}]}` | samma sak per yrkesbenämning, bara för yrken med ≥ 15 annonser |
| `regulated{occId: [skillId]}` | behörigheter som regleras i lag (legitimation, specialistbevis med flera), ur Arbetsförmedlingens datamängd Kompetensväljaren. 109 yrken, nästan alla inom vård |
| `transitions{occId: [occId]}` | yrken som både liknar yrket och är statistiska yrkesövergångar, ur datamängden Närliggande yrken (med och utan yrken i samma yrkesgrupp). 1 050 yrken, högst cirka 15 per yrke |
| `barometer{ssyk: {lan: {jobbmojligheter, rekrytering, prognos}}}` | `lan` är länskoden, där `"00"` = riket |

Profilen för ett yrke tas från `occSkills[occId]` om den finns, annars från `groupSkills[groupId]`.

## data/raw/radata.json.gz

Fälten är `field`, `fields`, `fetched`, `groups`, `skills` (hela kompetenslistan med alternativa och dolda etiketter; äldre filer har `skillsByGroup`), `ads[]`, `barometerRows` och `occupations`.

Varje post i `ads[]` har `id`, `published`, `region`, `occupationId`, `text` (≤ 6 000 tecken), `skillIds` och `groupId`.

Annonstexten är extern och opålitlig data.

## Ersatta yrkesbenämningar (sedan december 2026)

Många annonser i Platsbanken är märkta med en yrkesbenämning som taxonomin sedan har ersatt: 27 % av annonserna den 10 november 2026 och 33 % den 1 december (14 311 av 43 143). De räknades förut bara till yrkesgruppen och aldrig till något yrke. `fetch_replacements` i `hamta.py` hämtar taxonomins ersatta benämningar (`deprecated`, `replaced_by`), och `reassign` för över annonsen till efterträdaren när den är exakt en, även i flera led, och flyttar den till efterträdarens yrkesgrupp. Ursprungligt id sparas i annonsens `occupationIdOrig`. Misslyckas uppslaget räknas annonserna som förut.

Den 1 december gick 10 421 annonser att föra över. 3 890 gick inte, eftersom benämningen delats upp på flera (Specialistläkare på 18, Forskarassistent på 11). Yrken med egen profil (minst 15 annonser) blev 427 i stället för cirka 330.

Samma dag bytte Arbetsförmedlingen ut 121 yrkesbenämningar (2 105 blev 2 027 yrken). Backend-utvecklare, Fullstack-utvecklare och Mjukvaruutvecklare blev Systemutvecklare. Sidans exempel på första skärmen tar därför det första av Backend-utvecklare, Systemutvecklare och Ekonomiassistent som finns i datan, och rubriken i exempelfönstret fylls ur datan.

## Matchning av kompetenser i annonstext (pipeline/kompetens.py)

1. Tokenisera på `[A-Za-zÅÄÖåäö…0-9#+.]+` och bilda 1–4-gram, både i originalform och i gemener.
2. Termerna för en kompetens är:
   - den egna etiketten, men bara om den inte innehåller "/";
   - alternativa och dolda etiketter. En etikett med komma används som hel fras, utom när första delen är samma som den egna etiketten.
3. Förkortningar matchas skiftlägeskänsligt. Det gäller termer på högst 3 tecken, och termer i versaler på högst 6 tecken.
4. Stopplistan innehåller Vi, Access, Progress, Client, Server, Logic, MOST, Ada, Management, Nätverk, Arbetsmiljö, E-post, Friskvård, Research, Source, Hälso- och sjukvård, Ledningssystem, Office, Go, Basic, Swift, Design, Sales, Support, Service och Teams.
5. Kompetenser med samma visningsnamn slås ihop till ett id. Visningsnamnet är etiketten före första kommatecknet, med ersättningarna CI → CI/CD, Node → Node.js, Amazon Web Services → AWS och Google Cloud Platform → Google Cloud.
6. Varje annons matchas mot **alla** kompetenser. Annonsens egna `skillIds` räknas också.
7. Andelen är antalet annonser med träff delat med antalet annonser. Konstanterna är `TOP_SKILLS = 40`, `MIN_SHARE = 0.02` och `MIN_OCC_ADS = 15`. Lika andelar sorteras på id, så att resultatet blir deterministiskt.

8. Egna tillägg och synonymer läses ur `pipeline/tillagg.json`. Termerna där är handgranskade och går förbi stopplistan. Termer i `cs` matchas skiftlägeskänsligt (React, Spark, SAFe).

9. Stoppord utöver punkt 4 läses ur `stopp` i `tillagg.json`. Meningar som matchar något uttryck i `standardfraser` tas bort innan matchningen.

## Arbetsförmedlingens härledda datamängder

Hämtas i `fetch_af_extras` (`hamta.py`) från GitLab, senaste taxonomiversion (`t31` i november 2026). Båda är licensierade CC0.

- **Kompetensväljaren** (`arbetsformedlingen/taxonomy-dev/backend/kompetensvaljaren`): bara `regulated_skills` används. Lärarlegitimation och liknande finns inte med i datamängden, så de märks inte som krav.
- **Närliggande yrken** (`.../narliggande-yrken`): filerna `narliggande-yrken.json` och `narliggande-yrken-gyr.json` slås ihop.

Misslyckas hämtningen behålls förra veckans värden. Sidan använder dem så här: ett yrke som kräver en behörighet användaren saknar märks "kräver behörighet" och rangordnas 15 procentenheter lägre, en vanlig övergång ritas som ett stråk med rörliga punkter från "Du" till yrket och rangordnas 12 procentenheter högre. Procenttalet som visas ändras inte.

Lediga jobb finns inte i datafilen. Sidan hämtar dem från JobSearch (`occupation-name`, `region`) först när användaren trycker på knappen.

## Granskning 10 nov 2026 (Claude)

Underlag: de 560 vanligaste kompetensträffarna i alla annonser och de fyra största yrkena i varje yrkesområde.

- **Allmänna ord dominerade.** Svenska fanns i 54 % av annonserna, Utbildning i 36 %, Engelska i 23 %, Miljö i 21 % och Kollektivavtal i 21 %. De och ett sjuttiotal liknande ord är nu stoppord: förmåner (Försäkringar, Företagshälsovård), allmänna meriter (Examen, Intyg, Certifikat) och ord med annan vardaglig betydelse (Mark, Balans, Post, Bild, Regi, Amanda, Julia).
- **Standardfraser.** PR och Marknadsföring låg på 15–20 % för förskollärare och elevassistenter, på grund av meningen om att man undanber sig säljare. Sådana meningar räknas inte längre, och inte heller meningar om AI i rekryteringen eller mångfaldspolicy.
- **Ser rimligt ut efteråt:** Redovisningsekonom (Redovisning 84 %, Bokslut 50 %), VVS-montör (VVS 87 %), Undersköterska hemtjänst (Hemtjänst 71 %, Omvårdnad 40 %), Distributionsförare (Distribution 47 %, ADR 40 %), Socialsekreterare (Socionomexamen 75 %).
- **Kvarstår:**
  - Service- och restaurangyrken nämner få kompetenser (Restaurangbiträde: högst 8 %). Sidan markerar dem som svag profil.
  - Arbetsplatser räknas som kompetenser i vården (Vårdavdelning, Vårdcentral).
  - Arbetsgivares standardtexter slår igenom i små yrken (Kriminalvårdare: Kriminologi, Juridik, Eget företagande kring 65 %).
  - DBT i taxonomin är terapiformen, men träffar också dataverktyget dbt skrivet med versaler.
  - Engelska annonser ger enstaka felträffar (Windows för fönsterputsare).
  - 5 yrkesgrupper har inga annonser, och 12 yrken saknar därför profil och går inte att välja.

Granskningen är gjord utan sakkunskap om varje yrke och ersätter inte vägledarnas.

## Kända kvalitetsproblem

| Problem | Effekt | Förslag |
|---|---|---|
| "AI" i 25–70 % av annonserna, ofta i företagsbeskrivningen | Drar upp likheten mellan alla IT-yrken | Räkna inte träffar i "Om oss"-stycken, eller nedvikta allmänna termer (idf) |
| Få annonser: Supporttekniker IT (18), Testledare/QA lead (18), Säkerhetsadministratör (19) | Osäkra profiler | Åtgärdat delvis: kortet visar "Osäker profil" under 25 annonser. Kvar: slå ihop med gruppen eller använd historiska annonser |
| Mjuka kompetenser och omskrivningar | Missas av ordmatchningen | JobAd Enrichments (JobTech) |
| Kubernetes med flera saknas i taxonomins kompetenslista | Syntes inte trots att de är vanliga | Åtgärdat med `pipeline/tillagg.json` (27 tillägg, 3 synonymer). Listan bör granskas och stämmas av med JobTech |
| "ML" i taxonomin är programspråket ML, men träffarna gäller maskininlärning | Visas som egen kompetens bredvid Machine learning | Slå ihop med Machine learning via `tillagg.json` |
| JobSearch ger max 2 000 träffar per sökning | Stora grupper blir ett stickprov | Historiska annonser eller fler filter (region, datum) |
| Utbytbarheten är grov (75/25) och ibland oväntad | Externa yrken kan bli konstiga | Använd den bara för att ta med kandidater. Rangordningen görs efter kompetensöverlapp |
| Taxonomin och barometern ändras från december 2026 | Hämtningen kan gå sönder | Versionshantera taxonomin och stäm av med JobTech |
