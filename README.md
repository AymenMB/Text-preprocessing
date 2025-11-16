# TP3 : Prétraitement de Texte & Expressions Régulières

## 📋 Description

Ce projet implémente une pipeline complète de prétraitement de texte en Python, couvrant la normalisation, la tokenisation, l'extraction de motifs et l'analyse de fréquences. Il a été développé dans le cadre d'un TP de Traitement Automatique du Langage Naturel (NLP).

## 🎯 Objectifs

- **Normalisation de texte** : minuscules, HTML, guillemets/tirets, accents, URLs, emails, téléphones, ponctuation, chiffres, espaces
- **Tokenisation** : avec regex et conservation des hashtags/mentions
- **Filtrage de stopwords** : français et anglais
- **Stemming/Lemmatisation** : utilisation de Snowball (NLTK) et spaCy
- **Extraction de motifs** : emails, URLs, dates, téléphones, hashtags, nombres, balises HTML
- **Analyse textuelle** : n-grammes et calcul de fréquences

## 📁 Structure du Projet

```
tp3/
├── tp3_pretraitement_texte.ipynb   # Notebook principal avec tous les exercices
└── README.md                        # Ce fichier
```

## 🚀 Fonctionnalités

### Exercice 1 : Fonctions de Normalisation

Le notebook implémente 8 fonctions de normalisation :

1. **`to_lower()`** - Convertit le texte en minuscules
2. **`remove_html()`** - Supprime les balises HTML et décode les entités (&amp; → &)
3. **`normalize_quotes_dashes()`** - Normalise les apostrophes, guillemets et tirets Unicode
4. **`strip_accents()`** - Supprime les accents et diacritiques (é → e, à → a)
5. **`remove_urls()`** - Supprime les URLs (http://, https://, www.)
6. **`remove_emails()`** - Supprime les adresses email
7. **`remove_phones()`** - Supprime les numéros de téléphone (formats variés)
8. **`remove_punctuation_keep_hashtag_mention()`** - Supprime la ponctuation en conservant # et @
9. **`remove_digits()`** - Supprime les chiffres avec option de conservation des ordinaux (1er, 2e, 3e)
10. **`remove_extra_spaces()`** - Normalise les espaces multiples et tabs

### Exercice 2 : Pipeline `clean_text()`

Une fonction pipeline qui enchaîne toutes les étapes de normalisation dans un ordre optimisé :

```python
def clean_text(text: str, keep_ordinal: bool = True) -> str:
    # 1. HTML → 2. Normalisation → 3. Minuscules → 4. Accents
    # 5. URLs/Emails/Téléphones → 6. Chiffres → 7. Ponctuation → 8. Espaces
```

**Justification de l'ordre** :
- HTML d'abord pour éviter les interférences avec autres traitements
- Normalisation des caractères spéciaux avant conversion en minuscules
- Extraction des données structurées (URLs, emails) avant nettoyage
- Ponctuation et espaces en dernier pour finaliser

### Exercice 3 : Tokenisation & Stopwords

- **`regex_tokenize()`** : Tokenisation avec regex qui conserve les #hashtags et @mentions
- **`remove_stopwords()`** : Filtrage avec liste combinée français + anglais (50+ mots)
- Comparaison avec NLTK (optionnelle si la librairie est disponible)

### Exercice 4 : Stemming/Lemmatisation

- Application de **Snowball Stemmer** (français) via NLTK
- Comparaison avec **spaCy** pour la lemmatisation
- Tests sur échantillon de mots (entrainer → entrain, utilisateurs → utilisateur)

### Exercice 5 : Extraction par Expressions Régulières

7 fonctions d'extraction de motifs depuis le corpus brut :

1. **`extract_emails()`** - Emails (format standard)
2. **`extract_urls()`** - URLs (http, https, www)
3. **`extract_dates()`** - Dates multiples formats (DD/MM/YYYY, YYYY-MM-DD, D Mon. YYYY)
4. **`extract_phones()`** - Téléphones (formats tunisiens : +216, (00216), XX-XXX-XXX)
5. **`extract_hashtags_mentions()`** - Hashtags (#) et mentions (@)
6. **`extract_numbers()`** - Nombres avec gestion des décimales et milliers
7. **`extract_html_tags()`** - Balises HTML

### Exercice 6 : Tests Unitaires

8 tests avec assertions pour valider :
- Suppression correcte des emails
- Suppression des accents
- Conservation des hashtags/mentions
- Suppression du HTML et décodage d'entités
- Suppression des URLs
- Extraction correcte des emails et URLs
- Option `keep_ordinal` pour les nombres

### Bonus : N-grammes et Features

- Génération de **bigrammes** et **trigrammes**
- Calcul des **fréquences de tokens**
- Statistiques : tokens uniques, longueur moyenne, n-grammes les plus fréquents

## 📊 Corpus de Test

Le notebook utilise un mini-corpus multilingue (FR/EN/AR) contenant :
- Emails et URLs variés
- Dates dans plusieurs formats
- Numéros de téléphone tunisiens
- Hashtags et mentions sociales
- Prix et nombres avec séparateurs
- Texte avec accents et diacritiques
- Emojis et symboles Unicode
- HTML brut avec entités
- Texte bruité (espaces multiples, tabs)

## 🛠️ Technologies Utilisées

- **Python 3.x**
- **Modules standards** : `re`, `unicodedata`, `html`, `collections`
- **Optionnel** : `nltk` (Snowball Stemmer, tokenization), `spacy` (lemmatisation)

## 📦 Installation

### Dépendances minimales (facultatives)

```bash
# Pour le stemming et tokenisation avancée
pip install nltk

# Pour la lemmatisation
pip install spacy
python -m spacy download fr_core_news_sm
```

**Note** : Le notebook fonctionne avec les modules standards Python uniquement. NLTK et spaCy sont optionnels.

## 🎓 Utilisation

1. Ouvrir le notebook `tp3_pretraitement_texte.ipynb` dans Jupyter ou VS Code
2. Exécuter les cellules séquentiellement
3. Observer les résultats de chaque étape de prétraitement

### Exemple d'utilisation

```python
# Charger le corpus
corpus_raw = """..."""

# Nettoyer le texte
cleaned = clean_text(corpus_raw)

# Tokeniser
tokens = regex_tokenize(cleaned)

# Filtrer les stopwords
filtered = remove_stopwords(tokens)

# Extraire des motifs
emails = extract_emails(corpus_raw)
urls = extract_urls(corpus_raw)
```

## ✅ Résultats

Le notebook démontre :
- **Réduction de ~40-50%** du nombre de tokens après filtrage des stopwords
- **Extraction précise** de tous les motifs du corpus (emails, URLs, dates, téléphones)
- **Pipeline robuste** gérant les cas edge (HTML, Unicode, formats variés)
- **Tests unitaires** validant le comportement attendu

## 📝 Livrables

- ✅ Notebook Python complet avec fonctions et tests
- ✅ Corpus de test intégré
- ✅ Documentation et commentaires détaillés
- ✅ Tests unitaires avec assertions
- ✅ Exemples d'extraction et statistiques

## 🔍 Points Clés

1. **Ordre de la pipeline** : Chaque étape est justifiée pour éviter les interférences
2. **Conservation des hashtags/mentions** : Important pour l'analyse des réseaux sociaux
3. **Gestion multilingue** : Fonctionne avec FR, EN et accents variés
4. **Patterns regex robustes** : Adaptés aux formats locaux (dates, téléphones tunisiens)
5. **Tests exhaustifs** : 8 assertions couvrant les cas critiques

## 📚 Sources & Références

- Documentation Python `re` (expressions régulières)
- Module `unicodedata` pour la normalisation Unicode
- Module `html` pour le décodage des entités HTML
- Patterns regex adaptés de Stack Overflow et documentation officielle

## 👨‍💻 Auteur

Développé dans le cadre du cours de NLP - ISIMM

## 📄 Licence

Ce projet est à usage éducatif.

---

**Note** : Ce notebook est conçu pour être pédagogique et démontre les concepts fondamentaux du prétraitement de texte en NLP. Il peut être étendu avec des techniques plus avancées (word embeddings, transformers, etc.).