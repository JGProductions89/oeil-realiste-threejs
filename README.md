# Œil humain ultra-réaliste — Three.js

Rendu temps réel d'un œil humain avec [Three.js](https://threejs.org/) et WebGL. Sclère, iris, pupille et cornée sont générés **100 % procéduralement** au chargement (aucune image externe) : textures dessinées sur canvas, géométries paramétriques et éclairage studio PMREM.

![Aperçu du rendu](assets/screenshot.png)

## ✨ Fonctionnalités

- **Sclère veinée** : texture équirectangulaire 2048×1024 avec marbrures de la conjonctive, vaisseaux sanguins ramifiés (marche aléatoire récursive) et capillaires fins convergent vers le limbe.
- **Iris fibreux procédural** : 5 palettes (Bleu-gris, Azur, Vert, Noisette, Ambre) avec stroma fibrillaire, cryptes, collerette pupillaire, taches ambrées et anneau limbique sombre.
- **Pupille vivante** : dilatation/rétraction liée au curseur de lumière, hippus (oscillation naturelle) et réponse à l'exposition.
- **Cornée réfractive** : profil bombé (arc de cercle R ≈ 7,8 mm) en `MeshPhysicalMaterial` avec transmission, IOR 1,32 et clearcoat — reflets humides crédibles.
- **Éclairage studio PMREM** : softboxes (key chaude, fill froide, rim, bande zénithale, rebond) générés dans une scène dédiée.
- **Interaction naturelle** : l'œil suit le curseur avec un ressort légèrement sous-amorti (saccades avec dépassement), errance et micro-saccades quand la souris est inactive.
- **UI responsive** : panneau de contrôle (luminosité, choix de l'iris, plein écran), repères d'aide, mise en page adaptée au mobile.

## 🎮 Contrôles

| Action | Commande |
|---|---|
| Orbiter | Glisser (souris / tactile) |
| Zoomer | Molette |
| Suivre le curseur | Automatique (mouvement de la souris) |
| Plein écran | Touche **F** ou bouton « Plein écran » |
| Luminosité de la scène | Curseur « Lumière » (dilate la pupille) |
| Couleur de l'iris | Pastilles de la palette (5 couleurs) |

## 🚀 Lancement

Aucun build, aucune dépendance à installer : ouvrez simplement `index.html` dans un navigateur moderne.

- **En local** : double-cliquez sur `index.html` ou servez le dossier :
  ```bash
  python3 -m http.server 8000
  # puis http://localhost:8000
  ```
- **Dépendance à distance** : Three.js 0.160 est chargé via import map depuis le CDN jsDelivr (jsdelivr). Une connexion internet est requise au premier chargement.

## 🧰 Technologies

- [Three.js](https://threejs.org/) 0.160 (module ES + import map) — rendu WebGL, `OrbitControls`, `MeshPhysicalMaterial`, `PMREMGenerator`
- Canvas 2D pour la génération des textures (sclère, iris, fond interne)
- RNG déterministe (mulberry32) pour des textures reproductibles
- HTML/CSS vanilla, sans framework

## 📁 Structure

```
.
├── index.html            # Application complète (rendu, UI, logique)
├── assets/
│   └── screenshot.png    # Capture d'écran du rendu
└── README.md
```

## 🌐 Compatibilité

Navigateurs récents avec WebGL 2 activé (Chrome, Firefox, Edge, Safari). En cas d'absence de WebGL ou d'échec de chargement du CDN, un message d'erreur explicite s'affiche à l'écran.
