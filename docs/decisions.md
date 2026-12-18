# Decisioni

Ogni scelta importante: cosa ho deciso e perché.

## Pulizia dei dati

**1. Battito pari a 0 → dato mancante.** Un battito zero è impossibile: errore del sensore.

**2. Temperatura pari a 0 °C → dato mancante.** Errore del sensore (una persona, fase cognitive). Nel paper non è stato tolto e produce la coda a −8 nella Figura 4.

**3. Zeri di `stress_skin` tenuti.** È un indice calcolato dal braccialetto: lo zero significa "nessuna reazione", non è un errore.

**4. Persona `a5e823ad`: riposo escluso.** Dura 82 minuti contro i ~10 degli altri, probabile pulsante premuto male. Le fasi più corte di 0 o più lunghe di 30 minuti vengono scartate.

**5. Righe con dati mancanti tolte (25 su 1.170).** Sono poche; così il "dato mancante" non può diventare un indizio per il modello.

## Figura 4

**6. Violin plot con `cut=0`.** Il violino si ferma ai valori osservati, senza code inventate.

**7. Accelerometro: media ogni 30 secondi.** Stesso ritmo delle altre misure; il paper parla di media dell'accelerometro.

**8. Standardizzazione per persona.** Ogni persona confrontata con sé stessa. Il paper dichiara lo z-score ma non dice se per persona o globale. Effetto collaterale: su `stress_skin`, pieno di zeri, appiattisce le differenze fra fasi.

## Tabella e classificatore (passi 1-2)

**9. Un campione ogni 30 secondi.** Come gli autori.

**10. Accelerometro: media, deviazione standard e varianza per blocco.** Come gli autori (sez. 4.1.2).

**11. Sudore da un valore ogni 60 s a uno ogni 30 s,** ripetendo il valore precedente (`ffill(limit=1)`).

**12. Binario: riposo = 0; calcolo, discorso e corsa = 1.** Come il paper.

**13. Validazione leave-one-subject-out.** Come gli autori; misura il modello su persone mai viste.

**14. Iperparametri standard, senza grid search.** Il paper non dichiara i valori provati.

**15. F1 macro.** Come il paper; adatta a classi sbilanciate (65% stress, 35% riposo).

**16. `random_state=42`.** Risultati riproducibili.

**17. Riferimento: Tabella 4 del paper (89%).** La Tabella 2 ha il titolo del binario ma i numeri del ternario.

## Le due persone difficili

**18. `ddca342b`: braccialetto orientato al contrario.** A riposo è l'unica persona con asse X positivo (+442) e asse Z negativo (−106); per le altre 20 X va da −502 a −68 e Z da +79 a +492. La gravità misurata è normale (462), quindi il sensore funziona. Il modello sbaglia 18 riposi su 20 perché usa la postura del polso. Verifica (addestrando sulle altre 20): senza le medie dell'accelerometro 0,75, con solo la fisiologia 0,91. Per ora lasciata così; la magnitudine del movimento (passo 4) non dipende dall'orientamento.

**19. `a5e823ad`: errori dovuti alla normalizzazione.** Senza riposo, la media della persona è calcolata solo sulle fasi di stress: metà delle righe di stress finisce sotto la media e viene scambiata per riposo (7 errori su 11 nel calcolo, 5 su 14 nella corsa). Con solo la fisiologia resta bassa (0,69). Rispondere sempre «stress» su questa persona darebbe 1,00: il suo risultato non è confrontabile.

## Ternario (call del 6 novembre)

**20. Binario chiuso, si continua sul ternario.** Decisione della prof. Il binario resta come replica riuscita.

**21. Classi del ternario come il paper:** riposo / calcolo + discorso (stress cognitivo e sociale) / corsa (stress fisico).

**22. `a5e823ad` in sospeso, esclusa per ora.** Nel ternario non avrebbe righe della classe riposo. Interruttore `ESCLUDI` nella Fase 0 del notebook 03. Con lei inclusa RF scende da 0,91 a 0,88.

**23. Ablation per gruppi di feature, non per singola feature.** Feature collegate (std e varianza dello stesso asse) si sostituiscono a vicenda: togliendone una sola il risultato non cambia e si concluderebbe a torto che non serve. Cinque gruppi: battito, sudore, temperatura, postura (medie acc), agitazione (std e varianza acc).

**24. Riferimento minimo del ternario:** rispondere sempre la classe più numerosa (0,36).

**25. MLP con scikit-learn** (`MLPClassifier`, strati 64 e 32, early stopping, random_state 42). Rete profonda sui segnali grezzi solo come ultimo capitolo opzionale.

## Aggiornamenti del 7 novembre (dal lavoro del collega)

**26. `ddca342b`: invertire gli assi Y e Z** (media di accY e accZ × −1 prima della normalizzazione). Corregge il braccialetto ruotato di 180° attorno a X. Sul ternario ddca342b passa da 0,49 a 0,98. Sostituisce l'ipotesi precedente «X e Z». Applicata nel notebook 03 (`ASSI_GIRATI`).

**27. `a5e823ad`: tenere gli ultimi 10 minuti del riposo** (il riposo annotato dura 82 minuti, gli altri circa 10). Sostituisce l'esclusione (decisione 22). Applicata nel notebook 03 (Fase 1).

**28. Permutation importance** accanto alla MDI: più affidabile per dire quanto conta davvero un gruppo di feature. Fatta il 16 novembre (notebook 03, Fase 20): un gruppo intero mescolato sulla persona esclusa, 5 ripetizioni.

**29. Domanda di ricerca:** distinguere lo stress psicologico dal riposo e dallo stress fisico senza il movimento; ogni esperimento con e senza accelerometro.

**30. Solo le 4 fasi principali** (riposo iniziale, calcolo, discorso, corsa): sono i momenti in cui sappiamo con certezza cosa sta facendo la persona. Pause, preparazione del discorso e recupero restano fuori. La prova con tutte le fasi (RF 0,80, vicino allo 0,77 del paper) va nella relazione come probabile spiegazione della differenza.

## Aggiornamenti del 16 novembre

**31. Pulsanti premuti più volte: l'ultimo inizio che ha una fine dopo di sé, con la prima fine successiva.** Prima si prendevano il primo inizio e la prima fine. Per `3f27501c` il calcolo preso era un tentativo interrotto di 2 minuti invece del calcolo vero di 5 minuti (con gli errori annotati). La regola «ultima fine» del collega da noi non va: togliendo le parentesi dai nomi, `7bb4dafd` avrebbe un riposo lungo un'ora. Se la fine non ha orario (`7bb4dafd`, calcolo) la fase viene saltata con un avviso. Effetto: 1.165 → 1.170 righe; RF 0,93 (con la tabella vecchia, 5 semi diversi davano 0,93–0,94: lo 0,94 era un seme fortunato).

**32. MLP: solo scikit-learn, una configurazione.** `MLPClassifier(hidden_layer_sizes=(64, 32), max_iter=1000, random_state=42)` (senza early stopping, vedi decisione 42), senza prove di architetture e senza PyTorch. Serve a dire se il limite sta nel modello o nelle feature: con le 12 feature degli autori pareggia Random Forest (0,93 contro 0,93). Si riprova una volta con le feature nuove. PyTorch solo se si fa la rete profonda.

**33. Parte 6 nel notebook 03:** le fasi intermedie si leggono solo per spiegare la differenza con il paper (pause e recupero = riposo, preparazione = stress; tutte le pause di una persona). Con tutto RF 0,81 (paper 0,77). Il lavoro resta sulle 4 fasi principali (decisione 30).
## Feature nuove (17 novembre)

**34. Magnitudine del movimento come misura principale del movimento nelle nostre prove.** √(accX² + accY² + accZ²), media e deviazione standard ogni 30 s. Non dipende da come è girato il braccialetto (a riposo `ddca342b` ha 505 come gli altri, 505–527, senza correzioni) e non contiene la postura: misura solo quanto ci si muove. Le 9 colonne degli autori restano solo per il confronto con il paper. Ogni prova «con movimento» si può fare nelle due versioni; quella principale è con la magnitudine.

**35. `temp_sk1` sostituita dalla temperatura della pelle.** `temp_sk1` coincide con `cbt` (differenza media 0,001 °C), la temperatura corporea interna stimata dal braccialetto: è quasi costante (37,2 °C in tutte le fasi) e per questo non serviva. Dal file `heat_flux_sensor_temperature` (1 Hz): `skin_temp` (media, deviazione standard, pendenza in °C al minuto) e `heatflux` (media). Valori della pelle sotto 15 °C → mancanti (nessuno nelle nostre righe).

**36. Feature nuove sugli stessi blocchi da 30 s del notebook 03** (stesse 1.170 righe), così i risultati si confrontano direttamente. La finestra da 60 s si decide quando serve (variabilità del battito dal PPG).

**37. Controllo del riposo come prima fase.** Il riposo è sempre all'inizio, con il braccialetto appena messo che si scalda: una feature che dipende dal tempo può riconoscere «inizio dell'esperimento». Per ogni feature nuova legata al tempo si controlla anche il confronto stress cognitivo contro stress fisico, senza riposo.

**38. Sudore: il segnale grezzo `bioz` invece del solo indice `stress_skin`.** `bioz` è la conduttanza della pelle a 25 Hz (sale quando si suda). In logaritmo, così una variazione dell'1% conta uguale per tutti; per ogni blocco da 30 s: livello (mediana mobile su 20 s), pendenza, numero di reazioni (picchi con prominenza ≥ 0,01, cioè circa 1%) e ampiezza totale. Soglia provata fra 0,5% e 5%: nessuna differenza (ternario 0,80–0,81, cognitivo contro fisico 0,77–0,78). Da solo l'indice `stress_skin` fa 0,36 (quasi il caso), il segnale grezzo 0,61. `stress_skin` resta nella fisiologia per non togliere niente rispetto agli autori.

**39. Righe senza livello del sudore tolte** (3 blocchi di riposo all'inizio, segnale insufficiente): da 1.170 a 1.167. Il riferimento «fisiologia degli autori» passa da 0,74 a 0,75.

**40. Variabilità del battito (PPG): documentata, non entra nel modello.** Il battito si vede bene nel PPG del polso quasi solo a riposo: finestre da 10 s con il battito visibile (più di metà dell'energia fra 0,5 e 4 Hz alla frequenza del cuore) riposo 71% · calcolo 15% · discorso 4% · corsa 3%, con risultati simili su tutti i canali (verde, rosso, infrarosso, `ppg3`). Anche gli intervalli del braccialetto (`rr_interval`) coprono il 85% del riposo, il 32% del calcolo, l'11% del discorso e lo 0% della corsa. Una colonna di variabilità del battito sarebbe piena a riposo e vuota o sbagliata sotto stress: il modello imparerebbe la qualità del segnale (cioè il movimento), non lo stress. È un limite del braccialetto da polso, da dichiarare nella tesi; spiega anche perché gli autori hanno scartato gli intervalli RR. Decisione mia, 19 novembre.

**41. MLP con le feature nuove: in attesa.** Decisione mia, 19 novembre. Fatta il 23 novembre (decisione 43).

**42. MLP senza early stopping** (22 novembre). Con `early_stopping=True` la rete mette da parte il 10% dei dati di addestramento per decidere quando fermarsi, e con circa 1.100 righe si fermava troppo presto: 0,86 invece di 0,93. Trovato confrontando il notebook del collega (stessa MLP, 0,93). Senza early stopping: accuracy 0,93 ± 0,07 (5 semi 0,92–0,93), recall riposo 0,95 · cognitivo 0,91 · fisico 0,94; solo fisiologia 0,75. Le conclusioni «la MLP è sotto Random Forest» e «è instabile» erano dovute a questa impostazione: la MLP **pareggia** Random Forest.

**43. MLP con le feature nuove** (23 novembre, notebook 04 Parte 8). La stessa MLP del notebook 03 (64 e 32 neuroni, senza early stopping), sulle stesse prove di Random Forest. Senza movimento (media su 5 semi): fisiologia autori 0,74 · + temperatura 0,76 · + sudore **0,78** (Random Forest 0,75 · 0,80 · **0,83**). Cognitivo contro fisico senza riposo: 0,72 → 0,73 (Random Forest 0,72 → 0,78). Con la magnitudine 0,86 (RF 0,90); con il movimento degli autori 0,93 (RF 0,93). Le feature nuove aiutano soprattutto Random Forest: la MLP ne approfitta poco. In alcune prove la MLP arriva a 1.000 iterazioni senza convergere del tutto (`ConvergenceWarning`): l'avviso è silenziato. Nessuna altra configurazione provata (decisione 32).

## Call del 30 novembre

**44. Normalizzazione sulla baseline di ogni persona** (indicazione della prof, 30 novembre; prove del 2 dicembre). Prima ogni persona era normalizzata sulla media e sulla deviazione standard di tutta la sessione, come fanno gli autori. Questo metodo usa anche le fasi di stress della persona di prova e rende il compito più facile: la media cade a metà fra riposo e stress. Ora ogni persona è normalizzata sul suo riposo iniziale:
- i **primi 5 minuti** del riposo (10 righe) fanno da riferimento e vengono tolti dalla tabella; gli **ultimi 5** restano come classe «riposo». Le righe scendono a 957;
- formula: (valore − media del riposo) ÷ deviazione standard del riposo. Se la deviazione standard di una persona è più piccola della mediana fra le persone, si usa la mediana: senza questo minimo i segnali quasi fermi a riposo (`temp_sk1`, `stress_skin`) esplodono.

Confronto sulle stesse 957 righe (Random Forest, 5 semi). Senza movimento, autori → + temperatura → + sudore: sessione 0,71 → 0,76 → 0,80; baseline 0,67 → 0,70 → 0,74. Mentale contro fisico: sessione 0,72 → 0,78; baseline 0,65 → 0,73. Con tutte le feature degli autori: 0,93 → 0,86.

Lettura: la normalizzazione sulla sessione era ottimista di circa 5 punti (data leakage: usa dati della persona di prova, comprese le fasi di stress), ma il contributo delle feature nuove resta (circa +7 punti). Varianti scartate:
- solo differenza dal riposo: le feature nuove non aiutano più;
- differenza ÷ deviazione standard della sessione: usa ancora tutta la sessione;
- z-score sul riposo senza minimo: i valori esplodono;
- riposo intero come riferimento e come classe: il riposo da riconoscere è lo stesso usato come riferimento.

Rifatto nel notebook 04, **Fase 29** (4 dicembre; 957 righe, RF, 5 semi). Con movimento (autori) / senza movimento autori → + temperatura → + sudore / cognitivo contro fisico: sessione 0,93 / 0,71 → 0,76 → 0,80 / 0,78; solo differenza 0,88 / 0,70 → 0,69 → 0,70 / 0,71; differenza ÷ std della sessione 0,91 / 0,70 → 0,73 → 0,73 / 0,72; z-score senza minimo 0,79 / 0,66 → 0,71 → 0,72 / 0,70; **z-score con minimo 0,86 / 0,67 → 0,70 → 0,74 / 0,71**. Qui «cognitivo contro fisico» è calcolato dalle previsioni a tre classi (fra le righe di stress riconosciute come stress, quante hanno il tipo giusto), quindi non coincide con i numeri del 2 dicembre.

**45. «Segnali corporei» e «segnali di movimento»** (2 dicembre). Nella tesi e nei documenti:
- **segnali corporei** = battito, sudore, temperatura (prima «fisiologia» o «feature fisiologiche»);
- **segnali di movimento** = accelerometro: le 9 colonne degli autori e la magnitudine.

«Senza movimento» vuol dire con i soli segnali corporei.

**46. Finestre di riposo: la seconda metà delle pause** (prof il 2 e il 4 dicembre; scelta nostra il 4 dicembre). La prof ha confermato:
- la separazione dei primi 5 minuti;
- la stessa normalizzazione (z-score sulla baseline, decisione 44) per tutte le finestre;
- il classificatore sempre a tre classi;
- la possibilità di usare come riposo anche le pause fra i compiti.

Ha chiesto di riportare nella tesi tutti e tre gli esperimenti, con una tabella di confronto delle strategie. Risultati (Random Forest, 3 classi, 5 semi; «mentale» = stress mentale riconosciuto senza movimento):

| finestre di riposo | righe | classe più numerosa | con movimento (autori) | senza movimento (corporei nuovi) | mentale |
|---|---|---|---|---|---|
| solo riposo iniziale (ultimi 5 min) | 957 | 0,42 | 0,86 | 0,74 | 0,65 |
| + pause intere | 1.577 | 0,53 | 0,79 | 0,71 | 0,40 |
| **+ seconda metà delle pause** | 1.270 | 0,41 | 0,79 | 0,70 | 0,51 |

Con la normalizzazione sulla sessione le stesse tre righe danno 0,93 / 0,84 / 0,88 con movimento e 0,80 / 0,82 / 0,79 senza movimento: con le pause la sessione «si adatta» di più, perché il riferimento contiene anche le pause.

**Scelta: seconda metà delle pause** come impostazione principale per ablation, MLP e CNN. Motivi:
1. il riposo non è più solo all'inizio della sessione, quindi toglie la scorciatoia «riposo = primi minuti, braccialetto che si scalda» (shortcut learning);
2. scarta i minuti subito dopo il compito, in cui il corpo è ancora attivato e l'etichetta «riposo» è dubbia (stress mentale 41% → 50%);
3. più esempi di riposo (523 invece di 210 nel notebook 04, 526 nel notebook 03; prima qui era scritto 518 per errore) e classi bilanciate (classe più numerosa 0,41).

Prezzo: numeri più bassi della versione senza pause, che resta come riferimento «facile». Numeri del notebook 04, Parte 9 (Fasi 23–28; notebook 03, Parte 7 per le feature degli autori e i sei classificatori). Con l'impostazione scelta, senza movimento: 0,61 → 0,68 → 0,70 (cognitivo contro fisico 0,63 → 0,73); con la magnitudine 0,80; MLP sotto Random Forest (0,64 senza movimento).

**47. Ablation per sensore, con il controllo del sensore mescolato** (6–7 dicembre; indicazione della prof del 30 novembre). Con l'impostazione scelta (decisione 46) si toglie un sensore alla volta, come se il braccialetto non lo avesse: accelerometro, battito, sudore, temperatura. Random Forest, media su 5 semi. Le colonne dello stesso sensore escono insieme:
- feature degli autori (notebook 03, Parte 8, Fasi 32–35): accelerometro = le 9 colonne `acc*`; battito = `bpm`; sudore = `stress_skin`; temperatura = `temp_sk1`;
- feature nuove (notebook 04, Parte 10, Fasi 30–33): «tutte» = segnali corporei nuovi + magnitudine (decisione 34); accelerometro = magnitudine; sudore = `stress_skin` + le 4 feature da `bioz` (stessi elettrodi); temperatura = le 4 feature della pelle e del flusso di calore.

Oltre alle prove chieste dalla prof («tutte» meno un sensore) c'è un secondo blocco **senza accelerometro**, in cui si toglie uno dei segnali corporei: con il movimento presente un sensore potrebbe sembrare inutile solo perché il movimento lo sostituisce. È un'aggiunta nostra.

**Controllo del sensore mescolato.** Togliere un sensore cambia anche il numero di colonne. Con le feature degli autori, senza movimento, ne restano due, e con così poche colonne Random Forest peggiora per conto suo. Per questo ogni prova è ripetuta con i valori del sensore **mescolati a caso dentro ogni persona**: le colonne restano, l'informazione sparisce (come nella permutation importance, decisione 28). Il calo vero è quello con il sensore mescolato.

Accuracy, sensore tolto / mescolato:

| prova | feature degli autori (1.273 righe) | feature nuove (1.270 righe) |
|---|---|---|
| tutte | 0,79 | 0,80 |
| senza accelerometro | 0,61 / 0,61 | 0,70 / 0,71 |
| senza battito | 0,76 / 0,76 | 0,73 / 0,73 |
| senza sudore | 0,80 / 0,80 | 0,77 / 0,77 |
| senza temperatura | 0,79 / 0,79 | 0,81 / 0,80 |
| senza movimento, senza battito | 0,44 / 0,45 | 0,58 / 0,58 |
| senza movimento, senza sudore | 0,58 / 0,60 | 0,66 / 0,68 |
| senza movimento, senza temperatura | 0,55 / 0,58 | 0,65 / 0,66 |

Lettura:
1. conta soprattutto l'**accelerometro** (−18 punti con le feature degli autori, −10 con le nuove);
2. fra i segnali corporei conta soprattutto il **battito**: con la magnitudine, senza battito lo stress mentale riconosciuto scende da 0,66 a 0,50 (la magnitudine non contiene la postura, e a separare il calcolo dal riposo resta il battito);
3. **sudore e temperatura** servono con le feature nuove e soprattutto senza movimento, per separare stress mentale e sforzo fisico: «cognitivo contro fisico» 0,73 → 0,68 senza sudore e 0,66 senza temperatura (sensore mescolato). Con le feature degli autori valgono 1–3 punti, come nella permutation importance di novembre.

**`temp_sk1`.** Senza movimento, toglierla sembrava costare 6 punti (0,61 → 0,55). Controllato il 6 dicembre: non sembra calcolata dal battito (correlazione con `bpm` dentro ogni persona da −0,61 a +0,47, mediana −0,29; il battito ne spiega il 16% delle variazioni), e metà del calo veniva dal numero di colonne (mescolata 0,58).

Il paper non ha un'ablation per sensore (solo «segnali corporei» e «movimento»): è un contributo nostro. Confronto con la Tabella 2 (Random Forest): tutte le feature degli autori 0,77 nel paper, 0,79 noi; soli segnali corporei 0,66 nel paper, 0,61 noi con le feature degli autori e 0,70 con quelle nuove. Le impostazioni sono diverse (normalizzazione, fasi incluse), quindi il confronto è indicativo.

**48. CNN, prima versione: senza pause** (7 dicembre; scelta di Matteo). La piccola CNN (indicazione della prof del 30 novembre) è provata prima nell'impostazione più semplice: 4 fasi principali, ultimi 5 minuti del riposo iniziale come classe «riposo», **senza pause**, normalizzazione sulla baseline (decisione 44) applicata ai segnali grezzi. Cambia in parte la decisione 46, che metteva le pause anche per la CNN. Motivi: per una cosa nuova (PyTorch, validation per persone, early stopping) si cambia una cosa alla volta; le pause sono il caso più difficile e un risultato basso non direbbe se il problema è la rete o i dati; il confronto con Random Forest in questa impostazione c'è già. La versione con la seconda metà delle pause viene dopo, se questa funziona.

Prima versione (7 dicembre; sostituita dalla seconda, decisione 49):
- canali: sudore (`bioz`, in logaritmo), temperatura della pelle, PPG verde, magnitudine (solo nella versione con movimento); tutti a 32 Hz, finestre da 30 s (960 punti); finestre con più del 20% di valori mancanti in un canale scartate → 964 finestre (Random Forest: 957 righe);
- il battito del braccialetto (`bpm`) **non** è fra i canali: la rete deve ricavarlo dal PPG;
- rete: 2 strati convoluzionali (16 e 32 filtri da 7 punti, `ReLU`, `MaxPool` da 4), media globale, uscita a 3 classi; 4.179 pesi; `Adam` (lr 0,001), gruppi da 32;
- validation per persone: in ogni giro del leave-one-subject-out 4 delle 20 persone di addestramento, scelte a caso; early stopping con pazienza 8, massimo 60 epoche, pesi dell'epoca migliore; 3 semi.

Risultati (accuracy, media su 3 semi):

| | CNN | RF, media e std delle stesse finestre | RF, feature a mano (notebook 04) |
|---|---|---|---|
| senza movimento | **0,46** (semi 0,42–0,50) | 0,61 | 0,74 |
| con movimento | **0,83** (semi 0,79–0,85) | 0,83 | 0,88 |

Con il movimento la CNN riconosce molto bene lo sforzo fisico (0,93) e pareggia Random Forest sui segnali grezzi. Senza movimento resta sotto anche al controllo con media e deviazione standard: l'informazione c'è, ma la rete non la trova. Le curve di loss mostrano overfitting precoce: senza movimento l'epoca migliore è in media la 9ª, poi la loss di validation risale mentre quella di addestramento continua a scendere. Con meno di 1.000 finestre le feature fatte a mano battono la rete; manca anche il battito del braccialetto, e il PPG grezzo è coperto dal movimento. Nessuna altra configurazione provata (decisione 32).

**49. CNN, seconda versione: finestre da 10 s e struttura del collega** (8 dicembre; scelta di Matteo). La prima versione (decisione 48) aveva poche finestre (964) e senza movimento imparava a memoria le persone di addestramento. Confrontando con la CNN del collega (`pipeline.ipynb`, commit del 1° dicembre) e provando la sua rete sui nostri dati (senza movimento 0,56 contro 0,46, con movimento 0,84 contro 0,83, un seme), si è deciso di prendere da lui **finestre e struttura della rete**, tenendo le nostre scelte di metodo.

Dal collega:
- finestre da **10 s** a **25 Hz** (250 punti), una dopo l'altra dentro le fasi: 2.890 finestre dopo il riferimento (tre volte la prima versione);
- rete: **4 blocchi** (convoluzione con 32 filtri da 7 punti, BatchNorm, ReLU, MaxPool da 2), media globale, dropout 0,3, uscita a 3 classi; 22.883 pesi; `AdamW` (lr 0,001, weight decay 0,01); pesi per classe nella loss.

Nostro, diverso dal collega:
- **normalizzazione sulla baseline** (decisione 44; lui usa tutta la sessione, cioè il data leakage tolto a dicembre); riferimento = prime 30 finestre (5 minuti) di riposo, poi tolte;
- **riposo** = ultimi 5 minuti del riposo iniziale, senza pause (decisione 48; lui usa tutti i 10 minuti);
- **canali**: sudore (`bioz` in log), temperatura della pelle, PPG verde, e la **magnitudine** nella versione con movimento (lui: 3 assi dell'accelerometro, che contengono la postura, e i 3 PPG; niente temperatura);
- **versione senza movimento** (lui non la fa);
- **early stopping** su 4 persone di validation, pazienza 8, massimo 60 epoche, con le curve di loss (lui: 20 epoche fisse, senza validation);
- **3 semi** (lui: uno).

Risultati (accuracy, media su 3 semi; notebook `05_cnn.ipynb`, che ora contiene solo questa versione):

| | CNN, prima versione | **CNN, seconda versione** | RF, media e std delle stesse finestre | RF, feature a mano (30 s) |
|---|---|---|---|---|
| senza movimento | 0,46 | **0,59** (0,59–0,60) | 0,60 | 0,74 |
| con movimento | 0,83 | **0,83** (0,82–0,84) | 0,82 | 0,88 |

Senza movimento la rete migliora di 13 punti ed è stabile fra i semi; riconosce il riposo (0,86) ma lo stress mentale una volta su due (0,52). Pareggia Random Forest su media e deviazione standard dei segnali grezzi e resta sotto le feature fatte a mano. Curve di loss: senza movimento l'epoca migliore è in media la 3ª, poi la rete comincia a imparare a memoria. Con il movimento riconosce molto bene lo sforzo fisico (0,94). Il collega arriva a 0,90 con movimento per l'impostazione (postura, normalizzazione sulla sessione, riposo intero), non per la rete. Nella tesi va dichiarato che la struttura della rete viene dal lavoro del collega.

**Confronto alla pari** (8 dicembre, notebook 05 Fase 11). La CNN non ha il battito del braccialetto (`bpm`), che è un valore già calcolato. Togliendolo anche alle feature fatte a mano (stessa impostazione senza pause): senza movimento Random Forest 0,74 → 0,65, MLP 0,66 → 0,57, contro la CNN 0,59; con movimento Random Forest 0,88 → 0,81, MLP 0,84 → 0,76, CNN 0,83. A parità di informazione la CNN sta fra la MLP e Random Forest: gran parte della distanza veniva dal battito del braccialetto.

**50. Curva di loss della MLP con validation per persone** (8 dicembre; indicazione della prof del 30 novembre). Notebook 04, Parte 11. La stessa MLP (64 e 32 neuroni) è addestrata un'epoca alla volta con `partial_fit`; in ogni giro del leave-one-subject-out 4 delle 20 persone di addestramento, scelte a caso, fanno da validation. Dopo ogni epoca si misura la `log_loss` su addestramento e validation; si tiene la rete dell'epoca con la validation migliore e ci si ferma dopo 20 epoche senza miglioramenti (massimo 300). È diverso da `early_stopping=True` (decisione 42), che teneva da parte il 10% delle righe a caso, quindi righe delle stesse persone. Impostazione scelta (baseline e seconda metà delle pause), 3 semi.

Risultati (accuracy): senza movimento 0,68 (senza early stopping 0,64; Random Forest 0,70); con la magnitudine 0,77 (0,75; Random Forest 0,80). Epoca migliore in media la 19ª senza movimento e la 22ª con la magnitudine: poi la loss di validation risale mentre quella di addestramento continua a scendere. La MLP migliora un po', ma resta sotto Random Forest.

**51. Misure complete e test persona per persona** (8 dicembre; dall'analisi del progetto). Notebook 04, Parte 12 (Fasi 37–39).

Da dicembre l'accuracy era calcolata su tutte le finestre (righe giuste ÷ righe totali), a novembre come media delle accuracy delle 21 persone: le persone con più righe pesano in modo diverso. Per le prove principali si danno ora tutte e due, con la **deviazione standard fra le persone** e la **F1 macro** (Random Forest, 5 semi, impostazione scelta):

| prova | accuracy (tutte le finestre) | accuracy (media per persona) | std fra le persone | F1 macro |
|---|---|---|---|---|
| movimento e segnali corporei degli autori | 0,79 | 0,79 | 0,13 | 0,78 |
| senza movimento, segnali corporei degli autori | 0,61 | 0,61 | 0,14 | 0,59 |
| + temperatura della pelle | 0,68 | 0,67 | 0,08 | 0,66 |
| + sudore grezzo | 0,70 | 0,70 | 0,07 | 0,69 |
| segnali corporei nuovi + magnitudine | 0,80 | 0,81 | 0,08 | 0,80 |

Le misure dicono la stessa cosa (differenze di un punto). Nella tesi: accuracy su tutte le finestre come numero principale, media per persona ± std e F1 macro nella tabella dei risultati.

**Test di Wilcoxon** sulle accuracy delle 21 persone (`scipy.stats.wilcoxon`): dice se un miglioramento si ripete sulle persone o può venire dal caso.

| confronto | prima → dopo | persone che migliorano | p |
|---|---|---|---|
| senza movimento: autori → + temperatura | 0,61 → 0,67 | 13 su 21 | 0,067 |
| + temperatura → + sudore | 0,67 → 0,70 | 15 su 21 | 0,076 |
| **autori → segnali corporei nuovi** | 0,61 → 0,70 | **17 su 21** | **0,003** |
| segnali corporei nuovi → + magnitudine | 0,70 → 0,81 | 20 su 21 | < 0,001 |
| MLP (early stopping per persone) → Random Forest | 0,68 → 0,70 | 13 su 21 | 0,34 |

Lettura: le feature nuove nel loro insieme migliorano davvero; temperatura e sudore presi uno alla volta no (con 21 persone servono differenze più grandi). Random Forest e MLP si equivalgono. Con le feature nuove la deviazione standard fra le persone si dimezza (0,14 → 0,07).

**52. Il binario resta con il metodo degli autori** (8 dicembre). Il notebook 02 (binario, chiuso il 6 novembre) usa la normalizzazione su tutta la sessione e non ha le correzioni venute dopo (`ddca342b`, `a5e823ad`, pulsanti doppi): è la replica del paper, non va rifatto. Lo dichiarano una nota nel notebook 02 e il README. Il notebook 01 e il 02 sono stati rieseguiti, così nella repo hanno gli output; nel notebook 02 «fisiologia» è diventato «segnali corporei» (decisione 45), e la figura `importanza_feature_rf.png` è stata rifatta con la nuova legenda.

## Chiusura della repo (18 dicembre)

**53. Repo pubblica, codice con licenza MIT, guide fuori dalla repo** (18 dicembre). Il progetto è concluso. La repo resta pubblica; il codice ha licenza MIT, il dataset resta fuori con la sua licenza (CC BY-NC 4.0). Le guide PDF dei notebook e la preparazione delle call (`docs/guide/`) sono materiale personale: tolte dalla repo e aggiunte al `.gitignore` (restano in `Desktop\TIROCINIO\07_guide_notebook`). Restano nella cronologia dei commit passati. Aggiunti `requirements.txt`, `CITATION.cff` e un'anteprima animata di 24 secondi in `media/`, con una storia sua (il battito che diventa la barra dell'accuracy e poi le 21 persone) (GIF in cima al README); tolte le cartelle vuote (`src/` e i `.gitkeep`). Nel README le sezioni «Conclusioni», «Limiti» e «Sviluppi futuri» prendono il posto di «Prossimi passi».

## Da decidere

- Fase di preparazione del discorso: conta come stress? (per ora esclusa)
- Standardizzazione del sudore con la mediana invece della media (passo 4)
- Passo 3 (confronto fisiologia / movimento): da chiedere alla prof prima di procedere
- Compito senza corsa (riposo contro calcolo + discorso): da proporre alla prof come domanda
- `ddca342b` e `a5e823ad`: tenerle o escluderle dalla valutazione (da chiedere alla prof)
- Finestre da 60 s per le feature del battito

## Note di metodo

- La normalizzazione per persona usa tutte le righe della persona, compresa quella di prova. Non usa le etichette ed è la scelta degli autori, ma va dichiarata.
