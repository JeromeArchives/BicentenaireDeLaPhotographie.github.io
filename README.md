# Bicentenaire de la photographie – Archives d’Antibes Juan-les-Pins

Site statique (un seul fichier `index.html`) : exposition du bicentenaire de la photographie, en anglais, français et italien.

## Mise en ligne avec GitHub Pages

1. Crée un dépôt GitHub (par exemple `bicentenaire-photographie`), public.
2. Envoie-y les fichiers de ce dossier : `index.html`, `.nojekyll` et `README.md` (bouton **Add file → Upload files**).
3. Va dans **Settings → Pages**.
4. Dans **Build and deployment**, choisis **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
5. Après une à deux minutes, le site est disponible sur `https://<ton-pseudo>.github.io/<nom-du-depot>/`.

## À savoir

- Les photos et le logo sont intégrés dans `index.html` (environ 2,7 Mo). Aucun autre fichier n’est nécessaire.
- La 3D (section « vol dans les archives ») charge la bibliothèque three.js depuis cdnjs, et le titre utilise la police Bebas Neue de Google Fonts. Une connexion internet est donc nécessaire pour ces deux éléments.
- La langue (EN / FR / IT) et le thème clair/sombre sont mémorisés dans le navigateur du visiteur.
- Pour un nom de domaine personnalisé, ajoute-le dans **Settings → Pages → Custom domain**.
