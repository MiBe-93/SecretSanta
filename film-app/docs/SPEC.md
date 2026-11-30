# Specifikation (utkast 1)

## Syfte

Hålla koll på filmer och serier jag har sett eller vill se, med egna betyg och listor, och med
officiellt material (poster, skådespelare, IMDb/Rotten Tomatoes-betyg) hämtat automatiskt.

## Vyer / listor

1. **Sök**: sök upp filmer och serier och lägg till dem i listorna.
2. **Vill se**: allt markerat med gult frågetecken.
3. **Sett**: allt jag har sett (gillat, ogillat eller favorit).
4. **Favoriter**: allt markerat med gul stjärna.

Alla vyer använder samma kort.

## Kortet

Uppifrån och ned:

1. **Rad med fyra symboler** (klickbara, ovanför innehållet):
   | Symbol | Betydelse | Sparas som |
   |---|---|---|
   | ⭐ Gul stjärna | Favorit | läggs i Favoriter |
   | ✅ Grön checkmark | Jag gillar den | status `liked` |
   | ❓ Gult frågetecken | Vill se | status `want` |
   | ❌ Rött kryss | Inte bra | status `disliked` |
2. **Officiell poster**
3. **Titel** (med år) och **underrubrik**: sammanfattning
4. **Betyg**: IMDb och Rotten Tomatoes
5. **Skådespelare**: namn med miniatyrbild
6. **Mitt betyg**: stjärnor 0–5, halva steg (t.ex. 3,5)

Symbolerna ska visa tydligt på kortet vilket val jag har gjort (t.ex. fylld/ifylld symbol, och en
färgad ram eller märke så man ser det direkt i en lista).

## Mitt stjärnbetyg

- När jag sätter ett val (se fråga 2 i OPPNA-FRAGOR) visas ett stjärnsystem.
- Skala 0–5 i steg om 0,5 (alltså 11 värden: 0, 0.5, … 5).
- Går att ändra eller ta bort i efterhand.

## Datamodell (förslag)

```
Title
  id            intern id
  tmdbId        id hos TMDB (källa för söktäckning och bilder)
  imdbId        t.ex. "tt0111161" (nyckel för betyg)
  type          "movie" | "series"
  title, year, overview, posterUrl
  cast[]        { name, character, photoUrl }
  ratings       { imdb, rottenTomatoes, fetchedAt }   // cachas, uppdateras sällan

UserEntry (mitt val per titel)
  titleId
  status        "want" | "liked" | "disliked" | null
  favorite      true | false                          // stjärnan, oberoende av status
  rating        0..5 i steg om 0.5 | null
  updatedAt
```

Listorna blir filter på `UserEntry`:
- Vill se: `status = want`
- Sett: `status in (liked, disliked)` (och ev. favoriter, se fråga 3)
- Favoriter: `favorite = true`

## Utanför första versionen

- Inloggning och flera användare
- Kommentarer, taggar och egna listor
- Statistik (antal sedda, snittbetyg, genrer)
- Serier per säsong eller avsnitt
- Streamingtillgänglighet (var titeln finns att se)
- Import från IMDb/Letterboxd-export
