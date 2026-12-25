# portfolio-smm

# Portfolio — Giada Vicentini

Sito statico pubblicabile con GitHub Pages. `index.html` è la Home e deve restare nella cartella principale del repository.

## Struttura

```text
.
├── index.html
├── progetti.html
├── profilo.html
├── fenix.html
├── villa.html
├── assets/
│   ├── css/style.css
│   ├── images/giada-vicentini.jpg
│   └── documents/cv-giada-vicentini.pdf
└── media/videos/
    ├── fenix/fenix-01.mp4
    └── villa/villa-01.mp4
```

## Aggiungere i video

Metti i video Fenix in `media/videos/fenix/` e quelli della Villa in `media/videos/villa/`. Le pagine attuali puntano ai nomi `fenix-01.mp4` fino a `fenix-06.mp4` e `villa-01.mp4` fino a `villa-06.mp4`. Puoi sostituire i segnaposto oppure aggiungere card in `fenix.html` e `villa.html`, aggiornando il percorso `src` e titolo/descrizione.

Esempio:

```html
<video controls playsinline preload="metadata" src="media/videos/fenix/fenix-01.mp4"></video>
```

## Foto e CV

Aggiungi la foto come `assets/images/giada-vicentini.jpg` e il CV come `assets/documents/cv-giada-vicentini.pdf`. Puoi cambiare i nomi, aggiornando i relativi percorsi in `profilo.html`.
