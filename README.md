# Costantini – Realtà Aumentata (MindAR)

Carica TUTTI questi file nella radice del repository GitHub (nessuna cartella):
index.html, targets.mind, logocostantini.png, icim9001.png, icim14001.png, apave.png, fb.png, ig.png, in.png, yt.png

Poi: Settings › Pages › Deploy from a branch › main / (root) › Save.
Il QR code deve puntare a https://TUONOME.github.io/NOME-REPOSITORY/

| Inquadri la pagina | Appare in AR | Al tocco |
|---|---|---|
| Scritta COSTANTINI | logo Costantini | costantini1962.it (dentro la pagina, con bottone rosso) |
| Loghi in alto | ICIM 9001, ICIM 14001, Apave (tap unico) | pagina certificazioni (con bottone rosso) |
| Icone in basso | Facebook, Instagram, LinkedIn, YouTube | app / nuova scheda |

## Sfondo nero "liquid glass"
Quando la pagina viene riconosciuta, sotto tutti i loghi compare uno sfondo a tutto schermo:
nero scuro a sinistra che sfuma verso destra, con la foto sfocata come dietro un vetro.
Si regola in `index.html`, blocco `BACKDROP` (`left`, `right`, `blur`; `on: false` per spegnerlo).
Il logo COSTANTINI e l'icona LinkedIn vengono mostrati in bianco per restare leggibili sul nero.
