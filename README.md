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
| **Tecnologie** | HTML, CSS e JavaScript in un unico file, senza framework né build |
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
- **La famiglia in tre tappe:** territorio, qualità e radici.
- **Responsive:** layout per telefono, tablet e desktop, con menu a tutto schermo sui dispositivi mobili.
- **Movimento ridotto:** le comparse si disattivano con l'impostazione `prefers-reduced-motion`.

<img src="docs/screenshots/seta.jpg" alt="Scheda dell'olio Seta con note di degustazione" width="900">

## Avvio in locale

Non serve installare dipendenze: basta un server statico, per esempio quello di Python.

```bash
python3 -m http.server 4174   # http://localhost:4174
```

Fotografie, grafiche, video e caratteri sono caricati da servizi esterni, quindi serve la connessione a internet.

## Struttura

```text
index.html          pagina completa: contenuti, stile e script
icons/              favicon e icona per la schermata Home
docs/screenshots/   immagini usate in questo README
```

I testi sono in `index.html`: ogni contenuto è presente nelle due lingue, distinto dagli attributi `lang="it"` e `lang="en"`.

## Pubblicazione

Ogni push sul branch `main` aggiorna automaticamente l'anteprima su GitHub Pages. La pagina contiene un'istruzione `noindex`, che chiede ai motori di ricerca di non indicizzare la bozza.

## Prima della versione definitiva

- [ ] Fotografie delle bottiglie e della famiglia
- [ ] Approvazione dei titoli e dei testi riscritti
- [ ] Scelta tra vendita online e richieste via email
- [ ] Copia di immagini e video all'interno del progetto
- [ ] Rimozione di `noindex` e pubblicazione sul dominio ufficiale

## Licenza

Codice e design © 2026 Vincenzo Esposito, tutti i diritti riservati. Testi originali, fotografie, video, logo e marchi appartengono all'Azienda Agricola Tenute TerraMala o ai rispettivi titolari. Vedi [LICENSE](LICENSE).

---

<sub>Vincenzo Esposito · <a href="https://esposito-vincenzo.it/">Sito web</a> · <a href="https://www.linkedin.com/in/vincenzo-e">LinkedIn</a></sub>
