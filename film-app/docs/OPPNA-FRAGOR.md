# Öppna frågor

Svara på dessa innan kodning börjar. Min rekommendation står först i varje punkt.

## 1. Plattform och var datan sparas

- **Rekommendation:** Webbapp (PWA) som funkar på både mobil och dator, där dina val sparas i
  webbläsaren och en liten serverless-proxy hanterar API-nycklarna.
- Alternativ: ren lokal app utan server (enklast, men ingen synk mellan enheter), eller en
  riktig molndatabas (synk mellan enheter, men mer att bygga och drifta).
- **Fråga:** Vill du kunna använda appen på både mobil och dator med samma data?

## 2. När visas stjärnbetyget?

Du skrev att stjärnsystemet visas när jag ger ett av valen.
- **Rekommendation:** Visa det för ✅ gillade, ❌ ogillade och ⭐ favoriter, inte för ❓ vill se.
- **Fråga:** Stämmer det, eller ska det visas för alla fyra?

## 3. Hur hänger valen ihop?

- **Rekommendation:** ✅, ❓ och ❌ utesluter varandra (en titel är antingen gillad, vill se eller
  ogillad). ⭐ är en oberoende flagga som kan kombineras med ✅ eller ❌.
- **Fråga:** Räknas en titel som bara är ⭐ som "sedd"? Kan en titel vara både ⭐ och ❓?

## 4. Vad ska "Sett" innehålla?

- **Rekommendation:** Allt med ✅ eller ❌ (och ⭐ om den inte också är ❓).
- **Fråga:** Vill du ha en egen "Sedd"-markering utan att ta ställning, till exempel en titel du
  sett men inte vill betygsätta?

## 5. Serier

- Räcker det att behandla en serie som en enda titel i första versionen?
- Ska man senare kunna markera säsonger eller avsnitt?

## 6. Språk

- Ska titlar och sammanfattningar vara på svenska när det finns, annars engelska?
- Appens eget språk: svenska?

## 7. Betyg från IMDb och Rotten Tomatoes

- Är det okej att betygen kommer via OMDb (se DATAKALLOR), med risken att Rotten Tomatoes
  saknas för vissa titlar?
- Ska betygen uppdateras automatiskt eller bara när du öppnar en titel?

## 8. Repo

- Ska projektet ligga kvar i den här mappen i `SecretSanta`, eller flyttas till ett eget repo?
