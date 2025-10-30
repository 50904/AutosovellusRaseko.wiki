# Tyylimääritykset

Sovelluksen tyylit on määritelty tiedostossa `styles.css`. Se Sijaitsee `public`-hakemistossa. Käytettävä tyylitiedosto on määritelty `main.handlebars`-tiedostossa, joka on tallenettu hakemistoon `views/layouts`.

## Sivuston värit
Sivujen elementeissä käytetään Rasekon graafisen ohjeistuksen mukaisia värejä.

![Rasekon värit](https://github.com/50904/AutosovellusRaseko/blob/development/docs/Pictures/RasekoColors.png)

## CSS-luokat
Tyylienmäärityksissä käytettävät luokat ilmenevät seuraavasta taulukosta.

| Luokka | Käyttötarkoitus |
|---|---|
`.container` | Yleinen määritys yksittäisen auton tms. tietojen esittämiseen sivulla: koko ja marginaalit
`.card-group` | Autokorttien ryhmä: float, välit ja marginaalit
`.card-ajossa` | Autokortin muotoilut (ajossa): float, värit, välit, ja marginaalit
`.card-vapaana` | Autokortin muotoilut (vapaana): float, värit, välit, ja marginaalit
`.vehicle-Image` | Auton kuvan skaalaus ja reunat
`.card-body` | Autokortin marginaalit
`.card-title`| Autokortin otsikon asetukset
`.card-text` | Autokortin leipätekstin asetukset
`.ajossa-btn`| Autokortin (ajossa) linkkinä toteutetun painkkeen asetukset
`.vapaana-btn` | Autokortin (vapaana) linkkinä toteutetun painkkeen asetukset

## Mediakyselyt
Koko sivua koskeva mediakysely määrittelee alle 600px leveiden näyttöjen toiminnan. Kyselyssä säädetään sivun pääkontainerin koko. Esimerkiksi autojen tilasivulla `vehiclelist.handlebars` määritellään `.card-group`-elementin leveydeksi koko näytön leveys:

```CSS
@media (min-width: 600px) {
    .card-group {
        width: 100%;
    } 
}
```

## Luokkien dynaaminen nvalinta
Handlebars-tiedostossa voidaan valita elemenin luokka dynaamisesit sivun renderöitidatan perusteella. Tästä syystä osa luokkien nimistä on suomeksi. Tietokannasta saaatavan suomenkielisen tidon perusteella valitaan sopuva luokka tiedon näyttämiseen. Seuraavassa esimekissä on `vehiclelist.handlebars`-toedostossa tehtyjä tyyliasetksia:

```handlebars
<body>
    <div class="card-group">
        {{#each vehicleList}}
        <div class="card"><img class="vehicle-image" src="/images/{{rekisterinumero}}.png" />
            <div class="card-body">
                <h4 class="card-title">{{rekisterinumero}}  <br>on {{status}}</h4>
                <p class="card-text">{{merkki}} {{malli}}<br />henkilömäärä {{henkilomaara}}<br />automaatti {{automaatti}}</p>
                <button class="{{status}}" type="button">Näytä</button>
            </div>
        </div>
        {{/each}}
    </div>
</body>
```

Esimerkissä ajoneuvon tila, joka on luettavissa `{{status}}`-muuttujasta, valitsee oikean tyylin luokan, kuten `.card-ajossa` tai `.card-vapaana` tai painkkeen tyylin `.ajossa-btn` tai `vapaana-btn`.

> ⚠️ Pinikkeet on toteutettu hyperlinkeinä, jotka muotoillaan näyttämään painikkeilta. Koodissa on linkki on määritelty seuraavasti:  `<a class="{{status}}-btn" href="http://localhost:8080/vehicleDetail?register={{rekisterinumero}}">Näytä</a>`. Siinä sivun oisoite viittaa paikalliseen koneeseen. Tätä ei voi käyttää tuotantoympäristössä. URL-osoitteen pitää viitata todelliseen palvelimeen sen DNS-nimellä.