# Ma Vidéo — Site prêt à héberger

## 📁 Structure
```
ma-video-site/
├── index.html
├── css/style.css
├── js/script.js
└── videos/
    └── METTRE_TA_VIDEO_ICI.txt   ← remplace par ta vidéo "ma-video.mp4"
```

## ✅ Étapes pour l'utiliser

1. **Ajoute ta vidéo**
   Place ton fichier vidéo dans le dossier `videos/` et renomme-le
   `ma-video.mp4` (ou modifie le nom dans `index.html`, ligne `<source src=...>`).

2. **Teste en local**
   Ouvre simplement `index.html` dans ton navigateur pour vérifier que
   tout fonctionne avant de mettre en ligne.

## 🚀 Héberger sur GitHub Pages (gratuit)

1. Crée un compte sur [github.com](https://github.com) si tu n'en as pas.
2. Crée un nouveau dépôt (repository), par exemple nommé `ma-video-site`.
3. Mets tous les fichiers de ce dossier (`index.html`, `css/`, `js/`, `videos/`)
   dans ce dépôt :
   - soit en les glissant-déposant sur la page du dépôt GitHub (bouton
     **"Add file" → "Upload files"**),
   - soit en ligne de commande :
     ```
     git init
     git add .
     git commit -m "Premier envoi de mon site vidéo"
     git branch -M main
     git remote add origin https://github.com/TON-PSEUDO/ma-video-site.git
     git push -u origin main
     ```
4. Une fois les fichiers en ligne, va dans **Settings → Pages** du dépôt.
5. Dans "Branch", choisis `main` et le dossier `/ (root)`, puis clique sur **Save**.
6. Après une minute ou deux, ton site sera visible à l'adresse :
   ```
   https://TON-PSEUDO.github.io/ma-video-site/
   ```
7. Partage ce lien avec qui tu veux 🎉

## ⚠️ À savoir sur la taille de la vidéo
GitHub n'aime pas les gros fichiers (limite stricte de 100 Mo par fichier).
Si ta vidéo est lourde :
- compresse-la (HandBrake, format H.264/mp4, résolution plus basse),
- ou héberge-la sur YouTube/Vimeo et remplace la balise `<video>` dans
  `index.html` par une balise `<iframe>` d'intégration (YouTube te la
  fournit via le bouton "Partager → Intégrer").
