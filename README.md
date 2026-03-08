# 📺 WebTV Studio — Documentation

**Version Collège · 2026**
Imaginé par Nicolas Maître · Codé par Claude.ai

---

## Présentation

WebTV Studio est une application web autonome (un seul fichier HTML) conçue pour la production vidéo en milieu scolaire. Elle permet aux élèves d'enregistrer, habiller et monter des séquences vidéo directement depuis un navigateur, sans installation.

Compatible **iPad** (Safari iOS 15.4+) et **PC/Mac** (Chrome, Firefox, Edge).

---

## Démarrage rapide

1. Ouvrir le fichier `chromakey-recorder.html` dans un navigateur
2. Autoriser l'accès à la **caméra** et au **microphone** quand demandé
3. Cliquer sur **📷 Démarrer caméra**
4. Configurer les overlays si besoin (onglets Fond / Écran)
5. Cliquer sur **⏺ Enregistrer** — un décompte 3-2-1 se lance
6. Cliquer sur **⏹ Arrêter** pour terminer
7. Le clip apparaît automatiquement dans l'onglet **🎬 Clips**

---

## Interface

L'interface se divise en trois zones :

| Zone | Contenu |
|---|---|
| **Colonne centrale** | Prévisualisation en direct, boutons d'enregistrement, VU-mètre audio |
| **Sidebar droite** | Paramètres organisés en onglets |
| **Header** | Navigation Studio / Prompteur, indicateur REC, bouton thème |

### Onglets de la sidebar

| Onglet | Rôle |
|---|---|
| 📷 **Cam** | Sélection caméra, résolution, FPS, micro, volume, décompte |
| 🟢 **Fond** | Chroma key (fond vert), fond de remplacement, filtres couleur |
| 🎨 **Écran** | Bandeau présentateur, ticker breaking news, logo WebTV |
| 🎬 **Clips** | Liste des enregistrements avec lecture, téléchargement, suppression |
| 💾 **Export** | Format (WebM/MP4), qualité vidéo |

---

## Fonctionnalités

### 🎥 Caméra
- Détection automatique de toutes les sources vidéo disponibles
- Résolutions : HD 720p, Full HD 1080p
- Fréquences : 24, 30 ou 60 fps
- Compatibilité iPad (caméra frontale et arrière)

### 🟢 Chroma Key (fond vert)
- Suppression de fond par couleur configurable
- **Pipette** : cliquer directement sur le canvas pour capturer la couleur exacte
- Réglages fins : seuil, douceur des bords, dé-halo (spill removal)
- Presets couleur : Vert standard, Vert vif, Bleu, Magenta

### 🖼 Fond de remplacement
- 6 dégradés préréglés (Océan, Nuit, Rouge, Nature, Gris bleu, Saphir)
- Import d'image personnalisée (JPEG, PNG)
- Import de vidéo en fond (MP4, WebM) — lecture en boucle

### 🎨 Filtres colorimétriques
8 filtres applicables en temps réel avec réglage d'intensité :
`Aucun · JT · Cinéma · Vintage · Cool · Chaud · Noir & Blanc · Drama`

### 🎙 Audio
- Sélection du microphone indépendante de la caméra
- Réglage du volume d'entrée (0–300 %)
- **VU-mètre** 22 barres avec code couleur (vert → orange → rouge) et niveau en dB
- Suppression d'écho et réduction du bruit automatiques

### ⏱ Décompte 3-2-1
- Animation plein écran avant chaque enregistrement
- Activable/désactivable dans l'onglet Cam

### 📺 Overlays (incrustés dans la vidéo)

#### Bandeau présentateur
- Nom et rôle/émission personnalisables
- Couleur d'accent réglable
- Dégradé de fond dessiné directement sur le canvas

#### Ticker / Breaking News
- Texte défilant en bas d'image
- Étiquette configurable (ex : FLASH, DIRECT, INFO)
- Vitesse, couleur de fond réglables

#### Logo WebTV
- Import d'un fichier image (PNG transparent recommandé)
- Texte "📺 WebTV" utilisé par défaut si aucun logo importé
- Position : 4 coins disponibles
- Taille et opacité réglables

> **Note** : tous les overlays sont dessinés sur le canvas et donc **capturés dans la vidéo enregistrée**.

### 📸 Capture photo
Le bouton **📸 Capture** exporte une image PNG du canvas à tout moment.

---

## Éditeur de clips (Post-production)

Accessible en cliquant sur ▶ dans la liste des clips.

### Fonctionnalités
- **Timeline visuelle** avec miniatures de frames extraites automatiquement
- **Waveform audio** (forme d'onde) pour repérer les silences
- **Navigation image par image** : boutons −1 / +1 frame et sauts de 10 frames
- **Points IN / OUT** : marquer le début et la fin du segment voulu
- **Prévisualisation** du segment sélectionné
- **Téléchargement** de l'enregistrement original

### Timecodes
Les timecodes sont affichés avec précision au 1/10e de seconde : `M:SS.f`

---

## Prompteur

Accessible via l'onglet **📜 Prompteur** dans le header.

- Saisie du texte à lire
- Réglages : vitesse de défilement, taille du texte, couleurs
- Lancement en **plein écran** — idéal pour placer la tablette face caméra
- Boutons Ralentir / Accélérer disponibles pendant la lecture

---

## Thème clair / sombre

Le bouton 🌙 / ☀️ en haut à droite bascule entre les deux thèmes. Le choix est mémorisé dans le navigateur.

---

## Export vidéo

| Paramètre | Options |
|---|---|
| Format | WebM (recommandé, meilleure compatibilité navigateur) · MP4 |
| Qualité | Normale 2.5 Mbps · Haute 5 Mbps · Très haute 10 Mbps |

Les fichiers sont nommés automatiquement : `WebTV_HHhMM.webm`

---

## Compatibilité

| Navigateur | Enregistrement | Chroma Key | Prompteur |
|---|---|---|---|
| Chrome (PC/Mac) | ✅ | ✅ | ✅ |
| Safari iPad (iOS 15.4+) | ✅ | ✅ | ✅ |
| Firefox | ✅ | ✅ | ✅ |
| Edge | ✅ | ✅ | ✅ |
| Safari macOS | ⚠️ WebM uniquement | ✅ | ✅ |

> Sur **iPad**, utiliser Safari. Chrome iOS ne donne pas accès à `captureStream()`.

---

## Conseils d'utilisation en classe

- **Fond vert** : utiliser un tissu ou carton bien éclairé, éviter les reflets. Régler le seuil progressivement (commencer à 80).
- **Éclairage** : éclairer le sujet de face, pas par derrière. Une simple lampe de bureau suffit.
- **Micro** : sur iPad, le micro intégré capte bien à moins de 1 m. Pour les groupes, préférer un micro externe.
- **Format** : WebM est recommandé pour rester dans le navigateur. Pour envoyer à un monteur externe (iMovie, etc.), choisir MP4.
- **Stockage** : les enregistrements sont en mémoire vive — ils disparaissent si la page est rechargée. Télécharger les clips avant de fermer.

---

## Architecture technique

```
chromakey-recorder.html   ← fichier unique, aucune dépendance externe
│
├── CSS                   Variables CSS custom (thème clair/sombre)
├── HTML                  Interface studio + prompteur + éditeur trim
└── JavaScript
    ├── Capture caméra    getUserMedia, contraintes progressives
    ├── Render loop       requestAnimationFrame → canvas 2D
    ├── Chroma Key        Traitement pixel par pixel (getImageData)
    ├── Filtres           Manipulation ImageData (sat/contraste/teinte)
    ├── Overlays canvas   Presenter bar, ticker, logo dessinés sur canvas
    ├── VU-mètre          AudioContext + AnalyserNode + FFT
    ├── Enregistrement    MediaRecorder + captureStream()
    ├── Éditeur trim      captureStream() sur <video>, miniatures rVFC
    └── Prompteur         Animation CSS scroll-up plein écran
```

---

*WebTV Studio · Imaginé par Nicolas Maître 2026 · Codé par Claude.ai*
