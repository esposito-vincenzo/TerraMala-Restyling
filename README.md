<div align="center">

<img src="brand/logo-card.png" alt="Terra Mala" width="220">

**L'olio extravergine di Seminara, raccontato dal suo uliveto.**

Restyling del sito di Terra Mala, azienda agricola calabrese che produce gli oli **Seta** e **Lino**: una pagina dal taglio editoriale, in italiano e in inglese, pensata anche per il telefono.

[**🌐 Vedi l'anteprima online**](https://esposito-vincenzo.it/TerraMala-Restyling/)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?logo=javascript&logoColor=black)
![Senza dipendenze](https://img.shields.io/badge/dipendenze-nessuna-22271B)
![Deploy](https://img.shields.io/badge/deploy-GitHub_Pages-222222?logo=github&logoColor=white)

</div>

<p align="center">
  <img src="docs/screenshots/home.jpg" alt="Apertura del sito con il video dell'uliveto e il simbolo dorato" width="900">
</p>

> [!NOTE]
> Questa è l'anteprima del nuovo sito. Finché il dominio non viene collegato, il sito ufficiale resta quello su [terramalaevo.it](https://terramalaevo.it/).

---

## Il progetto

Il nuovo sito mette al centro le fotografie, il racconto dell'azienda e i suoi oli, e offre un modo semplice per richiederli. La pagina segue il percorso dell'olio:

1. **Il territorio**: il paesaggio di Seminara e la tenuta.
2. **Le cultivar e la lavorazione**: Ottobratica e Sinopolese, poi la raccolta fino al frantoio.
3. **Gli oli e la famiglia**: le schede di Seta e Lino, la storia dell'azienda e i contatti.

| Olio | Tipo | Come richiederlo |
|---|---|---|
| **Seta** | Monovarietale, cultivar Ottobratica | Pulsante nella scheda, apre un'email con l'oggetto già scritto |
| **Lino** | Blend di cinque cultivar | Pulsante nella scheda, apre un'email con l'oggetto già scritto |

## Caratteristiche del sito

- **Video a tutto schermo** in apertura: prima che parta si vedono la fotografia e il simbolo dorato, nello stesso punto in cui compare nel filmato.
- **Italiano e inglese**, con la lingua scelta ricordata alla visita successiva.
- **La lavorazione** in fotografie, con il collegamento al video su Instagram.
- **Schede degli oli** con note di degustazione e pulsante di richiesta.
- **Numeri animati** e comparse leggere allo scorrimento.
- **Adatto a ogni schermo**: menu a tutto schermo, immagini in più dimensioni e freccia per tornare in cima.
- **Movimento ridotto**: video e animazioni si disattivano con l'impostazione `prefers-reduced-motion`.

<p align="center">
  <img src="docs/screenshots/lavorazione.jpg" alt="Sezione La lavorazione con le fotografie della raccolta" width="445">
  <img src="docs/screenshots/seta.jpg" alt="Scheda dell'olio Seta con le note di degustazione" width="445">
</p>

## Linee guida del brand

Sintesi della *Brand Guide Terra Mala 2026*, fornita dall'azienda, e di come viene applicata al sito.

### Logo
Il marchio è composto dal **simbolo** e dalla scritta **TERRA MALA**. La guida prevede:

- solo simbolo;
- solo scritta, su una riga;
- simbolo a sinistra e scritta su due righe;
- simbolo al centro, con TERRA sopra e MALA sotto;
- simbolo bianco in un riquadro nero, con la scritta sotto.

### Carattere
La scritta è in **PingFang TC Semibold**, con spaziatura tra le lettere **-50**. Nel sito è un disegno vettoriale, quindi resta identica su ogni dispositivo. Titoli e testi usano il carattere di sistema, come nel sito precedente.

### Palette

<p align="center">
  <img src="brand/palette.svg" alt="Palette: rosso #A90001, sabbia #EAC891, arancio #EC7329, tortora #C09D7A" width="900">
</p>

> [!NOTE]
> Nella guida il codice del tortora è incompleto (`#c09d7…`): l'ultima cifra è da confermare con l'azienda.

### Abbinamenti ammessi per la scritta

| Sfondo | Colori della scritta |
|---|---|
| **Rosso** | Nero, sabbia, arancio |
| **Sabbia** | Nero, rosso, arancio |
| **Arancio** | Nero, sabbia |
| **Tortora** | Nero, rosso |

Per i testi piccoli contano anche i contrasti: l'arancio su rosso o su sabbia va riservato a scritte grandi ed elementi decorativi.

## Tecnologie

- **HTML, CSS e JavaScript**, senza framework né build
- **Carattere di sistema** come nel sito precedente (San Francisco su iPhone e Mac, Segoe UI su Windows, Roboto su Android), senza font da scaricare
- **Logotipo vettoriale** in PingFang TC Semibold, come da guida del marchio
- [Vimeo](https://vimeo.com/) per il video di apertura
- [GitHub Pages](https://pages.github.com/) per la pubblicazione

## Avvio rapido

Non serve installare dipendenze: basta un server statico, per esempio quello di Python.

```bash
git clone https://github.com/esposito-vincenzo/TerraMala-Restyling.git
cd TerraMala-Restyling
python3 -m http.server 4174
```

Il sito è disponibile su **http://localhost:4174/**. Solo il video arriva da internet: senza connessione resta visibile la fotografia.

## Struttura del progetto

```
TerraMala-Restyling/
├── index.html              # Pagina completa: contenuti, stile e script
├── privacy-policy/         # Informativa privacy, allo stesso indirizzo del sito attuale
├── 404.html                # Pagina di errore
├── brand/                  # Logo e palette usati in questo README
├── images/                 # Fotografie in più dimensioni, grafiche e immagine per i social
├── icons/                  # Favicon e icona per la schermata Home
├── docs/screenshots/       # Schermate di questo README
├── robots.txt              # Indicazioni per i motori di ricerca
└── sitemap.xml             # Elenco delle pagine
```

## Personalizzazione

### Testi
I testi sono in [`index.html`](index.html). Ogni contenuto è presente nelle due lingue, distinto dagli attributi `lang="it"` e `lang="en"`: quando se ne modifica uno va aggiornato anche l'altro.

### Fotografie
Ogni fotografia è in [`images/`](images/) in più larghezze, indicate alla fine del nome (per esempio `olive-sui-rami-800.webp` e `olive-sui-rami-1600.webp`). Il browser sceglie quella adatta allo schermo.

### Colori e carattere
Colori e carattere sono variabili CSS all'inizio di `index.html` e seguono le [linee guida del brand](#linee-guida-del-brand).

| Variabile | Valore | Uso nel sito |
|---|---|---|
| `--red` | `#A90001` | Accenti, sezione degli oli |
| `--sand` | `#EAC891` | Contatti, scheda Seta, testi sul rosso |
| `--orange` | `#EC7329` | Scheda Lino |
| `--taupe` | `#C09D7A` | Tortora di riferimento; le linee ne usano una versione trasparente (`--line`) |
| `--paper`, `--paper-2` | `#FCF8F1`, `#F7ECDA` | Sfondi chiari, tinte tenui della sabbia |
| `--ink` | `#101418` | Testi e piè di pagina |
| `--sans` | Carattere di sistema | Titoli e testi |

## Deploy

Ogni push sul branch `main` aggiorna in automatico l'anteprima su **GitHub Pages**. La pagina contiene un'istruzione `noindex`, che chiede ai motori di ricerca di non indicizzarla finché non è definitiva.

### Messa online

Canonical, sitemap e anteprima social puntano già a `terramalaevo.it`.

1. Rimuovere `<meta name="robots" …>` da `index.html` e `privacy-policy/index.html`.
2. Salvare una copia del sito WordPress attuale.
3. Impostare `terramalaevo.it` come dominio personalizzato in GitHub Pages.
4. Nel DNS modificare solo i record del sito (`A` e `www`), **mai `MX`**, che gestisce la posta.
5. Attivare HTTPS e verificare sito, email e anteprima dei link.

## Roadmap

- [ ] Fotografie delle bottiglie e della famiglia
- [x] Approvazione dei titoli e dei testi rielaborati
- [ ] Scelta tra vendita online e richieste via email
- [x] Copia di immagini e caratteri all'interno del progetto
- [ ] File originale del video, per non dipendere da Vimeo
- [x] Approvazione dell'informativa privacy da parte dell'azienda
- [ ] Messa online sul dominio ufficiale

## Licenza

Codice e design © 2026 Vincenzo Esposito, tutti i diritti riservati. Testi originali, fotografie, video, logo e marchi appartengono all'Azienda Agricola Tenute TerraMala o ai rispettivi titolari. Vedi [LICENSE](LICENSE).

---

<sub>Vincenzo Esposito · <a href="https://esposito-vincenzo.it/">Sito web</a> · <a href="https://www.linkedin.com/in/vincenzo-e">LinkedIn</a></sub>
