---
title: "Il tuo primo articolo in stile rivista (esempio pronto da modificare)"
date: 2026-12-28T12:00:00+01:00
draft: false
summary: "Esempio pratico di articolo con immagine di copertina, box colorati, codice copiabile e categorie. Copialo come modello per i tuoi prossimi post!"
categories: ["Guide"]
tags: ["hugo", "blowfish", "netlify", "tutorial"]
---

Questo è un articolo di esempio già configurato per **Blowfish v3**. Ogni articolo vive nella propria cartella dentro `content/posts/nome-articolo/` insieme alla propria immagine di copertina chiamata `featured.jpg`.

{{< alert "lightbulb" >}}
**Trucco rapido:** per scrivere o modificare articoli senza installare nulla sul PC, apri la tua repository su GitHub e premi il tasto **`.`** (punto) sulla tastiera: si aprirà **github.dev** (VS Code completo nel browser!).
{{< /alert >}}

## Come aggiungere un nuovo articolo

1. Crea una nuova cartella dentro `content/posts/` (es. `content/posts/la-mia-guida/`).
2. Inserisci un'immagine `featured.jpg` (formato `16:9` consigliato).
3. Crea `index.it.md` (e, se vuoi anche l'inglese, `index.en.md`).
4. Fai **Commit & Push** → Netlify aggiorna il sito in ~15 secondi!

```yaml
# Esempio di blocco codice con pulsante "Copia" integrato
title: "Il mio nuovo articolo"
categories: ["Guide"]
tags: ["esempio"]
```
