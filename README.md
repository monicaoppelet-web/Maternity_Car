MaterniteCare – Plateforme de Suivi Obstétrical et de Gestion Hospitalière

1. Présentation du projet

MaterniteCare est une application web Full-Stack et mobile dédiée au suivi obstétrical et à la gestion opérationnelle d'un centre de maternité.

La plateforme permet :

- Aux patientes de consulter leurs rendez-vous, suivre leur dossier médical et déposer des documents médicaux en toute confidentialité.
- Au personnel médical (sages-femmes, gynécologues, pédiatres et infirmiers) de gérer les admissions, assurer le suivi clinique et coordonner les soins.

L'objectif principal est de garantir un accès rapide, sécurisé et intuitif aux informations médicales tout en respectant la confidentialité des données de santé.

---

2. Objectifs fonctionnels

Espace Patiente

- Consultation des rendez-vous prénataux
- Accès aux ordonnances et rappels de vaccination
- Dépôt sécurisé des documents médicaux
- Génération d'un code de suivi confidentiel
- Consultation des informations liées à la grossesse

Espace Personnel Médical

- Authentification sécurisée des soignants
- Gestion des admissions
- Consultation des dossiers patients
- Suivi des constantes vitales
- Gestion des partogrammes
- Attribution des lits
- Suivi des accouchements
- Gestion des nouveau-nés
- Classification des patientes selon le niveau de risque

---

3. Architecture du projet

MaterniteCare/
│
├── frontend/
│   ├── assets/
│   ├── css/
│   ├── js/
│   ├── pages/
│   └── index.html
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── migrations/
│   ├── seeders/
│   └── app.js
│
├── database/
│   ├── MCD.png
│   ├── MPD.png
│   └── MaterniteCare.mdj
│
├── docs/
│   └── API.md
│
└── README.md

---

4. Stack technique

Frontend

- HTML5
- CSS3
- Tailwind CSS
- JavaScript Vanilla

Backend

- Node.js
- Express.js

Base de données

- PostgreSQL

Outils complémentaires

- Postman
- Git & GitHub
- StarUML
- Render / Railway
- GitHub Pages

---

5. Modèle de données

Principales entités

- Workspace
- Utilisateur
- Patiente
- Admission
- Consultation prénatale
- Accouchement
- Nouveau-né
- Lit
- Document médical
- Symptôme
- Vaccination
- Partogramme

Relations principales

- Un workspace possède plusieurs utilisateurs.
- Un workspace gère plusieurs patientes.
- Une patiente peut avoir plusieurs admissions.
- Une admission peut générer un accouchement.
- Un accouchement peut concerner plusieurs nouveau-nés.
- Une patiente peut déposer plusieurs documents médicaux.
- Un utilisateur peut prendre en charge plusieurs patientes.

---

6. Sécurité

Les données manipulées par MaterniteCare sont des données médicales sensibles.

Les mesures suivantes ont été implémentées :

- Authentification par jeton sécurisé (JWT)
- Hachage des mots de passe avec bcrypt
- Contrôle d'accès par rôles
- Validation des entrées utilisateur
- Protection contre les injections SQL
- Protection contre les attaques XSS
- Limitation des requêtes (Rate Limiting)
- Validation stricte des fichiers téléversés
- Vérification du type MIME
- Autorisation des formats : PDF, PNG, JPEG
- Stockage sécurisé des fichiers
- Variables sensibles dans un fichier ".env"

---

7. Gestion des statuts

Statut d'admission

Statut| Couleur
Travail actif / Urgence| 🔴 Rouge
Observation| 🔵 Bleu
Sortie autorisée| 🟢 Vert

Niveau de risque obstétrical

Niveau| Couleur
Haut risque| 🔴 Rouge
Surveillance modérée| 🟠 Orange
Risque normal| ⚪ Gris

---

8. Fonctionnalités avancées

- Recherche multicritère des patientes
- Corrélation des symptômes
- Recherche par numéro de lot de vaccin
- Détection des patientes à risque
- Tableau de bord dynamique
- Gestion des patientes critiques via localStorage
- Notifications visuelles prioritaires

---

9. API REST

Authentification

POST /api/auth/login
POST /api/auth/register

Workspaces

GET /api/workspaces
GET /api/workspaces/:id

Patientes

GET /api/patients
GET /api/patients/:id
POST /api/patients
PUT /api/patients/:id
DELETE /api/patients/:id

Admissions

GET /api/admissions
POST /api/admissions
PUT /api/admissions/:id

Documents médicaux

POST /api/uploads
GET /api/documents/:id

---
10. Installation du projet

Cloner le dépôt

git clone https://github.com/votre-utilisateur/maternitecare.git
cd maternitecare

Backend

cd backend
npm install

Créer un fichier ".env" :

PORT=5000

DB_HOST=localhost
DB_PORT=5432
DB_NAME=maternitecare
DB_USER=postgres
DB_PASSWORD=votre_mot_de_passe

JWT_SECRET=votre_cle_secrete

Lancer les migrations :

npm run migrate

Insérer les données de test :

npm run seed

Démarrer le serveur :

npm run dev

Frontend

Ouvrir le dossier "frontend" avec Visual Studio Code puis lancer l'application avec Live Server.

---

11.Jeux de données

Le projet inclut des données fictives réalistes :

- Grossesses gémellaires
- Cas de pré-éclampsie
- Accouchements par voie basse
- Césariennes
- Suivis post-partum
- Admissions d'urgence

---

12 Déploiement

Frontend

- GitHub Pages

Backend

- Render
- Railway

Base de données

- PostgreSQL hébergé dans le cloud

---

13. Livrables

- Code source Frontend
- Code source Backend
- Script SQL PostgreSQL
- Diagrammes MCD et MPD
- Fichier StarUML
- Documentation API
- README.md
- Historique Git (minimum 10 commits)
- Vidéo de démonstration

---

14. Équipe projet

Maîtrise d'Ouvrage (MOA)

Représentant du centre de maternité.

Maîtrise d'Œuvre (MOE)

Étudiants développeurs responsables de :

- L'analyse
- La modélisation
- Le développement
- Les tests
- Le déploiement

---

📄15. Licence

Projet académique réalisé dans le cadre d'une formation en développement Full-Stack.

Toute utilisation commerciale est interdite sans autorisation préalable.
