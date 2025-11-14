# 🔐 Configuration OAuth pour Scroll Meter

## ⚠️ IMPORTANT : Vous n'avez PAS besoin de payer pour un domaine !

Ce guide vous montre comment héberger gratuitement les pages de callback OAuth.

---

## 📋 Étape 1 : Héberger les pages de callback (GRATUIT)

### Option A : GitHub Pages (Recommandé - 100% Gratuit)

1. **Créer un nouveau repository GitHub**
   - Allez sur https://github.com/new
   - Nom du repo : `scrollmeter-oauth` (ou n'importe quel nom)
   - Cochez "Public"
   - Cliquez "Create repository"

2. **Uploader les fichiers HTML**
   - Uploadez ces 3 fichiers dans le repo :
     - `tiktok-callback.html`
     - `instagram-callback.html`
     - `oauth-callback.html` (optionnel)

3. **Activer GitHub Pages**
   - Allez dans Settings → Pages
   - Source : "Deploy from a branch"
   - Branch : `main` / `root`
   - Cliquez "Save"

4. **Votre URL sera** : `https://VOTRE-USERNAME.github.io/scrollmeter-oauth/`

### Option B : Vercel (Alternative gratuite)

1. Allez sur https://vercel.com
2. Créez un compte gratuit
3. Importez les fichiers HTML
4. Vous obtiendrez une URL comme : `https://scrollmeter-oauth.vercel.app/`

### Option C : Netlify Drop (Le plus simple)

1. Allez sur https://app.netlify.com/drop
2. Glissez-déposez les 3 fichiers HTML
3. Vous obtiendrez une URL comme : `https://random-name.netlify.app/`

---

## 🔧 Étape 2 : Configurer TikTok

1. **Allez sur TikTok for Developers**
   - https://developers.tiktok.com/apps/

2. **Créez une nouvelle app**
   - Cliquez "Create an app"
   - Remplissez les informations de base
   - App Type : **Consumer**

3. **Configurez OAuth**
   - Dans "Login Kit" → "Redirect URLs"
   - Ajoutez : `https://VOTRE-URL.github.io/scrollmeter-oauth/tiktok-callback.html`
   - Ajoutez aussi : `scrollmeter://tiktok/callback` (pour iOS)

4. **Activez les scopes**
   - `user.info.basic`
   - `video.list` (optionnel)

5. **Récupérez vos credentials**
   - Client Key
   - Client Secret

---

## 📸 Étape 3 : Configurer Instagram/Facebook

1. **Créez une app Facebook**
   - https://developers.facebook.com/apps/create/

2. **Ajoutez Instagram Basic Display**
   - Dans le dashboard → "Add Product"
   - Choisissez "Instagram Basic Display"

3. **Configurez OAuth Redirect URIs**
   - Dans Instagram Basic Display → Settings
   - **Valid OAuth Redirect URIs** :
     ```
     https://VOTRE-URL.github.io/scrollmeter-oauth/instagram-callback.html
     ```
   - Ajoutez aussi :
     ```
     scrollmeter://instagram/callback
     ```

4. **Créez un Instagram App**
   - Allez dans "Basic Display" → "Create New App"
   - Remplissez les informations

5. **Récupérez vos credentials**
   - Instagram App ID
   - Instagram App Secret

---

## 📝 Étape 4 : Mettre à jour le code Swift

Une fois que vous avez vos URLs hébergées et vos credentials :

### 1. Mettre à jour `Secrets.swift`

```swift
struct Secrets {
    // TikTok Credentials
    static let tiktokClientKey = "VOTRE_TIKTOK_CLIENT_KEY"
    static let tiktokClientSecret = "VOTRE_TIKTOK_CLIENT_SECRET"

    // Instagram/Facebook Credentials
    static let facebookAppId = "VOTRE_INSTAGRAM_APP_ID"
    static let facebookAppSecret = "VOTRE_INSTAGRAM_APP_SECRET"
}
```

### 2. Mettre à jour `AuthenticationManager.swift`

Remplacez les redirect URIs :

```swift
struct TikTokConfig {
    static let clientKey = Secrets.tiktokClientKey
    static let clientSecret = Secrets.tiktokClientSecret
    static let redirectUri = "https://VOTRE-URL.github.io/scrollmeter-oauth/tiktok-callback.html"
}

struct InstagramConfig {
    static let clientId = Secrets.facebookAppId
    static let clientSecret = Secrets.facebookAppSecret
    static let redirectUri = "https://VOTRE-URL.github.io/scrollmeter-oauth/instagram-callback.html"
}
```

---

## ✅ Étape 5 : Tester

1. **Build et lancez l'app** sur votre iPhone
2. **Cliquez sur "Continue with TikTok"** ou Instagram
3. **Autorisez l'app** sur TikTok/Instagram
4. **Vous serez redirigé** vers la page de callback
5. **L'app devrait s'ouvrir** automatiquement

---

## 🐛 Dépannage

### Erreur "redirect_uri invalid"
- Vérifiez que l'URL dans le code correspond EXACTEMENT à celle configurée dans TikTok/Facebook
- Les URLs doivent commencer par `https://`

### Erreur "client_key invalid"
- Vérifiez que vous avez copié le bon Client Key depuis le dashboard
- Assurez-vous que l'app est en mode "Production" et non "Development"

### L'app ne s'ouvre pas après l'autorisation
- Vérifiez que `Info.plist` contient bien le URL scheme `scrollmeter`
- Vérifiez que le fichier `Info.plist` est bien ajouté au projet Xcode

### "This form has 4 errors"
- Vous essayez probablement de valider un URL scheme (`scrollmeter://`)
- Utilisez plutôt une vraie URL HTTPS (`https://...`)

---

## 💡 Résumé

✅ **GRATUIT** : Hébergement sur GitHub Pages / Vercel / Netlify
✅ **GRATUIT** : Apps TikTok et Facebook en mode développement
✅ **AUCUN PAIEMENT** requis pour faire fonctionner l'OAuth

Le seul coût éventuel serait si vous voulez un domaine personnalisé (scrollmeter.com), mais ce n'est **PAS nécessaire** !

---

## 📞 Support

Si vous rencontrez des problèmes, vérifiez :
1. Les URLs sont EXACTEMENT les mêmes dans le code et dans les dashboards
2. Les credentials sont corrects dans `Secrets.swift`
3. Le fichier `Info.plist` est ajouté au projet Xcode
4. Les pages HTML sont bien accessibles (testez dans un navigateur)
