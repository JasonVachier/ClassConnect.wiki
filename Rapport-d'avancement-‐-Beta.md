# 🚀 Rapport d’avancement – Version Bêta (ClassConnect)

## 🎯 Objectif
Ce rapport résume l’état actuel du projet ClassConnect à l’étape intermédiaire (version Bêta), dans le cadre du cours de développement Web à l’UQAC.

---

## ✅ Ce qui a été réalisé jusqu'à présent

### 🔐 1. Système d’authentification
- Création de compte (Professeur / Parent)
- Connexion et déconnexion
- Gestion des sessions PHP
- Mot de passe sécurisé via `password_hash`

### 🏫 2. Gestion des classes
- Un professeur peut créer plusieurs classes
- Génération automatique d’un **code de classe unique**
- Affichage dans le *Dashboard* professeur
- Un parent peut rejoindre une classe avec le code
- Vérification des droits d’accès à chaque classe

### 📢 3. Annonces (version fonctionnelle)
- Le professeur peut publier une annonce pour une classe
- Les parents et le professeur voient les annonces dans la page de classe
- Affichage du titre, contenu, auteur, date

### 💬 4. Messagerie de classe
- Professeur + parents peuvent envoyer des messages
- Messages affichés avec :
  - Auteur
  - Rôle (Parent / Professeur)
  - Date et heure
- Tri chronologique

### 🌐 5. Pages principales du site
- Page d’accueil (`index.php`)
- Page **À propos** (`apropos.php`) — contexte + explication UQAC
- Page **Aide / FAQ** (`faq.php`)
- Inscription (`register.php`)
- Connexion (`login.php`)
- Dashboard (prof/parent)
- Page de classe complète (`class.php`)

### 🎨 6. Design & UX
- Fond en dégradé doux (approche enfant/école primaire)
- Cartes arrondies
- Interface épurée centrée sur le contenu
- Refonte visuelle complète des pages À propos et FAQ

---

## 🔧 Ce qu’il reste à faire

### 🛠️ Fonctionnel
- Améliorer la mise en page des messages (bulle type chat)
- Ajouter une page de profil utilisateur (optionnel)
- Système de modification de mot de passe (non obligatoire mais possible)
- Vérification améliorée des erreurs (ex: validation plus stricte)

### 📱 Design / Responsive
- Optimiser l’affichage mobile
- Harmoniser encore certaines marges / tailles

### 📄 Contenu
- Ajouter un script SQL complet directement dans le dépôt
- Ajouter captures d’écran dans le README (optionnel pour la Beta)

---

## 📌 État global du projet

La plateforme ClassConnect, en version Bêta :

- possède toutes les fonctionnalités principales,
- permet une démonstration fluide du scénario prof → parent,
- est déployée sur Hostinger pour la présentation en classe,
- est structurée proprement (MVC simple en PHP procédural).

➡️ La démonstration en classe peut être effectuée sans problème. 🎉