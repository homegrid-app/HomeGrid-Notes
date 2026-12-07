---
tipo: progetto
argomenti:
  - panoramica
  - arredamento stanze
stato: in-corso
aliases:
  - Panoramica progetto
  - Il nostro progetto
tags:
  - gpoi/progetto
---
# Progetto: arredatore di stanze

Webapp in Python che propone come arredare una stanza con mobili IKEA, partendo dal disegno della stanza con le misure.

**Scadenza**: entro Natale 2026 (consegna prevista il 19 dicembre, margine fino al 25).

## Come funziona

1. L'utente **disegna la stanza** e inserisce le misure.
2. Indica **che tipo di stanza** è (camera, soggiorno, cucina, studio...).
3. Il programma **chiede quali mobili** si vogliono inserire.
4. Cerca i mobili nel catalogo IKEA con l'API non ufficiale [ikea-api-client](https://github.com/vrslev/ikea-api-client) (licenza MIT).
5. **Dispone i mobili nel modo migliore** nella stanza. Un pulsante permette di **randomizzare** e ottenere un'altra disposizione.
6. L'utente sceglie i **colori** di pareti e altri elementi. Il programma fa **color matching** con i mobili e controlla i **contrasti**.
7. Il risultato è mostrato con una **visualizzazione curata**.

## Cosa non facciamo

"Basta" così: niente account utente, niente acquisto o carrello, niente rendering 3D fotorealistico. Se avanza tempo si valuta, ma non è nel piano.

## Rischi principali

| Rischio | Perché | Come ci proteggiamo |
|---|---|---|
| API non ufficiale | Il repository è **archiviato dal 2024**: nessuna manutenzione. IKEA può cambiare i suoi servizi e rompere la libreria. | Salvare in locale uno snapshot del catalogo (JSON) e usare quello come riserva. |
| Termini d'uso IKEA | Un'API non ufficiale non è garantita dal punto di vista legale. | Uso solo didattico, nessuna pubblicazione commerciale, niente carico di richieste. |
| Dati incompleti | Non tutti i prodotti hanno misure e colori affidabili. | Scartare i prodotti senza misure. |
| Layout difficile | Disporre mobili bene è un problema di ottimizzazione. | Partire da regole semplici e migliorare solo se resta tempo. |
| Poco tempo | Circa 6 settimane. | Definire subito un MVP (vedi [[4W - Pratica]]) e rispettare il [[Gantt - Pratica]]. |

## Note del progetto

- [[4W - Pratica]]: cosa, per chi, limiti, perché
- [[Stakeholders - Pratica]]: chi è coinvolto
- [[Obiettivi e KPI - Pratica]]: obiettivi SMART e come misurarli
- [[WBS - Pratica]]: scomposizione del lavoro
- [[Gantt - Pratica]]: pianificazione fino a Natale

## Teoria collegata

[[4W - Teoria|4W]], [[Stakeholders -  Teoria|Stakeholder]], [[Triplo vincolo]], [[Obiettivi SMART]], [[KPI]], [[WBS - Teoria|WBS]], [[Gantt]], [[Percorso critico]], [[Milestone]], [[Deliverable]], [[Waterfall]], [[Agile]]. Tutto parte dall'[[Indice GPOI]].
