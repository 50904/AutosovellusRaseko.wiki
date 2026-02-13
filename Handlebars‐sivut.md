# Handlebars-sivut
Sovelluksen sivut on tallennettu `view`-hakemistoon. Sivuissa on HTML-dokumentin `body`-osat. `head`-osan sisältö on tallennettu
`main.handlebars`-tiedostoon, joka sijaitsee `views`-hakemiston `layouts`-alihakemistossa.

| Sivu | Tarkoitus | Dynaamisen datan avaimet |
|---|---|---|
`/` | Aloitussivu: kirjautuminen | `username`, `password`
`/main` | Hoitaa elementtien asettelun | Body
`/menu` | Hampurilaismenu | `"/diary" = Ajopäiväkirjat`, `"/filterDiary" = Ajopäiväkirjahaku`, `"/vehiclelist" = Autojen tila`, `"/diaryTax" = Verottajan tiedot`, `"/signOut" = Kirjaudu ulos`
`/vehicles` | Luettelo ajoneuvoista ja niiden tila | Tulosjoukko: `vehicleList`, Sarakkeet: `rekisterinumero`, `merkki`, `malli`, `paikkoja`, `automaatti` ja `status`.
`/vehicleDetail` | Yksittäisen ajossa olevan auton tiedot | Sarakkeet: `rekisterinumero`, `kuljettaja`, `tarkoitus`,`lähto`.
`/diary` | Kaikkien autojen ajopäiväkirjat yhdessä taulukossa | Tulosjoukko: `diaryData`. Sarakkeet ks.[tietokantadokumentaatio](url)