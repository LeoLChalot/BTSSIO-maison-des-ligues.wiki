## Sécurité des données

La sécurité des données revêt une importance capitale dans ce contexte pour plusieurs raisons essentielles. Tout d'abord, les utilisateurs font souvent confiance aux applications web pour protéger leurs informations personnelles, telles que les données d'identification, les informations de paiement, etc. Une faille de sécurité pourrait compromettre la confidentialité de ces données, entraînant des conséquences dommageables telles que le vol d'identité ou la fraude financière. De plus, les réglementations telles que le RGPD imposent des obligations strictes aux entreprises en matière de protection des données, avec des sanctions sévères en cas de non-respect. Enfin, la confiance des utilisateurs dans l'application est étroitement liée à sa réputation et à sa fiabilité, ce qui souligne l'importance critique de mettre en œuvre des mesures de sécurité robustes pour garantir l'intégrité et la confidentialité des données transitant par l'application.

Dans le cadre de ce projet, plusieurs mesures de sécurité ont été mises en place pour garantir l'intégrité des données transitant sur le site.

### Protection des routes
#### Création du contexte d'authentification
```jsx
import { createContext, useContext, useState } from 'react'
import { jwtDecode } from 'jwt-decode'

// Crée le contexte d'authentification
const AuthContext = createContext()

// Crée le fournisseur d'authentification
export const AuthProvider = ({ children }) => {
  // État local pour stocker les informations d'authentification
  const [isLoggedIn, setIsLoggedIn] = useState(false)
  const [isAdmin, setIsAdmin] = useState(false)
  const [pseudo, setPseudo] = useState('')
  const [mail, setMail] = useState('')
  const [panier, setPanier] = useState(null)
  const [jwtToken, setJwtToken] = useState('')

  // Fonction pour mettre à jour l'état d'authentification en fonction du token JWT
  const updateState = (jwtToken) => {
    if (jwtToken) {
      // Décode le token pour obtenir les informations nécessaires
      const decodedToken = jwtDecode(jwtToken)

      // Vérifie si le token est encore valide
      const currentDateTime = new Date().getTime() / 1000
      const isValidToken = decodedToken.exp > currentDateTime

      // Met à jour l'état avec les informations du token
      setIsLoggedIn(isValidToken)
      setMail(decodedToken.email)
      setPseudo(decodedToken.pseudo)
      setPanier(decodedToken.panier)
      setJwtToken(jwtToken)

      // Vérifie le rôle de l'utilisateur pour déterminer s'il est administrateur
      if (decodedToken.role) {
        setIsAdmin(true)
      }
    } else {
      // Réinitialise l'état si aucun token n'est fourni
      setIsLoggedIn(false)
      setIsAdmin(false)
      setPseudo('')
    }
  }

  return (
    // Fournit le contexte d'authentification à tous les composants enfants
    <AuthContext.Provider value={{ isLoggedIn, isAdmin, pseudo, mail, panier, updateState }}>
      {children}
    </AuthContext.Provider>
  )
}
```

#### Utilisation du Hook useAuth dans les composants

```jsx
import { useContext } from 'react'
import { AuthContext } from './AuthProvider'

const MyComponent = () => {
  // Utilise le contexte d'authentification
  const { isLoggedIn, isAdmin, pseudo, mail, panier, updateState } = useContext(AuthContext)

  // Utilise les informations d'authentification
  // ...code ici...
}
```
Le Hook useAuth permet ainsi de gérer facilement l'authentification et d'accéder aux informations utilisateur dans n'importe quel composant de l'application React.

Les routes sensibles de l'application sont protégées en utilisant le module `react-router-dom`. Les utilisateurs non authentifiés sont redirigés vers la page de connexion lorsqu'ils tentent d'accéder à des pages restreintes.

```jsx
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
```

### Hashage des mots de passe avec bcrypt

Les mots de passe des utilisateurs sont sécurisés en utilisant le module bcrypt pour les hacher avant de les stocker dans la base de données. Le hachage des mots de passe ajoute une couche de sécurité supplémentaire en rendant les données originales illisibles, même en cas de compromission de la base de données.

Le mot de passe est haché côté client pour éviter de l'envoyer en *clair* jusqu'au serveur, de cette façon, les attaques dites de **man-in-the-middle** sont évitées dans ce contexte.

```jsx
// FormConnexion.jsx - handleFormData()

setPrenom(e.target['prenom'].value)
setNom(e.target['nom'].value)
setPseudo(e.target['pseudo'].value)
setEmail(e.target['email'].value)
setPasswordCheck(e.target['password-check'].value)
let passwordHash = await bcrypt.hash(passwordCheck, 10)

const user = {
   prenom: prenom,
   nom: nom,
   pseudo: pseudo,
   email: email,
   passwordHash: passwordHash,
}

try {
   const inscription = await axios.post(
      `http://localhost:3000/m2l/user/inscription`,
   {
      prenom: user.prenom,
      nom: user.nom,
      pseudo: user.pseudo,
      email: user.email,
      mot_de_passe: user.passwordHash,
   }
) catch (err) {
   console.error(err)
}
```

### Authentification avec JSON Web Token (JWT)

L'authentification des utilisateurs est gérée à l'aide de JSON Web Token (JWT). Lorsqu'un utilisateur se connecte avec succès, un JWT est généré côté serveur et renvoyé au client. Ce token est ensuite inclus dans les en-têtes des requêtes ultérieures pour authentifier l'utilisateur. Les tokens JWT sont signés avec une clé secrète et peuvent également être configurés avec une expiration, ce qui renforce la sécurité en limitant leur durée de validité.

```jsx
// userController - login()
const jwt_token = jwt.sign(
   {
      email: utilisateur.email,
      pseudo: utilisateur.pseudo,
      role: utilisateur.isAdmin,
      panier: panier[0][0].id_panier,
   },
   process.env.SECRET_KEY,
   {
      expiresIn: '1h',
   }
);

res.status(200).json({
   success: true,
   message: 'Utilisateur connecté',
   infos: {
      utilisateur: {
         pseudo: utilisateur.pseudo,
         jwt_token: jwt_token,
       },
   },
});
```
```jsx
// FormConnexion.jsx - Réponse du server et récupération du token
const res = await axios.post(`http://localhost:3000/m2l/user/connexion`, {
   login: login,
   mot_de_passe: password,
})

if (res.data.success === true) {
   console.log(res.data.infos)
   Cookies.set('jwt_token', res.data.infos.utilisateur.jwt_token, {
      expires: 1,
      secure: true,
   })
   let token = Cookies.get('jwt_token')
   updateState(token)
   navigate(`/profil/${res.data.infos.utilisateur.pseudo}`)
}
```

### Utilisation de cookies sécurisés

Les tokens JWT sont stockés côté client sous forme de cookies sécurisés. Les cookies sont envoyés automatiquement par le navigateur dans les requêtes ultérieures, assurant ainsi une authentification transparente pour l'utilisateur. En outre, les cookies peuvent être configurés avec des directives de sécurité telles que `HttpOnly` et `Secure` pour empêcher les attaques de type XSS (cross-site scripting) et assurer la transmission sécurisée des données sur des canaux HTTPS uniquement.



Ces mesures de sécurité combinées garantissent que les données des utilisateurs sont protégées tout au long de leur cycle de vie sur le site, de la création de compte à l'authentification et à l'accès aux ressources protégées.