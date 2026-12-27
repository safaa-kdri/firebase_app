# Firebase App — Atelier 6

Application Flutter connectée à Firebase permettant l'inscription, la connexion et la déconnexion d'utilisateurs via **Firebase Auth** et **Cloud Firestore**.

---

## Objectif

- Créer une application Flutter avec **Firebase**
- Authentifier les utilisateurs (email / mot de passe)
- Enregistrer les utilisateurs dans **Cloud Firestore**
- Afficher les informations utilisateur sur une page d'accueil

---

## Technologies utilisées

| Technologie | Rôle |
|-------------|------|
| **Flutter** | Framework UI |
| **Firebase Core** | Initialisation Firebase |
| **Firebase Auth** | Authentification |
| **Cloud Firestore** | Base de données NoSQL |
| **Android SDK** | Plateforme cible |

---

## Installation

### Prérequis

- Flutter SDK
- Android SDK (ou Android Studio)
- Un téléphone Android ou un émulateur
- Un projet Firebase configuré

### Étapes

```bash
# 1. Cloner le projet
git clone https://github.com/safaa-kdri/firebase_app.git
cd firebase_app

# 2. Installer les dépendances
flutter pub get

# 3. Lancer sur Android
flutter run -d <device-id>

```

## Captures d'écran

### 1. Inscription remplie

![Inscription remplie](screenshots/inscription_remplie.jpeg)

*Figure 1 : Formulaire d'inscription rempli (email + mot de passe)*

### 2. Connexion

![Connexion](screenshots/connexion.jpeg)

*Figure 2 : Écran de connexion (AuthScreen)*

### 3. Page d'accueil

![HomePage](screenshots/homepage.jpeg)

*Figure 3 : Page d'accueil après connexion (HomePage) — email + date de création*