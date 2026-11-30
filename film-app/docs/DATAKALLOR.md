# Datakällor

Det svåra i projektet är datan. **Varken IMDb eller Rotten Tomatoes har ett öppet, gratis API
för appar.** Därför delas jobbet mellan flera källor. Uppgifterna nedan kommer från allmän kännedom
och bör verifieras mot respektive tjänsts aktuella villkor innan bygget börjar.

## Förslag: TMDB + OMDb

| Behov | Källa | Kommentar |
|---|---|---|
| Sök titel | **TMDB** | Gratis nyckel för icke-kommersiellt bruk. Bra sökning, även svenska titlar. |
| Poster | **TMDB** | Officiella bilder via TMDB:s bild-URL. |
| Sammanfattning | **TMDB** (`overview`) | Finns på svenska och engelska. IMDb:s egen sammanfattning kan inte hämtas lagligt via API. |
| Skådespelare + miniatyr | **TMDB** (`credits`) | Namn, roll och profilbild per skådespelare. |
| IMDb-betyg | **OMDb** | Slås upp via `imdbId` som TMDB ger. |
| Rotten Tomatoes-betyg | **OMDb** | Kommer med i OMDb:s svar när det finns. Kan saknas för vissa titlar. |

Flöde: sök i TMDB → hämta detaljer och `imdb_id` → slå upp betyg i OMDb → spara i cache.

## Alternativ och varför de är sämre

- **IMDb direkt:** Officiellt API är betalt och kommersiellt (via AWS Data Exchange). IMDb har
  gratis datafiler med betyg, men utan poster, skådespelarbilder eller sammanfattning, och bara
  för icke-kommersiellt bruk.
- **Rotten Tomatoes direkt:** Inget publikt API. Skrapa inte sidan: det bryter mot deras villkor.
- **Skrapning av IMDb/RT:** Avråds. Bryter mot villkor och går sönder när sidorna ändras.

## Att verifiera innan bygget

1. **OMDb:s gratisnivå:** begränsning per dag. Räcker det för en personlig app med cache?
2. **Rotten Tomatoes via OMDb:** hur ofta saknas värdet, och är det okej att visa det i appen?
3. **TMDB:s villkor:** kräver att man anger TMDB som källa i appen.
4. **Visa IMDb/RT-logotyper:** får man använda deras loggor, eller räcker text som "IMDb 8,1"?

## API-nycklar

API-nycklar får inte ligga i frontend-kod som publiceras. Alternativ:
- **Liten egen proxy** (serverless-funktion) som håller nycklarna och anropar TMDB/OMDb.
- **Lokal app** där nycklarna ligger i en lokal config-fil som inte checkas in (`.env`).

Se OPPNA-FRAGOR (fråga 1) för kopplingen till val av plattform.

## Cache

Betyg och bilder ändras sällan. Spara hämtad data lokalt och uppdatera t.ex. högst en gång per
vecka. Det sparar API-anrop och gör appen snabb och användbar utan nät.
