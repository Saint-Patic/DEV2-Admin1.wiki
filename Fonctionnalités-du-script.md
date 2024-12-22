# Fonctionnalités du Programme de Gestion d'Inventaire
Ce programme de gestion d'inventaire centralise les données provenant de plusieurs fichiers CSV, permet de les rechercher, de les visualiser et de générer des rapports. Il est conçu pour répondre à des objectifs SMART afin d'assurer une manipulation efficace des données.

## 1. Consolidation des fichiers CSV
Le programme combine plusieurs fichiers CSV contenant des données d’inventaire en une seule base. Les fichiers doivent respecter un format compatible avec des colonnes comme Product, Category, Quantity, et UnitPrice. Cette fonctionnalité permet de consolider jusqu’à 100 fichiers en un seul traitement rapide. Les données sont immédiatement visibles après la consolidation et sauvegardées automatiquement dans un fichier nommé consolidated_database.csv.

## 2. Recherche dans la base consolidée
La recherche avancée permet de filtrer les données par des critères spécifiques tels que la catégorie, le produit ou d’autres colonnes. Que ce soit pour des valeurs textuelles ou numériques (Quantity, UnitPrice), la recherche retourne un tableau de résultats ou un message d’avertissement si aucun résultat n’est trouvé. Elle fonctionne même avec des valeurs manquantes ou des types de données mixtes.

## 3. Génération de rapports récapitulatifs
Le programme génère un rapport synthétisant les données d’inventaire, incluant des totaux par catégorie et par produit. Ces rapports sont automatiquement sauvegardés dans un fichier CSV ou affichés directement dans la console avec un tableau formaté. Ils permettent une analyse rapide des stocks et des valeurs financières.

## 4. Mode interactif (ligne de commande)
Un mode interactif guide l’utilisateur à travers les fonctionnalités principales via un menu clair et structuré. Les utilisateurs peuvent naviguer facilement entre les options sans avoir à connaître les arguments de commande. Le menu propose des options pour consolider des fichiers, afficher les données, effectuer une recherche ou générer un rapport. Les messages d’erreur sont clairs et les validations des entrées utilisateurs évitent les erreurs.

## 5. Sauvegarde et chargement automatiques
Le programme sauvegarde automatiquement la base consolidée lors de la fermeture et la charge au démarrage suivant. Cela permet de reprendre facilement une session sans perdre les données. Si aucun fichier sauvegardé n’est trouvé, le programme crée une nouvelle base vide. La charge d’une base consolidée se fait en moins de 2 secondes.

### Exemple d'utilisation
Supposons que l'utilisateur souhaite consolider deux fichiers CSV contenant l’inventaire des départements Outils et Jardinage. Il effectue ensuite une recherche sur les produits de la catégorie Outils pour vérifier les stocks disponibles et génère un rapport récapitulatif pour analyser la valeur totale des produits en stock. Le résultat est une consolidation réussie, des résultats de recherche immédiats et un rapport enregistré dans inventory_report.csv.

### Lien vers la vidéo youtube et le code

https://youtu.be/0KBYGeT7X-o

https://github.com/Saint-Patic/DEV2-Admin1/tree/main/Script