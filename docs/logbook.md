# Diario di lavoro

Una voce per sessione: cosa ho fatto, cosa ho scoperto, prossimo passo.

---

## Settimana 1

**Fatto**
- Letto il paper di VitaStress e la versione arXiv con il benchmark
- Corso Google sulle reti neurali, basi di PyTorch
- Scaricato il dataset su Colab: 21 persone, 13 file ciascuna
- Letto il file delle annotazioni e trovato gli orari delle quattro fasi
- Violin plot del battito per una persona, poi delle sei variabili della Figura 4

**Scoperto**
- I nomi degli eventi nelle annotazioni non sono uniformi (`Physical: Start` / `Physical Start`)
- Un battito pari a zero nella fase fisica: errore del sensore
- Le date sono spostate al 2035 per anonimato

---

## Settimana 2 — Figura 4

**Fatto**
- Figura 4 riprodotta su tutti i 21 soggetti, standardizzata per persona
- Confronto con la figura del paper, riquadro per riquadro
- Guida PDF della Figura 4

**Scoperto**
- La figura coincide con quella del paper per tutte e sei le misure
- La coda a −8 della temperatura nel paper è un valore a 0 °C (errore del sensore) non rimosso
- In tre punti il testo del paper descrive andamenti che la sua figura non mostra (sudore, temperatura, accX)
- `stress_skin` è pieno di zeri (20–45%): la standardizzazione appiattisce le differenze fra fasi

---

## Settimana 3 — Tabella e classificatore

**Fatto**
- Indicazioni della prof: replicare il classificatore binario, usare i grezzi per nuove feature, poi MLP
- Documentato quali feature usano gli autori (`feature_autori.md`) e il piano (`piano.md`)
- Passo 1: tabella come gli autori, 1.145 righe da 30 s
- Passo 2: sei classificatori con leave-one-subject-out
- Quattro grafici dei risultati e guida PDF dei passi 1-2

**Risultati**
- Random Forest 0,93 ± 0,11 contro 0,89 ± 0,11 del paper: replica in linea
- 19 persone su 21 sopra 0,85; due intorno a 0,62 (`ddca342b`, `a5e823ad`)
- Le feature di movimento pesano circa il 61% delle decisioni di Random Forest

**Scoperto**
- La pipeline del paper (Figura 3 arXiv) coincide con la nostra
- Dalle loro matrici di confusione: 1.114 righe contro le nostre 1.145
- I titoli delle tabelle del paper sono scambiati: il binario all'89% è la Tabella 4

**Prossimo passo**
- Call di aggiornamento con la prof

---

## Settimana 4 — Preparazione alla call con la prof

**Fatto**
- Riletto lo scambio di mail: il piano concordato è replica → feature dai grezzi → MLP
- Pronta la lista delle feature usate dagli autori, chiesta dalla prof (`feature_autori.md`)
- Preparata la call di aggiornamento sui passi 1 e 2
- Analizzate le due persone su cui il modello sbaglia (notebook 02, Parte 4), con l'aiuto di Claude
- Mandato alla prof il documento di aggiornamento e chiesto un incontro

**Scoperto**
- `ddca342b` ha il braccialetto orientato al contrario: il modello sbaglia 18 riposi su 20 perché usa la postura del polso; con solo la fisiologia arriva a 0,91
- `a5e823ad` sbaglia per la normalizzazione: senza riposo, la media è calcolata solo sullo stress
- Importanza per gruppo: battito 0,35, sudore + temperatura 0,04, medie dell'accelerometro 0,29, std e varianza 0,32

**Da chiedere alla prof**
- Il confronto tutti / solo fisiologia / solo movimento va fatto? Non era nel piano concordato, ma sono righe della Tabella 4 del paper
- Ha senso un compito senza corsa, per capire se il modello riconosce lo stress o solo il movimento?
- Via libera alle feature nuove dai segnali grezzi e ordine con cui calcolarle
- Tabella 2 o Tabella 4 come riferimento
- Normalizzazione per persona: limite o variante con il solo riposo?
- Finestre da 60 secondi

**Prossimo passo**
- Dopo la call: passo 3 se confermato, altrimenti direttamente passo 4

---

## Settimana 5 — Call con la prof e inizio del ternario

**Fatto**
- Call con la prof (6 novembre), preparata con il recap PDF
- Notebook 03: ternario come gli autori, matrice di confusione, ablation per gruppi, MLP (primo giro)
- README della repo arricchito con i grafici del passo 1, del passo 2 e delle due persone difficili

**Decisioni della prof**
- binario chiuso, si continua sul ternario
- to do: ternario, feature nuove dai grezzi, MLP sul ternario
- rete profonda sui grezzi solo se c'è tempo
- `a5e823ad` in sospeso

**Risultati (primo giro, RF, 20 persone)**
- ternario: 0,91 contro 0,77 del paper
- solo fisiologia 0,76 · solo movimento 0,87
- la fisiologia riconosce il riposo (0,91) ma confonde stress cognitivo e fisico (0,68 e 0,66)
- MLP 0,86

**Da capire**
- perché sul ternario siamo 8–14 punti sopra il paper (sul binario erano 0–7)

**Prossimo passo**
- Indagare la differenza con il paper, poi le feature nuove

---

## 7 novembre — Ternario sistemato, lavoro del collega

**Fatto**
- Cercata la causa della differenza col paper sul ternario: normalizzazione e modo di contare non c'entrano; includendo pause, recupero e preparazione del discorso RF scende a 0,80 (paper 0,77). Decisione: restare sulle 4 fasi principali
- Letto il lavoro del collega (stessa pipeline, risultati ancora più alti dei nostri)
- Adottate due sue correzioni: `a5e823ad` con gli ultimi 10 minuti del riposo, `ddca342b` con gli assi Y e Z invertiti (la mia ipotesi X e Z era sbagliata)
- Notebook 03 aggiornato ed eseguito; README con la sezione del ternario
- Animazione della MLP (pagina interattiva)

**Risultati (ternario, 21 persone)**
- RF 0,94 ± 0,06 · XGB 0,93 · MLP 0,88
- solo fisiologia 0,74: riposo 0,91, cognitivo 0,65, fisico 0,62
- `ddca342b` da 0,49 a 1,00 con la correzione degli assi

**Capito**
- per gli autori la corsa è stress fisico: usare il movimento per riconoscerla è corretto; la domanda della tesi è la parte psicologica
- domanda di ricerca: con feature fisiologiche migliori, il braccialetto distingue lo stress psicologico dallo sforzo fisico senza il movimento?

**Prossimo passo**
- Studiare il notebook 03 (Parti 1–5), poi le feature nuove dai segnali grezzi

---

## 16 novembre — Correzione degli orari

**Fatto**
- Confrontato il notebook 03 con quello del collega: trovati 5 casi di pulsanti premuti più volte nelle annotazioni
- Corretta `trova_orari` (Fase 1): ultimo inizio che ha una fine dopo di sé, con la prima fine successiva; avviso quando manca l'orario della fine
- Notebook 03 rieseguito, README e grafici aggiornati

**Risultati (ternario, 21 persone, 1.170 righe)**
- RF 0,93 ± 0,07 · XGB 0,93 · LR 0,91 · LDA 0,90 · kNN 0,89 · DT 0,85 · MLP 0,86
- solo fisiologia 0,74: riposo 0,89, cognitivo 0,67, fisico 0,64
- `3f27501c` 1,00

**Capito**
- RF con 5 semi casuali diversi varia fra 0,93 e 0,94: una differenza di un punto non è un risultato

**Pomeriggio: permutation importance e Parte 6**
- Notebook 03, Fasi 20–21: permutation importance per gruppo sulla persona esclusa. Contano postura (0,26), battito (0,22) e agitazione (0,20); sudore e temperatura quasi zero. La MDI sopravvalutava l'agitazione (0,39)
- Notebook 03, Parte 6 (Fasi 24–26): aggiungendo pause, recupero e preparazione del discorso RF scende da 0,93 a 0,81 (paper 0,77). Crolla lo stress cognitivo (0,66): le pause, seduti con il battito ancora alto, somigliano al calcolo
- Guida PDF del notebook 03

**Prossimo passo**
- Feature nuove dai segnali grezzi: magnitudine del movimento, temperatura, sudore (`bioz`), PPG

---

## 17 novembre — Feature nuove: magnitudine e temperatura della pelle

**Fatto**
- Notebook 04 (`04_feature_nuove.ipynb`): stessa tabella del notebook 03 più 6 colonne nuove da due segnali grezzi
- Magnitudine del movimento (media e std): misura del movimento che non dipende dall'orientamento del braccialetto
- Temperatura della pelle e flusso di calore dal file `heat_flux_sensor_temperature`

**Scoperto**
- `temp_sk1`, la temperatura usata dagli autori, è la temperatura interna stimata (`cbt`), quasi costante: per questo non serviva
- La pelle si scalda a riposo e nel calcolo, si raffredda nella corsa e nel discorso (pendenza media per fase: +0,21 · +0,10 · −0,19 · −0,02 °C al minuto)
- La colonna `body_pose` dell'accelerometro vale sempre 1: inutile

**Risultati (Random Forest, 1.170 righe)**
- Senza movimento: fisiologia degli autori 0,74 → fisiologia nuova **0,80** (media su 5 semi; cognitivo 0,67 → 0,72, fisico 0,64 → 0,75)
- Controllo senza riposo, cognitivo contro fisico: 0,70 → **0,76** (classe più numerosa 0,54)
- Con la magnitudine: 0,88–0,89 (con fisiologia degli autori o nuova: con il movimento la temperatura non aggiunge niente)
- Con tutto (autori + nuove): 0,94, come il notebook 03

**Prossimo passo**
- Sudore da `bioz`: reazioni, ampiezza, livello di fondo

---

## 18 novembre — Feature nuove: sudore dal segnale grezzo

**Fatto**
- Aggiornamento per la prof (`aggiornamento_tirocinio_18_novembre.pdf`), nello stile del documento del 6 novembre
- Notebook 04, Parte 4: sudore dal segnale grezzo `bioz` (conduttanza della pelle, 25 Hz): livello, pendenza, reazioni, ampiezza

**Scoperto**
- Il segnale sale quando si suda: dopo la corsa resta alto per molti minuti
- A riposo il segnale sta ancora salendo (l'elettrodo si assesta): il livello dipende dall'ordine delle fasi
- Nel discorso ci sono buchi improvvisi dovuti ai movimenti del polso
- Reazioni per blocco da 30 s: riposo 0,78 · calcolo 1,78 · corsa 1,51 · discorso 2,20
- L'indice `stress_skin` da solo fa 0,36 (quasi il caso), il segnale grezzo 0,61

**Risultati (Random Forest, 1.167 righe, media su 5 semi)**
- Senza movimento: autori 0,75 → + temperatura 0,80 → + sudore grezzo **0,83** (cognitivo 0,69 → 0,76)
- Cognitivo contro fisico, senza riposo: 0,72 → 0,76 → **0,78**
- Con la magnitudine: 0,90; con tutto: 0,95

**Prossimo passo**
- Variabilità del battito dal PPG

---

## 19 novembre — Battito dal PPG: misurato, non usato

**Fatto**
- Notebook 04, Parte 5: quanto si vede il battito nel PPG del polso, fase per fase, e quanto coprono gli intervalli del braccialetto
- Provati tutti i canali (verde, rosso, infrarosso, `ppg3`) e un primo rilevatore di battiti con `scipy`: affidabile solo a riposo

**Scoperto**
- Finestre da 10 s con il battito visibile: riposo 71% · calcolo 15% · discorso 4% · corsa 3%
- Intervalli del braccialetto (`rr_interval`): 85% del riposo · 32% del calcolo · 11% del discorso · 0% della corsa
- Appena si parla, si scrive, si gesticola o si corre, i movimenti del polso coprono il battito

**Deciso**
- La variabilità del battito resta documentata ma fuori dal modello (decisione 40): sarebbe una misura del movimento, non dello stress
- MLP con le feature nuove: in attesa (decisione 41)

---

## 22 novembre — Correzione della MLP

**Fatto**
- Letto l'aggiornamento del collega (19 novembre): MLP, feature dai segnali grezzi, CNN 1D. Anche lui ha trovato che `temp_sk1` = `cbt`, ma ha tenuto `cbt` invece della temperatura della pelle
- La sua MLP fa 0,93, la nostra 0,86: la causa era `early_stopping=True` (decisione 42). Tolto nel notebook 03 (Fase 22) e rieseguito

**Risultati (ternario, MLP senza early stopping)**
- Accuracy 0,93 ± 0,07, come Random Forest (0,93) e XGBoost (0,93); con 5 semi 0,92–0,93
- Recall riposo 0,95 · cognitivo 0,91 · fisico 0,94; una sola persona sotto 0,80 (`a360c459`, 0,74)
- Solo fisiologia 0,75 (Random Forest 0,74)
- Con le feature nuove, senza movimento, prova veloce: MLP 0,80 contro Random Forest 0,83

**Capito**
- La MLP non è peggio dei classificatori classici: li pareggia. Un modello più complesso non aiuta, ma non perché la rete sia instabile

**Prossimo passo**
- Mandare l'aggiornamento alla prof e chiedere la call; parlare con il collega

---

## 23 novembre — MLP con le feature nuove

**Fatto**
- Notebook 04, Parte 8 (Fasi 20–22): la stessa MLP del notebook 03 accanto a Random Forest, sulle stesse prove con e senza movimento, con 5 semi e con il controllo cognitivo contro fisico

**Risultati**
- Senza movimento (media 5 semi): MLP 0,74 → 0,76 → **0,78**; Random Forest 0,75 → 0,80 → **0,83**
- Cognitivo contro fisico senza riposo: MLP 0,72 → 0,73; Random Forest 0,72 → 0,78
- Con la magnitudine: MLP 0,86, RF 0,90; con il movimento degli autori: tutte e due 0,93

**Capito**
- Con le feature degli autori MLP e Random Forest pareggiano; con le feature nuove Random Forest ne approfitta molto di più
- Un modello più complesso non porta vantaggi su questi dati: il miglioramento viene dalle feature, e lo sfrutta meglio Random Forest

**Prossimo passo**
- Mandare l'aggiornamento alla prof e chiedere la call; parlare con il collega

---

## 24 novembre — Punto della situazione e indice della tesi

**Fatto**
- Commit «MLP con nuove features» (23 novembre, 12:53) verificato su GitHub: i passi 1–5 sono tutti online
- Valutato se fare la rete profonda: probabilmente non migliora niente (pochi dati, la MLP non batte RF, la CNN 1D del collega fa 0,90). Da decidere con la prof
- Letta la tesi di Torino indicata dalla prof come riferimento per la struttura (Calza-Metre, 2024/25: feature a mano contro CNN 1D, 4 dataset)
- Scritto `materiale_tesi.md`: indice per capitoli (Introduzione → Stato dell'arte → Materiali e metodi → Risultati e discussione → Conclusioni), con le fonti di ogni sezione
- Simulata l'impaginazione: prima 40 pagine (troppo stretta), poi **45 pagine in tutto**: frontespizio, abstract e indice, capitoli di 5 · 6 · 11 · 15 · 2 pagine, bibliografia, ringraziamenti. 15 figure, 10 tabelle, circa 27 pagine di testo
- Preparato il messaggio per il collega: MLP finita, call con la prof la settimana prossima, come gestire i due lavori

**Scoperto**
- La tesi dell'Insubria indicata come riferimento non si trova: in `Desktop\TIROCINIO` c'è solo l'articolo «Automatic stress detection in car drivers» (Siam et al. 2023), che non è una tesi
- `DATE LAUREA.txt`: 16 febbraio e 23 marzo

**Da chiedere alla prof**
- Se vanno bene 45 pagine in tutto; lingua della tesi; modello di frontespizio; rete profonda sì o no; divisione con il collega

**Prossimo passo**
- Sentire il collega; mandare l'aggiornamento del 23 novembre alla prof e chiedere la call per la settimana del 30 novembre

---

## 30 novembre — Call con la prof

**Indicazioni**
- Normalizzare ogni persona sulla sua baseline iniziale, non su tutta la sessione
- Ablation per sensore: senza accelerometro, senza battito, senza sudore, senza temperatura
- Il nostro problema si chiama shortcut learning
- Nel grafico della loss la riga rossa dev'essere la validation
- Una piccola CNN sui segnali grezzi (in PyTorch)

---

## 2 dicembre — Normalizzazione sulla baseline: prime prove

**Fatto**
- Provate quattro normalizzazioni sul riposo iniziale. I primi 5 minuti fanno da riferimento, gli ultimi 5 restano come classe riposo (957 righe)
- Scelta: (valore − media del riposo) ÷ deviazione standard del riposo, con un minimo (decisione 44)
- Nuovi termini per la tesi: «segnali corporei» e «segnali di movimento» (decisione 45)

**Risultati (Random Forest, 5 semi, stesse 957 righe)**
- Senza movimento: sessione 0,71 → 0,76 → 0,80; baseline 0,67 → 0,70 → 0,74
- Mentale contro fisico: sessione 0,72 → 0,78; baseline 0,65 → 0,73
- Tutte le feature degli autori: 0,93 → 0,86

**Capito**
- La normalizzazione sulla sessione era ottimista di circa 5 punti; il contributo delle feature nuove resta

**Prossimo passo**
- Scrivere la normalizzazione nei notebook 03 e 04; messaggio alla prof

---

## 3–4 dicembre — Pause come riposo

**Fatto**
- La prof ha confermato la separazione dei primi 5 minuti e la stessa normalizzazione per tutte le finestre (sempre 3 classi); ha suggerito di usare anche le pause fra i compiti come riposo
- Provato: pause intere e seconda metà delle pause, accanto alla versione senza pause, con le due normalizzazioni (sessione e baseline)
- La prof ha chiesto di riportare tutti e tre gli esperimenti nella tesi, con una tabella di confronto

**Risultati (baseline, senza movimento)**
- Senza pause 0,74 (stress mentale 65%) · pause intere 0,70 (41%) · seconda metà 0,70 (50%)

**Capito**
- Le pause subito dopo un compito non sono un vero riposo: il corpo è ancora attivato e somiglia al calcolo

**Deciso**
- Impostazione principale: seconda metà delle pause (decisione 46)

**4 dicembre, pomeriggio — nei notebook**
- Notebook 03, Parte 7 (Fasi 27–31): pause, normalizzazione sulla baseline, le sei combinazioni, sei classificatori e MLP con l'impostazione scelta. Random Forest 0,79, XGBoost 0,77, LR e LDA 0,75, MLP 0,74 (con la sessione erano 0,93)
- Notebook 04, Parte 9 (Fasi 23–28): le stesse combinazioni con le feature nuove e le prove principali. Senza movimento 0,61 → 0,68 → 0,70; con la magnitudine 0,80; MLP sotto Random Forest (0,64 senza movimento)

**4 dicembre, sera — formula della baseline e chiusura**
- Notebook 04, Fase 29: rifatto il confronto fra le formule della baseline (957 righe, RF, 5 semi). Lo z-score sul riposo con minimo resta la scelta: 0,86 con movimento; senza movimento 0,67 → 0,70 → 0,74. I numeri sono in decisione 44
- Decisione 44 corretta: la normalizzazione sulla sessione è data leakage, non shortcut learning
- Copiati sul PC il notebook 04 eseguito e `docs/decisions.md`; recap `punto_situazione_4_dicembre.pdf` in `Desktop\TIROCINIO`; scritti la sezione 0 di `stato_progetto.md` e `prompt_nuova_chat.md`

**Prossimo passo**
- Ablation per sensore con l'impostazione scelta

---

## 6–7 dicembre — Ablation per sensore

**Fatto**
- Notebook 03, Parte 8 (Fasi 32–35) e notebook 04, Parte 10 (Fasi 30–33): ablation per sensore con l'impostazione scelta (baseline + seconda metà delle pause, Random Forest, 5 semi). Tolti uno alla volta accelerometro, battito, sudore, temperatura; poi, senza accelerometro, uno dei segnali corporei
- Controllo del sensore mescolato: lo stesso sensore con i valori mescolati a caso dentro ogni persona, invece che tolto (decisione 47)
- Controllato il dubbio su `temp_sk1`
- Notebook eseguiti e copiati sul PC, con i grafici `ablation_sensori_autori.png` e `ablation_sensori_nuove.png`

**Risultati (accuracy; feature degli autori / feature nuove)**
- Tutte 0,79 / 0,80; senza accelerometro 0,61 / 0,70; senza battito 0,76 / 0,73; senza sudore 0,80 / 0,77; senza temperatura 0,79 / 0,81
- Senza movimento, sensore mescolato: senza battito 0,45 / 0,58; senza sudore 0,60 / 0,68; senza temperatura 0,58 / 0,66
- Con le feature nuove, senza battito, lo stress mentale riconosciuto scende da 0,66 a 0,50

**Capito**
- Conta soprattutto l'accelerometro, poi il battito. Sudore e temperatura servono solo con le feature nuove e senza movimento, per separare stress mentale e sforzo fisico (cognitivo contro fisico 0,73 → 0,68 e 0,66)
- Con poche colonne Random Forest peggiora da solo: togliere un sensore non basta, serve il controllo con il sensore mescolato
- `temp_sk1` non sembra calcolata dal battito (correlazione che cambia segno da persona a persona); metà del suo calo apparente veniva dal numero di colonne
- Rispetto al paper (Tabella 2, RF): tutte 0,79 contro 0,77; soli segnali corporei 0,61 contro 0,66 con le feature degli autori, 0,70 con le nuove. Il paper non ha un'ablation per sensore

**Da fare**
- Il commit del 5 dicembre era sul PC ma non ancora su GitHub: serve Push origin

**Prossimo passo**
- Curva di loss della MLP con validation per persone

---

## 7 dicembre, pomeriggio — Piccola CNN, prima versione

**Deciso**
- La prima CNN si fa senza pause: 4 fasi, ultimi 5 minuti di riposo, baseline (decisione 48). Prima una cosa nuova alla volta, poi eventualmente le pause

**Fatto**
- Notebook `05_cnn.ipynb` in PyTorch: segnali grezzi a 32 Hz (sudore, pelle, PPG verde, magnitudine), finestre da 30 s, normalizzazione sulla baseline, 2 strati convoluzionali, validation su 4 persone, early stopping; 3 semi
- Curve di loss (blu addestramento, rossa validation) e controllo con Random Forest su media e deviazione standard delle stesse finestre
- Notebook e grafico `cnn_curve_loss.png` copiati sul PC

**Risultati (accuracy, 3 semi)**
- Senza movimento: CNN 0,46 (0,42–0,50); RF su media e std delle finestre 0,61; RF con le feature a mano 0,74
- Con movimento: CNN 0,83; RF su media e std 0,83; RF con le feature a mano 0,88

**Capito**
- Senza movimento la rete impara a memoria le persone di addestramento: la loss di validation smette di scendere dopo poche epoche
- L'informazione nei segnali grezzi c'è (media e std bastano per 0,61), ma con meno di 1.000 finestre la rete non la trova; e senza `bpm` il PPG grezzo non basta
- Conta cosa si misura, non il modello

**Prossimo passo**
- Guida PDF della CNN; curva di loss della MLP; decidere se fare la versione con le pause

---

## 8 dicembre — CNN, seconda versione

**Fatto**
- Letta la CNN del collega (`pipeline.ipynb`, 1° dicembre): finestre da 10 s, 4 blocchi con BatchNorm, dropout, weight decay, pesi per classe; 3 assi dell'accelerometro, normalizzazione sulla sessione, 20 epoche fisse, un seme; 0,90 con movimento
- Provata la sua rete sui nostri dati: con movimento come la nostra (0,84 contro 0,83), senza movimento meglio (0,56 contro 0,46)
- Notebook 05 riscritto (decisione 49): finestre e rete del collega; baseline, riposo, magnitudine, versione senza movimento, early stopping e 3 semi nostri. Eseguito (26 minuti) e copiato sul PC con il nuovo `cnn_curve_loss.png`

**Risultati (accuracy, 3 semi)**
- Senza movimento: 0,46 → **0,59** (0,59–0,60); RF su media e std delle stesse finestre 0,60; RF con le feature a mano 0,74
- Con movimento: 0,83; RF su media e std 0,82; feature a mano 0,88

**Capito**
- Più esempi (finestre da 10 s) e freni contro l'overfitting aiutano la rete, ma senza movimento arriva solo al livello di media e deviazione standard dei segnali: le feature fatte a mano restano migliori
- Il collega ha numeri più alti per l'impostazione (postura, normalizzazione sulla sessione, riposo intero), non per la rete. Nella stessa impostazione i nostri numeri di novembre e i suoi coincidono entro uno o due punti

**Prossimo passo**
- Guida PDF della CNN; curva di loss della MLP; tabella dello shortcut learning

---

## 8 dicembre, pomeriggio — Curva di loss della MLP e shortcut learning

**Fatto**
- Notebook 04, Parte 11 (Fasi 34–36): MLP addestrata un'epoca alla volta, validation su 4 persone, early stopping per persone, curve di loss (decisione 50). Notebook rieseguito (46 minuti) e copiato sul PC con `mlp_curva_loss.png`
- `docs/shortcut_learning.md`: tabella scorciatoia → controllo → risultato (7 scorciatoie) e altri controlli contro risultati troppo ottimisti
- README aggiornato dall'inizio (stato, «In breve», passi)
- Bozza della nuova struttura della tesi, da rivedere

**Risultati**
- MLP senza movimento 0,64 → 0,68 con l'early stopping per persone; con la magnitudine 0,75 → 0,77; Random Forest 0,70 e 0,80
- Epoca migliore in media la 19ª–22ª, poi la rete impara a memoria

**Prossimo passo**
- Guida PDF della CNN; struttura della tesi; aggiornamento per la prof

---

## 8 dicembre, sera — Chiusura del lavoro sperimentale

**Fatto**
- Analisi completa del progetto: mancavano una metrica unica, un test statistico, gli output dei notebook 01 e 02 e la dichiarazione dei limiti del binario
- Notebook 04, Parte 12 (Fasi 37–39): accuracy su tutte le finestre e media per persona, std fra le persone, F1 macro; test di Wilcoxon persona per persona (decisione 51). Notebook rieseguito (48 minuti): le Parti 1–11 danno gli stessi numeri di prima
- Notebook 01 e 02 rieseguiti con gli output; nel 02 «fisiologia» → «segnali corporei», nota sul binario che resta con il metodo degli autori (decisione 52); `importanza_feature_rf.png` rifatta con la nuova legenda
- README rivisto: nota sul binario, numeri di novembre segnalati come tali, sezione «Misure complete e test persona per persona», riferimento a Geirhos et al.
- Cartella `Desktop\TIROCINIO` riorganizzata per argomenti, con 16 PDF di spiegazione (uno per argomento, con frasi da dire e domande della prof)

**Risultati**
- Le tre misure coincidono entro un punto; F1 macro uno o due punti sotto l'accuracy
- Feature nuove senza movimento: 0,61 → 0,70, 17 persone su 21 migliorano, p = 0,003; temperatura e sudore da soli non significativi (p = 0,067 e 0,076)
- Magnitudine: +10 punti, 20 persone su 21, p < 0,001
- MLP contro Random Forest: 0,68 contro 0,70, p = 0,34 (si equivalgono)

**Capito**
- Il risultato principale (le feature nuove aiutano senza movimento) regge anche persona per persona; i singoli gruppi no, con 21 persone
- Con le feature nuove il modello va bene su più persone (std fra le persone 0,14 → 0,07)

**Prossimo passo**
- Tesi: approvare la bozza della struttura, poi le figure mancanti e la scrittura

---

## 18 dicembre — Chiusura della repo

**Fatto**
- README finale: stato «progetto concluso», anteprima animata in cima, sezioni «Conclusioni», «Limiti» e «Sviluppi futuri», come eseguire, licenza e citazione
- `LICENSE` (MIT), `requirements.txt`, `CITATION.cff`, `.gitignore` con `docs/guide/`
- Guide PDF tolte dalla repo (materiale personale, decisione 53)
- Video del progetto (95 s, grafici sui dati veri) e anteprima animata da 24 s in `media/`

**Controllato**
- Ricostruita la tabella dell'impostazione scelta dal codice del notebook 04: 1.270 righe (523 riposo, 405 stress mentale, 342 sforzo fisico); accuracy 0,79 / 0,61 / 0,70 e test di Wilcoxon (17 su 21, p = 0,003) uguali a quelli del notebook
- Il riposo dell'impostazione scelta conta 523 finestre, non 518: corretta la decisione 46 (nel notebook 03, con le feature degli autori, sono 526 su 1.273)

**Prossimo passo**
- La tesi, in una nuova chat

