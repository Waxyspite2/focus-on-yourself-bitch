# 🏋️ FOYB

**FOYB** est une Progressive Web App (PWA) de musculation, pensée pour suivre tes séances, ta progression et tes records personnels — directement depuis ton téléphone, sans passer par un store.

![Version](https://img.shields.io/badge/version-1.0.2-7c3aed)
![PWA](https://img.shields.io/badge/PWA-ready-22d3a5)
![License](https://img.shields.io/badge/license-MIT-blue)

## ✨ Fonctionnalités

- **Séances personnalisées** — crée, modifie et organise tes propres séances d'entraînement
- **Mode entraînement guidé** — chrono de repos, minuteur isométrique, suivi des répétitions et du poids série par série
- **Bibliothèque d'exercices** — catalogue d'exercices classés par groupe musculaire, ajout rapide à une séance
- **Historique** — retrouve toutes tes séances passées et reprends une séance mise en pause
- **Records personnels** — suivi automatique de tes PR (Premium)
- **Graphiques de progression** — visualise l'évolution de ton volume et de tes performances par exercice (Premium)
- **Templates de séances** — programmes prêts à l'emploi (Premium)
- **Compte & synchronisation** — authentification et sync cloud via Firebase (Auth + Firestore), avec repli en mode local (localStorage) si non connecté
- **Abonnement Premium** — paiement géré via Stripe Checkout
- **Notifications** — rappel quotidien, relance après inactivité, résumé hebdomadaire
- **Personnalisation** — 5 thèmes de couleur (violet, bleu, rouge, vert, orange), prénom, objectif hebdomadaire, sons de timer
- **Multilingue** — Français / Anglais, avec détection automatique de la langue du navigateur
- **Export / import des données** et réinitialisation locale
- **100 % PWA** — installable sur l'écran d'accueil (iOS/Android), détection et invitation de mise à jour automatique

## 🛠️ Stack technique

- **Frontend** : HTML / CSS / JavaScript vanilla (application single-file)
- **Auth & Base de données cloud** : [Firebase](https://firebase.google.com/) (Authentication + Firestore)
- **Stockage local** : `localStorage` (mode hors-ligne / sans compte)
- **Paiement** : [Stripe Checkout](https://stripe.com/) pour l'abonnement Premium
- **Polices** : Syne (titres) & DM Sans (texte) via Google Fonts
- **PWA** : manifest + Service Worker, installable et utilisable hors-ligne

## 🚀 Installation

### Utiliser l'app directement

Aucune installation nécessaire : ouvre l'URL de déploiement dans ton navigateur mobile et ajoute FOYB à ton écran d'accueil (`Partager` → `Sur l'écran d'accueil`).

### Lancer le projet en local

```bash
git clone https://github.com/<ton-user>/<ton-repo>.git
cd <ton-repo>
```

Comme il s'agit d'une app statique, un simple serveur local suffit, par exemple :

```bash
npx serve .
# ou
python3 -m http.server 8080
```

Puis ouvre `http://localhost:8080` dans ton navigateur.

### Configuration Firebase

L'app nécessite un projet Firebase avec **Authentication** et **Firestore** activés. Renseigne ta configuration dans le fichier principal :

```js
const firebaseConfig = {
  apiKey: "...",
  authDomain: "...",
  projectId: "...",
  // ...
};
```

> ⚠️ Ne commite jamais de clés Firebase/Stripe sensibles dans un dépôt public sans restreindre leurs permissions côté console (règles Firestore, domaines autorisés, etc.).

### Configuration Stripe (optionnel)

Pour activer les paiements Premium, renseigne tes `priceId` Stripe et connecte un backend (Cloud Function ou API) chargé de créer les sessions de Checkout et de mettre à jour le champ `premium` du document utilisateur dans Firestore.

## 📁 Structure du projet

```
.
├── index.html      # Application complète (markup, styles, logique)
└── README.md
```

L'application est actuellement construite comme un fichier unique auto-contenu, ce qui simplifie le déploiement (Firebase Hosting, Netlify, Vercel, GitHub Pages…).

## 📦 Déploiement

Compatible avec n'importe quel hébergeur de fichiers statiques :

- **Firebase Hosting** : `firebase deploy`
- **Netlify / Vercel** : drag & drop ou connexion au dépôt Git
- **GitHub Pages** : activer Pages sur la branche `main`

## 🗺️ Roadmap

- [ ] Séparer le projet en modules (HTML/CSS/JS distincts)
- [ ] Ajouter des tests automatisés
- [ ] Étendre la bibliothèque d'exercices
- [ ] Statistiques avancées et export PDF des séances

## 🤝 Contribuer

Les contributions sont les bienvenues ! N'hésite pas à ouvrir une issue ou une pull request.

1. Fork le projet
2. Crée ta branche (`git checkout -b feature/ma-feature`)
3. Commit tes changements (`git commit -m 'Ajoute ma feature'`)
4. Push la branche (`git push origin feature/ma-feature`)
5. Ouvre une Pull Request

## 📄 Licence

Ce projet est sous licence MIT — voir le fichier [LICENSE](LICENSE) pour plus de détails.
