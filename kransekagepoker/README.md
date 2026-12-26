# Kransekagepoker

Et dansk nytårsspil for 3-8 spillere på hver sin telefon. Alle byder jetoner ud fra et emne og et hint og løser så opgaven: talquiz, 2026 eller fantasi, sære ord, mime, dueller, prøver, afstemninger om hinanden eller en tidslinje over 2026.

Spil det her: https://chrisfromfald.github.io/julequiz/kransekagepoker/

1. Én åbner siden og trykker "Start et nyt spil".
2. De andre scanner QR-koden og skriver deres navn. Intet login.
3. Én er quizmaster og vælger varighed, tempo, opgaver og kategorier.

Telefonerne taler sammen via en gratis, offentlig beskedserver (MQTT over WebSocket) med to reserveservere. Beskederne er krypteret med koden i linket, så kun dem med linket kan læse dem.

Spørgsmålene ligger som lister i `index.html`: `FACTS`, `TF`, `WORDS`, `WHO`, `LIVE`, `DUEL`, `MIME`, `ALL` og `DECKS`.
