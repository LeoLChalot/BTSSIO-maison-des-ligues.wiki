## Sécurité des données

Dans le cadre de ce projet, plusieurs mesures de sécurité ont été mises en place pour garantir l'intégrité des données transitant sur le site.

### Protection des routes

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

Le mot de passe est haché côté client pour évité de l'envoyer en *clair* jusqu'au serveur, de cette façon, les attaques dites de **man-in-the-middle** sont évitées dans ce contexte.

```jsx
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
// Création du token côté server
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
// Récupération du token côté client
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