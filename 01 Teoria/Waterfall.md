---
tipo: teoria
argomenti:
  - Waterfall
  - metodologie
stato: da-ripassare
aliases:
  - Modello a cascata
  - Waterflow
tags:
  - gpoi/teoria
  - gpoi/metodologie
---
## Definizione

Il Waterfall (modello a cascata) è un modello di gestione del progetto in cui le fasi si svolgono in sequenza: ogni fase inizia quando la precedente è terminata.

## A cosa serve

Ci aiuta a organizzare il progetto in stadi ben distinti, ognuno con un risultato ([[Deliverable]]) da completare prima di passare al successivo.

## Le fasi

```mermaid
flowchart LR
    A[Requisiti] --> B[Analisi] --> C[Progettazione] --> D[Implementazione] --> E[Test] --> F[Rilascio] --> G[Manutenzione]
```

Il numero e il nome delle fasi possono cambiare da una fonte all'altra, ma l'ordine sequenziale resta.

## Vantaggi e svantaggi

**Vantaggi**
- Struttura semplice, facile da capire e da controllare.
- Tempi e costi più facili da stimare all'inizio.
- Documentazione completa a ogni fase.

**Svantaggi**
- Tornare indietro per cambiare i requisiti è costoso.
- Il cliente vede il prodotto solo verso la fine.
- Gli errori di analisi emergono tardi, spesso durante i test.

## Quando usarlo

Va bene quando i requisiti sono chiari e stabili. Se invece cambiano spesso, è più adatto un approccio [[Agile]].

## Waterfall e Gantt

Il Waterfall non è una parte del [[Gantt]]: è il modello che decide l'ordine delle fasi, mentre il Gantt è il diagramma con cui le si può rappresentare nel tempo.

## Collegamenti

- Indice: [[Indice GPOI]]
- Rappresentazione nel tempo: [[Gantt]]
- Alternativa: [[Agile]]
- Fine di ogni fase: [[Milestone]], [[Deliverable]]
