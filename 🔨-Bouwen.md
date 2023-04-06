In de bouwfase ben ik begonnen door een nieuwe route aan te maken naar de index.ejs, voor de categorieën en de producten. Ik kon niet twee keer een route aanmaken apart voor categorieën en producten want dan kreeg ik een error, omdat de eerstvolgende lijn code werd getoond op de website. Met Krijn samen ben ik uiteindelijk tot een oplossing gekomen om categorieën en notities in 1 route te zetten. Dit heb ik als volgt gedaan:

Wat hieronder gebeurt, is dat door de `fetchJson` 2x data wordt gehaald van de api en wordt getoond naar index.ejs. De notities worden vanuit Pepijns account gedaan en moet dan ook vanuit zijn account van de api gelezen worden. Dit heb ik gedaan door de ID van Pepijn te gebruiken en achter de url te plaatsen. Hierdoor krijg je Pepijn zijn notities te zien.
```js
// Maak een route naar de index.ejs voor categorieën en voor notities
server.get("/", (request, response) => {
    let categoriesUrl = url + "/categories";
    // let productenUrl = url + "/producten";

    fetchJson(categoriesUrl).then((data1) => {
        const baseUrl = "https://api.vinimini.fdnd.nl/api/v1/";
        const pepijnId = "notities?id=clemozv3c3eod0bunahh71sx7";
        const url = `${baseUrl}${pepijnId}`;

        fetchJson(url).then((data2) => {
            response.render("index", { categories: data1.categories, notities: data2.notities });
        });
    });
});
```

Als volgt voor het `POSTEN` heb ik gebruik gemaakt van nieuwe code. Hier ben ik een tijd mee bezig geweest, omdat het posten, maar niet wilde lukken (uiteindelijk lag het ook aan de api). Ik heb aan klasgenoten die ook bij Vini Mini horen gevraagd of ze me ermee konden helpen en heb ook naar hun code gekeken op GitHub. In de code hieronder wordt de afhandeling gedaan van het notitieformulier. In de api van notities had je enkele informatie wat je moest meegeven zodat de formulier verstuurd kon worden. Dit waren titel, beschrijving, datum en datum herinnering. Wanneer je 1 van deze data niet in het formulier had staan om te kunnen posten of iets niet had ingevuld, kreeg ik een error. Het was dus belangrijk om goed te kijken naar de api om te kijken welke data je moet mee geven om te kunnen posten. 

```js
// FORMULIER NOTITIE
// Stel de afhandeling van formulieren in
server.use(express.json());
server.use(express.urlencoded({ extended: true }));

server.post("/", function (req, res, next) {
    const baseurl = "https://api.vinimini.fdnd.nl/api/v1/";
    const url = `${baseurl}`;
    req.body.afgerond = false;
    req.body.persoonId = "clemozv3c3eod0bunahh71sx7";
    req.body.datum = req.body.datum + ":00Z";
    req.body.herinnering = [req.body.herinnering + ":00Z"];
    console.log(req.body);
    postJson(url + "/notities", req.body).then((data) => {
        console.log(JSON.stringify(data));
        let newNotitie = { ...req.body };

        if (data.success) {
            res.redirect("/index.ejs");
        } else {
            const errormessage = `${data.message}: Mogelijk komt dit door de slug die al bestaat.`;
            const newdata = { error: errormessage, values: newData };

            res.render("index", newdata);
        }
    });
});
```

In de code hieronder wordt ervoor gezorgd dat deze gegevens die in het formulier staan, wordt meegegeven naar de api van Vini Mini en in de database wordt gepost. 
```js
req.body.afgerond = false
  req.body.persoonId = 'clemozv3c3eod0bunahh71sx7'
  req.body.datum = req.body.datum + ':00Z';
  req.body.herinnering = [req.body.herinnering + ':00Z']
  console.log(req.body)
  postJson(url + '/notities', req.body).then((data) => {
    console.log(JSON.stringify(data))
    let newNotitie = { ... req.body }
```

In de code hieronder wordt er een class toegevoegd aan html elementen om JavaScript gemaakte componenten of animaties te laten zien. Zo kan elke gebruiker de essentiële functionaliteiten van de website nog gebruiken.
```js
// Adds a class called 'js-enabled' to show JavaScript made components on the website (animations etc.)
document.body.classList.add("js-enabled");
```