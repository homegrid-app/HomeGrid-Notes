---
tipo: teoria
argomenti:
  - percorso critico
  - pianificazione
stato: da-ripassare
aliases:
  - Critical Path
  - CPM
tags:
  - gpoi/teoria
  - gpoi/pianificazione
---
## Definizione

Il percorso critico è la sequenza di attività dipendenti con la durata totale più lunga. Stabilisce la durata minima dell'intero progetto.

## A cosa serve

Mostra quali attività non possono ritardare: un ritardo su una di queste sposta la fine del progetto. Le altre hanno un margine, detto **slack** o **float**, cioè il ritardo che possono subire senza spostare la fine.

## Esempio

Attività e dipendenze:

- **A** dura 3 giorni.
- **B** dura 2 giorni e parte dopo A.
- **C** dura 5 giorni e parte dopo A.
- **D** dura 2 giorni e parte dopo B e C.

Percorsi possibili:

- A → B → D = 3 + 2 + 2 = 7 giorni.
- A → C → D = 3 + 5 + 2 = **10 giorni**, il percorso critico.

Il progetto dura quindi 10 giorni. B ha 3 giorni di margine (10 - 7), mentre A, C e D non ne hanno.

## Collegamenti

- Indice: [[Indice GPOI]]
- Dove si visualizza: [[Gantt]]
- Da dove arrivano le attività: [[WBS - Teoria|WBS]]
- Vincolo collegato (tempi): [[Triplo vincolo]]
- Applicazione al progetto: [[Gantt - Pratica]]
