# NLP : extraction, exploration et vectorisation de données textuelles (data.gov.ma)

Travail réalisé par :BOUHOUCH khalid             || Encadrer Par :MOHAMED BENADDY

Ce projet applique les chapitres 1 à 3 du livre *Natural Language Processing Recipes* (A. Kulkarni & A. Shivananda)
sur des données du portail Open Data du Maroc : [data.gov.ma](https://data.gov.ma/).

## Contenu

| Notebook | Contenu |
|---|---|
| `Tuto_1_Data_extraction.ipynb` | Extraction de texte : API CKAN, PDF, Word, JSON, HTML, expressions régulières, chaînes, web scraping |
| `Tuto_2_Data_exploring.ipynb` | Prétraitement : minuscules, ponctuation, mots vides, standardisation, tokenisation, stemming, lemmatisation, analyse exploratoire, pipeline |
| `Tuto_3_Converting_Features.ipynb` | Vectorisation : One Hot, Count Vectorizer, N-grams, co-occurrence, Hashing, TF-IDF, Word2Vec, fastText |

## Données

- Catalogue des 760 jeux de données récupéré via l'API CKAN (`https://data.gov.ma/data/api/3/action/`) : titres et descriptions = corpus de texte.
- PDF : rapport annuel du secteur de la prévoyance sociale (ACAPS).
- Word : guide des musées du Maroc (Fondation Nationale des Musées).
- Les fichiers produits sont dans le dossier `data/`.

## Adaptations par rapport au livre

- API Twitter remplacée par l'API de data.gov.ma (gratuite, sans clé).
- Textes en français : mots vides français (nltk), SnowballStemmer("french"), lemmatisation avec spaCy (`fr_core_news_sm`).
- Correction orthographique (TextBlob) montrée mais non appliquée : elle ne gère que l'anglais.
- gensim récent : `vector_size` au lieu de `size`.

## Installation et exécution

Python 3.12 (gensim n'est pas disponible pour Python 3.14+).

```
pip install -r requirements.txt
python -m spacy download fr_core_news_sm
jupyter notebook
```

Exécuter les notebooks dans l'ordre : Tuto 1 et Tuto 2 et Tuto 3.