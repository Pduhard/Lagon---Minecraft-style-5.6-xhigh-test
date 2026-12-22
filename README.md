# Lagon

Un atoll en voxels, jouable au doigt ou au clavier, dans une seule page three.js.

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
