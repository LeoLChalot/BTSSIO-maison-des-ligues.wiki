# Utilisation de React.js et Approche Orientée Objets

Dans le cadre du développement de l'application Web pour le projet M2L, j'ai choisi d'utiliser React.js en combinaison avec une approche orientée objets pour garantir une structure modulaire, maintenable et extensible de notre code.

## React

React.js est une bibliothèque JavaScript open source développée par Facebook, utilisée pour la construction d'interfaces utilisateur interactives et dynamiques. Ses principaux avantages incluent :

- **Composants Réutilisables :** React.js encourage la construction d'interfaces sous forme de composants réutilisables, ce qui favorise la modularité et la maintenabilité du code.
  
- **Virtual DOM :** React.js utilise un Virtual DOM pour optimiser les mises à jour du DOM réel, ce qui améliore les performances des applications.

- **JSX :** JSX est une extension de syntaxe JavaScript qui permet d'écrire des balises HTML dans le code JavaScript, ce qui rend le code plus lisible et plus facile à comprendre.

- **Écosystème Robuste :** React.js bénéficie d'un vaste écosystème de bibliothèques et d'outils, tels que React.js Router pour la gestion des routes et Redux pour la gestion de l'état de l'application.

## Approche Orientée Objets

L'approche orientée objets consiste à organiser le code en classes et en objets, en regroupant les fonctionnalités connexes au sein de ces entités. Les principaux avantages de cette approche incluent :

- **Encapsulation :** Les données et les fonctionnalités sont encapsulées dans des objets, ce qui limite leur accès et garantit la cohérence des données.

- **Réutilisabilité :** Les classes et les objets peuvent être réutilisés dans différentes parties de l'application, ce qui favorise la modularité et l'extensibilité du code.

- **Héritage :** L'héritage permet aux classes de partager des fonctionnalités communes et de dériver de nouvelles classes avec des fonctionnalités supplémentaires.

- **Polymorphisme :** Le polymorphisme permet de traiter des objets de différentes classes de manière uniforme, en utilisant des interfaces communes.

En combinant React.js avec une approche orientée objets, nous pouvons bénéficier de la puissance de la bibliothèque React.js pour la construction d'interfaces utilisateur interactives, tout en organisant notre code de manière structurée et modulaire grâce à l'approche orientée objets.


# Décryptage des fichiers de l'application
## main.jsx
```js
// Import des modules nécessaires depuis React et ReactDOM
import React from 'react'
import ReactDOM from 'react-dom/client'

// Import du composant racine de l'application
import App from './App.jsx'

// Import du composant BrowserRouter pour gérer les routes
import { BrowserRouter as Router } from 'react-router-dom'

// Import du composant AuthProvider pour gérer l'authentification
import { AuthProvider } from './hooks/useAuth.jsx'

// Import du fichier CSS global
import './index.css'

// Utilisation de ReactDOM.createRoot pour rendre l'application dans la racine du DOM
// Le composant racine de l'application est entouré de plusieurs composants de haut niveau pour fournir certaines fonctionnalités supplémentaires.

ReactDOM.createRoot(document.getElementById('root')).render(
  // Utilisation de <React.StrictMode> pour identifier les problèmes potentiels dans l'application
  <React.StrictMode>
    {/* Utilisation du composant AuthProvider pour fournir les fonctionnalités d'authentification à l'ensemble de l'application */}
    <AuthProvider>
      {/* Utilisation du composant Router pour gérer les routes de l'application */}
      <Router>
        {/* Utilisation du composant App comme composant racine de l'application */}
        <App />
      </Router>
    </AuthProvider>
  </React.StrictMode>
)
```
### Explications détaillées
`ReactDOM.createRoot(document.getElementById('root')).render(` : Utilisation de createRoot de ReactDOM pour rendre l'application dans la racine du DOM, qui est un élément avec l'ID root. Cela permet d'activer le mode de rendu expérimental asynchrone.

`<React.StrictMode>` : Utilisation du composant React.StrictMode pour identifier les problèmes potentiels dans l'application pendant le développement. Il active plusieurs vérifications supplémentaires pour aider à détecter les problèmes dans le code.

`<AuthProvider>` : Utilisation du composant AuthProvider pour envelopper l'ensemble de l'application et fournir les fonctionnalités d'authentification à tous les composants enfants. Cela garantit que les composants de l'application ont accès aux informations d'authentification, le cas échéant.

`<Router>` : Utilisation du composant Router pour envelopper l'ensemble de l'application et gérer les routes de l'application. Cela permet à l'application d'avoir des URL propres et de naviguer entre différentes pages sans rechargement de la page.

`<App />` : Utilisation du composant App comme composant racine de l'application. C'est à partir de ce composant que l'ensemble de l'application est rendu et organisé.

## App.jsx
```jsx
import { Route, Routes } from 'react-router-dom'
import React, { lazy, Suspense } from 'react'

// Import des composants de pages
import Accueil from './pages/Accueil'
const Boutique = lazy(() => import('./pages/Boutique'))
import Connexion from './pages/Connexion'
import Inscription from './pages/Inscription'
import Profil from './pages/Profil'
import Dashboard from './pages/admin/Dashboard'
import ErreurNonAdmin from './pages/Erreurs/ErreurNonAdmin'
import Navbar from './components/Navbar/Navbar'
import './App.css'
import LoaderPage from './components/Loader/LoaderPage'
import ArticleDetail from './components/Articles/ArticleDetail'
import Erreur404 from './pages/Erreurs/Erreur404'
import PagePanier from './pages/Panier'
import ErreurAuth from './pages/Erreurs/ErreurAuth'

// Import du hook d'authentification
import { useAuth } from './hooks/useAuth'

const App = () => {
  // Utilisation du hook d'authentification pour obtenir l'état de connexion et l'état administrateur
  const { isLoggedIn, isAdmin } = useAuth()
  
  return (
    <>
      {/* En-tête de l'application contenant la barre de navigation */}
      <header>
        <Navbar />
      </header>

      {/* Contenu principal de l'application */}
      <div className="App">
        {/* Utilisation de Suspense pour gérer le chargement asynchrone des composants */}
        <Suspense fallback={<LoaderPage />}>
          <Routes>
            <Route path="/" element={<Accueil />} />
            <Route path="/boutique" element={<Boutique />} />
            <Route path="/article/:id" element={<ArticleDetail />} />
            {!isLoggedIn && (
              <>
                <Route path="/connexion" element={<Connexion />} />
                <Route path="/inscription" element={<Inscription />} />
              </>
            )}
            {isLoggedIn && (
              <>
                <Route path="/profil/:pseudo" element={<Profil />} />
                <Route path="/panier/:pseudo" element={<PagePanier />} />
              </>
            )}
            {isLoggedIn && isAdmin && (
              <Route path="/dashboard" element={<Dashboard />} />
            )}
            <Route path="/notyou" element={<ErreurAuth />} />
            <Route path="*" element={<Erreur404 />} />
            <Route path="/unauthorized" element={<ErreurNonAdmin />} />
          </Routes>
        </Suspense>
      </div>

      {/* Pied de page de l'application */}
      <footer>{/* Contenu du footer */}</footer>
    </>
  )
}

export default App
```

### Explications détaillées
- Import des modules et des composants : Importation des modules nécessaires depuis React, ainsi que des composants de pages, des composants de navigation et des fichiers de style.

- Définition du composant App : Création d'un composant fonctionnel App qui représente l'application principale. Ce composant gère l'en-tête, le contenu principal et le pied de page de l'application.

- Utilisation du hook d'authentification : Utilisation du hook useAuth pour obtenir l'état de connexion de l'utilisateur et déterminer s'il est administrateur ou non.

- Routes et composants : Définition des routes de l'application à l'aide du composant Routes et des composants Route. Chaque route est associée à un composant de page correspondant.

- Suspense pour le chargement asynchrone : Utilisation du composant Suspense pour gérer le chargement asynchrone des composants de page importés de manière dynamique à l'aide de lazy.

- Gestion des routes conditionnelles : Utilisation d'instructions conditionnelles pour afficher certaines routes en fonction de l'état de connexion de l'utilisateur.

- Gestion des erreurs d'authentification : Définition de routes spéciales pour gérer les erreurs d'authentification, telles que l'accès non autorisé ou les tentatives d'accès à des ressources protégées.

- Pied de page : Définition d'un composant de pied de page vide pour le moment, qui peut être rempli avec du contenu personnalisé selon les besoins.

## Gestion de l'inscription et de la connexion

### Inscription

Le composant du formulaire d'inscription est organisé de la façon suivante.

#### 1. Imports
```jsx
import React, { useState } from 'react'
import bcrypt from 'bcryptjs'
import axios from 'axios'
import { useNavigate } from 'react-router-dom'
import './FormInscription.css'
```
Importe les modules nécessaires : React, useState pour gérer les états, bcryptjs pour le hashage du mot de passe, axios pour les requêtes HTTP, useNavigate pour la navigation, et le fichier CSS pour les styles du formulaire.

#### 2. Composant `FormInscription()
```jsx
const FormInscription = () => {
  // Déclaration des états avec useState
  const [prenom, setPrenom] = useState('')
  const [nom, setNom] = useState('')
  const [pseudo, setPseudo] = useState('')
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [passwordCheck, setPasswordCheck] = useState('')
  const [showPassord, setShowPassword] = useState(false)
  const navigate = useNavigate()
  
  { ... }

}
```
Initialisation des états pour permettre la manipulation des données du formulaire, le contrôle de l'affichage du mot de passe et la navigation.

#### 3. Fonction `showPasswordToggle()`
```jsx
const showPassordToggle = () => {
  setShowPassword(!showPassord)
}
```
Fonction pour basculer l'affichage du mot de passe entre visible et caché.

#### 4. Fonction `handleFormData()`
```jsx
async function handleFormData(e) {
  e.preventDefault()
  // Hashage du mot de passe avec bcrypt
  let passwordHash = await bcrypt.hash(passwordCheck, 10)
  
  // Création de l'objet utilisateur
  const user = {
    prenom: prenom,
    nom: nom,
    pseudo: pseudo,
    email: email,
    passwordHash: passwordHash,
  }

  try {
    // Requête POST pour l'inscription de l'utilisateur
    const inscription = await axios.post(
      `http://localhost:3000/m2l/user/inscription`,
      user
    )

    // Redirection vers la page de connexion si l'inscription est réussie
    if (inscription.status === 200) {
      navigate('/connexion')
    }
  } catch (err) {
    throw err
  }
}
```
Fonction pour gérer la soumission du formulaire :
- Empêche le comportement par défaut du formulaire avec `e.preventDefault()`.
- Hashage du mot de passe avec `bcrypt.hash()`.
- Crée un objet utilisateur avec les données du formulaire.
- Effectue une requête **POST** à l'**API** d'inscription.
- Redirige vers la page de connexion si l'inscription est réussie.
___
<img src="https://github.com/LeoLChalot/BTSSIO-maison-des-ligues/blob/main/app/public/logo_attention.png" alt="logo attention" width="24">
Les champs du formulaire sont soumis à leur propre RegEx. Ainsi, nous détaillerons l'expression régulière correspondant au champ du mot de passe de la façon suivante.

```jsx
/^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#\$%\^&\*])(?=.{12,})/
```
Cette RegEx vérifie si le mot de passe contient au moins :
- Une lettre minuscule ((?=.*[a-z])).
- Une lettre majuscule ((?=.*[A-Z])).
- Un chiffre ((?=.*[0-9])).
- Un caractère spécial parmi !@#$%^&*() ((?=.*[!@#\$%\^&\*])).
- Au moins 12 caractères au total ((?=.{12,})).
___
#### 5. Rendu JSX
```jsx
return (
  <>
    {/* Formulaire d'inscription */}
    <h1>Inscription</h1>
    <div className="form">
      <form id="formulaire-inscription" onSubmit={(e) => handleFormData(e)}>
        {/* ... Contenu du formulaire ... */}
      </form>
    </div>
  </>
)
```
Rendu du composant :
- Affiche le titre "Inscription".
- Affiche le formulaire avec les champs et les boutons appropriés.
- Appelle `handleFormData()` lors de la soumission du formulaire.

### Connexion

Le composant du formulaire de connexion est organisé de la façon suivante.

#### 1. Imports
```jsx
import React, { useState } from 'react'
import axios from 'axios'
import Cookies from 'js-cookie'
import { isValidToken } from '../../utils/isValidToken'
import './FormConnexion.css'
import { useNavigate } from 'react-router-dom'
import { useAuth } from '../../hooks/useAuth'
```

Les imports comprennent les dépendances nécessaires pour le composant, telles que React, les hooks (`useState`, `useNavigate`, `useAuth`), des composants, des utilitaires, et des styles.

#### 2. Composant
```jsx
const FormConnexion = () => {
  const [login, setLogin] = useState('')
  const [password, setPassword] = useState('')
  const [showPassord, setShowPassword] = useState(false)
  const { isLoggedIn, isAdmin, pseudo, updateState } = useAuth()
  const navigate = useNavigate()
```

- Le composant `FormConnexion` est une fonction composant qui utilise le hook `useState` pour gérer l'état des champs de saisie (`login`, `password`) et l'affichage du mot de passe (`showPassword`).
- Il utilise également les hooks personnalisés `useAuth` et `useNavigate` pour gérer l'authentification de l'utilisateur et la navigation.

#### 3. Fonction `handleFormData()`
```jsx
const handleFormData = async (e) => {
  e.preventDefault()

  try {
    const res = await axios.post(`http://localhost:3000/m2l/user/connexion`, {
      login: login,
      mot_de_passe: password,
    })

    if (res.data.success === true) {
      Cookies.set('jwt_token', res.data.infos.utilisateur.jwt_token, {
        expires: 1,
        secure: true,
      })
      let token = Cookies.get('jwt_token')
      updateState(token)
      navigate(`/profil/${res.data.infos.utilisateur.pseudo}`)
    } else {
      toast.error('Login ou mot de passe invalide')
    }
  } catch (err) {
    throw err
  }
}
```

`handleFormData` est une fonction qui est appelée lors de la soumission du formulaire de connexion. Elle envoie une requête POST au serveur avec les informations de connexion (`login` et `password`). 

Si l'authentification réussit, elle stocke le jeton JWT dans un cookie, met à jour l'état d'authentification de l'utilisateur et le redirige vers sa page de profil. 

Sinon, elle affiche une erreur avec `toast.error`.

#### 4. Rendu
```jsx
return (
  <>
    <h1>Connexion</h1>
    <div className="form">
      <form id="formulaire-inscription" onSubmit={(e) => handleFormData(e)}>
        {/* Champs de saisie pour le login et le mot de passe */}
        {/* Bouton de soumission */}
        {/* Icône pour afficher ou masquer le mot de passe */}
      </form>
    </div>
  </>
)
```

- Le rendu JSX comprend un formulaire de connexion avec des champs de saisie pour le login et le mot de passe, un bouton de soumission et une icône pour afficher ou masquer le mot de passe.
- Le composant `ToastContainer` est utilisé pour afficher les notifications de connexion.