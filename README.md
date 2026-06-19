# 🎮 NÉON SURVIE

Un petit jeu d'arcade **100% hors ligne**, rapide et nerveux, dans un style néon rétro.
Tout tient dans **un seul fichier** (`index.html`) : aucune dépendance, aucun serveur, aucune connexion internet requise.

> Survis le plus longtemps possible dans l'arène, détruis les ennemis néon,
> enchaîne les **combos** et ramasse les **bonus** !

---

## ▶️ Comment jouer

Il suffit d'**ouvrir le fichier `index.html` dans n'importe quel navigateur** (double-clic).
Aucune installation, aucun build.

### 🖥️ Au clavier / souris

| Action | Touche |
| --- | --- |
| Se déplacer | `Z` `Q` `S` `D` ou les **flèches** |
| Viser | **Souris** |
| Tirer | **Clic gauche** ou **Espace** |
| Pause | `P` |
| Couper le son | `M` |
| Démarrer / Rejouer | `Entrée` ou `Espace` |

### 📱 Sur mobile / tablette

- Pose et **glisse ton doigt** pour déplacer le vaisseau (joystick virtuel).
- Le **tir est automatique** et vise l'ennemi le plus proche.

---

## 🎯 But du jeu

- Tu commandes un vaisseau au centre d'une arène.
- Des ennemis néon arrivent par vagues de plus en plus difficiles.
- Chaque ennemi détruit rapporte des points. **Enchaîne les éliminations** sans te faire toucher pour faire grimper ton **multiplicateur de combo**.
- Ta meilleure partie (le **record**) est sauvegardée localement dans le navigateur.

### 👾 Les ennemis

| Ennemi | Couleur | Particularité |
| --- | --- | --- |
| **Chasseur** | rose | basique, fonce vers toi |
| **Rapide** | jaune | véloce et zigzague |
| **Tank** | violet | lent mais encaisse 4 tirs |
| **Diviseur** | vert | se scinde en deux à sa mort |

### ✨ Les bonus (à ramasser)

| Bonus | Effet |
| --- | --- |
| `»` **Tir rapide** | cadence de tir accélérée |
| `Ψ` **Tir triple** | tire trois projectiles en éventail |
| `◆` **Bouclier** | détruit les ennemis au contact pendant quelques secondes |
| `+` **Soin** | rend 2 points de vie |

---

## 🛠️ Détails techniques

- **HTML5 Canvas** pour le rendu (effets de glow néon, particules, screen shake).
- **Web Audio API** pour des sons générés à la volée (aucun fichier audio).
- **localStorage** pour mémoriser le record.
- Responsive : s'adapte à la taille de l'écran, support tactile inclus.

Bon jeu ! 🚀
