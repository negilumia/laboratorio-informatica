# Laboratorio di informatica – attività interattive

Giochi e attività per le lezioni di Informatica, pubblicati con GitHub Pages. Ogni attività è una pagina web che si apre dal browser (anche su Chromebook), senza account e senza installare niente.

## Struttura

```
index.html            pagina iniziale: elenca le attività leggendo attivita.json
attivita.json         il catalogo delle attività
assets/stile.css      stile comune
_modello/index.html   modello da copiare per una nuova attività
reti/                 una cartella per argomento
  collega-il-laboratorio/
    index.html        un'attività
```

## Aggiungere un'attività (3 passi)

1. **Crea la cartella** `argomento/nome-attivita/` (minuscole, parole separate da trattini, senza accenti). Esempi: `reti/il-viaggio-dei-pacchetti/`, `fogli/caccia-all-errore/`.
2. **Metti dentro il file `index.html`** dell'attività. Per partire da zero copia `_modello/index.html`. Lo stile comune si collega con `../../assets/stile.css` e il link «Tutte le attività» con `../../`.
3. **Aggiungi una voce in `attivita.json`**, separata dalla precedente da una virgola:

```json
{
  "titolo": "Nome dell'attività",
  "percorso": "argomento/nome-attivita/",
  "argomento": "Reti",
  "classi": ["Prime"],
  "lezione": "Reti, Lezione 3",
  "durata": "15 minuti",
  "descrizione": "Una o due frasi su che cosa fanno gli studenti.",
  "aggiornato": "2027-01"
}
```

La pagina iniziale si aggiorna da sola: compaiono la nuova scheda e, se l'argomento è nuovo, il suo pulsante di filtro.

Per caricare i file da GitHub: apri la cartella giusta → «Add file» → «Upload files». Per creare una cartella nuova, in «Create new file» scrivi il percorso con le barre, ad esempio `reti/nuova-attivita/index.html`.

## Pubblicazione

Settings → Pages → «Deploy from a branch» → branch `main`, cartella `/ (root)`. Indirizzo del sito: `https://NOMEUTENTE.github.io/NOME-REPOSITORY/`. Ogni modifica è online dopo uno o due minuti.

## Regole

- Nessun dato degli studenti: le attività non chiedono nomi, non salvano e non inviano risposte.
- Niente immagini o testi di cui non si conosce la licenza.
- Prima di usare un'attività in classe, aprila da un Chromebook della scuola per verificare che la rete d'istituto non la blocchi.
- Dopo aver modificato `attivita.json`, controlla che le virgole e le parentesi siano al loro posto: se il file ha un errore, la pagina iniziale mostra un avviso al posto dell'elenco.
