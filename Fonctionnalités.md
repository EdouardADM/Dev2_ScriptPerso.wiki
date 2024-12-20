# Fonctionnalités SMART:

## 1. Consolider plusieurs fichiers CSV en une base unique

**Résumé** : Permet de fusionner plusieurs fichiers CSV (qu'on a choisi) contenant des données d'inventaire en une base consolidée.

**Explication** : Les fichiers CSV fournis sont chargés, leurs données sont vérifiées, et ils sont fusionnés en un seul tableau pour permettre une analyse unifiée.

* Spécifique : Fusionner plusieurs fichiers CSV contenant des données d'inventaire dans une base de données consolidée.
* Mesurable : Tous les fichiers fournis par l'utilisateur sont chargés et validés avant la fusion.
* Atteignable : Implémenté via la méthode load_csv_files de la classe InventoryManager.
* Pertinent : Répond à la demande de centralisation des données d'inventaire.
* Temporellement défini : L'opération de consolidation est réalisée instantanément lors de l'exécution du programme.

## 2. Rechercher des informations rapidement:

### Recherche par nom de produit

**Résumé** : Trouver un produit à partir de son nom exact ou partiel.

**Explication** : Le programme cherche le nom du produit dans la colonne correspondante des fichiers CSV consolidés et retourne les lignes correspondantes.

* Spécifique : Permet de trouver un ou plusieurs produits par leur nom exact ou partiel.
* Mesurable : Affiche les résultats correspondant au critère de recherche.
* Atteignable : Implémenté via la méthode search_by_name.
* Pertinent : Accélère la localisation d'un produit spécifique.
* Temporellement défini : Recherche effectuée immédiatement après la saisie du critère.

### Recherche par catégorie:

**Résumé** : Identifier les produits appartenant à une catégorie donnée.

**Explication** : On filtre la colonne des catégories dans la base consolidée pour afficher uniquement les produits correspondant à la catégorie recherchée.

* Spécifique : Permet de rechercher des produits en fonction de leur catégorie.
* Mesurable : Affiche les produits correspondant à la catégorie spécifiée.
* Atteignable : Implémenté via la méthode search_by_category.
* Pertinent : Pratique pour regrouper les produits similaires.
* Temporellement défini : Recherche effectuée instantanément.

### Recherche par plage de prix

**Résumé** : Rechercher les produits dont les prix se situent dans une plage spécifique.

**Explication** : Le programme sélectionne les produits ayant un prix compris entre les valeurs minimale et maximale spécifiées par l'utilisateur.

* Spécifique : Recherche les produits dont les prix se situent dans une plage donnée.
* Mesurable : Renvoie un tableau des résultats dans les limites de prix spécifiées.
* Atteignable : Réalisé grâce à la méthode search_by_price_range.
* Pertinent : Facilite l'analyse et la comparaison de produits selon leur coût.
* Temporellement défini : Recherche immédiate après la saisie des critères.

## 3. Afficher les données consolidées

**Résumé** : Afficher toutes les données d'inventaire dans un tableau clair.

**Explication** : Toutes les données des fichiers CSV consolidés sont affichées sous forme de tableau pour permettre une vue d'ensemble des stocks.

* Spécifique : Afficher toutes les données d'inventaire dans un tableau clair et organisé.
* Mesurable : Affiche l'ensemble des produits chargés dans le programme.
* Atteignable : Accessible via une option dédiée dans le menu principal.
* Pertinent : Vérification rapide des données consolidées.
* Temporellement défini : Affichage immédiat lorsque l'utilisateur le demande.

## 4. Générer un rapport récapitulatif exportable

**Résumé** : Générer un fichier CSV contenant un récapitulatif des stocks avec statistiques globales et par catégorie.

**Explication** : Le programme calcule le total des produits, des quantités et des valeurs pour l’ensemble des stocks. Il génère un fichier CSV exportable avec ces données et des statistiques regroupées par catégorie.

* Spécifique : Génère un rapport récapitulatif en fichier CSV contenant :
Le nombre total de produits.
La quantité totale en stock.
La valeur totale des stocks.
Les statistiques par catégorie.
* Mesurable : Le fichier de sortie inclut toutes les données consolidées et calculées.
* Atteignable : Réalisé grâce à la méthode generate_report.
* Pertinent : Permet une analyse détaillée et une exportation pour un suivi externe.
* Temporellement défini : Génération immédiate après la demande de l'utilisateur.

## 5. Gestion des erreurs utilisateur

**Résumé** : Générer un fichier CSV contenant un récapitulatif des stocks avec statistiques globales et par catégorie.

**Explication** : Le programme calcule le total des produits, des quantités et des valeurs pour l’ensemble des stocks. Il génère un fichier CSV exportable avec ces données et des statistiques regroupées par catégorie.

Spécifique : Gérer les erreurs courantes comme les fichiers manquants ou les données invalides.
Mesurable : Retourne un message clair et concis pour chaque erreur détectée.
Atteignable : Implémenté via des try/except et des raise dans le code.
Pertinent : Garantit la robustesse et l'utilisation intuitive du programme.
Temporellement défini : Erreurs signalées immédiatement après leur détection.