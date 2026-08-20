# Programme Major de Promo — PWA

Contenu :
- index.html : application
- manifest.json : identité de l'application
- service-worker.js : cache / fonctionnement hors connexion
- icon-192.png et icon-512.png : icônes Android
- icon.svg : icône source

## Installation sur Android / Chrome
1. Héberger ce dossier sur une URL HTTPS (GitHub Pages, Netlify, etc.) — le même hébergement que la dernière fois si tu en as déjà un. Remplace juste les fichiers : le lien ne change pas.
2. Ouvrir l'URL dans Chrome sur le téléphone.
3. Menu ⋮ → « Ajouter à l'écran d'accueil » ou « Installer l'application ».
4. L'application s'ouvrira ensuite en mode autonome.

Les données restent dans le stockage local du navigateur/appareil.

## Nouveautés de cette version
- Mise en page pleine largeur (téléphone comme desktop).
- Onglet "QCM" : scores, réussite par UE, chapitres faibles, erreurs récurrentes, journal.
- Sauvegarde (onglet Aujourd'hui, tout en bas) : export/import JSON de toutes les données.
- "NEXT ACTION" : tout en haut de l'onglet Aujourd'hui, une carte unique te dit quoi faire maintenant,
  par ordre de priorité : révisions en retard (les plus anciennes d'abord), chapitres QCM faibles
  (<70%), puis révisions dues aujourd'hui. Bouton "Marquer fait" pour valider une révision directement
  (ça coche le jalon et enregistre la révision dans le Suivi), ou "Autre suggestion" pour voir la
  suivante. Si rien n'est urgent, la carte le dit clairement.

## Rappel sur la gestion des retards
Le "système anti-retard" existe de façon transversale : le Suivi Cours détecte les révisions en 
retard/dues, le Dashboard et le Next Action les affichent en priorité, et le Planning les place en 
premier dans le planning du jour.
