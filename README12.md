# Lab 12 – Statistiques avec NumPy

Ce dépôt contient mon travail pour le **Lab 12 : Statistiques** (cours MLIAEdu).

**Scénario :** jouer le rôle d'un analyste qui examine les notes de **quatre étudiants** ayant passé **trois épreuves**, en tirer des indicateurs clés, repérer les performances remarquables et préparer un rapport enrichi.

## Contenu

| Fichier | Description |
|---|---|
| `Lab12-Statistiques.py` | Script complet avec toutes les étapes du lab |
| `requirements.txt` | Dépendances Python |
| `README.md` | Ce fichier |

## Installation et exécution

```bash
git clone <URL-de-ton-depot>
cd lab12-numpy-statistiques
pip install -r requirements.txt
python Lab12-Statistiques.py
```

## Jeu de données

Chaque ligne = un étudiant, chaque colonne = une épreuve (E1, E2, E3).

| Étudiant | E1 | E2 | E3 |
|---|---|---|---|
| Alice | 14.5 | 16.0 | 13.0 |
| Bob | 11.0 | 10.5 | 12.5 |
| Chloé | 17.0 | 18.5 | 16.5 |
| David | 9.0 | 11.0 | 10.0 |

`notes.shape = (4, 3)`

## Étapes du lab

1. **Initialisation** : `import numpy as np`, création de `noms` et `notes`.
2. **Statistiques globales** : `np.mean`, `np.min`, `np.max`, `np.sum`, `np.std`.
3. **Statistiques par axe** :
   - `axis=0` : agrégation sur les lignes, un résultat **par épreuve** ;
   - `axis=1` : agrégation sur les colonnes, un résultat **par étudiant**.
4. **Identification de performances** : `np.argmax` (meilleur étudiant) et `np.argmin` (épreuve la plus difficile).
5. **Sélection conditionnelle** : masques booléens (moyenne ≥ 12, note ≥ 15 en E2).
6. **Enrichissement** : ajout d'une colonne avec `np.hstack`, d'une ligne avec `np.vstack`, et `reshape(-1, 1)` pour passer d'un vecteur `(4,)` à une colonne `(4, 1)`.
7. **Synthèse / rapport** : affichage formaté du `tableau_final`.

## Résultats obtenus

| Indicateur | Valeur |
|---|---|
| Moyenne générale | 13.29 |
| Minimum / Maximum global | 9.0 / 18.5 |
| Somme globale | 159.5 |
| Écart-type global | 3.00 |
| Moyennes par épreuve (E1, E2, E3) | 12.88, 14.00, 13.00 |
| Meilleur étudiant | Chloé (17.33) |
| Épreuve la plus difficile | E1 (moyenne 12.88) |
| Étudiants avec moyenne ≥ 12 | Alice, Chloé |
| Étudiants avec ≥ 15 en E2 | Alice, Chloé |

Tableau final (5 lignes × 4 colonnes, dernière ligne = moyennes globales) :

```
Alice               : 14.50 | 16.00 | 13.00 | 14.50
Bob                 : 11.00 | 10.50 | 12.50 | 11.33
Chloé               : 17.00 | 18.50 | 16.50 | 17.33
David               :  9.00 | 11.00 | 10.00 | 10.00
Moyennes globales   : 12.88 | 14.00 | 13.00 | 13.29
```

## À retenir

- `axis=0` donne un résultat par colonne ; `axis=1` donne un résultat par ligne.
- `np.argmax` / `np.argmin` renvoient un **indice**, qu'on utilise ensuite pour retrouver le nom.
- Les masques booléens permettent de filtrer des lignes selon un critère métier.
- `np.hstack` ajoute des colonnes, `np.vstack` ajoute des lignes (les shapes doivent être compatibles, d'où le `reshape(-1, 1)`).

## Compétences acquises

- Construire un dataset 2D dans NumPy et en extraire des statistiques globales et par axe.
- Identifier les top performers et les épreuves critiques.
- Filtrer conditionnellement les lignes selon des critères métiers.
- Enrichir un tableau en ajoutant des colonnes/lignes dérivées (`np.hstack`, `np.vstack`).

## Auteur

Étudiante en Licence 2 Informatique.
