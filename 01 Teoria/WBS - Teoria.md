---
tipo: teoria
argomenti:
  - WBS
  - pianificazione
stato: da-ripassare
aliases:
  - WBS
  - Work Breakdown Structure
tags:
  - gpoi/teoria
  - gpoi/pianificazione
---
## Definizione

La WBS (Work Breakdown Structure) è la scomposizione gerarchica di tutto il lavoro del progetto in parti sempre più piccole e gestibili.

## A cosa serve

Trasforma il "What" delle [[4W - Teoria|4W]] in un elenco concreto di lavoro. Permette di stimare tempi e costi, assegnare le responsabilità e costruire il [[Gantt]].

## Come è fatta

- **Radice**: il progetto intero.
- **Livelli intermedi**: fasi o [[Deliverable]] principali.
- **Work package**: il livello più basso, abbastanza piccolo da poter essere stimato e assegnato.

Ogni elemento ha un codice che ne indica la posizione, ad esempio 1.2.1.

## Regole

- **Regola del 100%**: la WBS comprende tutto il lavoro del progetto, e i figli di un elemento coprono interamente il padre. Niente in più, niente in meno.
- **Niente sovrapposizioni**: uno stesso lavoro compare in un solo ramo.
- **Si descrive cosa, non quando**: l'ordine e le date si decidono nel [[Gantt]].

## Esempio

```mermaid
flowchart TD
    R[1 App biblioteca] --> A[1.1 Analisi]
    R --> B[1.2 Sviluppo]
    R --> C[1.3 Rilascio]
    A --> A1[1.1.1 Raccolta requisiti]
    A --> A2[1.1.2 Documento di specifiche]
    B --> B1[1.2.1 Database]
    B --> B2[1.2.2 Interfaccia]
    C --> C1[1.3.1 Test]
    C --> C2[1.3.2 Messa online]
```

## Collegamenti

- Indice: [[Indice GPOI]]
- Applicazione al progetto: [[WBS - Pratica]]
- Da dove parte: [[4W - Teoria|4W]]
- Cosa produce: [[Deliverable]]
- Passo successivo: [[Gantt]]
