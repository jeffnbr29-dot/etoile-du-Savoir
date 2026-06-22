# Étoile du Savoir

## Guide de développement et installation

Un projet PHP simple pour gérer :
- l'authentification,
- l'inscription des élèves,
- la saisie des notes trimestrielles,
- l'affichage des résultats par matricule.

Le projet utilise PHP natif, MySQL/MariaDB et une feuille de style CSS.

---

## Table des matières

- [Présentation](#présentation)
- [Structure du projet](#structure-du-projet)
- [Environnement requis](#environnement-requis)
- [Base de données](#base-de-données)
- [Connexion MySQL](#connexion-mysql)
- [Description des pages](#description-des-pages)
- [Couleurs du site](#couleurs-du-site)
- [Comment coder le site](#comment-coder-le-site)
- [Bonnes pratiques](#bonnes-pratiques)
- [Améliorations possibles](#améliorations-possibles)
- [Lancement du site](#lancement-du-site)

---

## Présentation

Ce projet est un système de gestion scolaire pour une petite école. Il couvre :

- l'authentification de l'utilisateur,
- l'ajout d'élèves,
- l'enregistrement des notes,
- la consultation des résultats.

---

## Structure du projet

Fichiers principaux :

- `connexion.php` : page de connexion et authentification.
- `accueil.php` : tableau de bord avec statistiques et liste des élèves.
- `eleve.php` : formulaire d'inscription des élèves et génération de matricule.
- `note.php` : saisie des notes par élève et trimestre.
- `resultats.php` : consultation des résultats par matricule.
- `css/style.css` : feuille de style principale.
- `img/logo.png` : logo de l'établissement.

> Chaque page PHP inclut sa propre connexion à la base de données et son propre menu latéral.

---

## Environnement requis

- PHP 7.4 ou supérieur
- Extension PHP `mysqli`
- MySQL ou MariaDB
- Serveur local : WAMP, XAMPP, EasyPHP, Laragon ou équivalent
- Navigateur moderne

---

## Base de données

### Création de la base

```sql
CREATE DATABASE ES_bd CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
USE ES_bd;
```

### Création des tables

```sql
CREATE TABLE users (
  Id_user INT AUTO_INCREMENT PRIMARY KEY,
  login VARCHAR(50) NOT NULL,
  mot_de_passe VARCHAR(255) NOT NULL
) CHARACTER SET utf8mb4;

CREATE TABLE eleves (
  Id_eleve INT AUTO_INCREMENT PRIMARY KEY,
  matricule VARCHAR(20) NOT NULL,
  nom VARCHAR(50) NOT NULL,
  prenom VARCHAR(50) NOT NULL,
  date_naissance DATE NOT NULL,
  sexe VARCHAR(10) NOT NULL,
  classe VARCHAR(10) NOT NULL
) CHARACTER SET utf8mb4;

CREATE TABLE note (
  Id_notes INT AUTO_INCREMENT PRIMARY KEY,
  eleve_id INT NOT NULL,
  trimestre VARCHAR(20) NOT NULL,
  maths DECIMAL(5,2) NOT NULL,
  communication_lecture DECIMAL(5,2) NOT NULL,
  ES DECIMAL(5,2) NOT NULL,
  moyenne DECIMAL(5,2) NOT NULL,
  FOREIGN KEY (eleve_id) REFERENCES eleves(Id_eleve)
) CHARACTER SET utf8mb4;
```

### Utilisateur de test

```sql
INSERT INTO users (login, mot_de_passe) VALUES ('admin', 'admin1234');
```

> Remarque : la version actuelle stocke les mots de passe en clair. En production, utilisez `password_hash()` / `password_verify()`.

### Exemples d'élèves

```sql
INSERT INTO eleves (matricule, nom, prenom, date_naissance, sexe, classe) VALUES
('ES-25001', 'HODJO', 'Rachelle', '2026-03-03', 'Féminin', 'CM2'),
('ES-25002', 'HOUE', 'Jean', '2026-03-03', 'Masculin', 'CM1'),
('ES-25003', 'OHO', 'Rachelle', '2026-03-03', 'Féminin', 'CM2'),
('ES-25004', 'HOUENOU', 'Adèle', '2026-03-03', 'Féminin', 'CM1');
```

---

## Connexion MySQL

Dans chaque page PHP, configurez les variables suivantes :

```php
$serveur = "localhost";
$utilisateur = "root";
$mot_de_passe = "";
$base = "ES_bd";
```

Si le serveur, l'utilisateur ou le nom de base diffèrent, adaptez ces valeurs dans :

- `connexion.php`
- `accueil.php`
- `eleve.php`
- `note.php`
- `resultats.php`

---

## Description des pages

### `connexion.php`

- Démarre la session.
- Se connecte à MySQL.
- Vérifie le couple `login` / `mot_de_passe`.
- Enregistre les informations en session si la connexion réussit.
- Redirige vers `accueil.php`.
- Affiche un message d'erreur en cas d'échec.

### `accueil.php`

- Vérifie la présence d'une session.
- Affiche les statistiques suivantes :
  - nombre d'élèves,
  - nombre de notes,
  - nombre de classes.
- Affiche la liste des élèves avec : matricule, nom complet, classe, sexe et date de naissance.

### `eleve.php`

- Vérifie la session.
- Lit le dernier matricule enregistré.
- Génère un nouveau matricule au format `ES-AANNN`.
- Propose le formulaire d'inscription : nom, prénom, date de naissance, sexe, classe.
- Enregistre l'élève dans la table `eleves`.

### `note.php`

- Vérifie la session.
- Charge la liste des élèves.
- Propose un formulaire de saisie des notes.
- Calcule la moyenne côté serveur.
- Enregistre les notes et la moyenne dans la table `note`.
- Affiche un message de confirmation.
- Affiche également un calcul de moyenne instantané côté client.

### `resultats.php`

- Vérifie la session.
- Recherche l'élève par `matricule`.
- Affiche la dernière note trouvée.
- Calcule l'appréciation à partir de la moyenne.
- Affiche un message si l'élève n'existe pas.

---

## Couleurs du site

Palette principale : thème sombre avec accents jaune-or et vert foncé.

| Élément | Couleur |
|---|---|
| Fond général | `#1a1a1a` |
| Texte principal | `#ffffff` |
| Menu latéral / entête | `#2e7d32` |
| Boutons / accents | `#fdd835` |
| Bouton actif | `#c9b830` |
| Survol menu | `#256528` |
| Sections secondaires | `#2b2b2b` |
| Cartes de notes | `#3a3a3a` |
| Fond des champs de formulaire | `#ffffff` |
| Texte des champs | `#000000` |

---

## Comment coder le site

### Étape 1 : Préparer l'environnement

1. Démarrez Apache et MySQL.
2. Placez le dossier du projet dans le répertoire racine du serveur.
3. Ouvrez `http://localhost/connexion.php`.

### Étape 2 : Créer la base et les tables

1. Ouvrez phpMyAdmin ou un client MySQL.
2. Exécutez les requêtes SQL de création de base et de tables.
3. Insérez un compte de test et des élèves.

### Étape 3 : Écrire `connexion.php`

1. Ajouter `session_start()`.
2. Se connecter à MySQL.
3. Vérifier l'identifiant et le mot de passe.
4. Gérer la redirection en cas de succès.
5. Afficher un message d'erreur en cas d'échec.

### Étape 4 : Écrire `accueil.php`

1. Vérifier la session.
2. Récupérer les statistiques.
3. Afficher le tableau de bord.
4. Lister les élèves.
5. Ajouter la navigation latérale.

### Étape 5 : Écrire `eleve.php`

1. Vérifier la session.
2. Générer le matricule.
3. Créer le formulaire d'inscription.
4. Enregistrer l'élève.

### Étape 6 : Écrire `note.php`

1. Vérifier la session.
2. Charger les élèves.
3. Proposer le formulaire de notes.
4. Calculer la moyenne.
5. Enregistrer les notes.

### Étape 7 : Écrire `resultats.php`

1. Vérifier la session.
2. Rechercher l'élève par matricule.
3. Afficher la moyenne et l'appréciation.

### Étape 8 : Styliser avec `css/style.css`

1. Définir une palette de couleurs cohérente.
2. Soigner les formulaires, boutons et tableaux.
3. Tester le rendu dans le navigateur.

---

## Bonnes pratiques

- Ne stockez pas les mots de passe en clair.
- Utilisez des requêtes préparées pour éviter les injections SQL.
- Centralisez la connexion MySQL avec un fichier `config.php` ou `db.php`.
- Ajoutez un `logout.php` pour fermer proprement la session.

---

## Améliorations possibles

- Ajouter une page de déconnexion.
- Autoriser la modification et la suppression d'élèves.
- Afficher l'historique des notes pour chaque élève.
- Ajouter plusieurs rôles utilisateurs.
- Ajouter une validation de formulaire côté serveur.

---

## Lancement du site

1. Ouvrez un navigateur.
2. Accédez à : `http://localhost/connexion.php`
3. Connectez-vous avec l'utilisateur créé.
4. Utilisez le menu pour naviguer entre :
   - `Accueil`
   - `Elèves`
   - `Notes`
   - `Résultat`

> Ce README fournit un guide complet pour installer, comprendre et développer le site de gestion scolaire.
