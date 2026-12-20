# Représentation des femmes au cinéma

**Équipe :** Christelle Samira TANOH · Statistiques exploratoires · Décembre 2026

**Jeu de données :** Films et test de Bechdel ([fiche](catalogue/bechdel/FICHE.md))

## Question

Ce projet vise à étudier la représentation des femmes au cinéma à travers le test de Bechdel et son association avec la performance économique des films.

Nous cherchons à déterminer si les recettes mondiales diffèrent selon la réussite au test de Bechdel, s'il existe une corrélation entre le budget de production et les recettes mondiales, et comment le taux de réussite au test a évolué au fil des décennies.

## Jeu de données

Les données proviennent de FiveThirtyEight, à partir de BechdelTest.com et The-Numbers.com sous la licence CC BY 4.0.

Chaque ligne représente un film. Après la préparation des données, nous avons conservé 1 794 films sortis entre 1970 et 2013, avec 8 variables initiales et une variable supplémentaire représentant la décennie de sortie.

## Reproduire l'analyse

```bash
git clone https://github.com/tanohchristelle222-oss/stats-exploratoires-tanoh.git
cd stats-exploratoires-tanoh
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Réussite au test de Bechdel et recettes mondiales :** les films réussissant le test génèrent en moyenne 55,17 millions de dollars de moins que ceux qui ne le réussissent pas. Cette différence est statistiquement significative (test de Welch, p = 0,00003132). Toutefois, le budget pourrait expliquer une partie de cet écart.

2. **Budget et recettes mondiales :** une corrélation positive est observée entre le budget de production et les recettes mondiales, avec un coefficient de Pearson de 0,594 et un coefficient de Spearman de 0,699.

3. **Évolution du taux de réussite :** la proportion de films réussissant le test passe de 25,93 % dans les années 1970 à 44,98 % sur la période 2010-2013, soit une augmentation de 19,05%.

![Réussite au test de Bechdel selon la décennie](figures/reussite_bechdel_decennie.png)

*Lecture de la figure : le taux de réussite au test de Bechdel augmente globalement au fil des décennies, malgré une légère diminution sur la dernière période.

## Limites

- L'échantillon provient d'une plateforme collaborative et n'est pas nécessairement représentatif de l'ensemble des films.
- Les associations statistiques observées ne permettent pas d'établir des relations de causalité.
- Certaines variables susceptibles d'influencer les recettes mondiales sont absentes, notamment le genre du film, les dépenses publicitaires et la popularité des acteurs.
- Les données s'arrêtent en 2013 et ne permettent donc pas de décrire la situation actuelle du cinéma.

## Répartition du travail

Ce projet a été réalisé individuellement par moi, Christelle Samira TANOH. J'ai préparé les données, les analyses descriptives, les croisements de variables, les tests statistiques, les visualisations, la rédaction des conclusions et du README.

## Usage de l'IA

ChatGPT a été utilisé comme outil d'accompagnement tout au long du projet, notamment pour :

- Comprendre les notions et méthodes statistiques.
- Structurer les différentes étapes de l'analyse.
- Aider au niveau du code Python.
- Aider à l'interpretation de certains tests statistiques


## Sources

- **Données :** FiveThirtyEight. *The Dollar-And-Cents Case Against Hollywood's Exclusion of Women*, données `bechdel/movies.csv`. https://github.com/fivethirtyeight/data. Licence CC BY 4.0.
- **Assistant IA :** [ChatGPT](https://chatgpt.com/), utilisé pour l'accompagnement méthodologique, le code Python et l'interprétation de certains tests statistiques