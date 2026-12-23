<h1 align="center">Terra Mala — Restyling</h1>

<p align="center">
  <b>Proposta di restyling del sito di Terra Mala, olio extravergine d'oliva di Seminara, in Calabria: una homepage dal taglio editoriale, bilingue e pensata anche per il telefono.</b>
</p>

<p align="center">
  <a href="https://esposito-vincenzo.it/TerraMala-Restyling/"><b>🌐 Anteprima online</b></a> ·
  <a href="#caratteristiche"><b>✨ Caratteristiche</b></a> ·
  <a href="#avvio-in-locale"><b>⚙️ Avvio in locale</b></a>
</p>

<p align="center">
  <img src="docs/screenshots/home.jpg" alt="Schermata iniziale della proposta di restyling di Terra Mala" width="900">
</p>

> [!NOTE]
> Questa è una bozza dimostrativa, non il sito ufficiale dell'azienda, che si trova su [terramalaevo.it](https://terramalaevo.it/). Testi, immagini e marchi appartengono ai rispettivi titolari.

---

## In breve

| | |
|---|---|
| **Cos'è** | Una proposta di restyling della homepage, realizzata come prototipo funzionante |
| **Obiettivo** | Valorizzare fotografie, racconto e oli dell'azienda, con una lettura più semplice e un modo chiaro per richiedere i prodotti |
| **Tecnologie** | HTML, CSS e JavaScript, senza framework né build |
| **Lingue** | Italiano e inglese |
| **Pubblicazione** | GitHub Pages |

## Direzione visiva

- **Colori:** avorio `#F6F1E7`, verde oliva scuro `#22271B` e oro `#B8914A`, con il terracotta `#C8672F` riservato a Lino.
- **Caratteri:** Cormorant Garamond per i titoli, Jost per i testi.
- **Ritmo:** fotografie grandi, spazi ampi e comparse leggere allo scorrimento.

## Caratteristiche

- **Video a tutto schermo** in apertura.
- **Selettore IT / EN:** una lingua alla volta, con la scelta ricordata alla visita successiva.
- **Schede di Seta e Lino:** cultivar, note di degustazione e pulsante per richiederli via email.
- **Cultivar a confronto:** Ottobratica e Sinopolese affiancate, con i rispettivi sentori.
- **Prim'Olio in evidenza:** richiamo in apertura e fascia dedicata, con la corona d'ulivo che si disegna allo scorrimento.
- **La famiglia in tre tappe:** territorio, qualità e radici.
- **Responsive:** layout per telefono, tablet e desktop, con menu a tutto schermo sui dispositivi mobili.
- **Movimento ridotto:** le comparse si disattivano con l'impostazione `prefers-reduced-motion`.

<img src="docs/screenshots/seta.jpg" alt="Scheda dell'olio Seta con note di degustazione" width="900">

## Avvio in locale

Non serve installare dipendenze: basta un server statico, per esempio quello di Python.

```bash
python3 -m http.server 4174   # http://localhost:4174
```

Fotografie, grafiche e caratteri sono nel progetto. Solo il video di apertura arriva da Vimeo: senza connessione resta visibile la fotografia.

## Struttura

```text
index.html          pagina completa: contenuti, stile e script
privacy-policy/     informativa privacy, allo stesso indirizzo del sito attuale
404.html            pagina di errore
images/             fotografie in più dimensioni, grafiche e immagine per i social
fonts/              caratteri e relative licenze
robots.txt          indicazioni per i motori di ricerca
sitemap.xml         elenco delle pagine
icons/              favicon e icona per la schermata Home
docs/screenshots/   immagini usate in questo README
```

I testi sono in `index.html`: ogni contenuto è presente nelle due lingue, distinto dagli attributi `lang="it"` e `lang="en"`.

## Pubblicazione

Ogni push sul branch `main` aggiorna automaticamente l'anteprima su GitHub Pages. La pagina contiene un'istruzione `noindex`, che chiede ai motori di ricerca di non indicizzare la bozza.

## Prima della versione definitiva

- [ ] Fotografie delle bottiglie e della famiglia
- [ ] Approvazione dei titoli e dei testi rielaborati
- [ ] Scelta tra vendita online e richieste via email
- [x] Copia di immagini e caratteri all'interno del progetto
- [ ] File originale del video, per non dipendere da Vimeo
- [ ] Conferma del riconoscimento Prim'Olio
- [ ] Approvazione dell'informativa privacy da parte dell'azienda
- [ ] Messa online sul dominio ufficiale

### Messa online

Canonical, sitemap e anteprima social puntano già a `terramalaevo.it`.

1. Rimuovere `<meta name="robots" …>` da `index.html` e `privacy-policy/index.html`.
2. Salvare una copia del sito WordPress attuale.
3. Impostare `terramalaevo.it` come dominio personalizzato in GitHub Pages.
4. Nel DNS modificare solo i record del sito (`A` e `www`), **mai `MX`**, che gestisce la posta.
5. Attivare HTTPS e verificare sito, email e anteprima dei link.

## Licenza

Codice e design © 2026 Vincenzo Esposito, tutti i diritti riservati. Testi originali, fotografie, video, logo e marchi appartengono all'Azienda Agricola Tenute TerraMala o ai rispettivi titolari. Vedi [LICENSE](LICENSE).

---

<sub>Vincenzo Esposito · <a href="https://esposito-vincenzo.it/">Sito web</a> · <a href="https://www.linkedin.com/in/vincenzo-e">LinkedIn</a></sub>
