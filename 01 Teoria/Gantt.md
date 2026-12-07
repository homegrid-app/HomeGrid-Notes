---
tipo: teoria
argomenti:
  - Gantt
  - pianificazione
stato: da-ripassare
aliases:
  - Diagramma di Gantt
  - Gantt chart
tags:
  - gpoi/teoria
  - gpoi/pianificazione
---
## Definizione

Il diagramma di Gantt è un grafico a barre che mostra le attività di un progetto nel tempo: sull'asse orizzontale c'è il calendario, su ogni riga un'attività.

## A cosa serve

Serve a disporre attività, scadenze e planning in un'unica vista, così si capisce subito chi deve fare cosa e quando.

## Come si legge

- **Barra**: un'attività. Inizio e lunghezza indicano quando parte e quanto dura.
- **Dipendenza**: un'attività può iniziare solo dopo la fine di un'altra.
- **[[Milestone]]**: un traguardo con durata zero, di solito disegnato come un rombo.
- **[[Percorso critico]]**: la catena di attività che non può subire ritardi.

## Come si costruisce

1. Si parte dalle attività della [[WBS - Teoria|WBS]].
2. Si stima la durata di ogni attività.
3. Si definiscono le dipendenze.
4. Si disegnano le barre sul calendario e si assegnano le risorse.

## Esempio

```mermaid
gantt
    title App biblioteca
    dateFormat YYYY-MM-DD
    section Analisi
    Raccolta requisiti :a1, 2026-01-12, 7d
    section Sviluppo
    Progettazione :a2, after a1, 7d
    Implementazione :a3, after a2, 21d
    section Chiusura
    Test :a4, after a3, 7d
    Rilascio :milestone, after a4, 0d
```

## Gantt e Waterfall

Gantt e [[Waterfall]] non sono la stessa cosa: il Gantt è uno **strumento** per visualizzare la pianificazione, il Waterfall è un **modello** di gestione del progetto.

Si associano spesso perché le fasi sequenziali del Waterfall, disegnate sul Gantt, formano una scala "a cascata". Il Gantt però si può usare anche con altri modelli.

## Collegamenti

- Indice: [[Indice GPOI]]
- Da dove arrivano le attività: [[WBS - Teoria|WBS]]
- Elementi del diagramma: [[Milestone]], [[Percorso critico]]
- Modello spesso associato: [[Waterfall]]
- Applicazione al progetto: [[Gantt - Pratica]]
