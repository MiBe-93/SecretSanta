# Film- & serielogg (arbetsnamn)

En personlig app för att logga allt man sett och vill se. Varje titel visas som ett kort med
officiell poster, titel, sammanfattning, skådespelare och betyg från IMDb och Rotten Tomatoes.
Du markerar själv titlar med fyra symboler och sätter ett eget stjärnbetyg (0–5, halva steg).

> **Status: planering.** Ingen kod är skriven ännu. Mappen innehåller bara specifikation och
> öppna frågor, så att design och tekniska val kan slipas innan bygget börjar.

## Innehåll

| Fil | Vad den handlar om |
|---|---|
| [docs/SPEC.md](docs/SPEC.md) | Vad appen ska göra: kort, symboler, stjärnbetyg, listor, datamodell |
| [docs/DATAKALLOR.md](docs/DATAKALLOR.md) | Hur poster, skådespelare, sammanfattning och betyg hämtas (TMDB, OMDb, IMDb, Rotten Tomatoes) |
| [docs/DESIGN.md](docs/DESIGN.md) | Plats för designförslag, skisser och designbeslut |
| [docs/OPPNA-FRAGOR.md](docs/OPPNA-FRAGOR.md) | Beslut som behövs innan kodning |

## Nästa steg

1. Gå igenom [OPPNA-FRAGOR.md](docs/OPPNA-FRAGOR.md) och bestäm plattform (webbapp, mobilapp) och var datan sparas.
2. Lägg in designförslag i [docs/DESIGN.md](docs/DESIGN.md) (skisser, färger, korttyper).
3. Skaffa API-nycklar (se DATAKALLOR) och testa ett par uppslag för hand.
4. Först därefter: skapa kodstruktur och bygg första versionen (sök → kort → symboler → listor).

## Om mappen

Mappen ligger i repot `SecretSanta` för att det är det repo sessionen hade tillgång till. Den är helt
fristående från Secret Santa-sidan (`docs/`). Vill du ha ett eget repo, flytta hela `film-app/` dit.
