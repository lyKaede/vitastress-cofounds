# Shortcut learning: scorciatoie, controlli e risultati

Lo **shortcut learning** (Geirhos et al., 2020, *Shortcut learning in deep neural networks*) è quando un modello impara un indizio facile che nei dati va insieme all'etichetta, ma che non è la cosa che vogliamo riconoscere. Esempio classico: un modello che deve riconoscere le mucche impara a riconoscere il prato, perché nelle foto le mucche stanno sempre sull'erba.

Nel nostro caso la domanda è: il braccialetto riconosce **lo stress** o qualcosa che nell'esperimento va insieme allo stress (il movimento, la postura, il momento dell'esperimento)? Ogni riga della tabella è una scorciatoia possibile, con il controllo fatto e il risultato. Numeri: ternario, Random Forest, leave-one-subject-out.

## Le scorciatoie

| # | scorciatoia | perché è una scorciatoia | come l'abbiamo controllata | risultato | dove |
|---|---|---|---|---|---|
| 1 | **Movimento** | Il modello può riconoscere che ci si muove (scrivere nel calcolo, gesticolare nel discorso) invece dello stress. Per la corsa il movimento è lecito: per gli autori è «stress fisico» | Ogni prova con e senza movimento; ablation per sensore | Senza accelerometro: 0,79 → 0,61 (feature degli autori), 0,80 → 0,70 (feature nuove). Senza movimento lo stress mentale è riconosciuto circa una volta su due (0,51) | decisioni 29, 47; notebook 03 Parte 8, notebook 04 Parte 10 |
| 2 | **Postura e orientamento del braccialetto** | Le medie dei 3 assi dicono come è tenuto il polso (in piedi nel discorso) e come è indossato il braccialetto, non quanto ci si muove | Correzione di `ddca342b` (braccialetto girato); magnitudine al posto dei 3 assi; ablation senza postura | `ddca342b`: 0,49 → 0,98 con la correzione degli assi. Senza postura lo stress mentale riconosciuto scende da 0,93 a 0,82: la postura aiutava. La magnitudine a riposo è uguale per tutti (505–527) | decisioni 18, 26, 34; notebook 03 Fase 18 |
| 3 | **Riposo sempre per primo** | Il riposo è sempre all'inizio: il braccialetto appena messo si scalda e l'elettrodo del sudore si assesta. Il modello può riconoscere «inizio dell'esperimento» | Confronto stress mentale contro sforzo fisico **senza riposo**; persona `f9513e4b` (calcolo come ultima fase); pause come riposo (il riposo non è più solo all'inizio) | Senza riposo il guadagno della temperatura resta (0,70 → 0,76). Con le pause come riposo, senza movimento: 0,74 → 0,70 | decisioni 37, 46; notebook 04 Fasi 6, 18, 25 |
| 4 | **Sudore che resta alto dopo la corsa** | Dopo la corsa il sudore resta alto per molti minuti: la fase che viene dopo «eredita» il sudore, e il modello può riconoscere l'ordine delle fasi | Reazioni brevi del sudore separate dal livello; prova con le sole reazioni | Con le sole reazioni, stress mentale contro sforzo fisico 0,773, quasi come con tutto il sudore (0,780): il guadagno viene dalle reazioni, che dipendono meno dall'ordine | decisione 38; notebook 04 Fase 18 |
| 5 | **Battito visibile solo da fermi** | Nel PPG del polso il battito si vede solo da fermi. Una colonna di variabilità del battito sarebbe piena a riposo e vuota o sbagliata sotto stress: il modello riconoscerebbe la qualità del segnale, cioè il movimento | Misurata la qualità del PPG fase per fase; variabilità del battito tenuta fuori dal modello | Finestre con il battito visibile: riposo 71% · calcolo 15% · discorso 4% · corsa 3%. Intervalli del braccialetto: 85% · 32% · 11% · 0% | decisione 40; notebook 04 Parte 5 |
| 6 | **Dati mancanti** | I dati mancano più spesso in certe fasi: «manca un valore» può diventare un indizio della fase | Righe incomplete tolte; mai una colonna «dato mancante» | 25 righe su 1.170 tolte; 3 righe di riposo senza livello del sudore | decisioni 5, 39 |
| 7 | **Pause subito dopo un compito** | Subito dopo un compito il corpo è ancora attivato: l'etichetta «riposo» è dubbia e il riposo somiglia allo stress mentale | Come riposo solo la seconda metà delle pause | Stress mentale riconosciuto 41% → 50% | decisione 46; notebook 04 Fase 25 |

## Altri controlli contro risultati troppo ottimisti

Questi non sono shortcut learning, ma errori di valutazione che fanno sembrare il modello migliore di quello che è.

| problema | che cos'è | controllo | risultato | dove |
|---|---|---|---|---|
| **Normalizzazione su tutta la sessione** | Data leakage: la media della persona di prova è calcolata anche sulle sue fasi di stress | Normalizzazione sulla baseline (primi 5 minuti di riposo, poi tolti) | Con movimento 0,93 → 0,86; senza movimento 0,80 → 0,74 | decisione 44 |
| **Persona di prova nell'addestramento** | Il modello riconosce la persona, non lo stress | Leave-one-subject-out | Sempre usato | decisione 13 |
| **Seme fortunato** | Un risultato vale solo se è più grande della variabilità dovuta al caso | Media su 3–5 semi | Random Forest 0,93–0,94; CNN senza movimento 0,59–0,60 | decisioni 31, 49 |
| **Numero di colonne nell'ablation** | Togliendo un sensore restano meno colonne, e con poche colonne Random Forest peggiora da solo | Sensore mescolato invece che tolto | `temp_sk1` senza movimento: tolta 0,55, mescolata 0,58 (partenza 0,61) | decisione 47 |
| **Rete che impara a memoria** | Una rete con pochi esempi impara le persone di addestramento | Validation per persone, early stopping, curve di loss | CNN: epoca migliore in media la 3ª senza movimento | decisioni 49, 50 |
| **Fasi incluse nella tabella** | Il paper non dice quali momenti usa | Prove con e senza fasi intermedie | Con pause, recupero e preparazione: 0,93 → 0,81 (paper 0,77) | decisione 33; notebook 03 Parte 6 |

## Frase per la tesi

«Il braccialetto riconosce bene il riposo e lo sforzo fisico, ma una parte del risultato viene da scorciatoie: il movimento, la postura, il momento dell'esperimento. Togliendole una alla volta, lo stress mentale senza movimento viene riconosciuto circa una volta su due; i segnali che aiutano davvero a separarlo dallo sforzo fisico sono il battito, le reazioni del sudore e la temperatura della pelle.»
