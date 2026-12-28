# Szentírás – időzített igevers

Node.js/Express szolgáltatás, amely ciklikusan ad vissza igeverseket a Szentírás.eu REST API-ból.

## Funkciók

- `GET /verse` a következő elem JSON-válaszát adja.
- A kliensoldali időzítést az `index_2.0.html` vezérli.
- A ciklus aktuális indexét a `log.json` tárolja.

## Követelmények

Node.js, npm, valamint Szentírás.eu API-kulcs.

## Telepítés és futtatás

```bash
npm install express cors axios
export SZENTIRAS_API_KEY="..."
node app.js
```

A port a `PORT` változóval állítható. A program az API-kulcsot `X-API-Key` fejlécben küldi.

## Fájlok

- `data.json` – igevers-hivatkozások
- `log.json` – utolsó index
- `index_2.0.html` – megjelenítés és időzítés
- `app.js` – HTTP-szolgáltatás

## Ellenőrzés

```bash
node --check app.js
```

A bibliai szöveget a Szentírás.eu szolgáltatja.