# Caro carburanti: osservatorio prezzi e simulatore di risparmio (Power BI)

Dashboard interattiva in **Microsoft Power BI** nata da un'esigenza concreta di servizio pubblico: rendere leggibili e utilizzabili da cittadini e piccole imprese di autotrasporto gli Open Data ministeriali sui carburanti (MIMIT e MASE).

## Contenuto del repository
* **`Osservatorio_Carburanti_Gremito.pbix`** — File sorgente Power BI desktop (4 pagine, aggiornabile via Web).
* **`Osservatorio Carburanti – Presentazione d'esame.pdf`** — Presentazione del progetto in 12 slide.
* **`Relazione_Osservatorio_Carburanti_Gremito.pdf`** — Relazione tecnica accompagnatoria e guida all'uso (con appendici M e DAX).

## Struttura del report
1. **Panoramica Nazionale** *(analisi descrittiva)* — KPI medi, confronto tra compagnie (Top 10), self-service vs servito e rete stradale vs autostradale.
2. **Storico e Fiscalità** *(analisi diagnostica)* — Serie storica settimanale MASE (2005–2026) con scomposizione tra prezzo netto, accise e IVA.
3. **Mappa e Territorio** *(analisi descrittiva)* — Distribuzione geografica su coordinate GPS e classifica dei distributori più convenienti.
4. **Simulatore di Risparmio** *(analisi prescrittiva What-If)* — Stima dei costi e del risparmio potenziale su 5 direttrici logistiche Sud–Nord per privati e flotte.

## Architettura tecnica
* **ETL (Power Query / M):** connessione Web diretta agli URL ufficiali di MIMIT (*Osservaprezzi*) e MASE (*SISEN–DGSAIE*), parsing CSV (separatore `|`), conversione da €/1.000 L a €/L e pulizia outlier (`0,50–3,50 €/L`). Da **92.944 righe grezze** a **74.523 prezzi validi** su **21.678 impianti**.
* **Data Modeling (Star Schema esteso):** separazione tra tabella dei fatti (`Prezzi_Praticati`) e dimensione (`Anagrafica_Impianti`) su chiave univoca `idImpianto` (`1:*`), estesa con la tabella ponte `Direttrici_Logistiche` (`*:*` su `Provincia`, filtro incrociato unidirezionale). `Storico_MASE` è mantenuta indipendente per rispettare la diversa granularità.
* **DAX e What-If:** **15 misure DAX** centralizzate in `_Misure` e **2 parametri What-If disconnessi** (*Consumo Medio km/l* e *Viaggi Annui Flotta*).

## Come aggiornare i dati
Apri il file `.pbix` in **Power BI Desktop** e clicca **Home → Aggiorna**: le query si riconnettono ai CSV ufficiali del MIMIT e del MASE ripetendo automaticamente tutti i passaggi di pulizia.
