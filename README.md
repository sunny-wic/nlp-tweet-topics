# Grundlagen des NLP – WS25/26
## Team

- Hikmet Acig
- Sunny Wicklein
- Justus Jochum

## Verantwortlichkeiten (Notebooks)

- Justus Jochum: Lab 2, Lab 5, Lab 8
- Hikmet Acig: Lab 4, Lab 6, Lab 10
- Sunny Wicklein: Lab 3, Lab 7, Lab 9

Dieses Repository gehört zur Lehrveranstaltung **Grundlagen des Natural Language Processing** (WS 2025/26).
Es dokumentiert eine vollständige NLP-Pipeline auf einem mehrthemenbezogenen Tweet-Datensatz – von Exploration und Preprocessing bis hin zu (Multi‑Label) Klassifikation, Evaluation und Reflexion.

## Ziele & Inhalte

- Datenanalyse & Visualisierung
- Vorverarbeitung (Cleaning, Tokenisierung, Stopwords, Lemmatization/Normalisierung)
- Feature-Engineering & Baselines
- Modellierung (u. a. Multi‑Label Klassifikation)
- Evaluation & Interpretation
- Ethik/Responsible AI (Reflexionsaufgaben)

## Projektstruktur

```bash
.
├── Abgabe/
│   ├── Notebooks/                 # Konsolidierte Abgabe-Notebooks (Lab 1–10)
│   └── Data/                      # Generierte Artefakte/Exports (z. B. .parquet, .json, .html, .png)
├── Hikmet/                        # Persönlicher Arbeitsbereich
│   └── notebooks/
├── Justus/                        # Persönlicher Arbeitsbereich
│   ├── Data/
│   └── *.ipynb
├── Sunny/                         # Persönlicher Arbeitsbereich
│   └── *.ipynb
├── environment.yml                # Reproduzierbare Conda-Umgebung
├── README.md
└── .gitignore
```

Hinweis: Die „finalen“/konsolidierten Versionen liegen in `Abgabe/Notebooks/`.

Wichtig: **Bewertet wird ausschließlich der Ordner `Abgabe/`**. Die persönlichen Arbeitsbereiche (`Hikmet/`, `Justus/`, `Sunny/`) dienen nur für Notizen, Experimente und Zwischenstände.

## Setup

### Voraussetzungen

- Conda (empfohlen) oder eine Python‑Umgebung mit Python 3.11

### Conda-Umgebung (empfohlen)

```bash
conda env create -f environment.yml
conda activate nlp_tweets
```

Falls die Umgebung bereits existiert:

```bash
conda env update -f environment.yml --prune
conda activate nlp_tweets
```

### Jupyter Kernel (falls nötig)

```bash
python -m ipykernel install --user --name nlp_tweets --display-name "nlp_tweets (WS25/26)"
```

### Sprachressourcen (NLTK / spaCy)

Einige Notebooks benötigen zusätzliche Ressourcen, die einmalig heruntergeladen werden müssen:

```bash
python -c "import nltk; nltk.download('stopwords')"
python -m spacy download en_core_web_sm
```

## Nutzung

JupyterLab starten:

```bash
jupyter lab
```

Empfohlener Einstieg:

- `Abgabe/Notebooks/lab1.ipynb` (Exploration)
- `Abgabe/Notebooks/lab2.ipynb` (Preprocessing)
- Danach der Reihe nach `lab3.ipynb` … `lab10_ethics.ipynb`

## Daten & Artefakte

- Vorverarbeitete Splits liegen in `Abgabe/Data/` (z. B. `tweets_preprocessed_train.parquet`).
- Visualisierungen/Exports (z. B. pyLDAvis HTMLs, JSON-Rankings, LR‑Finder Plots) liegen ebenfalls in `Abgabe/Data/`.
- Modellartefakte (falls vorhanden) liegen unter `Abgabe/Notebooks/tiny_gpt2_tweets_ft/`.


## Lizenz

Dieses Projekt ist Teil einer universitären Lehrveranstaltung und nicht öffentlich lizenziert.
Verwendung ausschließlich zu Lernzwecken im Rahmen des Kurses **Grundlagen des NLP**.

## Kontakt / Zusammenarbeit

Für Fragen oder Beiträge: bitte über Merge Requests/Issues (je nach Hosting) oder direkt an das Team.