# Création de l'API avec Node.js et Express
Le choix de Node.js et Express pour le développement de l'API a été motivé par plusieurs facteurs clés. Tout d'abord, Node.js est une plateforme basée sur JavaScript, ce qui offre une cohérence dans le langage de programmation utilisé à la fois pour le front-end et le back-end, simplifiant ainsi le développement et la maintenance du code. 

Node.js est connu pour sa rapidité et sa légèreté, ce qui en fait un choix idéal pour les applications nécessitant des performances élevées et une extensibilité. 

Express est un framework minimaliste et flexible pour Node.js, offrant une gestion simplifiée des routes, des requêtes et des réponses HTTP, ainsi que la possibilité d'intégrer facilement des middlewares pour ajouter des fonctionnalités supplémentaires. En combinant Node.js et Express, nous avons pu créer une API robuste, rapide et facile à développer, répondant efficacement aux besoins de notre application.

Cette partie explique en détail la mise en place de l'API avec Node.js et Express. Nous couvrirons l'utilisation des middlewares pour la gestion des requêtes HTTP, la création des controllers pour la logique métier, l'utilisation des modèles DAO pour interagir avec la base de données, et enfin la définition des routes pour exposer les fonctionnalités de l'API.

# Composition de l'API

## Server.js
Ce fichier sert de point d'entrée à l'API. Voici comment il est construit.

### 1. Importation des Modules
 ```js
 const express = require('express');
const cors = require('cors');
const path = require('path');
const app = express();
const PORT = 3000;
const cookieParser = require('cookie-parser');
```
-   `express`, `cors`, et `path` sont des modules Node.js utilisés pour créer et gérer le serveur.
-   `cookie-parser` est utilisé pour analyser les cookies de la requête.

### 2. Middleware pour les Fichiers Statiques
```js
app.use('/images', express.static(path.join(__dirname, 'images')));
```
Ce middleware permet de servir les fichiers statiques, tels que les images, à partir du répertoire `images`.

### 3. Configuration des Options CORS
```js
const whiteList = ['http://localhost:3000', 'http://localhost:5173'];
const corsOptions = {
   origin: function (origin, callback) {
      if (whiteList.indexOf(origin) !== -1 || !origin) {
         callback(null, true);
      } else {
         callback(new Error('Not allowed by CORS'));
      }
   },
   credentials: true,
   optionsSuccessStatus: 200,
};
app.use(cors(corsOptions));
```
-   Cette configuration spécifie les options CORS pour autoriser les requêtes provenant des origines spécifiées dans `whiteList`.
-   `credentials: true` permet l'envoi et la réception de cookies avec les requêtes.

### 4. Middleware pour l'Analyse du Corps de la Requête
```js
app.use(express.json());
```
Ce middleware permet à l'application d'analyser les données envoyées dans le corps des requêtes au format JSON.

### 5. Configuration des Routes
```js
const routesBoutique = require('./routes/boutiqueRoute');
const routesUsers = require('./routes/usersRoute');
const routesAdmin = require('./routes/adminRoute');
const routesPanier = require('./routes/panierRoute');
const routesTests = require('./routes/testsRoute');

app.use('/m2l/user', routesUsers);
app.use('/m2l/boutique', routesBoutique);
app.use('/m2l/admin', routesAdmin);
app.use('/m2l/panier', routesPanier);
app.use('/m2l/tests', routesTests);
```
Cette section configure les routes pour chaque partie de l'application, en utilisant les fichiers de routes correspondants.

### 6. Gestion des Erreurs
```js
app.use((req, res, next) => {
   res.status(400).json({ message: 'Bad request' });
});

app.use((req, res, next) => {
   res.status(401).json({ message: 'Unauthorized' });
});

app.use((req, res) => {
   res.status(404).json({ message: 'Page not found' });
});

app.use((err, req, res, next) => {
   console.error(err.stack);
   res.status(500).json({ message: 'Internal server error' });
});
```
-   Ces middlewares gèrent les erreurs HTTP. Ils renvoient un code d'état approprié et un message JSON en cas d'erreur.
-   Le premier middleware gère les erreurs 400 (mauvaise requête), le deuxième les erreurs 401 (non autorisé), le troisième les erreurs 404 (page non trouvée), et le dernier les erreurs 500 (erreur interne du serveur).

### 7. Démarrage du Serveur
```js
app.listen(PORT, () => {
   console.log(`Listen on port ${PORT}`);
});
```
Cette ligne lance le serveur Express sur le port spécifié (dans ce cas, le port 3000).

## Les Routes
Ce fichier, prix pour l'exemple, définit les routes pour la partie boutique de l'application. Voici son fonctionnement.

### 1. Importation des Modules et du Contrôleur
```js
const express = require('express');
const router = express.Router();
const boutiqueController = require('../controller/boutiqueController');
const cookieParser = require('cookie-parser');
```
Ce bloc importe les modules nécessaires, notamment `express` pour créer les routes, `boutiqueController` qui contient la logique métier associée à la boutique, et `cookie-parser` pour analyser les cookies.

### 2. Middleware pour les Cookies
```js
router.use(
   cookieParser(null, {
      sameSite: 'None',
      secure: true,
   })
);
```
Ce middleware utilise `cookie-parser` pour analyser les cookies de la requête. Il spécifie également des options pour la sécurité des cookies.

### 3. Routes pour les Catégories
```js
router.get('/categories', async (req, res) => {
   try {
      const { nom, id } = req.query;
      if (nom) {
         boutiqueController.getCategoryByName(req, res);
      } else if (id) {
        boutiqueController.getCategoryById(req, res);
      } else {
         boutiqueController.getAllCategories(req, res);
      }
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw error;
   }
});
```
Cette route gère les requêtes GET sur `/categories`. Elle vérifie les paramètres de requête pour déterminer quelle action effectuer.

-   Si `nom` est spécifié dans la requête, le contrôleur `getCategoryByName` est appelé pour récupérer une catégorie par son nom.
-   Si `id` est spécifié dans la requête, le contrôleur `getCategoryById` est appelé pour récupérer une catégorie par son ID.
-   Sinon, le contrôleur `getAllCategories` est appelé pour récupérer toutes les catégories.

### 4. Routes pour les Articles
```js
router.get('/articles', async (req, res) => {
   try {
      const { nom, id_categorie, id_article } = req.query;
      if (nom) {
         boutiqueController.getArticleByName(req, res);
      } else if (id_categorie) {
         boutiqueController.getArticlesByIdCategory(req, res);
      } else if (id_article) {
         boutiqueController.getArticleById(req, res);
      } else {
         boutiqueController.getAllArticles(req, res);
      }
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw error;
   } 
});
```
Cette route gère les requêtes GET sur `/articles`. Elle analyse les paramètres de requête pour déterminer quelle action effectuer.

-   Si `nom` est spécifié dans la requête, le contrôleur `getArticleByName` est appelé pour récupérer un article par son nom.
-   Si `id_categorie` est spécifié dans la requête, le contrôleur `getArticlesByIdCategory` est appelé pour récupérer tous les articles par l'ID de la catégorie.
-   Si `id_article` est spécifié dans la requête, le contrôleur `getArticleById` est appelé pour récupérer un article par son ID.
-   Sinon, le contrôleur `getAllArticles` est appelé pour récupérer tous les articles.

### 5. Exportation du Router
```js
module.exports = router;
```

Cette ligne exporte le router, permettant aux autres parties de l'application de l'utiliser pour gérer les requêtes associées à la boutique.

### 6. Résumé
En **résumé**, ce fichier définit les routes pour la partie boutique de l'application, en utilisant le contrôleur `boutiqueController` pour gérer la logique métier associée. Il utilise `cookie-parser` pour analyser les cookies et gérer les requêtes GET pour les catégories et les articles.

## Les Controllers
Le fichier `boutiqueController.js` pris pour l'exemple contient les différentes fonctions qui gèrent les requêtes liées à la boutique de l'application. Voici son fonctionnement.
Dans cette section, nous aborderons la création de votre application web avec React. Nous décrirons les fonctionnalités disponibles pour les utilisateurs et les administrateurs sur le site de l'association. Nous mettrons également en lumière les pratiques de codage utilisées, telles que la programmation orientée objet, l'utilisation des hooks, ainsi que d'autres bonnes pratiques de développement front-end.

### 1. `getAllCategories`
```js
/**
* ## Retourne la liste des categories
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de résponse.
* @return {Promise<void>} - Une promesse qui contient le résultat.
*/

exports.getAllCategories = async (req, res) => {
   let connexion;
   try {
      connexion = await  ConnexionDAO.connect();
      const categorieDAO = new  CategorieDAO();
      const result = await categorieDAO.find_all(connexion);
      console.log(result);
      res.status(200).json({
         success: true,		
         message:result[0].length > 1 ? 'Liste des categories':'Infos catégorie',
	 infos: result[0],
      });
      return;
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw  error;
   } finally {
      if (connexion) {
      ConnexionDAO.disconnect(connexion);		}
   }
};
```
Cette fonction récupère toutes les catégories disponibles dans la boutique.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Ensuite, elle utilise `CategorieDAO` pour récupérer toutes les catégories à partir de la connexion établie.
-   Une fois les catégories récupérées, elle renvoie une réponse JSON contenant la liste des catégories.

### 2. `getCategoryById`
```js
/**
* ## Retourne la catégorie en fonction de son identifiant
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de résponse.
* @return {Promise<void>} - Une promesse qui contient le résultat.
*/

exports.getCategoryById = async (req, res) => {
   let connexion;
   try {
      connexion = await ConnexionDAO.connect();
      const findById = {id_categorie: req.query.id};
      const categorieDAO = new CategorieDAO();
      const result = await categorieDAO.find(connexion, findById);
      if (result[0].length === 0) {
         res.status(404).json({
       	    success: false,
	    message: 'Categorie non trouvé',
	 });
         return;
      }
      res.status(200).json({
         success: true,
	 message: result[0].length > 1 ? 'Liste des categories':'Infos catégorie',
 	 infos: result[0],
      });
      return;
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw error;
   } finally {
      if (connexion) {
         ConnexionDAO.disconnect(connexion);
      }
   }
};
```
Cette fonction récupère une catégorie spécifique en fonction de son identifiant.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Elle utilise `CategorieDAO` pour trouver la catégorie en fonction de l'ID spécifié dans la requête.
-   Si la catégorie est trouvée, elle renvoie une réponse JSON avec les informations de la catégorie. Sinon, elle renvoie un message d'erreur.
- 
### 3. `getCategoryByName`
```js
/**
* ## Retourne la catégorie en fonction de son nom
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de résponse.
* @return {Promise<void>} - Une promesse qui contient le résultat.
*/
exports.getCategoryByName = async (req, res) => {
   let connexion;
   try {
      connexion = await ConnexionDAO.connect();
      const findByNom  = {nom: req.query.nom};
      const categorieDAO = new CategorieDAO();
      const result = await categorieDAO.find(connexion, findByNom);
      if (result[0].length ===  0) {
         res.status(404).json({
            success: false,
	    message: 'Categorie non trouvé',
	 });
	 return;
      }
      res.status(200).json({
         success: true,
	 message: result[0].length > 1 ? 'Liste des categories':'Infos catégorie',
	 infos: result[0],
      });
      return;
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw  error;
   } finally {
      if (connexion) {
          ConnexionDAO.disconnect(connexion);
      } 
   }
};
```
Cette fonction récupère une catégorie spécifique en fonction de son nom.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Elle utilise `CategorieDAO` pour trouver la catégorie en fonction du nom spécifié dans la requête.
-   Si la catégorie est trouvée, elle renvoie une réponse JSON avec les informations de la catégorie. Sinon, elle renvoie un message d'erreur.

### 4. `getAllArticles`
```js
/**
* ## Retourne la liste des articles
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de résponse.
* @return {Promise<void>} - Une promesse qui contient le résultat.
*/
exports.getAllArticles = async (req, res) => {
   let connexion;
   try {
      connexion = await ConnexionDAO.connect();
      const articleDAO = new ArticleDAO();
      const result = await articleDAO.find_all(connexion);
      res.status(200).json({
         success: true,
         message: 'Liste des articles',
         infos: result[0],
      });
      return;
   } catch (error) { 
      console.error('Error connecting shop:', error);
      throw  error;
   } finally {
      if (connexion) {
         ConnexionDAO.disconnect(connexion);
      }
   }
};
```
Cette fonction récupère tous les articles disponibles dans la boutique.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Ensuite, elle utilise `ArticleDAO` pour récupérer tous les articles à partir de la connexion établie.
-   Une fois les articles récupérés, elle renvoie une réponse JSON contenant la liste des articles.

### 5. `getArticleById`
```js
/**
* Retourne l'article en fonction de son identifiant
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de réponse.
* @return {Promise<void>} - Une promesse qui contient le résultat.
*/
exports.getArticleById = async (req, res) => {
   let connexion;
   try {
      connexion = await ConnexionDAO.connect(); 
      const articleDAO = new ArticleDAO();
      const findByIdArticle = {id_article: req.query.id_article};
      const  result = await articleDAO.find(connexion,findByIdArticle);
      if (result[0].length ===  0) {
         res.status(404).json({
	    success: false,
	    message: 'Article non trouvé',
	  );
         return;
      }
      res.status(200).json({
          success: true,
	  message: result[0].length > 1 ? 'Liste des articles':'Infos article',
	  infos:  result[0],
      });
      return;
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw  error;
   } finally {
      if (connexion) {
         ConnexionDAO.disconnect(connexion);
      }
   }
};
```
Cette fonction récupère un article spécifique en fonction de son identifiant.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Elle utilise `ArticleDAO` pour trouver l'article en fonction de l'ID spécifié dans la requête.
-   Si l'article est trouvé, elle renvoie une réponse JSON avec les informations de l'article. Sinon, elle renvoie un message d'erreur.

### 6. `getArticleByName`
```js
/**
* Retourne l'article en fonction de son nom
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de réponse.
* @return {Promise<void>} - Une promesse qui contient le résultat.
*/
exports.getArticleByName = async (req, res) => {
   let connexion;
   try {
      connexion = await ConnexionDAO.connect();
      const articleDAO = new ArticleDAO();
      const findByNom ={nom: req.query.nom};
      result = await articleDAO.find(connexion, findByNom);
      if (result[0].length === 0) {
         res.status(404).json({
	    success: false,
	    message: 'Article non trouvé',
	 });
         return;
      }
      res.status(200).json({
      success: true,
         message: result[0].length > 1 ? 'Liste des articles':'Infos article',
         infos: result[0],
      });
      return;
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw  error; 
   } finally {
      if (connexion) {
	  ConnexionDAO.disconnect(connexion);
      }
   }
};
```
Cette fonction récupère un article spécifique en fonction de son nom.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Elle utilise `ArticleDAO` pour trouver l'article en fonction du nom spécifié dans la requête.
-   Si l'article est trouvé, elle renvoie une réponse JSON avec les informations de l'article. Sinon, elle renvoie un message d'erreur.

### 7. `getArticlesByIdCategory`
```js
/**
* Retourne la liste des articles en fonction de la catégorie.
*
* @param {Object} req - L'objet de requête.
* @param {Object} res - L'objet de réponse.
* @returns {Promise<void>} Une promesse qui contient la liste des articles.
*/
exports.getArticlesByIdCategory = async (req, res) => {
   let connexion;
   try {
      connexion = await ConnexionDAO.connect();
      const articleDAO = new ArticleDAO();
      const findByIdCategorie = {categorie_id: req.query.id_categorie};
      const result = await articleDAO.find(connexion, findByIdCategorie);
      if (result[0].length === 0) {
         console.log({ res: result[0].length });
	 res.status(400).json({
 	    success: false,
	    message: 'Article non trouvé',
          });
	  return;
      }
      res.status(200).json({
          success: true,
	  message: result[0].length > 1 ? 'Liste des articles':'Infos article',
	  infos:  result[0],
      });
      return;
   } catch (error) {
      console.error('Error connecting shop:', error);
      throw  error;
   } finally {
      if (connexion) {
         ConnexionDAO.disconnect(connexion);
      }
   }
};
```
Cette fonction récupère tous les articles d'une catégorie spécifique en fonction de son identifiant.

-   Elle utilise `ConnexionDAO` pour se connecter à la base de données.
-   Elle utilise `ArticleDAO` pour trouver les articles en fonction de l'ID de la catégorie spécifié dans la requête.
-   Si des articles sont trouvés, elle renvoie une réponse JSON avec les informations des articles. Sinon, elle renvoie un message d'erreur.

### 8. Résumé
En **résumé**, le fichier `boutiqueController` agit comme une interface entre les routes d'application et la base de données. Il utilise les DAOs (Data Access Objects) pour interagir avec la base de données et récupérer les données nécessaires pour répondre aux requêtes des clients.

## Data Access Object (DAO)
### Connexion à la base de données
Afin d'accéder aux données de la base de données il faudra avant toute chose établir une logique de connexion.
C'est pour cela que j'utiliserai l'objet de connexion suivant.
```js
require('dotenv').config();
class ConnexionDAO {
   static pool;
   static createPool() { ... }
   static async connect() { ... }
   static disconnect(connection) { ... }
}
module.exports  =  ConnexionDAO;
```
#### 1. `createPool()`
```js
static createPool() {
   if (!this.pool) {
      this.pool = mysql.createPool({
         host: process.env.DB_HOST,
         database: process.env.DB_NAME,
         user: process.env.DB_USER,
         password: process.env.DB_PASS,
         connectionLimit: 20,
      });
   }
   return  this.pool;
}
```
-   Cette méthode crée un pool de connexions à la base de données si celui-ci n'existe pas déjà.
-   Le pool de connexions permet de gérer plusieurs connexions à la base de données de manière efficace, en réutilisant les connexions existantes plutôt que d'en créer de nouvelles à chaque requête.
-   Les informations de connexion à la base de données sont récupérées à partir des variables d'environnement définies dans le fichier `.env`.
-   La méthode renvoie le pool de connexions créé ou existant.

#### 2. `connect()`
```js
static async connect() {
   const pool = this.createPool();
   const connection = await pool.getConnection();
   return connection;
}
```
-   Cette méthode établit une connexion à la base de données en récupérant une connexion à partir du pool de connexions.
-   Elle utilise la méthode `createPool()` pour obtenir le pool de connexions.
-   La connexion est obtenue en appelant la méthode `getConnection()` du pool de connexions, qui renvoie une promesse résolue avec un objet de connexion à la base de données.
-   La méthode renvoie la connexion à la base de données.

#### 3. `disconnect(connection)`
```js
static disconnect(connection) {
   if (connection) {
       connection.release();
   }
}
```
-   Cette méthode libère une connexion à la base de données une fois que celle-ci n'est plus utilisée.
-   Elle prend en paramètre l'objet de connexion à libérer.
-   Elle utilise la méthode `release()` sur l'objet de connexion pour le libérer et le remettre dans le pool de connexions, où il pourra être réutilisé pour une autre requête.
-   Cette méthode est importante pour éviter les fuites de connexions et garantir une utilisation efficace du pool de connexions.

En résumé, l'objet `ConnexionDAO` encapsule la logique de gestion de la connexion à la base de données en fournissant des méthodes pour créer, établir et libérer des connexions. Cela permet d'abstraire la complexité de la gestion des connexions à la base de données et de rendre le code plus modulaire et réutilisable.

### DAOModel
Pour le développement de l'API, j'ai dû réfléchir à un moyen simple d'accéder aux données de ma base de données. Je me suis tourné vers une approche de conception orientée objets pour simplifier l'accès et la manipulation de ces données.

Avant toute chose, j'ai pensé une ***classe Mère*** DAOModels qui contiendrait l'ensemble des méthodes à utiliser sur les tables de la base de données.

```js
/**
* @class DAOModel - Classe de base pour tous les modeles.
* @property  {string}  table - La table de la base de données.
* @method  find_all(connexion) - Retourne toutes les lignes de la table.
* @method  find(connexion, object) - Retourne tous les items correspondant à la recherche.
* @method  create(connexion, object) - Ajoute un nouvel item dans la base de données.
* @method  delete(connexion, object) - Supprime un item dans la base de données.
* @method  update(connexion, object) - Met à jour un item dans la base de données.
* @method  deleteAll(connexion) - Supprime tous les items de la table.
*/

class  DAOModel {
   constructor() {}
   async  find_all(connexion) { ... }
   async  find(connexion, object) { ... }
   async  create(connexion, object) { ... }
   async  update(connexion, object) { ... }
   async  delete(connexion, object) { ... } 
   async  deleteAll(connexion) { ... }
}

module.exports = DAOModel;
```
#### 1. `find_all(connexion)`
```js
async find_all(connexion) {
   try {
      const query = `
         SELECT *
         FROM ${this.table}
         ORDER BY nom
      `;
      const rows = await connexion.query(query);
      return  rows;
   } catch (error) {
      console.error('Error fetching articles:', error);
      throw  error;
   }
}
```
-   Cette méthode récupère toutes les lignes de la table associée au modèle.
-   Elle prend en paramètre l'objet de connexion à la base de données.
-   Elle exécute une requête SQL SELECT pour sélectionner toutes les lignes de la table.
-   Elle renvoie un tableau d'objets représentant les lignes de la table.

#### 2. `find(connexion, object)`
```js
async find(connexion, object) {
   const columns = Object.keys(object);
   const values = Object.values(object);
   try {
      let query = '';
      if (columns.length > 1  &&  values.length  >  1) {
         query = `
	    SELECT * 
	    FROM ${this.table} 
	    WHERE 
         `;
	 for (let i = 0; i < columns.length - 1; i++) {
    	    if (i < columns.length - 2) {
	       query += `${columns[i]} = ?, `;
	    } else {
               query += `AND ${columns[i]} = ? `;
	    }
         }
      } else {
         query = `
            SELECT * 
	    FROM ${this.table} 
	    WHERE ${columns[0]} = ?
         `;
      }
      const result = await connexion.query(query, values);
      return result;
   } catch (error) {
      console.error('Error deleting article:', error);
      throw  error;
   }
}
``` 
-   Cette méthode récupère les lignes de la table correspondant à un critère de recherche spécifié dans l'objet.
-   Elle prend en paramètre l'objet de connexion à la base de données et un objet contenant les colonnes et les valeurs de recherche.
-   Elle exécute une requête SQL SELECT avec une clause WHERE pour filtrer les résultats en fonction des valeurs spécifiées dans l'objet.
-   Elle renvoie un tableau d'objets représentant les lignes correspondant aux critères de recherche.

#### 3. `create(connexion, object)`
```js
async create(connexion, object) {
   try {
      const columns = Object.keys(object);
      const values = Object.values(object);  
      let query = `
	 INSERT INTO ${this.table} (
      `;
      for (let i = 0; i < columns.length; i++) {		
         if (i < columns.length - 1) {
	    query += `${columns[i]}, `;
	 } else {
	    query += `${columns[i]}) VALUES(`;
	 }
      }
      for (let i = 0; i < values.length; i++) {
         if (i < values.length - 1) {
	    query += `?, `;
	 } else {
	    query += `?)`;
	 }
      }
      const result = await connexion.query(query, values);
      return  result;
   } catch (error) {
      console.error('Error adding article:', error);
      throw  error;
   }
}
```
-   Cette méthode ajoute un nouvel enregistrement dans la table.
-   Elle prend en paramètre l'objet de connexion à la base de données et un objet contenant les colonnes et les valeurs du nouvel enregistrement.
-   Elle exécute une requête SQL INSERT pour insérer les valeurs spécifiées dans l'objet dans la table.
-   Elle renvoie un objet représentant le résultat de l'opération d'insertion.

#### 4. `update(connexion, object)`
```js
async update(connexion, object) {
   try {
      const columns = Object.keys(object);
      const values = Object.values(object);
      let query = `
         UPDATE ${this.table} 
         SET `
      ;
      for (let i = 0; i < columns.length - 1; i++) {
         if (i < columns.length - 2) {
	    query += `${columns[i]} = ?, `;
	 } else {
	    query += `${columns[i]} = ? `;
	 }
      }
      query += `WHERE id_article = ?`;  
      const  result = await  connexion.query(query, values);
      return  result;
   } catch (error) {
      console.error('Error updating article:', error);
      throw  error;
   }
}
```
-   Cette méthode met à jour un enregistrement dans la table.
-   Elle prend en paramètre l'objet de connexion à la base de données et un objet contenant les colonnes et les nouvelles valeurs de l'enregistrement à mettre à jour.
-   Elle exécute une requête SQL UPDATE avec une clause WHERE pour mettre à jour les valeurs spécifiées dans l'objet.
-   Elle renvoie un objet représentant le résultat de l'opération de mise à jour.

#### 5. `delete(connexion, object)`
```js
async delete(connexion, object) 
   try {
      const columns = Object.keys(object);
      const values = Object.values(object);
      let query = '';
      if (columns.length > 1 && values.length > 1) {
         query = `
	    DELETE FROM ${this.table} 
	    WHERE 
	 `;
         for (let i = 0; i < columns.length; i++) {
	    if (i < columns.length - 2) {
               query += `${columns[i]} = ?, `;
	    } else if (i === columns.length - 2) {
	       query += `${columns[i]} = ? `;
            } else {
	       query += `AND ${columns[i]} = ? LIMIT 1`;
	    }
         }
      } else {
         query = `
            DELETE FROM ${this.table} 
	    WHERE ${columns} = ?
	 `;
      }
      const result = await connexion.query(query, values);
      return result;
   } catch (error) {
      console.error('Error deleting article:', error);
      throw error;
   }
}
```
-   Cette méthode supprime un enregistrement de la table en fonction d'un critère de recherche spécifié dans l'objet.
-   Elle prend en paramètre l'objet de connexion à la base de données et un objet contenant les colonnes et les valeurs de recherche.
-   Elle exécute une requête SQL DELETE avec une clause WHERE pour supprimer les lignes correspondant aux critères spécifiés dans l'objet.
-   Elle renvoie un objet représentant le résultat de l'opération de suppression.

#### 6. `deleteAll(connexion)`
```js
async deleteAll(connexion) {
   try {
      const query = `
         DELETE FROM ${this.table}
      `;
      const result = await connexion.query(query);
      return result;
   } catch (error) {
      console.error('Error deleting article:', error);
      throw  error;
   }
}
```
-   Cette méthode supprime tous les enregistrements de la table.
-   Elle prend en paramètre l'objet de connexion à la base de données.
-   Elle exécute une requête SQL DELETE sans clause WHERE pour supprimer toutes les lignes de la table.
-   Elle renvoie un objet représentant le résultat de l'opération de suppression.

### Héritages
En utilisant la ***classe Mère*** DAOModel, nous pouvons maintenant utiliser cet héritage pour chacun des modèles d'accès aux données de la façon suivante.
```js
class CategorieDAO extends DAOModel {
   constructor() {
   super();
   this.table = 'categories';
   }
}
class ArticleDAO extends DAOModel {
   constructor() {
   super();
   this.table = 'articles';
   }
}
class PanierDAO extends DAOModel {
   constructor() {
   super();
   this.table = 'panier';
   }
}
class UtilisateurDAO  extends DAOModel {
   constructor() {
   super();
   this.table = 'utilisateurs';
   }
}
class CommandeDAO extends DAOModel {
   constructor() {
   super();
   this.table = 'commandes';
   }
}
class PanierProduitDAO extends DAOModel {
   constructor() {
   super();
   this.table = 'panier_produits';
   }
}
class CommandeProduitDAO extends DAOModel {
   constructor() {
   super();
   this.table = 'detail_commande';
   }
}
```