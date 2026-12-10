# StudyHub — Phase 1 (Déploiement statique Netlify)

## Déploiement rapide sur Netlify
1. Allez sur https://app.netlify.com/drop
2. Glissez-déposez le dossier `studyhub-netlify` (ou connectez ce dépôt GitHub).
3. Le site est en ligne en HTTPS.

## Important (Architecture & Sécurité)
- Cette version est un **prototype Phase 1 purement front-end** avec données fictives stockées localement dans le navigateur (`localStorage`).
- Netlify héberge uniquement des fichiers statiques (et des fonctions serverless) : il ne peut pas exécuter Django + PostgreSQL directement.
- Pour la Phase 2 (authentification réelle, hachage de mots de passe, rôles Apprenant/Modérateur/Admin, stockage PDF sécurisé) :
  - Option A : Garder Netlify pour le front-end et connecter **Supabase** (Auth + PostgreSQL + Storage).
  - Option B : Déployer **Django + PostgreSQL** sur Render, Railway ou PythonAnywhere.
