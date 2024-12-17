# Cahier des charges : Système de gestion d'inventaire en ligne de commande

## 1. **Introduction**
### 1.1 Contexte
Le système de gestion d'inventaire est destiné à fournir un outil simple et efficace pour consolider, rechercher et analyser des données d'inventaire issues de plusieurs fichiers CSV. L'application fonctionnera en ligne de commande et offrira des fonctionnalités clés comme l'importation, la recherche et la génération de rapports.

### 1.2 Objectifs
- Faciliter la gestion d'inventaire pour des utilisateurs non techniques.
- Proposer une solution portable et compatible avec différents systèmes d'exploitation (Windows, macOS, Linux).
- Garantir la persistance des données consolidées.
- Permettre l'analyse des données par catégorie et quantité.

## 2. **Description fonctionnelle**
### 2.1 Fonctionnalités principales
1. **Importation de fichiers CSV**
   - Consolider plusieurs fichiers CSV dans une base de données commune.
   - Identifier et rapporter les erreurs lors du chargement.

2. **Recherche dans l’inventaire**
   - Rechercher des éléments selon un critère spécifique (par exemple : Catégorie, Produit).
   - Afficher les résultats directement dans la console.

3. **Affichage des données consolidées**
   - Afficher toutes les données consolidées disponibles.
   - Signaler si la base est vide.

4. **Génération de rapports**
   - Produire un fichier CSV récapitulatif avec des statistiques par catégorie (quantité totale, valeur totale).
   - Sauvegarder le rapport dans un fichier spécifié par l’utilisateur.

5. **Persistance des données**
   - Sauvegarder automatiquement les données consolidées dans un fichier à chaque modification.
   - Charger la base consolidée à chaque démarrage.

### 2.2 Commandes disponibles
- **`import [fichiers]`** : Importer et consolider des fichiers CSV.
- **`search [critère] [valeur]`** : Rechercher des produits dans l’inventaire.
- **`report [chemin de sortie]`** : Générer un rapport récapitulatif.
- **`show`** : Afficher les données consolidées.

### 2.3 Messages d’erreur
- « Critère non valide » si un critère de recherche ne correspond pas aux colonnes disponibles.
- « Base consolidée vide » si aucune donnée n’est présente lors de l’affichage ou de la génération de rapports.
- Erreurs claires en cas de fichier CSV manquant ou mal formé.

## 3. **Description technique**
### 3.1 Technologies utilisées
- **Langage** : Python 3.10+
- **Bibliothèques** :
  - `argparse` : Gérer les arguments en ligne de commande.
  - `pandas` : Manipulation et analyse des données CSV.
  - `pathlib` : Gestion des chemins de fichiers.

### 3.2 Structure du projet
- **`script.py`** : Fichier principal contenant le code exécutable.
- **Fichiers CSV** : Fichiers d’entrée et fichier consolidé (`consolidated_database.csv`).

### 3.3 Algorithme général
1. Charger la base consolidée existante (étape initiale).
2. Lire et interpréter la commande utilisateur.
3. Exécuter la fonctionnalité demandée.
4. Sauvegarder les données modifiées si nécessaire.

## 4. **Contraintes**
### 4.1 Techniques
- Compatibilité avec les systèmes d’exploitation courants.
- Gestion d’erreurs pour garantir la stabilité de l’application.

### 4.2 Utilisateur
- Connaissances minimales en ligne de commande.
- Organisation des fichiers CSV en un emplacement accessible.

## 5. **Livrables**
1. Script Python fonctionnel : `script.py`.
2. Exemple de fichier CSV : `sample_inventory.csv`.
3. Documentation utilisateur expliquant les commandes et le fonctionnement.

## 6. **Tests**
### 6.1 Cas de test
- Importation de fichiers valides/invalides.
- Recherche avec critères valides/invalides.
- Affichage d’une base vide/non vide.
- Génération de rapport avec données correctes.

### 6.2 Critères de validation
- Toutes les fonctionnalités opèrent sans erreurs inattendues.
- Messages d’erreur clairs pour l’utilisateur.
- Persistance des données entre les exécutions du script.

## 7. **Planning**
- **Jour 1-2** : Élaboration de l’algorithme et structure du projet.
- **Jour 3-4** : Développement des fonctionnalités principales.
- **Jour 5** : Tests et validation.
- **Jour 6** : Documentation et livraison.

Problème pendant:
* redéfinition de variable