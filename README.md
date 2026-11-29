# Tabelle responsive per WordPress + Divi

| File | A cosa serve |
| --- | --- |
| `divi-tabelle-responsive.html` | Stile + script. Si installa **una sola volta** nel tema. |
| `esempi-tabelle.html` | Quattro tabelle pronte da copiare nel modulo **Codice**. |

## 1. Installazione (una volta)

Divi → **Opzioni del tema** → **Integrazione** → attivare *Abilita codice head* →
incollare tutto il contenuto di `divi-tabelle-responsive.html` in
*Aggiungi codice all'`<head>`* → Salva.

## 2. Creare una tabella

In un modulo **Codice** di Divi:

```html
<div class="cd-tab">
  <table>
    <thead>
      <tr><th>Tecnologia</th><th>Materiale</th><th>Rm</th></tr>
    </thead>
    <tbody>
      <tr><th scope="row">Saldatura</th><td>S890QL</td><td>940-1100&nbsp;MPa</td></tr>
      <tr><th scope="row">Fusione</th><td>ADI800-10</td><td>800&nbsp;MPa</td></tr>
    </tbody>
  </table>
</div>
```

Regole:

- la tabella va sempre dentro `<div class="cd-tab">`;
- le intestazioni vanno in `<thead>`, i dati in `<tbody>`;
- se la prima cella di una riga è `<th scope="row">`, su telefono diventa il titolo della scheda;
- `<small>…</small>` dentro una cella crea una nota su una riga a parte;
- niente `colspan`/`rowspan` nel `<tbody>` (nel `<thead>` sì, vedi esempio 1).

## Comportamento

| Larghezza | Cosa succede |
| --- | --- |
| oltre 767px | tabella normale; se lo spazio non basta scorre in orizzontale |
| fino a 767px (telefono Divi) | ogni riga diventa una scheda «etichetta → valore» |

Le etichette della scheda vengono lette dallo script direttamente dal `<thead>`.
Con intestazioni a due livelli, il nome del gruppo compare come fascia grigia.

## Varianti

- `class="cd-tab cd-tab--scroll"`: su telefono resta una tabella che scorre in
  orizzontale, con la prima colonna fissa (se è fatta di `<th>`).
- Colori per una singola tabella:
  `<div class="cd-tab" style="--cd-head:#1d3557; --cd-head-2:#16283f; --cd-hover:#e8eef6;">`
- Colori per tutto il sito: cambiare le variabili `--cd-…` in cima al file di installazione.

## Senza script

Se non si vuole lo script, basta scrivere le etichette a mano:
`<td data-label="Materiale">S890QL</td>` (e `data-group="…"` sulla prima cella di ogni gruppo).
