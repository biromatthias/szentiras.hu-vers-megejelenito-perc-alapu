Szentírás időzített igevers

Node.js/Express szolgáltatás, amely ciklikusan jelenít meg igeverseket a Szentírás.eu REST API segítségével.

Követelmények: Node.js 18+, express, cors, axios és Szentírás.eu API-kulcs.

Futtatás:
export SZENTIRAS_API_KEY="..."
node app.js

A PORT változóval állítható a port. A hivatkozások a data.json, az index a log.json fájlban található. A GET /verse JSON választ ad, az időzítés az index_2.0.html fájlban van. Ellenőrzés: node --check app.js.

A bibliai szöveget a Szentírás.eu szolgáltatja.