# Analisi dei permessi delle applicazioni Android per il rilevamento di malware

Relazione del progetto d'esame del corso *Principi e Modelli della Percezione*. Il codice completo è nel notebook [`Analisi_Dataset.ipynb`](Analisi_Dataset.ipynb); in questa relazione sono descritti i metodi, riportati i dati e discussi i risultati.

Il notebook si esegue dall'inizio alla fine con *Riavvia ed esegui tutto* (Google Colab o Jupyter). Le sezioni vanno eseguite nell'ordine in cui compaiono, perché la divisione in training e test è usata da tutti i metodi successivi.

- **Librerie**: elencate in `requirements.txt`.
- **Dati**: il dataset è scaricato con `ucimlrepo`; non servono file locali.
- **Casualità**: `random_state=42` nella divisione e in K-Means, `tf.keras.utils.set_random_seed(42)` per la rete. Tra esecuzioni diverse i valori possono variare di qualche decimo di punto.
- **Figure**: il notebook le salva nella cartella `figures/`.

La presentazione del progetto è disponibile al seguente link: [Analisi dataset NATICUSdroid](https://canva.link/9wu7nbqn8svtk33)

## Indice
1. [Introduzione e obiettivo](#1-introduzione-e-obiettivo)
2. [Dataset](#2-dataset)
3. [Analisi esplorativa dei dati](#3-analisi-esplorativa-dei-dati)
4. [Qualità dei dati e profili ambigui](#4-qualità-dei-dati-e-profili-ambigui)
5. [Pulizia dei dati e divisione in training e test](#5-pulizia-dei-dati-e-divisione-in-training-e-test)
6. [Clustering: PCA e K-Means](#6-clustering-pca-e-k-means)
7. [Classificazione con rete neurale artificiale](#7-classificazione-con-rete-neurale-artificiale)
8. [Confronto tra ANN e K-Means](#8-confronto-tra-ann-e-k-means)
9. [Modello ibrido](#9-modello-ibrido)
10. [Discussione, limiti e conclusioni](#10-discussione-limiti-e-conclusioni)
11. [Uso dell'intelligenza artificiale generativa](#11-uso-dellintelligenza-artificiale-generativa)
12. [Bibliografia](#bibliografia)

## 1. Introduzione e obiettivo

Il progetto studia le applicazioni Android attraverso i permessi che richiedono, con l'obiettivo di verificare quanto questi permessi siano sufficienti a distinguere le applicazioni legittime (*benign*) da quelle malevole (*malware*).

Sono messi a confronto due approcci alla stessa informazione:

- un approccio **non supervisionato** (PCA, *Principal Component Analysis*, analisi delle componenti principali, seguita da K-Means), che raggruppa le applicazioni senza conoscerne la classe. I risultati sono letti alla luce di due principi della Gestalt: la **prossimità** (elementi vicini sono percepiti come un gruppo) e la **somiglianza** (elementi con lo stesso colore sono percepiti come appartenenti alla stessa classe);
- un approccio **supervisionato** (ANN, *Artificial Neural Network*, rete neurale artificiale), addestrato con le classi note. La rete è un modello computazionale ispirato ai neuroni biologici: ogni neurone somma ingressi pesati e li trasforma con una funzione di attivazione.

La domanda è se i gruppi trovati dall'algoritmo non supervisionato coincidano con le classi reali e quanta informazione in più fornisca la conoscenza delle etichette.

## 2. Dataset

È stato utilizzato **NATICUSdroid (Android Permissions)**, disponibile presso l'*UCI Machine Learning Repository* (University of California, Irvine), relativo ad applicazioni rilasciate tra il 2010 e il 2019. I metadati dichiarano 29.333 osservazioni; la versione scaricata ne contiene **29.332**, che sono quelle utilizzate.

| Elemento | Valore |
| --- | --- |
| Osservazioni (applicazioni) | 29.332 |
| Variabili di ingresso | 86 permessi, binari (1 = richiesto, 0 = non richiesto) |
| Variabile target `Result` | 0 = applicazione benigna, 1 = malware |
| Valori mancanti | 0 |

Il **profilo di permessi** di un'applicazione è l'insieme dei suoi 86 valori binari: applicazioni diverse possono avere lo stesso profilo.

**Normalizzazione.** Non è stata applicata, perché tutte le variabili sono già binarie e sulla stessa scala. Una standardizzazione renderebbe i valori decimali e amplificherebbe artificialmente il peso dei permessi più rari.

## 3. Analisi esplorativa dei dati

### 3.1 Numero di permessi richiesti
Per ciascuna applicazione è stato calcolato il numero totale di permessi richiesti, sommando le 86 variabili. Le distribuzioni delle due classi sono confrontate con un istogramma impilato (conteggi assoluti) e con un grafico di densità (KDE, *Kernel Density Estimation*, stima della densità), normalizzato per classe in modo da confrontare la forma indipendentemente dal numero di applicazioni.

![Distribuzione del numero di permessi](figures/distribuzione_permessi.png)

| Tipologia | Media | Mediana | Massimo |
| --- | --- | --- | --- |
| Applicazione benigna | 8,1 | 6 | 65 |
| Malware | 10,8 | 10 | 52 |

I malware richiedono in media più permessi (10,8 contro 8,1) e la loro mediana è più alta (10 contro 6). Per le applicazioni benigne la media è superiore alla mediana, segno di una coda a destra della distribuzione (massimo osservato: 65). L'asse del grafico di densità è limitato a 40 permessi per leggibilità, perciò la coda non vi compare. Le due distribuzioni si sovrappongono in modo marcato: un numero elevato di permessi è **associato** a una maggiore probabilità di malware, ma non è sufficiente a classificare un'applicazione.

### 3.2 Bilanciamento delle classi
Il dataset contiene 14.632 applicazioni benigne (49,88%) e 14.700 malware (50,12%), con una differenza di 68 unità: le classi sono sostanzialmente bilanciate. Il controllo è necessario perché l'istogramma impilato riporta conteggi assoluti, che con classi sbilanciate dipenderebbero dalla numerosità e non dal comportamento.

![Bilanciamento delle classi](figures/bilanciamento_classi.png)

### 3.3 Permessi più discriminanti
Per ogni permesso è stata calcolata la frequenza nelle due classi e sono stati selezionati i dieci con la maggiore differenza assoluta. Il permesso READ_PHONE_STATE è richiesto da circa il 94% dei malware e dal 23% delle applicazioni benigne; differenze rilevanti si osservano anche per RECEIVE_BOOT_COMPLETED e per i permessi di localizzazione geografica (ACCESS_COARSE_LOCATION e ACCESS_FINE_LOCATION). Si tratta di associazioni statistiche, non di rapporti di causa ed effetto.

![Dieci permessi con la maggiore differenza di frequenza](figures/top10_permessi.png)

## 4. Qualità dei dati e profili ambigui

| Indicatore | Valore |
| --- | --- |
| Applicazioni / permessi | 29.332 / 86 |
| Valori mancanti | 0 |
| Valori delle variabili | 0 e 1 (codifica binaria rispettata) |
| Record duplicati (righe identiche, classe inclusa) | 21.841 |
| Profili di permessi distinti | 7.395 |
| Applicazioni con profilo già presente (oltre la prima per profilo) | 21.937 |

Le 29.332 applicazioni corrispondono a soli 7.395 profili distinti, con circa 4 applicazioni per profilo in media.

**Profili discordanti.** Sono presenti 96 profili associati a entrambe le classi, che coinvolgono 5.624 applicazioni: 4.387 benigne (78,0%) e 1.237 malware (22,0%). Per queste applicazioni i soli permessi non permettono di distinguere un malware da un'applicazione legittima. La differenza tra i record duplicati (21.841) e le applicazioni con profilo già presente (21.937) è pari a 96, cioè al numero dei profili discordanti: le applicazioni di un profilo discordante contano come profilo ripetuto ma non come record duplicato, perché la classe è diversa.

**Errori inevitabili.** Applicazioni con lo stesso profilo ricevono la stessa previsione da qualunque classificatore basato sui soli permessi; in ogni profilo discordante si sbaglia quindi almeno sulle applicazioni della classe meno numerosa. Sommando questi minimi si ottengono **530 errori su 29.332 applicazioni (1,81%)**, corrispondenti a un'accuratezza massima teorica del **98,19%** sulle applicazioni osservate. Il valore è un limite dei dati, non del modello, e non garantisce le stesse prestazioni su applicazioni nuove.

## 5. Pulizia dei dati e divisione in training e test

L'elevata presenza di profili identici provocherebbe **data leakage** (fuga di informazioni dal test al training): la stessa configurazione comparirebbe in entrambi gli insiemi e l'accuratezza risulterebbe sovrastimata. Per evitarlo sono stati eliminati i record duplicati esatti (mantenendo la prima occorrenza) ed esclusi i 96 profili discordanti, perché le etichette contraddittorie introducono rumore.

Il dataset pulito contiene 7.299 applicazioni con profili di permessi non duplicati e non discordanti: 4.771 benigne (circa 65%) e 2.528 malware (circa 35%). Ne derivano due conseguenze:

- le classi non sono più bilanciate: un modello che rispondesse sempre "benigna" otterrebbe già circa il 65% di accuratezza, che costituisce il riferimento da superare;
- sono stati rimossi i casi più ambigui, per cui le accuratezze non sono direttamente confrontabili con quelle ottenibili sul dataset originale.

**Divisione.** Il dataset pulito è stato diviso **una sola volta** in training (80%, 5.839 applicazioni) e test (20%, 1.460 applicazioni), con `random_state=42` e stratificazione per classe (954 benigne e 506 malware nel test). Tutti i metodi seguenti (PCA, K-Means, ANN, modello ibrido) apprendono esclusivamente dal training e sono valutati sul test, in modo che il confronto sia equo e il test non influenzi alcun passaggio.

## 6. Clustering: PCA e K-Means

### 6.1 Metodo
La **PCA** trasforma gli 86 permessi, spesso correlati, in componenti ortogonali e non correlate, ordinate per varianza spiegata. È stata addestrata sul training; il test è stato solo proiettato. Il **K-Means** assegna ogni punto al centroide più vicino e ne aggiorna iterativamente la posizione per minimizzare la somma dei quadrati delle distanze (inerzia).

Il numero di cluster **K = 3** è stato scelto con il metodo del gomito (*Elbow Method*) sulle prime due componenti principali. È stato calcolato anche **K = 2**, pari al numero delle classi, come controllo: è una scelta dichiarata e non indicata dai dati. Le applicazioni di test sono assegnate al centroide più vicino appreso sul training.

### 6.2 Risultati della PCA
Sul training, **31 componenti** spiegano l'85% della varianza e **49** il 95%: i permessi sono molto ridondanti (molti vengono richiesti insieme), ma una riduzione drastica comporta una perdita di informazione. Le prime due componenti, usate per la visualizzazione e per il K-Means, spiegano il **23,2%** della varianza (PC1 11,9%, PC2 11,3%): i grafici descrivono quindi solo una parte dell'informazione disponibile.

### 6.3 Risultati del K-Means
![Cluster e classi reali (training)](figures/cluster_vs_classi_train.png)

![Cluster e classi reali (test)](figures/cluster_vs_classi_test.png)

Le tabelle di contingenza incrociano cluster e classe reale (training). Le stesse proiezioni, calcolate sul test, mostrano la stessa struttura:

| Cluster (K = 3) | Applicazioni | Benigne | Malware | % benigne | % malware |
| --- | --- | --- | --- | --- | --- |
| 0 | 3.055 | 2.574 | 481 | 84,3 | 15,7 |
| 1 | 423 | 423 | 0 | 100,0 | 0,0 |
| 2 | 2.361 | 820 | 1.541 | 34,7 | 65,3 |
| Totale | 5.839 | 3.817 | 2.022 | 65,4 | 34,6 |

Il cluster 0 è a prevalenza benigna (84,3%), il cluster 1 è composto esclusivamente da applicazioni benigne, il cluster 2 è a prevalenza malware (65,3%) ma contiene una quota consistente di applicazioni benigne (34,7%). Nessun cluster è composto solo da malware. Sul test set le composizioni sono molto simili (cluster 0: 83,8% benigne; cluster 1: 100% benigne, 106 applicazioni; cluster 2: 65,1% malware), segno che i cluster appresi sul training si generalizzano alle applicazioni non viste.

![Composizione dei cluster, K = 3](figures/composizione_cluster_k3.png)

Con K = 2 il cluster 0 contiene 5.406 applicazioni (3.385 benigne e 2.021 malware, 37,4% malware) e il cluster 1 solo 433 (432 benigne e 1 malware): quasi tutti i malware finiscono nello stesso grande cluster delle applicazioni benigne, per cui i due cluster **non separano le classi**.

**Lettura in chiave Gestalt.** Nello spazio delle componenti principali la prossimità definisce i cluster, mentre la somiglianza di colore rappresenta la classe reale: nel piano delle prime due componenti i punti dei due colori si sovrappongono ampiamente, e solo un cluster (il 1) è interamente benigno. La vicinanza geometrica non coincide quindi con la somiglianza di classe, in accordo con i profili discordanti emersi nell'analisi esplorativa.

## 7. Classificazione con rete neurale artificiale

### 7.1 Architettura
La rete ha 86 ingressi, due hidden layer da 32 e 16 neuroni con attivazione ReLU (*Rectified Linear Unit*, che azzera i valori negativi) e un neurone di uscita con attivazione sigmoide, che restituisce la probabilità che l'applicazione sia un malware. I parametri di un livello sono (ingressi × neuroni) + neuroni, perché ogni neurone ha un peso per ciascun ingresso e un bias.

| Livello | Calcolo | Parametri |
| --- | --- | --- |
| Primo hidden layer | (86 × 32) + 32 | 2.784 |
| Secondo hidden layer | (32 × 16) + 16 | 528 |
| Uscita | (16 × 1) + 1 | 17 |
| **Totale** | | **3.329** |

### 7.2 Addestramento
Sono stati usati l'ottimizzatore Adam, la funzione di perdita `binary_crossentropy`, 20 epoche, dimensione del batch 32 e il 20% del training come validazione (`validation_split=0.2`), con seed fissato (`tf.keras.utils.set_random_seed(42)`).

| | Epoca 1 | Epoca 20 |
| --- | --- | --- |
| Accuracy di training | 0,800 | 0,978 |
| Accuracy di validazione | 0,940 | 0,948 |
| Loss di training | 0,415 | 0,063 |
| Loss di validazione | 0,195 | 0,136 |

L'accuracy di validazione resta tra il 94% e il 95% per tutto l'addestramento, mentre la loss di validazione smette di migliorare dopo le prime epoche (intorno a 0,133–0,138) e la loss di training continua a scendere. Il divario di circa tre punti di accuracy indica un **overfitting lieve**: il modello generalizza bene, ma dopo le prime epoche migliora soprattutto sui dati già visti. I valori variano leggermente tra le esecuzioni, perché i pesi iniziali sono casuali.

### 7.3 Risultati sul test
Accuratezza sul test: **95,07%** (loss 0,1434), contro il 65,34% del riferimento.

| Classe | Precision | Recall | F1 | Supporto |
| --- | --- | --- | --- | --- |
| Applicazione benigna | 0,97 | 0,95 | 0,96 | 954 |
| Malware | 0,91 | 0,95 | 0,93 | 506 |

La *precision* indica la quota di previsioni corrette per una classe, la *recall* la quota di elementi reali di quella classe individuati, l'F1 la loro media armonica. La recall sui malware è la misura più rilevante, perché un malware non individuato è l'errore più grave.

## 8. Confronto tra ANN e K-Means

### 8.1 Metodo
Tutti i metodi sono valutati sullo **stesso test set** (1.460 applicazioni). Per K-Means ogni cluster è associato alla classe più frequente nel training e le applicazioni di test ereditano la classe del cluster in cui cadono. Le metriche sono:

- **accuracy**: quota di applicazioni classificate correttamente;
- **ARI** (*Adjusted Rand Index*): accordo con le classi reali, pari a 1 se perfetto, a 0 se casuale, negativo se peggiore del caso;
- **NMI** (*Normalized Mutual Information*): informazione condivisa con le classi reali, da 0 a 1;
- **silhouette**: compattezza e separazione dei cluster, calcolata senza usare le etichette.

### 8.2 Risultati

| Metodo | Accuracy sul test | ARI | NMI | Silhouette |
| --- | --- | --- | --- | --- |
| Classe maggioritaria (riferimento) | 65,34% | — | — | — |
| K-Means, K = 2 | 65,34% | −0,046 | 0,066 | 0,636 |
| K-Means, K = 3 | 77,47% | 0,206 | 0,198 | 0,485 |
| ANN (86 permessi) | 95,07% | 0,811 | 0,703 | — |
| ANN ibrida (2 PC + cluster) | 90,07% | 0,639 | 0,507 | — |

![Confronto tra i metodi](figures/confronto_accuracy_metodi.png)

- **K-Means con K = 2** ha la silhouette più alta (0,636), ma la sua accuratezza coincide con il riferimento banale (65,34%) e l'ARI è negativo (−0,046): i cluster sono compatti ma non coincidono con le classi. La silhouette misura la geometria dei cluster, non l'accordo con le etichette.
- **K-Means con K = 3** recupera una parte della struttura (accuracy 77,47%, circa 12 punti sopra il riferimento; ARI 0,206; NMI 0,198), ma resta molto sotto la ANN.
- **La ANN a 86 permessi** raggiunge il 95,07% (ARI 0,811; NMI 0,703). La distanza dai cluster dipende dall'informazione disponibile: la ANN usa 86 permessi e le etichette, K-Means solo due componenti (23,2% della varianza) e nessuna etichetta.
- **La ANN ibrida** (90,07%) si colloca tra le due: meglio di K-Means, peggio della ANN completa.

Incrociando le previsioni della ANN con i cluster (test set), nel cluster 1 (106 applicazioni benigne) la ANN prevede sempre "benigna"; nel cluster 0 prevede 636 benigne e 131 malware; nel cluster 2 prevede 194 benigne e 393 malware.

### 8.3 Dove sbaglia la ANN
Gli errori della ANN sono stati incrociati con i cluster K = 3 sul test.

| Cluster | Applicazioni di test | Errori | Errore % |
| --- | --- | --- | --- |
| 0 | 767 | 41 | 5,3 |
| 1 | 106 | 0 | 0,0 |
| 2 | 587 | 31 | 5,3 |
| Totale | 1.460 | 72 | 4,93 |

![Errori della ANN per cluster](figures/errori_ann_per_cluster.png)

La ANN non sbaglia mai nel cluster interamente benigno (0 errori su 106) e sbaglia il 5,3% nei due cluster misti (41 su 767 e 31 su 587). Gli errori si concentrano quindi nelle zone in cui benigne e malware sono mescolate: la ANN riesce a separare ciò che la sola prossimità geometrica non separa, ma non del tutto.

![Errori della ANN nello spazio PCA](figures/errori_ann_spazio_pca.png)

## 9. Modello ibrido

Come ultimo esperimento una rete più piccola (livelli da 16 e 8 neuroni) riceve soltanto cinque ingressi: le prime due componenti principali e il cluster K-Means in codifica *one-hot*. La divisione train/test è la stessa degli altri metodi. L'accuratezza sul test è del **90,07%** (ANN a 86 permessi: 95,07%); per i malware precision e recall sono entrambe 0,86 (0,91 e 0,95 nella ANN completa), per le benigne 0,92. I cluster derivano da PC1 e PC2, quindi aggiungono poca informazione nuova, e le due componenti spiegano solo il 23,2% della varianza: il calo di prestazioni deriva dalla perdita di informazione nella riduzione dimensionale.

![Confronto finale tra i cinque metodi](figures/confronto_accuracy_metodi_finale.png)

## 10. Discussione, limiti e conclusioni

I permessi contengono un segnale utile: i malware ne richiedono in media di più e alcuni, come READ_PHONE_STATE, sono molto più frequenti nei malware. Questo segnale però emerge solo in parte dal raggruppamento: con K = 3 un cluster è interamente benigno e uno è a prevalenza malware, ma con K = 2 i malware non vengono separati e nessun cluster è composto solo da malware. La rete supervisionata, che sfrutta tutti gli 86 permessi e le etichette, raggiunge circa il 95% di accuratezza e sbaglia soprattutto nelle zone in cui le classi si mescolano. Dopo la pulizia questi errori non dipendono più dai profili discordanti, che sono stati rimossi, ma dalla difficoltà di generalizzare a profili nuovi che somigliano a quelli dell'altra classe.

Il confronto con il riferimento è quello che conta: l'accuratezza della ANN (95,07%) è misurata su profili mai visti, mentre il 96,7% ottenuto sul dataset originale, che includeva i duplicati, era in parte dovuto a profili identici presenti sia nel training sia nel test. Il modello ibrido perde cinque punti rispetto alla ANN completa perché due componenti spiegano solo il 23,2% della varianza.

**Limiti**
- **Profili discordanti**: 96 profili (5.624 applicazioni) compaiono in entrambe le classi; almeno 530 applicazioni (1,81%) sono inevitabilmente classificate male da qualunque algoritmo che usi i soli permessi.
- **Effetto della pulizia**: il dataset pulito (7.299 applicazioni) ha classi sbilanciate (65/35) e le accuratezze non sono direttamente confrontabili con quelle sul dataset originale. Il test contiene 1.460 applicazioni, quindi i valori hanno un margine di variabilità.
- **Clustering su due componenti**: PC1 e PC2 descrivono una parte ridotta dell'informazione e K = 3 deriva dal gomito su queste due sole componenti. Non sono stati provati DBSCAN, Mean Shift e il clustering gerarchico, e l'importanza dei permessi è stata valutata solo con la differenza di frequenza tra le classi.
- **Variabilità della ANN**: l'overfitting è lieve e i risultati cambiano leggermente tra le esecuzioni; per questo i valori sono riportati come approssimati.
- **Associazione, non causalità**: un permesso frequente nei malware non prova che renda dannosa un'applicazione. Il dataset riguarda applicazioni del 2010–2019 e può non rappresentare quelle attuali.

**Conclusioni**
1. I malware richiedono in media più permessi (10,8 contro 8,1), ma le distribuzioni si sovrappongono molto.
2. Alcuni permessi sono fortemente associati ai malware: READ_PHONE_STATE, RECEIVE_BOOT_COMPLETED e quelli di localizzazione.
3. Il clustering non supervisionato trova una struttura solo in parte coerente con le classi: K-Means con K = 3 raggiunge il 77,47% di accuratezza (ARI 0,206) contro il 65,34% del riferimento, mentre con K = 2 non separa le classi.
4. La ANN supervisionata raggiunge il 95,07% di accuratezza contro il 65,34% del riferimento, con recall sui malware pari a 0,95.
5. Il modello ibrido (90,07%) non migliora la ANN a 86 permessi.
6. Dal punto di vista della percezione, prossimità e somiglianza non coincidono: applicazioni vicine nello spazio dei permessi possono appartenere a classi diverse, e per separarle servono le etichette.

## 11. Uso dell'intelligenza artificiale generativa

Sono stati utilizzati assistenti di intelligenza artificiale generativa (Claude, Gemini e ChatGPT) per spiegare concetti, proporre il codice di alcune celle e rivedere i testi. L'output è stato trattato come una proposta da verificare: ogni numero e ogni affermazione sono stati controllati rieseguendo il notebook.

**Contributi utili**
- Spiegazione di metriche (ARI, NMI, silhouette) e di formule, come il conteggio dei parametri della rete.
- Stesura del codice di tabelle e grafici, eseguito e controllato dal gruppo.
- Individuazione del data leakage a partire dai profili ripetuti e proposta dell'indicatore degli errori inevitabili.

**Errori o semplificazioni corretti dal gruppo**
- **Parametri della rete**: il testo riportava 3.313 parametri, mentre `model.summary()` indica 3.329; il calcolo è stato rifatto a mano.
- **Numeri copiati da un singolo log**: alcune cifre proposte (per esempio il minimo della loss all'epoca 10) valevano per un'altra esecuzione e non per la nostra. I testi sono stati riscritti con valori coerenti con l'output o arrotondati.
- **Etichette 0/1 invertite** nel codice del clustering: i grafici e i nomi attribuiti ai cluster ("Safe Haven", "High Risk") contraddicevano le tabelle (un cluster era interamente benigno, un altro solo in parte malware). La codifica è stata corretta e i commenti riscritti a partire dai numeri.
- **Seed**: l'AI ha presentato come anomalia un'accuracy che cresce dal 92% al 97% durante l'addestramento, mentre è normale apprendimento; il confronto nel gruppo ha mostrato che l'anomalia reale era un secondo `model.fit` sullo stesso modello.
- **K = 2**: per il confronto con le due classi è stato dichiarato che è un controllo e non una scelta dei dati.
- **Train e test**: il gruppo ha notato che PCA e K-Means erano appresi su tutti i dati mentre la ANN usava una divisione propria; la divisione è stata unificata.
- **Scelte del gruppo**: pulire i dati invece di tenere i duplicati, accettando un dataset più piccolo e più facile, e confrontare ogni accuratezza con il riferimento del 65,34%.

## Bibliografia
- Mathur, A., Podila, L. M., Kulkarni, K., Niyaz, Q., & Javaid, A. Y. (2021). *NATICUSdroid: A malware detection framework for Android using native and custom permissions.* Journal of Information Security and Applications, 58, 102696.
- UCI Machine Learning Repository. *NATICUSdroid (Android Permissions).* https://doi.org/10.24432/C5FS64
- Per la ANN: https://www.datacamp.com/it/tutorial/multilayer-perceptrons-in-machine-learning
