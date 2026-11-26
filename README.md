# 🎬 SAÉ 2.03 - Plateforme de Streaming (Type Netflix)

> **Objectif :** Concevoir une application web complète (APP utilisateur et back-office ADMIN) reliée à une base de données MySQL.

## 📝 Description du projet

Ce projet est la création d'une application web de type plateforme de streaming vidéo (Netflix, Prime Video...). Elle permet la consultation fluide de contenus stockés dans une base de données et permet aux utilisateurs d'interagir avec ces contenus. Le projet est divisé en itérations successives pour construire le front-end, le back-end et modéliser la base de données.

## 🛠️ Technologies utilisées

*   **Front-End :** HTML5, CSS3 (Création d'un Framework CSS personnalisé : Atomic CSS & BEM), Vanilla JavaScript.
*   **Back-End :** PHP (Architecture MVC : controller, model, script).
*   **Base de données :** MySQL (Modélisation via Looping).
*   **Outils & Qualité :** Git/GitHub (authentification SSH), Lighthouse (audit de performance).

## ✨ Fonctionnalités (Itérations)

### Côté Utilisateur (APP)
*   🎥 Consultation du catalogue de films (titre, affiche).
*   🎞️ Affichage des informations détaillées d'un film (synopsis, réalisateur, trailer YouTube).
*   📂 Regroupement et filtrage par catégories et par âge (profils).
*   ⭐ Ajout de films à une liste de favoris personnelle.
*   🔍 Recherche de films par mots-clés.
*   📝 Système de notation (étoiles) et de commentaires.

### Côté Administrateur (ADMIN)
*   ➕ Ajout et édition de films dans la base de données via formulaire.
*   👥 Création et modification de profils utilisateurs (nom, avatar, restriction d'âge).
*   🌟 Gestion des films "mis en avant" (recherche et modification de statut).
*   🛡️ Modération des commentaires (approbation/suppression).

## 🏗️ Architecture du projet

```text
Site-SAE203/
├── DocumentationBD/      # Base de donnée
├── index.html/           # Liens d'accès
├── style.css/
├── app/                  # Application côté utilisateur
│   ├── index.html
│   ├── component/        # Composants UI (Movie, MovieDetail, NavBar...)
│   └── data/             # Requêtes HTTP vers le serveur (fetch)
├── admin/                # Back-office côté administrateur
│   ├── index.html
│   ├── component/
│   └── data/
├── appSurprise/          # Version colorée du site
│   ├── index.html
│   ├── component/
│   └── data/
├── adminSurprise/
│   ├── index.html
│   ├── component/
│   └── data/
└── server/               # Back-end PHP
    ├── script.php        # Point d'entrée (routing via paramètre 'todo')
    ├── controller.php    # Logique métier
    ├── model.php         # Requêtes SQL vers la base MySQL
    └── images/           # Affiches des films
```

## 🚀 Installation & Utilisation

1.  Cloner le repository : `git clone <URL_DU_FORK>`
2.  Importer la base de données `SAE203.sql` via PhpMyAdmin.
3.  Configurer la connexion à la base de données dans les fichiers du dossier `server/`.
4.  Lancer le projet sur un serveur web local ou distant (ex: serveur de l'IUT).
