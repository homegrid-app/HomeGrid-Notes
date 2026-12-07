---
tipo: progetto
argomenti:
  - Gantt
  - pianificazione
stato: in-corso
tags:
  - gpoi/progetto
  - gpoi/pianificazione
---
Pianificazione del nostro progetto, secondo [[Gantt]]. Le attività vengono dalla [[WBS - Pratica]].

Per semplicità i giorni sono di calendario, senza distinguere i weekend. Le durate sono stime iniziali da rivedere con il team.

## Diagramma

```mermaid
gantt
    title Progetto arredatore (partenza 9 novembre 2026)
    dateFormat YYYY-MM-DD
    section Analisi
    Requisiti e tecnologie :req, 2026-11-09, 7d
    section Dati
    API IKEA e catalogo :api, after req, 7d
    section Sviluppo
    Editor stanza :edit, after req, 10d
    Motore di disposizione :lay, after api, 14d
    Colori e contrasti :col, after api, 10d
    Visualizzazione :viz, after edit, 12d
    section Chiusura
    Integrazione webapp :int, 2026-12-08, 4d
    Test e correzioni :test, after int, 5d
    Documentazione e messa online :doc, after test, 2d
    Consegna :milestone, m1, 2026-12-19, 0d
```

## Percorso critico

Il [[Percorso critico]] è: requisiti, editor stanza, visualizzazione, integrazione, test, documentazione. Dura 40 giorni e finisce il 19 dicembre.

- La disposizione dei mobili finisce il 7 dicembre, un solo giorno prima della visualizzazione: **margine di 1 giorno**, quasi critica.
- I colori finiscono il 3 dicembre: **margine di 5 giorni**.
- Dal 19 al 25 dicembre ci sono 6 giorni di scorta per imprevisti.

## Traguardi

| Data | [[Milestone]] |
|---|---|
| 16 novembre | Requisiti e tecnologie decisi |
| 23 novembre | Chiamate all'API IKEA funzionanti |
| 7 dicembre | Disposizione automatica funzionante |
| 12 dicembre | Webapp completa (integrazione finita) |
| 19 dicembre | Consegna |

## Modello di lavoro

Il piano è sequenziale come nel [[Waterfall]], ma con poco tempo conviene fare **mini-consegne ogni settimana**, come nell'[[Agile]]. Così si scoprono presto i problemi, ad esempio dati mancanti dall'API.

## Collegamenti

- Teoria: [[Gantt]], [[Percorso critico]], [[Milestone]]
- Attività: [[WBS - Pratica]]
- Obiettivi e misure: [[Obiettivi e KPI - Pratica]]
- Panoramica: [[Progetto - Panoramica]]
