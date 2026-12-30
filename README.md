# Analyse d'une série de notes avec AlgoBox

Projet réalisé dans le cadre du TP « Utiliser GitHub pour gérer et suivre un projet informatique » (Culture Numérique 3, EPF Montpellier, 2A).

## Contexte

Le TP demande de choisir un projet et de suivre son développement avec Git et GitHub. Le projet choisi est un algorithme AlgoBox qui analyse une série de notes sur 20.

## Objectifs

- Écrire un algorithme simple et le faire évoluer par petites étapes.
- Enregistrer chaque étape dans un commit clair.
- Obtenir une version finale testée et documentée.

## Fonctionnalités réalisées

1. Saisie du nombre de notes, puis des notes, et calcul de la moyenne.
2. Recherche de la note minimale et de la note maximale.
3. Contrôle de la saisie : nombre de notes entier et supérieur ou égal à 1, notes comprises entre 0 et 20.
4. Tri des notes par ordre croissant (tri à bulles) et calcul de la médiane.
5. Calcul de l'écart type et du taux de réussite (notes supérieures ou égales à 10).

## Technologies utilisées

- AlgoBox 1.1.1 pour l'algorithme
- Git et GitHub pour le suivi de versions
- Markdown pour la documentation

## Organisation du dépôt

```
README.md                  présentation du projet
src/analyse_notes.algo     algorithme AlgoBox
tests/jeux_de_tests.md     tests et résultats obtenus
```

## Ouvrir et exécuter

1. Installer AlgoBox : https://www.xm1math.net/algobox/
2. Télécharger `src/analyse_notes.algo`.
3. Ouvrir le fichier dans AlgoBox avec **Ouvrir**. La fenêtre n'affiche par défaut que les fichiers `.alg` : si le fichier n'apparaît pas, taper son nom complet, ou le renommer en `analyse_notes.alg`.
4. Cliquer sur **Tester**, puis sur **Lancer Algorithme**.
5. Entrer le nombre de notes, puis chaque note. Le séparateur décimal est le point (`12.5`).

## Exemple

Avec 5 notes (12, 8, 15, 10, 17) :

```
Notes triees : 8  10  12  15  17
Moyenne : 12.4
Note minimale : 8
Note maximale : 17
Mediane : 12
Ecart type : 3.2619013
Taux de reussite en % : 80
```

## Auteur

Maxime Betant
