# Handlebars-sivut
Sovelluksen sivut on tallenettu `views`-hakemistoon. Sivussa on HTML-dokumentin `body`-osta. `head`-osan sisältö  on tallennettu `main.handlebars`-tiedostoon, joka sijaitsee `views`-hakemiston `layouts`-alihaklemistossa.

| Sivu | Tarkoitus | Dynaamisen datan avaimet |
|---|---|---|
`/` | Aloitussivu: kirjautuminen | `username`, `password`
`/diaryTax` | Ajoneuvojen tiedot verottajalle | Tiedot: `rekisterinumero`, `lainaus`, `palautus`, `hetu`, `etunimi`, `sukunimi`, `tarkoitus`, `mista`, `mihin`, `km`, `mma`, `mml`, `ajossa`, `seisonnassa` |
`/filterDiary` | Ajoneuvojen filtteröinti valikko | Sisältää avainarvot: `rekisterinumero`, `tarkoitus`, `nimi`, `alkaa`, `loppuu` |
`/index` | Sisäänkirjautuminen | `user: sähköpostisi`, `password: salasanasi` |
`/invalidPassword` | Virheellinen salasana | `Palaa takaisin kirjautumissivulle, jos olet unohtanut salasanasi, saat sen opettajaltasi`
`/invalidUserName` | Virheellinen käyttäjäätunnus | `Sähköpostia ei löydy, tarkista kirjoitusasu` |
`/notAuthorized` | Ei oikeuksia tämän sivun käyttämiseen | `Sovelluksessa on erilaisia käyttäjärooleja eri käyttäjäryhmille. Käyttäjätunnuksesi ei anna oikeutta käyttää kaikkia sivuja` |
`/notSignedIn` | Et ole kirjautunut sisään | `Sovelluksen käyttäminen vaatii tunnistautumisen` |
`/signOutError` | Vanhentunut istunto | `istunnon kesto on 30minuuttia`|
`/signOutSuccess` | Onnistunut uloskirjatuminen | `Olet kirjautunut ulos ajoneuvohallintasovelluksesta`|
`/filteredDiary` | Hakuehdot täyttävät ajot | Sisältää avainarvot: `rekisterinumero`, `nimi`, `tarkoitus`, `otettu`, `palautettu` |
`/vehicleList` | Luettelo ajoneovoista ja niiden tila | Tulosjoukko: `vehicleList`. Sarakkeet: `rekisterinumero`, `merkki`, `malli`, `paikkoja`, `automaatti` ja `status`.
`/vehicleDetail` | Yksittäisen ajossa olevan auton tiedot | Sarakkeet: `rekisterinumero`. `kuljettaja`, `tarkoitus`, `otto`.
`/diary` | Kaikkien autojen ajopäiväkirjat yhdessä taulukossa | Tulosjoukko: `diaryData`. Sarakkeet ks. [tietokantadokumentaatio](https://github.com/TiViOpetus/Autolainaus_hallinta/wiki/Yll%C3%A4pit%C3%A4jille#ajop%C3%A4iv%C3%A4kirja)

## VehicleList
![alt](https://github.com/50904/AutosovellusRaseko/blob/development/docs/Pictures/vehicleslist.png)