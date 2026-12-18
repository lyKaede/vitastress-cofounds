# Riconoscimento dello stress da segnali wearable

Tirocinio · Interfacce uomo-macchina · Università degli Studi dell'Insubria · 2026

![Anteprima: stress o movimento?](media/anteprima.gif)

**Stato: progetto concluso (18 dicembre 2026).** Il lavoro sperimentale è chiuso e tutti i notebook sono eseguiti, con gli output.

Il percorso in breve: a novembre la replica del paper e le feature nuove (passi 1–5); a dicembre le indicazioni della call del 30 novembre (normalizzazione sulla baseline, pause come riposo, ablation per sensore, curve di loss, CNN sui segnali grezzi, shortcut learning), poi le misure complete e il test statistico persona per persona (passo 6).

> **In breve**
> - Il classificatore binario degli autori è **replicato**: Random Forest **0,93** contro l'**0,89** del paper. Anche il ternario (riposo / stress mentale / sforzo fisico) torna: **0,93**, sopra lo 0,77 del paper per via dei momenti inclusi nella tabella.
> - Una parte del risultato viene da **scorciatoie** (shortcut learning): il movimento, la postura del polso, il riposo sempre all'inizio. Con una valutazione più onesta (normalizzazione sulla baseline, pause come riposo) Random Forest scende a **0,79**.
> - **Senza movimento** il braccialetto riconosce bene il riposo, ma lo stress mentale circa **una volta su due**. Le feature nuove dai segnali grezzi (temperatura della pelle, sudore) portano i soli segnali corporei da **0,61** a **0,70**: migliorano 17 persone su 21 (test di Wilcoxon, p = 0,003).
> - L'**ablation per sensore** dice che conta soprattutto l'accelerometro, poi il battito; sudore e temperatura servono senza movimento, per separare lo stress mentale dallo sforzo fisico.
> - Un modello più complesso non aiuta: la **MLP** e la **CNN** sui segnali grezzi non battono Random Forest. Conta cosa si misura, non il modello.

---

## Il progetto

Partendo dal dataset VitaStress e dal lavoro dei suoi autori, il progetto:
1. riproduce il loro classificatore binario stress / non stress;
2. aggiunge feature calcolate dai segnali grezzi del braccialetto (PPG, conduttanza cutanea), che gli autori non usano;
3. confronta classificatori classici, una piccola rete neurale (MLP) e una rete convoluzionale (CNN) sui segnali grezzi;
4. controlla, una alla volta, le scorciatoie che il modello potrebbe usare al posto dello stress (shortcut learning).

**Regola:** prima si rifà il risultato degli autori, poi si cambia una cosa alla volta.
**Validazione, sempre la stessa:** **leave-one-subject-out**, cioè addestramento su 20 persone e prova sulla 21ª, a rotazione. Il modello viene sempre provato su una persona che non ha mai visto.

| passo | cosa | stato |
|---|---|---|
| — | esplorazione del dataset e Figura 4 del paper | ✅ |
| 1 | tabella dei dati come gli autori | ✅ |
| 2 | classificatore binario (sei modelli) | ✅ |
| 3 | classificatore ternario, ablation, prima MLP | ✅ |
| 4 | feature dai segnali grezzi | ✅ (3 gruppi nel modello, PPG documentato) |
| 5 | MLP con le nuove feature | ✅ |
| 6 | indicazioni della call del 30 novembre: baseline e pause, ablation per sensore, curve di loss, CNN, shortcut learning | ✅ |
| 7 | conclusioni, limiti e sviluppi futuri | ✅ |

---

## Dataset

[VitaStress](https://github.com/paulvincenz/VitaStress) — Schreiber et al., ICMI 2025.
21 partecipanti, braccialetto Corsano CardioWatch, quattro condizioni: riposo, stress cognitivo (calcolo mentale),
stress socio-valutativo (discorso in pubblico), sforzo fisico (corsa sul tapis roulant).

I dati **non sono inclusi** in questa repository: i notebook li scaricano automaticamente.
Licenza del dataset: CC BY-NC 4.0.

### Esplorazione: la Figura 4 del paper

Riprodotta su tutti i 21 soggetti, con i valori normalizzati per persona. Coincide con quella del paper per tutte e sei le misure.

![Figura 4 riprodotta](figures/figura4_21_soggetti.png)

- il **battito** sale in tutte le fasi di stress, soprattutto nella corsa;
- l'**accelerometro** cambia molto fra le fasi, anche quando non ci si muove: la media di ogni asse dipende da come è girato il polso;
- `stress_skin`, l'indice di sudore del braccialetto, ha molti zeri (20–45%) e la normalizzazione appiattisce le differenze fra fasi;
- la coda a −8 della temperatura nel paper è un valore a 0 °C, un errore del sensore non rimosso.

---

## Passo 1 — La tabella

Come gli autori: **una riga ogni 30 secondi** per ogni persona, 12 feature.

| segnale | feature | da dove |
|---|---|---|
| battito | `bpm` | valore del braccialetto |
| sudore | `stress_skin` | valore del braccialetto (uno ogni 60 s, ripetuto) |
| temperatura | `temp_sk1` | valore del braccialetto |
| movimento | media, dev. standard e varianza di `accX`, `accY`, `accZ` | calcolate dall'accelerometro grezzo (32 Hz) |

Battito e temperatura a 0 trattati come mancanti, righe incomplete tolte (25 su 1.170), normalizzazione z-score per persona.
Etichetta: riposo = 0, calcolo + discorso + corsa = 1.

![Righe per fase](figures/righe_per_fase.png)

Le classi non sono bilanciate: un modello che risponde sempre «stress» ha già il **65% di accuracy**. È questo il livello da battere, non il 50%.

---

## Passo 2 — Il classificatore binario

Sei classificatori, gli stessi del paper, con parametri standard. Validazione leave-one-subject-out.

| modello | accuracy (noi) | accuracy (paper, Tab. 4) | F1 macro (noi) |
|---|---|---|---|
| Logistic Regression | 0,92 ± 0,13 | 0,88 ± 0,13 | 0,90 ± 0,17 |
| **Random Forest** | **0,93 ± 0,11** | **0,89 ± 0,11** | **0,91 ± 0,16** |
| Decision Tree | 0,91 ± 0,09 | 0,88 ± 0,13 | 0,88 ± 0,15 |
| LDA | 0,91 ± 0,14 | 0,88 ± 0,10 | 0,89 ± 0,18 |
| XGBoost | 0,94 ± 0,10 | 0,87 ± 0,14 | 0,91 ± 0,16 |
| kNN | 0,87 ± 0,16 | 0,87 ± 0,13 | 0,84 ± 0,21 |
| *sempre «stress»* | *0,65* | — | *0,39* |

![Accuracy noi contro paper](figures/accuracy_noi_vs_paper.png)

> **Nota (dicembre).** Il binario è rimasto come replica del paper, con il metodo degli autori: **normalizzazione su tutta la sessione** (il data leakage tolto a dicembre nel ternario, passo 6) e **senza le correzioni** venute dopo (`ddca342b` non corretta, riposo di `a5e823ad` escluso, pulsanti doppi non gestiti). Per questo qui le due persone difficili risultano a 0,62–0,63. È chiuso dalla call del 6 novembre e non è stato rifatto (decisione 52).

La replica riesce: siamo tra 0 e 7 punti sopra il paper, con deviazioni standard simili. La differenza può dipendere dalla pulizia
dei dati e dagli iperparametri, che il paper non dichiara del tutto. La **F1 macro** (media della F1 delle due classi) conferma
che il modello non si limita a rispondere «stress»: il modello banale scende a 0,39.

### Persona per persona

Con il leave-one-subject-out ogni persona fa una volta da prova: si ottengono 21 accuracy, e lo 0,93 è la loro media.

![Accuracy per persona](figures/accuracy_per_persona.png)

**19 persone su 21 sono sopra 0,85**; due si fermano a 0,62–0,63 e sono analizzate più sotto.

<table>
<tr>
<td width="42%"><img src="figures/matrice_confusione_rf.png" alt="Matrice di confusione"></td>
<td>

**Matrice di confusione (Random Forest)**

| | previsto riposo | previsto stress |
|---|---|---|
| **riposo** | 362 | 41 falsi allarmi |
| **stress** | 31 stress mancati | 711 |

Errori: 72 su 1.145. Il riposo viene riconosciuto nel 90% dei casi.

</td>
</tr>
</table>

### Cosa usa il modello per decidere

![Importanza per gruppo](figures/importanza_per_gruppo.png)

- la feature più usata è il **battito** (0,35);
- il **movimento** vale nel complesso **0,61** dell'importanza, e quasi metà (0,29) viene dalle **medie dell'accelerometro**, cioè dalla postura del polso;
- **sudore e temperatura** quasi non vengono usati (0,04).

Il sospetto è che il modello riconosca in buona parte **che attività si sta facendo**, più che lo stress. L'importanza è un indizio, non una prova: la verifica è nel passo 3 (ablation e permutation importance) e nel passo 6 (ablation per sensore).

<details>
<summary>Importanza feature per feature</summary>

![Importanza delle feature](figures/importanza_feature_rf.png)

</details>

---

## Le due persone difficili

Le due persone su cui il modello va peggio **sbagliano in modo opposto**, quindi per cause diverse.

![Errori per fase](figures/errori_per_fase.png)

### `ddca342b`: il braccialetto è girato

Da fermi l'accelerometro misura soprattutto la gravità, quindi la media degli assi durante il riposo dice **come è orientato il polso**.
Per 20 persone su 21 l'asse X è negativo e l'asse Z positivo; `ddca342b` è l'unica con i segni invertiti.
L'intensità della gravità è normale (462 contro 428–518): il sensore funziona, è solo orientato al contrario (per esempio sull'altro polso).

![Orientamento del polso a riposo](figures/orientamento_riposo.png)

Dalle altre 20 persone il modello ha imparato che una certa posizione del polso vuol dire «riposo». Il riposo di `ddca342b` ha la
posizione che per gli altri corrisponde allo stress, e il modello si fida della postura più che del battito.

**Verifica** (addestrando sulle altre 20 persone e provando solo su `ddca342b`):

![Verifica su ddca342b](figures/verifica_ddca342b.png)

Con tutte le feature il modello non fa meglio di chi risponde sempre «stress». Togliendo la postura migliora, e con i soli
segnali corporei riconosce tutti i riposi: battito, sudore e temperatura di `ddca342b` sono normali, il problema è solo l'orientamento.
Nel ternario la persona è corretta invertendo gli assi Y e Z (passo 3); la **magnitudine del movimento** (passo 4), che non dipende da come è girato il braccialetto, evita il problema senza correzioni.

### `a5e823ad`: manca il riposo

Il suo riposo dura 82 minuti invece di 10 (probabile errore nelle annotazioni) e nel binario è stato escluso; dal ternario in poi se ne tengono gli ultimi 10 minuti. Senza riposo, la normalizzazione
per persona è calcolata solo sulle fasi di stress: circa metà delle righe di stress finisce «sotto la media» e il modello le scambia
per riposo. Su questa persona rispondere sempre «stress» darebbe 1,00, quindi il suo risultato non è confrontabile con gli altri.

---

## Passo 3 — Il classificatore ternario

Dopo la call del 6 novembre il binario è chiuso e il lavoro continua sul **ternario**, come nel paper:
**riposo** (0), **stress cognitivo e sociale** (1: calcolo + discorso), **stress fisico** (2: corsa).
Stessa tabella e stessa validazione del passo 2, con tre correzioni:

- `ddca342b`: la media di accY e accZ cambia segno (braccialetto ruotato di 180° attorno all'asse X);
- `a5e823ad`: del riposo di 82 minuti si tengono gli ultimi 10, come gli altri partecipanti;
- pulsanti premuti più volte (una fase ricominciata, come il calcolo di `3f27501c`): si tiene l'ultimo inizio che ha una fine dopo di sé, con la prima fine successiva.

Solo le 4 fasi principali (riposo iniziale, calcolo, discorso, corsa): **21 persone, 1.170 righe** (423 / 405 / 342).

> I numeri dei passi 3, 4 e 5 sono quelli di novembre, con la normalizzazione su tutta la sessione. Con l'impostazione di dicembre (baseline e pause, passo 6) scendono: per esempio Random Forest passa da 0,93 a 0,79.
Rispondere sempre la classe più numerosa dà **0,36**.

| modello | accuracy (noi) | accuracy (paper, Tab. 2) | F1 macro (noi) |
|---|---|---|---|
| Logistic Regression | 0,91 ± 0,09 | 0,77 | 0,90 ± 0,09 |
| **Random Forest** | **0,93 ± 0,07** | **0,77** | **0,93 ± 0,08** |
| Decision Tree | 0,85 ± 0,10 | 0,68 | 0,84 ± 0,11 |
| LDA | 0,90 ± 0,07 | 0,76 | 0,89 ± 0,07 |
| XGBoost | 0,93 ± 0,06 | 0,77 | 0,93 ± 0,07 |
| kNN | 0,89 ± 0,11 | 0,76 | 0,89 ± 0,11 |
| MLP (64, 32) | 0,93 ± 0,07 | — | 0,93 ± 0,07 |

Ripetendo Random Forest con 5 semi casuali diversi l'accuracy va da 0,93 a 0,94: differenze di un punto non vanno lette come miglioramenti.

![Ternario: noi contro il paper](figures/ternario_noi_vs_paper.png)

Qui siamo **12–17 punti sopra il paper**, molto più che nel binario. È una differenza da spiegare, non un miglioramento.
La pista più probabile sono le fasi incluse nella tabella: la vediamo più sotto, in «Perché siamo sopra il paper».

<table>
<tr>
<td width="42%"><img src="figures/ternario_matrice_confusione.png" alt="Matrice di confusione del ternario"></td>
<td>

**Dove sbaglia Random Forest**

- riposo riconosciuto nel 96% dei casi (15 righe scambiate per cognitivo);
- stress cognitivo nel 93% (18 righe scambiate per riposo, 10 per fisico);
- stress fisico nel 90% (32 righe scambiate per cognitivo).

</td>
</tr>
</table>

![Accuracy per persona nel ternario](figures/ternario_accuracy_per_persona.png)

Tutte le persone sono sopra 0,77. Con la correzione degli assi `ddca342b` (in arancione) arriva a 1,00.

### Ablation: quanto conta ogni gruppo di feature

Si toglie un **gruppo intero** e non una feature sola, perché feature collegate si sostituiscono a vicenda.

| prova (Random Forest) | accuracy | riposo | cognitivo | fisico |
|---|---|---|---|---|
| tutte le feature | 0,93 | 0,96 | 0,93 | 0,90 |
| senza battito | 0,91 | 0,92 | 0,90 | 0,89 |
| senza sudore | 0,93 | 0,96 | 0,92 | 0,90 |
| senza temperatura | 0,93 | 0,96 | 0,93 | 0,90 |
| senza postura (medie acc) | 0,88 | 0,94 | 0,82 | 0,86 |
| senza agitazione (std e var acc) | 0,89 | 0,96 | 0,85 | 0,84 |
| **solo segnali corporei** | **0,74** | 0,89 | **0,67** | **0,64** |
| solo movimento | 0,90 | 0,94 | 0,87 | 0,87 |

![Ablation](figures/ternario_ablation.png)

- **I soli segnali corporei riconoscono il riposo, ma confonde lo stress mentale con lo sforzo fisico**: battito e sudore salgono in entrambi.
- Per separarli serve il movimento. Per gli autori la corsa è «stress fisico», quindi usarlo è corretto.
- La **postura** aiuta soprattutto a riconoscere lo stress cognitivo: nel discorso si sta in piedi.
- Sudore e temperatura, come li calcola il braccialetto, contano poco.

### Quanto conta davvero ogni gruppo: permutation importance

Per ogni persona esclusa si **mescolano a caso le colonne di un gruppo** e si guarda di quanto scende l'accuracy.
A differenza dell'importanza interna di Random Forest (MDI), si misura sulla persona mai vista.

| gruppo | MDI (somma del gruppo) | permutation importance (calo di accuracy) |
|---|---|---|
| postura (medie acc) | 0,33 | **0,26** |
| battito | 0,23 | **0,22** |
| agitazione (std e var acc) | 0,39 | **0,20** |
| temperatura | 0,03 | 0,01 |
| sudore | 0,03 | 0,00 |

![Permutation importance](figures/ternario_permutation_importance.png)

- Contano tre gruppi: **postura, battito e agitazione**. Mescolando sudore o temperatura l'accuracy non cambia.
- La MDI metteva l'agitazione al primo posto: ha 6 colonne collegate fra loro, e la MDI tende a premiarle. Misurata sulla persona esclusa, scende al terzo.
- Il battito è l'unico segnale corporeo che conta davvero.

### Perché siamo sopra il paper: i momenti che entrano nella tabella

Il paper non dice quali momenti dell'esperimento usa. Noi usiamo solo le 4 fasi principali. Aggiungendo le altre
(pause fra i compiti e recupero finale come riposo, preparazione del discorso come stress), con tutto il resto uguale:

| prova (Random Forest) | righe | accuracy | riposo | cognitivo | fisico |
|---|---|---|---|---|---|
| solo le 4 fasi (come sopra) | 1.170 | **0,93** | 0,96 | 0,93 | 0,90 |
| + preparazione del discorso | 1.370 | 0,91 | 0,90 | 0,92 | 0,91 |
| + pause e recupero | 1.906 | 0,85 | 0,90 | **0,66** | 0,90 |
| + pause, recupero e preparazione | 2.106 | **0,81** | 0,86 | 0,67 | 0,92 |
| *paper (Tabella 2)* | — | *0,77* | | | |

![Prove sulle fasi incluse](figures/ternario_fasi_paper.png)

- Con tutte le fasi si scende a **0,81**, vicino allo 0,77 del paper: è la spiegazione più probabile della differenza.
- A crollare è lo **stress cognitivo** (da 0,93 a 0,66). Le pause arrivano subito dopo un compito: si è seduti e il battito è
  ancora alto, proprio come durante il calcolo. Il modello impara che «seduti con il battito alto» può essere riposo, e sbaglia il calcolo.
- È una pista forte, non una prova: il paper non lo scrive. Restiamo sulle 4 fasi principali, i momenti in cui sappiamo con certezza cosa sta facendo la persona.

**Domanda per i prossimi passi:** con segnali corporei più specifici (variabilità del battito, reazioni di sudore dai segnali grezzi),
il braccialetto riesce a distinguere lo stress psicologico **senza il movimento**? Ogni esperimento si fa con e senza accelerometro.

---

## Passo 4 — Feature nuove dai segnali grezzi

Stessa tabella del passo 3, con feature calcolate dai segnali grezzi del braccialetto (numeri di novembre, normalizzazione sulla sessione; quelli con l'impostazione scelta sono nel passo 6). Ogni prova si fa **con e senza movimento**:
la domanda è se, **senza il movimento**, i segnali corporei riescono a distinguere lo stress mentale dallo sforzo fisico.

**Tre gruppi nel modello (10 colonne), uno documentato:**

- **Magnitudine del movimento** √(x² + y² + z²), media e deviazione standard: misura quanto ci si muove senza dipendere da come è girato il braccialetto
  (a riposo `ddca342b` ha la stessa magnitudine degli altri, senza correzioni) e senza la postura. Nelle nostre prove sostituisce le 9 colonne di movimento degli autori.
- **Temperatura della pelle** (media, oscillazione, pendenza) e **flusso di calore**. La «temperatura» degli autori, `temp_sk1`, è in realtà la
  temperatura interna stimata dal braccialetto (coincide con `cbt`), quasi costante a 37,2 °C: per questo non serviva.
- **Sudore dal segnale grezzo** `bioz` (conduttanza della pelle, 25 Hz): livello, pendenza, numero e ampiezza delle reazioni.
  L'indice degli autori `stress_skin`, da solo, fa 0,36 (quasi il caso); il segnale grezzo 0,61.

| prova (Random Forest, 1.167 righe) | accuracy | riposo | cognitivo | fisico |
|---|---|---|---|---|
| senza movimento, segnali corporei degli autori | 0,75 | 0,90 | 0,69 | 0,64 |
| senza movimento, + temperatura della pelle | 0,80 | 0,95 | 0,70 | 0,75 |
| **senza movimento, + temperatura + sudore grezzo** | **0,84** | 0,98 | **0,76** | **0,76** |
| segnali corporei nuovi + magnitudine | 0,90 | 0,98 | 0,86 | 0,86 |
| segnali corporei + movimento degli autori (passo 3) | 0,93 | 0,97 | 0,92 | 0,89 |

![Recall per classe con le feature nuove](figures/feature_nuove_recall.png)

- **Senza movimento si sale da 0,75 a 0,83** (media su 5 semi): lo stress mentale da 0,69 a 0,76, lo sforzo fisico da 0,64 a 0,76.
- Il riposo è sempre la prima fase (braccialetto che si scalda, elettrodo del sudore che si assesta). Controllo: togliendo il riposo,
  **stress cognitivo contro fisico** sale da 0,72 a 0,76 con la temperatura e a **0,78** con il sudore grezzo.
- La pelle si scalda a riposo e nel calcolo, si raffredda nella corsa e nel discorso:

![Pendenza della temperatura della pelle](figures/feature_nuove_pendenza_pelle.png)

- Il sudore sale molto con la corsa e resta alto a lungo; a riposo il segnale sta ancora salendo:

![Sudore dal segnale grezzo](figures/feature_nuove_sudore.png)

### Il battito dal PPG: misurato, ma fuori dal modello

La variabilità del battito (quanto cambia il tempo fra un battito e l'altro) è molto legata allo stress mentale, ma per calcolarla
bisogna vedere ogni singolo battito nel PPG. Con il braccialetto da polso il battito si vede bene **quasi solo a riposo**:
appena si parla, si scrive, si gesticola o si corre, i movimenti del polso lo coprono, su tutti i canali di luce.
Anche gli intervalli fra i battiti che il braccialetto calcola da solo spariscono quando ci si muove.

![Qualità del PPG per fase](figures/feature_nuove_ppg_qualita.png)

Una colonna di variabilità del battito sarebbe piena a riposo e vuota o sbagliata sotto stress: il modello imparerebbe il movimento,
non lo stress. Per questo resta **documentata ma fuori dal modello**: è un limite del braccialetto da polso.

### La MLP con le feature nuove (passo 5)

La stessa MLP del passo 3 (64 e 32 neuroni, senza early stopping), accanto a Random Forest sulle stesse prove:

![MLP e Random Forest con le feature nuove](figures/feature_nuove_mlp_rf.png)

| prova | MLP | Random Forest |
|---|---|---|
| senza movimento, segnali corporei degli autori | 0,74 | 0,75 |
| senza movimento, + temperatura della pelle | 0,76 | 0,80 |
| **senza movimento, + temperatura + sudore grezzo** | **0,78** | **0,83** |
| stress cognitivo contro fisico, senza riposo (con tutto) | 0,73 | 0,78 |
| segnali corporei nuovi + magnitudine | 0,86 | 0,90 |
| segnali corporei + movimento degli autori | 0,93 | 0,93 |

- Con le feature degli autori le due pareggiano; con le feature nuove **Random Forest ne approfitta molto di più**.
- Un modello più complesso non porta vantaggi su questi dati: il miglioramento viene dalle feature.

---

## Passo 6 — Indicazioni della call del 30 novembre

Indicazioni della call del 30 novembre:
- ogni persona è normalizzata sul suo **riposo iniziale**, non più su tutta la sessione;
- il classificatore resta sempre a tre classi.

I primi 5 minuti del riposo fanno da riferimento e vengono tolti dalla tabella; poi ogni valore diventa (valore − media del riposo) ÷ deviazione standard del riposo, con un minimo (decisione 44). Come finestre di riposo si usano gli ultimi 5 minuti del riposo iniziale e la **seconda metà delle pause** fra un compito e l'altro (decisione 46).

Random Forest, 3 classi, media su 5 semi:

| normalizzazione | finestre di riposo | righe | classe più numerosa | con movimento | senza movimento | stress mentale (senza movimento) |
|---|---|---|---|---|---|---|
| sessione | solo riposo iniziale | 957 | 0,42 | 0,93 | 0,80 | 77% |
| sessione | + pause intere | 1.577 | 0,53 | 0,84 | 0,82 | 65% |
| sessione | + seconda metà delle pause | 1.270 | 0,41 | 0,88 | 0,79 | 68% |
| baseline | solo riposo iniziale | 957 | 0,42 | 0,86 | 0,74 | 65% |
| baseline | + pause intere | 1.577 | 0,53 | 0,79 | 0,71 | 40% |
| **baseline** | **+ seconda metà delle pause** | 1.270 | 0,41 | **0,79** | **0,70** | **51%** |

- La normalizzazione su tutta la sessione era **ottimista**: usava anche le fasi di stress per calcolare il riferimento.
- Le pause subito dopo un compito **non sono un vero riposo**: il corpo è ancora attivato e somiglia al calcolo. La seconda metà delle pause è un compromesso.
- Le feature nuove aiutano anche con la baseline: senza movimento, sul solo riposo iniziale, si sale da 0,67 a 0,74.

Con l'impostazione scelta (baseline + seconda metà delle pause, 1.270 righe, notebook 04 Parte 9), Random Forest, media su 5 semi:

| prova | accuracy | riposo | cognitivo | fisico | cognitivo contro fisico |
|---|---|---|---|---|---|
| senza movimento, segnali corporei degli autori | 0,61 | 0,75 | 0,45 | 0,58 | 0,63 |
| + temperatura della pelle | 0,68 | 0,82 | 0,52 | 0,64 | 0,69 |
| + sudore grezzo | 0,70 | 0,84 | 0,51 | 0,72 | 0,73 |
| segnali corporei nuovi + magnitudine | 0,80 | 0,88 | 0,66 | 0,86 | 0,89 |
| movimento e segnali corporei degli autori | 0,79 | 0,87 | 0,67 | 0,80 | 0,85 |

«Cognitivo contro fisico»: fra le righe di stress che il modello riconosce come stress, quante volte ne indovina il tipo (il classificatore resta a tre classi). Con la stessa impostazione la MLP fa 0,64 senza movimento e 0,76 con il movimento degli autori, sotto Random Forest. Con i sei classificatori sulle feature degli autori (notebook 03 Parte 7): Random Forest 0,79, XGBoost 0,77, LR e LDA 0,75, MLP 0,74, DT 0,71, kNN 0,70.

![Recall per classe con baseline e pause](figures/baseline_recall_classi.png)

### Ablation per sensore

Indicazione della call del 30 novembre: togliere un **sensore** alla volta, come se il braccialetto non lo avesse. Le colonne dello stesso sensore escono insieme (per esempio il sudore: `stress_skin` e le quattro feature da `bioz`, che vengono dagli stessi elettrodi). Oltre a «tutte meno un sensore» c'è un blocco **senza accelerometro**, in cui si toglie uno dei segnali corporei. Togliere un sensore cambia anche il numero di colonne, e con poche colonne Random Forest peggiora da solo: per questo ogni prova è ripetuta anche con il sensore **mescolato** a caso dentro ogni persona, così le colonne restano e l'informazione sparisce (decisione 47).

Random Forest, impostazione scelta, media su 5 semi. Accuracy con il sensore tolto / mescolato:

| prova | feature degli autori (notebook 03) | feature nuove (notebook 04) |
|---|---|---|
| tutte | 0,79 | 0,80 |
| senza accelerometro | 0,61 / 0,61 | 0,70 / 0,71 |
| senza battito | 0,76 / 0,76 | 0,73 / 0,73 |
| senza sudore | 0,80 / 0,80 | 0,77 / 0,77 |
| senza temperatura | 0,79 / 0,79 | 0,81 / 0,80 |
| senza movimento, senza battito | 0,44 / 0,45 | 0,58 / 0,58 |
| senza movimento, senza sudore | 0,58 / 0,60 | 0,66 / 0,68 |
| senza movimento, senza temperatura | 0,55 / 0,58 | 0,65 / 0,66 |

Nel notebook 04 «tutte» sono i segnali corporei nuovi più la magnitudine.

- Conta soprattutto l'**accelerometro**, poi il **battito**: con la magnitudine, senza battito lo stress mentale riconosciuto scende da 0,66 a 0,50.
- **Sudore e temperatura** servono con le feature nuove e soprattutto senza movimento: separano lo stress mentale dallo sforzo fisico («cognitivo contro fisico» 0,73 → 0,68 senza sudore e 0,66 senza temperatura). Con le feature degli autori valgono pochi punti.
- Il paper non ha un'ablation per sensore: si ferma a «segnali corporei» e «movimento».

![Ablation per sensore, feature degli autori](figures/ablation_sensori_autori.png)

![Ablation per sensore, feature nuove](figures/ablation_sensori_nuove.png)

### CNN sui segnali grezzi

Notebook `05_cnn.ipynb`, in PyTorch. La rete legge direttamente i segnali grezzi, senza feature fatte a mano: sudore (`bioz`), temperatura della pelle, PPG verde e, nella versione con movimento, la magnitudine; tutti a 25 Hz, **finestre da 10 s** (250 punti, 2.890 finestre). La struttura della rete viene dal lavoro di un collega sullo stesso dataset: 4 blocchi (32 filtri, BatchNorm, ReLU, MaxPool), media globale, dropout, `AdamW` con weight decay, pesi per classe (circa 23.000 pesi). Impostazione nostra: normalizzazione sulla baseline, ultimi 5 minuti di riposo, senza pause; in ogni giro del leave-one-subject-out 4 persone fanno da validation per l'early stopping; 3 semi (decisioni 48 e 49).

| accuracy | CNN | RF, media e std delle stesse finestre | RF, feature a mano |
|---|---|---|---|
| senza movimento | 0,59 | 0,60 | 0,74 |
| con movimento | 0,83 | 0,82 | 0,88 |

Con il movimento la CNN riconosce molto bene lo sforzo fisico (0,94). Senza movimento pareggia Random Forest su media e deviazione standard dei segnali grezzi, ma resta sotto le feature fatte a mano: dopo poche epoche comincia a imparare a memoria le persone di addestramento (la loss di validation risale). Una prima versione con finestre da 30 s e una rete più piccola faceva 0,46 senza movimento.

La CNN però non ha il battito del braccialetto (`bpm`), che è un valore già calcolato. Togliendolo anche alle feature fatte a mano, senza movimento Random Forest scende a 0,65 e la MLP a 0,57: **a parità di informazione** la CNN (0,59) sta fra le due. Gran parte della distanza veniva dal battito.

![Curve di loss della CNN](figures/cnn_curve_loss.png)

### Curva di loss della MLP

Notebook 04, Parte 11. La stessa MLP di sempre (64 e 32 neuroni) viene addestrata **un'epoca alla volta**; in ogni giro del leave-one-subject-out 4 delle 20 persone di addestramento fanno da validation (linea rossa) e la rete si ferma all'epoca in cui la loss di validation è più bassa (decisione 50). Impostazione scelta (baseline e seconda metà delle pause), 3 semi.

| accuracy | MLP, early stopping per persone | MLP senza early stopping | Random Forest |
|---|---|---|---|
| senza movimento | 0,68 | 0,64 | 0,70 |
| con movimento (magnitudine) | 0,77 | 0,75 | 0,80 |

La loss di validation scende per circa 20 epoche, poi risale mentre quella di addestramento continua a scendere: da lì la rete impara a memoria le persone di addestramento. Fermarla prima aiuta un po', ma la MLP resta sotto Random Forest.

![Curva di loss della MLP](figures/mlp_curva_loss.png)

### Misure complete e test persona per persona

Notebook 04, Parte 12 (decisione 51). Da dicembre l'accuracy è calcolata su tutte le finestre; a novembre (e nel paper) come media delle 21 persone. Per le prove principali ci sono tutte e due, con la deviazione standard fra le persone e la F1 macro (Random Forest, impostazione scelta, 5 semi):

| prova | accuracy (finestre) | accuracy (media per persona) | std fra le persone | F1 macro |
|---|---|---|---|---|
| movimento e segnali corporei degli autori | 0,79 | 0,79 | 0,13 | 0,78 |
| senza movimento, segnali corporei degli autori | 0,61 | 0,61 | 0,14 | 0,59 |
| + temperatura della pelle | 0,68 | 0,67 | 0,08 | 0,66 |
| + sudore grezzo | 0,70 | 0,70 | 0,07 | 0,69 |
| segnali corporei nuovi + magnitudine | 0,80 | 0,81 | 0,08 | 0,80 |

Il **test di Wilcoxon** confronta due prove persona per persona e dice se il miglioramento può venire dal caso (significativo se p < 0,05):

| confronto | prima → dopo | persone che migliorano | p |
|---|---|---|---|
| senza movimento: autori → + temperatura | 0,61 → 0,67 | 13 su 21 | 0,067 |
| + temperatura → + sudore | 0,67 → 0,70 | 15 su 21 | 0,076 |
| **autori → segnali corporei nuovi** | 0,61 → 0,70 | **17 su 21** | **0,003** |
| segnali corporei nuovi → + magnitudine | 0,70 → 0,81 | 20 su 21 | < 0,001 |
| MLP → Random Forest | 0,68 → 0,70 | 13 su 21 | 0,34 |

- Le feature nuove nel loro insieme migliorano davvero, e con loro la differenza fra le persone si dimezza (std 0,14 → 0,07). Temperatura e sudore presi uno alla volta non bastano: con 21 persone servono differenze più grandi.
- Random Forest e MLP si equivalgono: conta cosa si misura, non il modello.

### Shortcut learning

Una **scorciatoia** è un indizio facile che nei dati va insieme all'etichetta, ma che non è lo stress: per esempio il movimento, la postura del polso, il riposo che è sempre all'inizio dell'esperimento, il sudore che resta alto dopo la corsa, il battito che dal polso si vede solo da fermi. La tabella completa, con il controllo fatto per ogni scorciatoia e il risultato, è in [`docs/shortcut_learning.md`](docs/shortcut_learning.md).

## Conclusioni

- Con il movimento il braccialetto distingue bene riposo, stress mentale e sforzo fisico (Random Forest 0,79 con la valutazione onesta, 0,80 con la magnitudine). Ma 18 punti vengono dal movimento: senza accelerometro si scende a 0,61.
- Senza movimento il problema è lo **stress mentale**, riconosciuto circa una volta su due: battito e sudore salgono sia nel calcolo sia nella corsa.
- Le **feature dai segnali grezzi** (temperatura vera della pelle e reazioni del sudore) portano i soli segnali corporei da 0,61 a 0,70 e funzionano su quasi tutte le persone (17 su 21, p = 0,003).
- Parte dei risultati alti di novembre veniva da **scorciatoie**: la normalizzazione su tutta la sessione (data leakage, −7 punti) e il riposo sempre all'inizio dell'esperimento (−7 punti).
- **MLP e CNN** non battono Random Forest: con le stesse informazioni conta cosa si misura, non il modello.

## Limiti

- 21 persone, un solo dispositivo, in laboratorio: i numeri non dicono come andrebbe nella vita di tutti i giorni.
- L'ordine delle fasi è sempre lo stesso e il riposo vero è solo all'inizio: la seconda metà delle pause attenua la scorciatoia, non la toglie.
- Dal polso il battito si vede bene quasi solo da fermi: la variabilità del battito è misurata ma resta fuori dal modello.
- Nessuna ricerca degli iperparametri: i modelli usano parametri standard, uguali per tutte le prove.
- Il binario resta la replica del paper, con il metodo degli autori (decisione 52).

## Sviluppi futuri

Ognuno nasce da un limite trovato nel lavoro.

1. **Più persone e ordine delle fasi casuale**, riposo compreso.
2. **Compiti mentali senza movimento**, per esempio un calcolo fatto da seduti e senza scrivere.
3. **Le risposte ai questionari come etichetta**, per riconoscere lo stress percepito invece della fase.
4. **Un battito affidabile anche in movimento** (fascia toracica o ECG come riferimento, oppure un PPG ripulito con l'accelerometro), per usare la variabilità del battito.
5. **Calibrazione per persona** con pochi minuti etichettati della persona nuova.
6. **CNN con la seconda metà delle pause** e una **versione ibrida** (segnali grezzi + battito del braccialetto).
7. **Ricerca degli iperparametri** con validazione annidata.
8. **Un altro dataset** (per esempio WESAD, con un sensore al polso) e prove **fuori dal laboratorio**.

---

## Struttura

```
notebooks/
  01_figura4.ipynb                   esplorazione e riproduzione della Figura 4
  02_tabella_classificatore.ipynb    tabella degli autori, classificatori, grafici,
                                     analisi delle due persone difficili
  03_ternario.ipynb                  classificatore ternario, matrice di confusione,
                                     ablation e permutation importance, MLP,
                                     differenza con il paper, normalizzazione sulla
                                     baseline e pause, ablation per sensore
  04_feature_nuove.ipynb             feature dai segnali grezzi (magnitudine, temperatura
                                     della pelle, sudore; qualità del PPG),
                                     prove con e senza movimento, MLP, baseline e
                                     pause, ablation per sensore, curva di loss della MLP,
                                     misure complete e test di Wilcoxon
  05_cnn.ipynb                       CNN sui segnali grezzi (PyTorch, finestre da 10 s), con e senza
                                     movimento, curve di loss
docs/
  piano.md                           piano di lavoro
  feature_autori.md                  feature usate dagli autori
  decisions.md                       decisioni prese e motivi
  logbook.md                         diario di lavoro
  shortcut_learning.md               scorciatoie, controlli e risultati
figures/                             grafici prodotti dai notebook
media/                               anteprima animata del progetto (GIF e MP4, 24 s)
requirements.txt                     librerie usate
LICENSE                              licenza del codice (MIT)
CITATION.cff                         come citare il lavoro
```

## Come eseguire

I notebook sono pensati per Google Colab (Python 3.13): **Runtime → Esegui tutte**. Ogni notebook scarica da solo il dataset con `git clone` e non dipende dagli altri.

In locale: `pip install -r requirements.txt`, poi Jupyter. Tempi indicativi su Colab: il notebook 04 circa 50 minuti (le prove ripetute su 5 semi e la MLP addestrata un'epoca alla volta); la CNN (05) conviene eseguirla con una GPU.

I modelli usano semi fissi (`random_state`): rieseguendo si ottengono gli stessi numeri, a parte piccole differenze nella CNN se gira su GPU.

## Riferimenti

- Schreiber P., Burbach S., Cinar B., Mackert L., Maleshkova M. *VitaStress: A Multimodal Dataset for Stress Detection.* ICMI 2025.
- Schreiber P., Cinar B., Mackert L., Maleshkova M. *Stress Detection from Multimodal Wearable Sensor Data.* arXiv:2508.10468, 2025.
- Geirhos R., Jacobsen J.-H., Michaelis C., Zemel R., Brendel W., Bethge M., Wichmann F. A. *Shortcut learning in deep neural networks.* Nature Machine Intelligence 2, 665–673, 2020.

## Licenza

Il codice è distribuito con licenza **MIT** (vedi [`LICENSE`](LICENSE)). Il dataset VitaStress **non è incluso** e ha la sua licenza, CC BY-NC 4.0: le figure sono ottenute da quei dati.

## Come citare

Le informazioni per citare questo lavoro sono in [`CITATION.cff`](CITATION.cff). Per i dati e il benchmark, citare il paper di VitaStress.
