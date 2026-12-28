# LIFE OS PWA — version 0.2.1

PWA mobile-first, installable sur Android et utilisable hors connexion après une première ouverture en ligne réussie.

## Fonctions
- Tableau de bord avec progression quotidienne et niveau XP.
- Tâches avec date, catégorie, priorité et validation.
- Habitudes quotidiennes.
- Objectifs et progression.
- Revenus, dépenses et solde de suivi en Ariary.
- Profil, pseudo, badges de démonstration.
- Aperçu local de LIFE CIRCLE (les invitations et défis synchronisés demandent encore un backend).
- Export et restauration JSON.
- Service worker avec cache des ressources locales et page d'accueil hors connexion.
- Manifest et icônes PNG pour l'installation Android.

## Publication GitHub Pages
1. Décompresser l'archive.
2. Envoyer **le contenu** du dossier `LIFE_OS_PWA` à la racine du dépôt GitHub (index.html doit être à la racine).
3. Dans Settings → Pages : Deploy from a branch, `main`, `/ (root)`.
4. Attendre le déploiement puis ouvrir le site avec Chrome en HTTPS.
5. Laisser le site finir son premier chargement. Le service worker doit s'installer.
6. Installer depuis le menu Chrome ou le bouton « Installer » lorsqu'il apparaît.
7. Pour vérifier le hors connexion, ouvrir l'application une fois, puis activer le mode avion et relancer LIFE OS.

## Important
Le premier chargement doit être effectué avec Internet. Après cela, les fichiers de l'application sont mis en cache et l'interface ainsi que les données locales restent accessibles hors connexion. Les données sont conservées dans le stockage du navigateur sur cet appareil ; exporter régulièrement une sauvegarde JSON. Ne pas effacer les données du site si tu veux les garder.

LIFE CIRCLE n'est pas encore connecté à un serveur : création de comptes e-mail, pseudo unique en ligne, invitations, synchronisation entre amis, défis coopératifs/compétitifs et confidentialité partagée seront ajoutés avec un backend sécurisé.


## Correctif 0.2.1
Cette version répare les anciennes données locales mal formées avant le rendu et affiche un écran de récupération plutôt qu’un écran vide si une erreur JavaScript survient. Le cache du service worker est passé en v3 pour forcer le renouvellement des ressources.
