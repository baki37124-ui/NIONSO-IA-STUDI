# NIONSO IA Studio — Guide Android (français)

## Ce qui est déjà préparé
- Application React/Vite conservée.
- Capacitor 7 configuré (`com.himara.nionso`, nom affiché « NIONSO IA Studio »).
- Plateforme Android Capacitor déclarée comme dépendance.
- Les appels API du client passent par `VITE_API_BASE_URL` ; sans cette variable, ils restent sur le même domaine en version web.
- CORS du serveur préparé pour `https://localhost` et `capacitor://localhost`.
- Workflow GitHub Actions `.github/workflows/android-apk.yml` qui construit un APK de test et le publie comme artefact.

## Étape obligatoire avant compilation
NIONSO n'est pas seulement une interface : il possède un serveur Express (`server.ts`) qui gère les routes API. L'APK seul ne peut pas exécuter ce serveur. Il faut donc déployer le serveur séparément sur un hébergement compatible Node.js.

L'hébergement doit fournir :
1. Une URL HTTPS publique.
2. Un processus Node.js qui exécute `npm install` puis `npm start`.
3. Un stockage persistant pour `data/nionso.sqlite` (le disque local éphémère d'un hébergement gratuit ne suffit pas).
4. Les variables secrètes nécessaires côté serveur : au minimum `SESSION_SECRET` et la clé du fournisseur IA choisi. Ajouter les paramètres e-mail/paiement uniquement si ces fonctions sont activées.
5. `CORS_ALLOWED_ORIGINS=https://localhost,capacitor://localhost`.

Ne jamais publier un vrai fichier `.env`, une clé API, un mot de passe, une clé de paiement ou `SESSION_SECRET` dans GitHub. Ne jamais mettre ces secrets dans `VITE_*` : les variables Vite sont intégrées au code client.

## Publier le code sur GitHub depuis Android
1. Connectez-vous à https://github.com et créez un dépôt nommé `nionso-ia-studio`.
2. Téléchargez puis décompressez cette archive sur votre téléphone (gestionnaire de fichiers Android).
3. Dans le dépôt GitHub, choisissez **Add file → Upload files** et téléversez le contenu du dossier (pas le dossier ZIP lui-même). Conservez les dossiers `src`, `server`, `public` et `.github`.
4. Validez avec **Commit changes** sur la branche `main`.

## Définir l'URL de l'API
Dans GitHub : **Settings → Secrets and variables → Actions → New repository secret**.
- Nom : `VITE_API_BASE_URL`
- Valeur : l'origine HTTPS du serveur, par exemple `https://api.votre-domaine.com` (sans `/api` à la fin).

## Construire l'APK
1. Ouvrez l'onglet **Actions** du dépôt.
2. Sélectionnez **Build NIONSO Android APK**.
3. Cliquez sur **Run workflow**.
4. Lorsque le travail est terminé avec succès, ouvrez son exécution et téléchargez l'artefact `nionso-ia-studio-debug-apk`.
5. Décompressez l'artefact téléchargé : il contient `app-debug.apk`.
6. Installez cet APK sur Android. Android peut demander d'autoriser temporairement l'installation depuis le navigateur ou le gestionnaire de fichiers.

## Important
- L'APK debug est destiné aux essais. Pour une diffusion publique ou une vente, il faudra créer une version release signée et conserver la clé de signature en lieu sûr.
- Cette archive n'est pas encore un APK compilé.
- La compilation GitHub ne déploie pas le serveur Express.
- Les fonctions IA, comptes, crédits, fichiers et paiements ne fonctionneront pas tant que le serveur et ses variables ne seront pas correctement configurés.
