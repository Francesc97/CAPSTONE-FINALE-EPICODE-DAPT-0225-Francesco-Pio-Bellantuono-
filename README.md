**Progetto Capstone: Analisi Predittiva dei Prezzi di Airbnb in Italia**

*1. Obiettivo del Progetto*
L'obiettivo di questo progetto è analizzare un dataset di annunci Airbnb in Italia per costruire un modello di regressione lineare in grado di predire il prezzo per notte.

L'analisi documenta l'intero processo di iterazione e miglioramento di un modello predittivo. Si parte da un modello baseline con prestazioni quasi nulle (R² ≈ 0.008) e, attraverso un processo metodico di diagnosi, pulizia dei dati e feature engineering, si arriva a un modello finale robusto che spiega quasi l'80% della variabilità del prezzo (R² ≈ 0.796).

*2. Fonte dei Dati*
Il dataset utilizzato è "Italian Airbnb Dataset", disponibile pubblicamente sulla piattaforma Kaggle.

Link al Dataset: Italian Airbnb Dataset - https://www.kaggle.com/datasets/salvatoremarcello/italian-airbnb-dataset?select=airbnb.csv

*3. Metodologia, EDA e Sviluppo del Modello*
Il percorso di analisi è stato suddiviso in fasi distinte, come documentato nel notebook Capstone.ipynb:

Modello Baseline: È stato creato un primo modello di Regressione Lineare utilizzando le feature iniziali. Le prestazioni sono risultate estremamente scarse (R² ≈ 0.008).

Exploratory Data Analysis (EDA) e Diagnosi:

L'EDA ha rappresentato la fase critica per comprendere il fallimento del modello baseline.

Attraverso l'analisi esplorativa, è stata diagnosticata la presenza di outlier estremi nei prezzi (annunci con prezzi superiori a 900€) che distorcevano il modello e la scarsa potenza predittiva delle feature iniziali.

Pulizia dei Dati e Feature Engineering:

Cleaning: Gli outlier dei prezzi sono stati rimossi dal training set (filtrando via prezzi > 900€).

Engineering: Sono state create nuove feature più informative che meglio riflettono il valore dell'immobile, in particolare Host_years (anzianità dell'host) e Price_per_guest (normalizzando il prezzo per il numero massimo di ospiti).

Validazione e Modello Finale: Il nuovo modello è stato validato utilizzando una K-Fold Cross-Validation (con 5 fold) per garantirne la robustezza e l'affidabilità su diversi sottoinsiemi di dati.

*4. Risultati*
Il lavoro di EDA, pulizia e feature engineering ha trasformato radicalmente le prestazioni del modello:

R² Modello Baseline: 0.008

R² Modello Finale: 0.796

Il modello finale è ora in grado di spiegare quasi l'80% della varianza nei prezzi degli annunci, con un miglioramento sostanziale rispetto al modello iniziale.

*5. Tecnologie e Librerie Utilizzate*
Il progetto è stato sviluppato in un ambiente Python, utilizzando le seguenti librerie principali:

Pandas: Manipolazione e analisi dei dati.

NumPy: Operazioni numeriche.

Scikit-learn (sklearn): Implementazione dei modelli di Regressione Lineare, valutazione (R²) e K-Fold Cross-Validation.

Matplotlib / Seaborn: Utilizzate per la visualizzazione dei dati durante l'EDA.

*6. Metadati del Dataset*
Come da fonte Kaggle, il dataset include le seguenti colonne:

Listings id: Identificatore univoco per ogni annuncio.

- Last year reviews: Numero di recensioni ricevute nei dodici mesi precedenti lo scraping.

- Date of scraping: Data dello scraping.

- Host since: Data di iscrizione dell'host ad Airbnb.

- Host is superhost: Indica se l'host è un superhost.

- Host number of listings: Numero totale di annunci dell'host.

- Neighbourhood: Quartiere in cui si trova l'annuncio.

- Beds number: Numero di letti.

- Bedrooms number: Numero di stanze da letto.

- Property type: Tipo di stanza (es. casa intera, stanza privata).

- Maximum allowed guests: Numero massimo di ospiti consentiti.

- Price: Prezzo per notte (in Euro).

- Total reviews: Numero totale di recensioni.

- Rating score: Punteggio complessivo dell'annuncio.

- Accuracy score: Punteggio accuratezza.

- Cleanliness score: Punteggio pulizia.

- Checkin score: Punteggio check-in.

- Communication score: Punteggio comunicazione.

- Location score: Punteggio posizione.

- Value for money score: Punteggio rapporto qualità-prezzo.

- Reviews per month: Numero di recensioni al mese.

- City: Città.

- Season: Periodo in cui i dati sono stati raccolti (es. Inizio Inverno).

- Bathrooms number: Numero di bagni.

- Bathrooms type: Tipo di bagni (condiviso vs privato).

- Coordinates: Latitudine, Longitudine.
