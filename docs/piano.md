# Piano di lavoro

**Progetto concluso il 18 dicembre 2026.** Le sezioni «Prossima call» e «Da confermare con la prof» più sotto sono rimaste come storia del lavoro.

**Regola:** prima si rifà il risultato degli autori, poi si cambia una cosa alla volta.
**Validazione, sempre la stessa:** addestro su 20 persone, provo sulla 21ª, a rotazione (leave-one-subject-out).
**Scrittura:** una o due pagine di relazione alla fine di ogni passo.

---

## Fatto
- Esplorazione e controllo del dataset
- Figura 4 riprodotta su 21 soggetti, differenze dal paper spiegate
- Feature usate dagli autori → `docs/feature_autori.md`
- Passi 1–2 (notebook 02, guida PDF dei passi 1-2)
- Analisi delle due persone su cui il modello sbaglia (notebook 02, Parte 4)
- Aggiornamento e domande per la prof (preparazione della call del 6 novembre)
- Call del 6 novembre: binario chiuso, si passa al ternario
- Ternario, ablation e MLP (notebook 03)
- Feature nuove dai segnali grezzi e MLP sulle feature nuove (notebook 04)
- Indice della tesi → `materiale_tesi.md` (24 novembre)

---

## Passo 1 — Rifare la loro tabella ✅
**Obiettivo:** gli stessi dati usati dagli autori.
- una riga ogni 30 secondi, per tutte le persone
- colonne: `bpm`, `stress_skin`, `temp_sk1`, media / dev. standard / varianza di accX, accY, accZ
- etichetta: riposo = 0, calcolo + discorso + corsa = 1
- normalizzazione per persona

**Dati mancanti** *(nuovo)*
- contare quanti valori mancano per colonna e per fase → **Figura 3**
- decidere come trattarli e annotarlo in `decisions.md`
- **controllo:** il modello non deve poter capire la fase dal fatto che un dato manca. Mai usare "dato mancante sì/no" come colonna.

**Fatto quando:** tabella pronta, Figura 3 fatta, decisione sui mancanti scritta.

## Passo 2 — Il loro classificatore binario ✅
**Obiettivo:** avvicinarsi all'89% (Tabella 4).
- Random Forest, kNN, LDA, Decision Tree, Logistic Regression, XGBoost
- accuracy e F1 per ogni classificatore

**Fatto quando:** una tabella con i risultati di tutti e sei.

## Passo 3 — Classificatore ternario (decisione della prof, 6 novembre) ✅
**Obiettivo:** riprodurre il ternario degli autori (Tabella 2 del paper arXiv: RF 0,77).
- classi: riposo = 0, calcolo + discorso = 1, corsa = 2
- stessa tabella del passo 1, stessa validazione
- matrice di confusione 3×3 e accuracy per persona (controllare `ddca342b`)
- **ablation per gruppi**: livello A (tutte / solo fisiologia / solo movimento), livello B (togli un gruppo alla volta)
- notebook `03_ternario.ipynb`

**Fatto (7 novembre, corretto il 16):**
- 21 persone, 1.170 righe; RF 0,93 ± 0,07, XGB 0,93, MLP 0,93 (senza early stopping, corretta il 22).
- Solo fisiologia 0,74 (cognitivo 0,67, fisico 0,64).
- Correzioni: `a5e823ad` ultimi 10 minuti del riposo, `ddca342b` assi Y e Z invertiti, pulsanti premuti più volte (`3f27501c`).
- Permutation importance (Fasi 20–21): contano postura, battito e agitazione.
- Parte 6: con pause, recupero e preparazione RF scende a 0,81 (paper 0,77). La differenza si spiega probabilmente con le fasi incluse, quindi restiamo sulle 4 fasi principali.

## Passo 4 — Feature dai dati grezzi (notebook 04) ✅
**Obiettivo:** il contributo nuovo del tirocinio, valutato sul ternario, sempre con e senza movimento.

Un segnale alla volta, dal più facile:
1. ✅ **movimento**: magnitudine √(x²+y²+z²), indipendente dall'orientamento (media, std)
2. ✅ **temperatura della pelle** (non `temp_sk1`, che è la temperatura interna stimata): media, std, pendenza; flusso di calore
3. ✅ **sudore** da `bioz`: livello, pendenza, numero di reazioni, ampiezza
4. ✅ **battito** dal PPG: misurato quanto è utilizzabile; **la variabilità del battito non entra nel modello** (battito visibile solo a riposo, decisione 40)

Stessi blocchi da 30 s del notebook 03.

**Risultati (18 novembre):** senza movimento 0,75 → 0,80 con la temperatura della pelle → 0,83 con il sudore grezzo; cognitivo contro fisico 0,72 → 0,76 → 0,78.

**Fatto (19 novembre):** tre gruppi nel modello (magnitudine, temperatura, sudore); il quarto (PPG) è documentato come limite.

## Passo 5 — MLP sul ternario ✅
- Prima sulle 12 feature degli autori: 0,93, come Random Forest, senza early stopping.
- Poi con le feature nuove, con la stessa validazione e il confronto con i sei classificatori.
- **Fatto (23 novembre, su GitHub con il commit «MLP con nuove features»):** senza movimento MLP 0,78 contro Random Forest 0,83; con il movimento degli autori 0,93 tutte e due; con la magnitudine MLP 0,86 contro RF 0,90. Le feature nuove aiutano soprattutto Random Forest.

## Passo 6 — Indicazioni della call del 30 novembre ✅
1. ✅ **Normalizzazione sulla baseline** di ogni persona (notebook 03 e 04): primi 5 minuti di riposo come riferimento, ultimi 5 come classe; riposo = seconda metà delle pause. Fatto il 4 dicembre (notebook 03 Parte 7, notebook 04 Parte 9; decisioni 44–46).
2. ✅ **Ablation per sensore:** tutte / senza accelerometro / senza battito / senza sudore / senza temperatura, più un blocco senza accelerometro e il controllo del sensore mescolato. Fatto il 7 dicembre (notebook 03 Parte 8, notebook 04 Parte 10; decisione 47).
3. ✅ **Curva di loss della MLP con validation per persone** (blu addestramento, rossa validation). Fatto l'8 dicembre (notebook 04 Parte 11; decisione 50): senza movimento 0,68, con la magnitudine 0,77.
4. ✅ **CNN in PyTorch** (notebook 05), con e senza movimento, più la guida PDF. Prima versione il 7 dicembre (decisione 48: senza movimento 0,46, con movimento 0,83); seconda versione l'8 dicembre, con finestre da 10 s e la struttura della rete del collega (decisione 49): senza movimento 0,59, con movimento 0,83. Spiegazione in PDF fatta (`Desktop\TIROCINIO\06_spiegazioni`); versione con le pause solo se c'è tempo.
5. ✅ **Shortcut learning:** tabella delle scorciatoie e filo conduttore della tesi. Tabella fatta l'8 dicembre (`docs/shortcut_learning.md`); il testo va nella tesi.

6. ✅ **Misure complete e test statistico** (aggiunta nostra, 8 dicembre): accuracy su finestre e per persona, F1 macro, test di Wilcoxon (notebook 04 Parte 12; decisione 51). Notebook 01 e 02 rieseguiti; il binario resta con il metodo degli autori (decisione 52). **Lavoro sperimentale chiuso.**

## Passo 7 — Conclusioni e tesi ✅ (repo chiusa il 18 dicembre; la tesi va avanti a parte)
- Tabella finale; discussione: quale modello, quali feature, stress o movimento?
- Binario come replica riuscita, ternario come lavoro principale.
- Fine del lavoro sperimentale il 19 dicembre, poi la tesi. Sessioni di laurea: 16 febbraio e 23 marzo.
- Tesi di 45 pagine in tutto (frontespizio, indice, bibliografia e ringraziamenti compresi), sulla struttura della tesi di Torino. Indice e impaginazione in `materiale_tesi.md`.

## Prossima call con la prof
Da chiedere ora, per la **settimana del 30 novembre**: ternario, feature nuove e MLP sono pronti. Probabilmente sarà una delle ultime call. Prima va sentito il collega. Da mandare: `aggiornamento_tirocinio_23_novembre.docx`.

## Da confermare con la prof
- Il passo 3 (tutti / solo fisiologia / solo movimento) va fatto? Sono le altre righe della Tabella 4 del paper, quindi rientrerebbe nella replica.
- Ha senso provare anche un compito **senza corsa** (riposo contro calcolo + discorso)? Nella corsa il movimento rende lo stress ovvio; togliendola si vedrebbe se il modello riconosce lo stress o solo il movimento.
- Normalizzazione per persona: dichiararla come limite o provare una variante con il solo riposo (calibrazione)?
- `ddca342b` e `a5e823ad`: tenerle o escluderle dalla valutazione?
- Tabella 2 o Tabella 4? (la 2 ha il titolo del binario ma probabilmente i numeri del ternario)
- Va bene chiudere così il PPG (variabilità del battito documentata ma non usata)?
- Rete profonda (passo 6): sì o no?
- Come dividere il lavoro con il collega, visto che i due lavori si sovrappongono molto?
- Tesi:
  - vanno bene 45 pagine in tutto, con frontespizio, indice e bibliografia compresi?
  - lingua (italiano o inglese)?
  - c'è un modello di frontespizio dell'Insubria?
- ~~Finestre da 60 s~~: non servono più, perché la variabilità del battito non si usa (decisione 40).

## Da provare, non urgente
- standardizzazione del sudore con la mediana invece della media (passo 4)
