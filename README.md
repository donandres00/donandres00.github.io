# Andrea Arato · Portfolio

Sito personale realizzato come progetto finale del modulo HTML & CSS di Start2Impact.

**Sito online:** https://donandres00.github.io/
**Repository:** https://github.com/donandres00/donandres00.github.io

## Tecnologie

- **HTML5** semantico, 3 pagine in inglese + 3 in italiano
- **Sass** (sintassi SCSS) diviso in partial, compilato in `css/style.css`
- **Bootstrap 5.3** (solo il CSS, via CDN) per griglia, navbar e form
- **Flexbox** e **CSS Grid** (griglia dei progetti, card dei punti di forza, layout del CV)
- **Menu sticky** su desktop e mobile (`.sticky-top`)
- **Menu mobile solo in CSS**: checkbox nascosto + selettore `:checked`, nessun JavaScript
- **Favicon** SVG + PNG + icona Apple
- **Open Graph** e Twitter Card su ogni pagina
- **100% responsive**, con stili di stampa per il CV
- Modulo di contatto con attributi `required`, campo anti-spam e invio opzionale con **EmailJS**

**JavaScript:** l'unico JavaScript del sito è quello per l'invio del form (libreria EmailJS + `js/contact.js`), caricato solo nelle pagine `contact.html` e `it/contatti.html`.

## Struttura

Il repository deve avere **esattamente** questa struttura: i percorsi di CSS, immagini e script dipendono dalle cartelle.

```
donandres00.github.io/
├── index.html          Home (EN)
├── cv.html             CV in HTML (EN)
├── contact.html        Pagina "contattami" con form (EN)
├── README.md
├── it/
│   ├── index.html      Home (IT)
│   ├── cv.html         CV (IT)
│   └── contatti.html   Contatti (IT)
├── css/
│   └── style.css       CSS compilato dal Sass
├── scss/               Sorgenti Sass (main.scss + partial)
├── js/
│   └── contact.js      Invio del form con EmailJS
└── assets/
    └── img/            Foto, favicon, immagine Open Graph
```

## Compilare il Sass

Con l'estensione **Live Sass Compiler** di VS Code (output in `css/`), oppure da terminale:

```bash
npm install -g sass
sass --no-source-map scss/main.scss css/style.css
```

## Pubblicazione su GitHub Pages

1. Il repository si chiama **`donandres00.github.io`** ed è pubblico.
2. **Settings → Pages → Build and deployment**: *Source* = **Deploy from a branch**, branch **`main`**, cartella **`/ (root)`**, **Save**.
3. Dopo qualche minuto il sito è online su https://donandres00.github.io/

## Collegare il form a EmailJS (opzionale)

Senza configurazione il form controlla i campi obbligatori e mostra un avviso. Per ricevere i messaggi via email:

1. Crea un account gratuito su https://www.emailjs.com
2. **Email Services → Add New Service** (es. Gmail) e collega la tua casella. Copia il **Service ID**.
3. **Email Templates → Create New Template**. Usa queste variabili, che corrispondono ai `name` dei campi:
   `{{from_name}}`, `{{reply_to}}`, `{{company}}`, `{{reason}}`, `{{message}}`. Imposta *Reply To* su `{{reply_to}}`. Copia il **Template ID**.
4. **Account → General**: copia la **Public Key**.
5. Incolla i tre valori in cima a `js/contact.js` al posto di `YOUR_PUBLIC_KEY`, `YOUR_SERVICE_ID`, `YOUR_TEMPLATE_ID`.
6. In EmailJS, alla voce **Security**, limita le richieste al dominio `donandres00.github.io`.

L'indirizzo email resta salvato solo dentro EmailJS e non compare mai nel codice del sito.

## Da aggiornare in futuro

- **LinkedIn:** il link è già pronto ma commentato in `contact.html`, `cv.html` e nelle versioni italiane. Togli `<!--` e `-->` e inserisci l'indirizzo del profilo.
- **Progetti:** sostituisci la card "Coming soon" in `index.html#work` con i nuovi lavori.
