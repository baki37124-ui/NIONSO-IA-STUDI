# NIONSO IA Studio — Android

Projet React/Vite + serveur Express, préparé pour produire un APK Android avec Capacitor et GitHub Actions.

## À savoir
- L'APK embarque l'interface web.
- Le serveur Express doit être déployé séparément sur un hébergement Node.js avec HTTPS et stockage persistant pour `data/nionso.sqlite`.
- Les clés IA, secrets de session et identifiants de paiement restent exclusivement côté serveur. Ne jamais les mettre dans l'application Android ni dans une variable `VITE_*`.

Consultez `ANDROID-DEMARRAGE-FR.md` pour les étapes de déploiement et de compilation.
