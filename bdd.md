# Création de la base de données
La décision d'utiliser MySQL comme base de données pour ce projet s'appuie sur plusieurs considérations. Tout d'abord, MySQL est l'une des bases de données relationnelles les plus largement utilisées et éprouvées dans l'industrie, offrant une fiabilité et une stabilité éprouvées. De plus, MySQL est open source, ce qui signifie qu'il est libre d'utilisation et offre une grande communauté de soutien et une abondance de ressources disponibles en ligne.

En outre, MySQL est reconnu pour ses performances élevées, sa capacité à gérer de grandes quantités de données et sa compatibilité avec de nombreux systèmes d'exploitation et langages de programmation. En choisissant MySQL, nous avons donc opté pour une solution robuste, largement adoptée et bien soutenue, offrant une base solide pour le stockage et la gestion des données de notre application.

Dans cette section, nous détaillerons la structure de la base de données utilisée par votre API. Cela inclura la création des différentes tables, leurs relations, ainsi que les types de données utilisés. Nous pourrons également discuter des choix de conception et des bonnes pratiques en matière de modélisation de données.

# Diagramme
## Diagramme entité relation

```mermaid
classDiagram
    class Utilisateurs {
        id_utilisateur
        prenom
        nom
        pseudo
        email
        mot_de_passe
        is_admin
        register_date
    }
    
    class Articles {
        id_article
        nom
        photo
        description
        prix
        quantite
        categorie_id
    }
    
    class Categories {
        id_categorie
        nom
    }
    
    class Commandes {
        id_commande
        id_utilisateur
        date
        total
    }
    
    class DetailsCommandes {
        id
        id_commande
        id_article
        quantite
    }
    
    class Panier {
        id_panier
        id_utilisateur
        date
    }
    
    class PanierProduits {
        id
        id_panier
        id_article
    }
    
    Utilisateurs -- Commandes : a passé
    Utilisateurs -- Panier
    Articles -- Categories : appartient à
    Articles -- DetailsCommandes : inclus dans
    Commandes -- DetailsCommandes : contient
    Panier -- PanierProduits : contient
    Articles -- PanierProduits : ajouté dans
```
# Code source
### Table Articles
```sql
-- Structure de la table `articles` -- 
DROP TABLE IF EXISTS `articles`; 
CREATE TABLE IF NOT EXISTS `articles` ( 
	`id_article` varchar(40) NOT NULL, 
	`nom` varchar(191) NOT NULL, 
	`photo` varchar(191) SET DEFAULT 'images\\no-image.png', 
	`description` text NOT NULL, 
	`prix` float(10,2) NOT NULL, 
	`quantite` int NOT NULL, 
	`categorie_id` varchar(40) NOT NULL, 
	PRIMARY KEY (`id_article`), 
	UNIQUE KEY `nom` (`nom`), 
	KEY `categorie_id` (`categorie_id`) 
);
```
-   Cette table stocke les informations sur les articles disponibles dans l'application.
-   Chaque article a un identifiant unique `id_article`.
-   Les articles sont associés à une catégorie via la colonne `categorie_id`, qui est une clé étrangère faisant référence à la table `categories`.
---
### Table Categories
```sql
-- Structure de la table `categories` -- 
DROP TABLE IF EXISTS `categories`; 
CREATE TABLE IF NOT EXISTS `categories` ( 
	`id_categorie` varchar(40) NOT NULL, 
	`nom` varchar(255) NOT NULL, 
	PRIMARY KEY (`id_categorie`) 
);
```
-   Cette table stocke les différentes catégories d'articles.
-   Chaque catégorie a un identifiant unique `id_categorie`.
-   La table `articles` utilise la colonne `categorie_id` pour faire référence aux catégories.
---
### Table Commandes
```sql
-- Structure de la table `commandes` -- 
DROP TABLE IF EXISTS `commandes`; 
CREATE TABLE IF NOT EXISTS `commandes` ( 
	`id_commande` int NOT NULL AUTO_INCREMENT,
	`id_utilisateur` int NOT NULL, 
	`date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP, 
	`total` decimal(10,2) NOT NULL, 
	PRIMARY KEY (`id_commande`), 
	KEY `id_utilisateur` (`id_utilisateur`)
);
```
-   Cette table stocke les informations sur les commandes passées par les utilisateurs.
-   Chaque commande a un identifiant unique `id_commande`.
-   Les commandes sont associées à un utilisateur via la colonne `id_utilisateur`, qui est une clé étrangère faisant référence à la table `utilisateurs`.
---
### Table Detail_Commandes
```sql
-- Structure de la table `details_commandes` -- 
DROP TABLE IF EXISTS `details_commandes`; 
CREATE TABLE IF NOT EXISTS `details_commandes` ( 
	`id` varchar(40) NOT NULL, 
	`id_commande` int NOT NULL, 
	`id_article` int NOT NULL, 
	`quantite` int NOT NULL, 
	PRIMARY KEY (`id`), 
	KEY `id_article` (`id_article`) 
);
```
-   Cette table stocke les détails de chaque article inclus dans une commande.
-   Chaque détail de commande a un identifiant unique `id`.
-   Les détails de commande sont associés à une commande via la colonne `id_commande`, qui est une clé étrangère faisant référence à la table `commandes`.
-   Chaque détail de commande est également associé à un article via la colonne `id_article`, qui est une clé étrangère faisant référence à la table `articles`.
---
### Table Panier
```sql
-- Structure de la table `panier` -- 
DROP TABLE IF EXISTS `panier`; 
CREATE TABLE IF NOT EXISTS `panier` ( 
	`id_panier` varchar(40) NOT NULL, 
	`id_utilisateur` varchar(40) NOT NULL, 
	`date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP, 
	PRIMARY KEY (`id_panier`), 
	KEY `id_utilisateur` (`id_utilisateur`) 
);
```
-   Cette table stocke les informations sur le panier de chaque utilisateur.
-   Chaque panier a un identifiant unique `id_panier`.
-   Les paniers sont associés à un utilisateur via la colonne `id_utilisateur`, qui est une clé étrangère faisant référence à la table `utilisateurs`.
---
### Table Panier_Produits
```sql
-- Structure de la table `panier_produits` -- 
DROP TABLE IF EXISTS `panier_produits`; 
CREATE TABLE IF NOT EXISTS `panier_produits` ( 
	`id` varchar(40) NOT NULL, 
	`id_panier` varchar(40) NOT NULL, 
	`id_article` varchar(40) NOT NULL, 
	PRIMARY KEY (`id`), KEY `id_article` (`id_article`), 
	KEY `id_panier` (`id_panier`) 
);
```
-   Cette table stocke les détails des produits ajoutés dans le panier de chaque utilisateur.
-   Chaque détail de produit dans le panier a un identifiant unique `id`.
-   Les détails de produit dans le panier sont associés à un panier via la colonne `id_panier`, qui est une clé étrangère faisant référence à la table `panier`.
-   Chaque détail de produit dans le panier est également associé à un article via la colonne `id_article`, qui est une clé étrangère faisant référence à la table `articles`.
---
### Table Utilisateurs
```sql
-- Structure de la table `utilisateurs` -- 
DROP TABLE IF EXISTS `utilisateurs`; 
CREATE TABLE IF NOT EXISTS `utilisateurs` ( 
	`id_utilisateur` varchar(40) NOT NULL, 
	`prenom` varchar(191) NOT NULL, 
	`nom` varchar(255) NOT NULL, 
	`pseudo` varchar(191) NOT NULL, 
	`email` varchar(191) NOT NULL, 
	`mot_de_passe` varchar(191) NOT NULL, 
	`is_admin` tinyint(1) NOT NULL, 
	`register_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP, 
	PRIMARY KEY (`id_utilisateur`), 
	UNIQUE KEY `email` (`email`), 
	UNIQUE KEY `pseudo` (`pseudo`) 
);
```
-   Cette table stocke les informations sur les utilisateurs de l'application.
-   Chaque utilisateur a un identifiant unique `id_utilisateur`.
-   Les utilisateurs peuvent passer des commandes et avoir un panier associé.