# Djoneb Studio — page développeur

Page qui présente les deux applis Android de Djoneb et renvoie vers leurs sites :
- Cyberdeck : https://cyberdeck.eu1z.com (dépôt `djoneb/cyberdeck-web`) ;
- Halo Launcher : https://halolauncher.eu1z.com (dépôt `djoneb/Halo-launcher-website`).

Réponses à l'utilisateur : en français.

## Fichiers
- `index.html` : version française.
- `en/index.html` : version anglaise. Même page, textes traduits, chemins en `../img/`.
  Toute modification de mise en page doit être faite dans les deux fichiers.
- `img/` : logos (`cyberdeck.svg`, `halo.svg`) et captures (`cyberdeck.webp`, `halo.webp`). Les deux langues utilisent les mêmes images.
- `og.jpg` : image d'aperçu des liens (1200 × 630).

## Design
- Les deux applis l'une sous l'autre, avec un fondu de couleurs continu :
  bleu nuit cyan de Cyberdeck (`--c1`, `--c2`) vers bleu-vert de Halo (`--h1`, `--h2`).
- Pas de ligne de coupure entre les parties : les décors s'estompent avant la fin de chaque partie.
- Boutons : Cyberdeck « Découvrir » (page de présentation) et « Jouer en ligne » ; Halo « Découvrir ». Pas de bouton « Télécharger ».

## Publication
`.github/workflows/pages.yml` met le site en ligne (GitHub Pages) à chaque push sur `main`.
Les fichiers de travail (`CLAUDE.md`, `README.md`, `.github`) ne sont pas publiés.
Quand une adresse personnalisée sera choisie : ajouter le fichier `CNAME` et mettre à jour les balises `canonical`, `hreflang` et `og:image` des deux pages.
