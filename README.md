# CongoBrick — Investir dans le futur

Plateforme d'annonces immobilières pour la République du Congo : recherche de biens, publication d'annonces avec photos, likes, messagerie avec l'équipe et espace administration.

## Fichiers

- `index.html` : le site complet (HTML, CSS et JavaScript, logo intégré)

## Mettre le site en ligne avec GitHub Pages

1. Ajoutez `index.html` à la racine du dépôt (**Add file** → **Upload files**), puis **Commit changes**.
2. Ouvrez **Settings** → **Pages**.
3. Dans **Build and deployment**, choisissez **Deploy from a branch**.
4. Sélectionnez la branche **main** et le dossier **/ (root)**, puis **Save**.
5. Après une ou deux minutes, le site est disponible à l'adresse `https://VOTRE-NOM.github.io/NOM-DU-DEPOT/`.

## Fonctions

- Mode clair / sombre (bouton lune/soleil dans l'en-tête, choix mémorisé)
- Onglet **Messages** dédié, avec réponses rapides et badge de messages non lus
- Connexion Administration toujours accessible depuis Connexion / Compte
- Numéros congolais : préfixe `+242` prérempli et format uniformisé

## Remarque

Les annonces, comptes, messages, photos, équipe et identifiants d'administration sont enregistrés dans le navigateur de chaque appareil (`localStorage`). Les données ne sont pas partagées entre appareils : une base de données et une authentification côté serveur seront nécessaires pour une mise en production sécurisée.

Contact : congobrick12@gmail.com
