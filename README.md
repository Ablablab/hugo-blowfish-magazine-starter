# Hugo + Blowfish v3 Magazine Starter (Free on GitHub + Netlify)

Un template pronto all'uso, **100% gratuito e testato in produzione su Netlify**, per creare un blog-rivista bilingue (IT + EN) con **Hugo Extended `0.172.4`** e **Blowfish v3** — lo stesso identico scaffold usato per [TecnoDomotica.casa](https://tecnodomotica.casa/).

> **Guida completa passo-passo (a mano, con `github.dev` e con agenti AI):** leggi l'articolo dedicato su [BugDrivenDevelopment.net](https://bugdrivendevelopment.net/it/creare-blog-rivista-gratis-hugo-blowfish-netlify/) ([English version](https://bugdrivendevelopment.net/creare-blog-rivista-gratis-hugo-blowfish-netlify/)).

## Avvio rapido in 5 minuti (zero terminale!)

1. Clicca **Fork** (in alto a destra) per copiare questo repository sul tuo account GitHub (puoi anche renderlo privato se preferisci).
2. Vai su [Netlify](https://app.netlify.com/) → **Add new site → Import an existing project → GitHub** e seleziona il tuo repository.
3. Clicca **Deploy site**: `netlify.toml` è già configurato con `HUGO_VERSION = "0.172.4"` + `HUGO_EXTENDED = "true"` + `git submodule update --init --recursive`.
4. Per modificare testi e scrivere nuovi articoli direttamente dal browser, apri il tuo repository su GitHub e premi il tasto **`.`** (punto): si aprirà **github.dev** (editor visuale completo nel browser!).

## Struttura del progetto

- `netlify.toml` — configurazione build Netlify già collaudata.
- `config/_default/hugo.toml` — URL del sito (`baseURL`) e lingue.
- `config/_default/params.toml` — colori, layout rivista, widget floating Buy Me a Coffee e verifica Google Search Console.
- `config/_default/menus.{it,en}.toml` — voci del menu principale e del footer.
- `content/_index.{it,en}.md` — testata hero della homepage.
- `content/posts/<slug>/` — i tuoi articoli (`index.it.md`, `index.en.md` e `featured.jpg`).
