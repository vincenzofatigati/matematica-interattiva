# Matematica interattiva

Pagine web interattive di matematica per la scuola secondaria. Ogni pagina spiega una regola, la fa vedere con un disegno e propone esercizi con correzione immediata.

Sono pensate per essere accessibili anche a studenti con BES e DSA: font ad alta leggibilità (Atkinson Hyperlegible), colori coerenti per ogni concetto, pulsanti grandi, consegne brevi e suggerimenti in caso di errore.

**Apri il sito:** https://vincenzofatigati.github.io/matematica-interattiva/

## Le pagine

| Pagina | Cosa contiene | Link |
|---|---|---|
| **Le percentuali** | Le tre formule (parte, percentuale, totale), calcolatore passo passo con griglia da 100 e barra, tabella delle percentuali da ricordare, trucco del 10% | [Apri](https://vincenzofatigati.github.io/matematica-interattiva/percentuali/) |
| **Multipli e divisori** | Scelta di un numero da 1 a 100; rettangoli di piastrelle per trovare i divisori, numeri primi e composti, divisione in gruppi con resto, primi dieci multipli, tabella del 100 | [Apri](https://vincenzofatigati.github.io/matematica-interattiva/multipli-divisori/) |
| **MCD e mcm** | Esercizi con punteggio: divisori, MCD e mcm con gli elenchi, scomposizione in fattori primi, MCD e mcm con la scomposizione, vero o falso, problemi, allenamento libero con esercizi generati a caso | [Apri](https://vincenzofatigati.github.io/matematica-interattiva/mcd-mcm/) |
| **Quadrato di binomio** | Quattro schede. *Capisci*: il problema di 21², la tabella dei quattro prodotti, la regola, il disegno delle aree con i cursori, gli errori tipici, un esempio svolto, scheda stampabile. *Calcola*: sviluppo passo passo di (a ± b)² con monomi, frazioni e potenze, controllo con i numeri, disegno, quadrati a mente. *Esercitati*: tre livelli; esercizi guidati, liberi, da completare e «trova l'errore», con correzione degli errori tipici. *Scomponi*: riconoscere e scomporre il trinomio, anche con trinomi che non sono quadrati | [Apri](https://vincenzofatigati.github.io/matematica-interattiva/quadrato-binomio/) |
| **Somma per differenza** | Quattro schede. *Capisci*: il problema di 49 · 51, la tabella con i prodotti misti che si annullano, la regola, «chi è a e chi è b», il disegno con la striscia che si sposta, gli errori tipici, un esempio svolto. *Calcola*: sviluppo con la tabella dei prodotti, controllo con i numeri, prodotti a mente. *Esercitati*: tre livelli; esercizi guidati, liberi, da completare, «trova l'errore» e «riconosci il prodotto». *Scomponi*: la differenza di quadrati, con somme di quadrati e altri casi che non si scompongono | [Apri](https://vincenzofatigati.github.io/matematica-interattiva/somma-differenza/) |

## Come usarle

- **In classe:** si aprono dal link sulla LIM o sul proiettore, senza installare niente.
- **Su Google Classroom:** basta incollare il link della singola pagina come materiale. Nelle pagine dei prodotti notevoli si può linkare direttamente una scheda aggiungendo `#capisci`, `#calcola`, `#esercitati` o `#scomponi` alla fine dell'indirizzo.
- **A casa:** funzionano su computer, tablet e telefono, con tema chiaro o scuro in automatico.
- **Offline:** si può scaricare la repository (*Code → Download ZIP*) e aprire i file `index.html` con il browser. Senza connessione cambia solo il font, perché arriva da Google Fonts.

## Struttura

```
matematica-interattiva/
├── index.html               pagina iniziale con l'elenco
├── percentuali/index.html
├── multipli-divisori/index.html
├── mcd-mcm/index.html
├── quadrato-binomio/index.html
└── somma-differenza/index.html
```

Ogni pagina è un unico file HTML con CSS e JavaScript al suo interno, senza librerie esterne e senza bisogno di compilazione. Nessuna pagina raccoglie dati degli studenti: il punteggio degli esercizi resta salvato solo nel browser del dispositivo.

## Pubblicazione

Il sito è pubblicato con GitHub Pages dal ramo `main`, cartella principale. Ogni modifica caricata sul ramo `main` va online in un paio di minuti.

Per aggiungere una pagina nuova: si crea una cartella con dentro un file `index.html`, si aggiunge un link `← Tutte le pagine` che punta a `../` e si aggiunge una scheda nella pagina iniziale e una riga nella tabella qui sopra.

## Licenza

Materiali rilasciati con licenza [Creative Commons BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.it): si possono usare, modificare e condividere per scopi non commerciali, citando l'autore e mantenendo la stessa licenza.

---

A cura di **Vincenzo Fatigati**, Liceo Scientifico Statale "B. Cavalieri", Verbania.
Pagine realizzate con l'assistenza di Claude (Anthropic).
