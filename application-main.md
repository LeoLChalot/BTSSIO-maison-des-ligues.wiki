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
