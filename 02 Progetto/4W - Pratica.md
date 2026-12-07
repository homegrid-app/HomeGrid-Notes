---
tipo: progetto
argomenti:
  - 4W
  - avvio del progetto
stato: in-corso
tags:
  - gpoi/progetto
  - gpoi/avvio
---
Le 4W definite in [[4W - Teoria]], applicate al nostro progetto.

## What - Cosa stiamo progettando?

Una webapp in Python + JS che, dato il disegno di una stanza con le misure, propone come disporre i mobili IKEA scelti dall'utente, con colori abbinati e una visualizzazione curata. Descrizione completa in [[Progetto - Panoramica]].

Funzioni, divise per priorità:

**Indispensabili (MVP)**
- Disegno della stanza con misure (almeno stanza rettangolare).
- Scelta del tipo di stanza.
- Scelta dei mobili dal catalogo IKEA tramite l'API.
- Disposizione automatica senza sovrapposizioni.
- Visualizzazione 2D dall'alto.

**Importanti**
- Pulsante per randomizzare la disposizione.
- Scelta dei colori di pareti e altri elementi.
- Color matching tra colori scelti e mobili.
- Controllo dei contrasti.

**Se avanza tempo**
- Stanze non rettangolari.
- Porte e finestre (influiscono sulla disposizione).
- Visualizzazione più ricca, ad esempio isometrica o 3D.

## Who - Chi sono gli stakeholder?

Chi usa la webapp (persone che vogliono arredare una stanza), la scuola e i prof che valutano il progetto, e il team che lo sviluppa. Dettaglio in [[Stakeholders - Pratica]].

## Which limits - Quali sono i limiti?

- **Tempo**: consegna entro Natale 2026, circa 6 settimane.
- **Costi**: nessun budget, quindi solo strumenti gratuiti e open source.
- **Tecnologia**: programmata in Python, interfaccia online (webapp).
- **Dati**: si usa solo l'API non ufficiale ikea-api-client (MIT), **archiviata** dal 2024, quindi senza garanzie di funzionamento futuro.
- **Risorse**: componenti del team e ore a disposizione da definire.

I tre limiti principali si bilanciano come spiegato nel [[Triplo vincolo]]: con tempo e budget fissi, l'unica leva è l'ambito. Per questo l'MVP sopra è il minimo da consegnare e il resto si taglia se serve.

## Why - Perché facciamo questo progetto?

- Progettare un arredamento a mano, con misure e colori, è lungo e facile da sbagliare.
- Unisce molti temi interessanti: API, algoritmi di disposizione, colore, interfaccia web.
- È un progetto realistico da completare nel tempo disponibile, con un risultato che si può mostrare.

## Collegamenti

- Teoria: [[4W - Teoria]]
- Panoramica: [[Progetto - Panoramica]]
- Come si trasforma in obiettivi: [[Obiettivi e KPI - Pratica]]
- Passo successivo: [[WBS - Pratica]]
- Vincoli: [[Triplo vincolo]]
