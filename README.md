# LIFE OS PWA

Progressive Web App personnelle en français, avec interface Dark Premium.

## Fonctionnalités de cette première version
- Tableau de bord et résumé des finances
- Gestion locale des tâches
- Revenus et dépenses en Ariary
- Calendrier et événements
- Objectifs avec progression
- Liste de courses
- Journal personnel
- Statistiques calculées depuis les données saisies
- Assistant local à règles simples
- Export et import de sauvegarde JSON
- Manifest PWA et service worker pour cache hors ligne

## Lancer en local
Une PWA doit être servie depuis `localhost` ou un hébergement HTTPS (pas directement en ouvrant `index.html` en `file://`).

Avec Python :
```bash
python -m http.server 8080
```
Puis ouvrir `http://localhost:8080`.

## Installer sur Android
1. Déployer le dossier sur un hébergement HTTPS (par exemple GitHub Pages).
2. Ouvrir l'adresse dans Chrome Android.
3. Menu ⋮ > Installer l'application (ou Ajouter à l'écran d'accueil).
4. Lancer LIFE OS depuis l'icône installée.

## Limites connues
- Les données sont stockées dans le navigateur via localStorage : elles restent sur cet appareil et ce profil de navigateur. Exporter régulièrement une sauvegarde JSON.
- Les notifications ne sont pas encore des rappels planifiés persistants. Cette version demande l'autorisation du navigateur, mais les rappels en arrière-plan seront ajoutés dans une prochaine phase.
- L'assistant est local et basé sur des règles, pas une IA générative.
- Le cache hors ligne prend effet après la première visite réussie en ligne sur l'hébergement HTTPS.
