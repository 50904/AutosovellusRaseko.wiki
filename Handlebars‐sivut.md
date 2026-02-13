# Handlebars-sivut
Sovelluksen sivut on tallennettu `view`-hakemistoon. Sivuissa on HTML-dokumentin `body`-osat. `head`-osan sisältö on tallennettu
`main.handlebars`-tiedostoon, joka sijaitsee `views`-hakemiston `layouts`-alihakemistossa.

| Sivu | Tarkoitus | Dynaamisen datan avaimet |
|---|---|---|
`/` | Aloitussivu: kirjautuminen | `username`, `password`
`/main` | Hoitaa elementtien asettelun | `{{{body}}}`
`/menu` | Hampurilaismenu | `"/diary" = Ajopäiväkirjat`, `"/filterDiary" = Ajopäiväkirjahaku`, `"/vehiclelist" = Autojen tila`, `"/diaryTax" = Verottajan tiedot`, `"/signOut" = Kirjaudu ulos`
`/diary` | Kaikkien autojen ajopäiväkirjat yhdessä taulukossa | Tulosjoukko: `diaryData`. Sarakkeet ks.[tietokantadokumentaatio](url)
`/diaryTax`| Ajotiedot verottajalle | `Auto = rekisterinumero`, `Otettu = lainaus`, `Palautettu = palautus`, `Hetu = hetu`, `Etunimi = etunimi`, `Sukunimi = sukunimi`, `Tarkoitus = tarkoitus`, `Mistä = mista`, `Mihin = mihin`, `km = km`, `MM alussa = mma`, `MM lopussa = mml`, `Ajossa = ajossa`, `Seisonnassa = seisonnassa`.
`filterdiary` | Ajopäiväkirjan suodattaminen | `Rekisteri`, `Ajontarkoitus`, `Kuljettaja`, `Alkaen`, `Päättyen` 
`filteredDiary` | Hakuehdot täyttävät ajot | `Rekisterinumero`, `Nimi`, `Tarkoitus`, `Otettu`, `Palutettu` 
`index` | Sivu sisäänkirjatumiseen | `Sähköpostiosoite`, `Salasana`
`invalidPassword` | Salasana virheellinen | `Palaa takaisin kirjautumissivulle, jos olet unohtanut salasanasi, saat sen opettajaltasi`, `Kirjaudu`
`invalidUserName` | Käyttäjätunnus virheellinen | `Virheellinen käyttäjätunnus`, `Sägköpostia ei löydy, tarkista kirjoitusasu`, `Kirjaudu`
`notAuthorized` | Ei oikeuksia tämän sivun käyttöön | `Sinulla ei ole oikeuksia tämän sivun käyttämiseen`
`notSignedIn` | Et ole kirjautunut sisään | `Sovelluksen käyttäminen vaatii tunnistautumista`, `Kirjaudu sisään sähköpostiosoitteellasi`, `Kirjaudu`
`signOutError` | Et ole kirjautunut tai istuntosi on vanhentunut | `Jos haluat vielä jatkaa sovelluksen käyttöä, kirjaudu uudelleen`, `Kirjaudu`
`signOutSuccess` | Ulos kirjautuminen onnistui | `Olet kirjautunut ulos ajoneuvohallintasovelluksesta`, `Kiitos käynnistä, tervetuloa uudelleen`, `Kirjaudu uudelleen`
`/vehicleDetails` | Yksittäisen ajossa olevan auton tiedot | Sarakkeet: `rekisterinumero`, `kuljettaja`, `tarkoitus`,`lähto`.
`/vehicleDiary` | Auton kaikki ajot | `Nimi`, `Tarkoitus`, `Otettu`, `Palautettu`
`/vehiclelist` | Auto lista | `Rekisterinumero`, `Status`, `Merkki`, `Malli`, `Henkilömäärä`, `Automaattivaihteet`, `Manuaalivaihteet`
`/vehiclePosition` | Auton sijainti | `Auton tiedot ja sijainti kartalla`
`/vehicles` | Luettelo ajoneuvoista ja niiden tila | Tulosjoukko: `vehicleList`, Sarakkeet: `rekisterinumero`, `merkki`, `malli`, `paikkoja`, `automaatti` ja `status`.

