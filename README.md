# Lagon

Un atoll en voxels, jouable au doigt ou au clavier, dans une seule page three.js.

![Coucher de soleil derrière le temple englouti](docs/captures/couchant.jpg)

## Avec et sans ray tracing

À gauche le rendu complet, à droite l'éclairage plat. Le bouton **RT** bascule de l'un à l'autre en jeu.

![Le même plan, ray tracing à gauche, éclairage plat à droite](docs/captures/comparaison-rt.jpg)

## Captures

| | |
|---|---|
| ![Cabane sur pilotis éclairée par ses lanternes](docs/captures/cabane-nuit.jpg) Lanternes et cristaux, la nuit | ![Temple et cristal reflétés dans l'eau](docs/captures/temple-nuit.jpg) Le temple sous la lune |
| ![Coraux lumineux vus d'en haut](docs/captures/recif-nuit.jpg) Coraux et plancton lumineux | ![Caustiques sur le sable et surface vue d'en dessous](docs/captures/sous-eau.jpg) Caustiques sous l'eau, vers midi |
| ![Lagon turquoise et récif en plein jour](docs/captures/lagon-jour.jpg) Le récif en plein jour | ![Cascade qui tombe de la falaise](docs/captures/cascade.jpg) La cascade |

Images sorties du moteur du jeu, sans retouche, en 1600×900 et qualité maximale.

## Rendu

- **Visibilité** : maillage par morceaux 16×16, couleur, face et matière dans une seule cible RGBA8.
- **Lumière** : un shader plein écran lance des rayons dans la grille de voxels (texture 3D + champ de distance) pour les ombres, les reflets et le sable mouillé.
- **Lumière indirecte** : un Web Worker tire des rayons depuis chaque case proche d'une surface (ciel, rebonds du soleil, lanternes) et affine le résultat passe après passe.
- **Eau** : réfraction, absorption, caustiques, écume, rais de lumière sous la surface.
- **Image finale** : accumulation temporelle avec montée en résolution, halo, courbe ACES.

WebGL 2 uniquement, pas de WebGPU.

## Commandes

| | Tactile | Clavier et souris |
|---|---|---|
| Marcher | pouce gauche | ZQSD ou flèches |
| Regarder | pouce droit | souris |
| Poser / casser | toucher / rester appuyé | clic droit / clic gauche |
| Sauter, remonter | flèche haut | Espace |
| Plonger | flèche bas | C |

Le texte « i/s, qualité » ouvre le panneau d'infos : appareil, GPU, temps par image, réglage de qualité.

## Lancer en local

```sh
npx wrangler dev
```

## Déployer sur Cloudflare

```sh
npx wrangler deploy
```

Ou relier ce dépôt à un Worker dans le tableau de bord Cloudflare : aucune commande de build, commande de déploiement `npx wrangler deploy`. Chaque push sur `main` met alors le site à jour.
