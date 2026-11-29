# Page Link-in-Bio LMLa Radio (`05_Site_LinkInBio/`)

- **Site en ligne (GitHub Pages) :** https://les-doubles-a.github.io/lmlaradio/
- **Dépôt GitHub :** https://github.com/Les-Doubles-A/lmlaradio.git

## Fichiers du site
- `index.html` : page principale (logo 5 ondes, encart Prochain Live, liens Twitch / Radio Éducation / Instagram, bouton de partage, balises OpenGraph).
- `favicon.svg` : icône d'onglet navigateur.
- `og-image.png` : aperçu visuel lors du partage du lien sur Instagram, Discord, WhatsApp ou l'ENT.

## 1. Modifier les liens ou le prochain live
Ouvrez **`index.html`** dans VS Code (ou le Bloc-notes) et éditez simplement les deux blocs en bas du fichier :
- **`const NEXT_SHOW = { ... }`** : titre, date/heure et date d'expiration automatique (`expiresAt`) de la prochaine émission (ou `enabled: false` pour masquer l'encart).
- **`const LINKS = [ ... ]`** : liste des boutons (Twitch, Radio Éducation / Saooti, Instagram, etc.).

## 2. Publier une mise à jour sur GitHub Pages
Depuis le dossier `05_Site_LinkInBio` :
```powershell
git add .
git commit -m "Mise a jour Link-in-Bio"
git push origin main
```
GitHub Pages met à jour automatiquement **https://les-doubles-a.github.io/lmlaradio/** en ~1 minute.
