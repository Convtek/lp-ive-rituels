# Ivé, page Rituels v2 : aperçu de maquette

Aperçu partageable de la maquette HTML de la nouvelle page Rituels d'Ivé (ive-paris.com/pages/protocoles), préparée par Convtek.

- En ligne : https://convtek.github.io/lp-ive-rituels/
- Ce n'est pas la boutique : le panier est simulé, aucune donnée n'est collectée, aucun suivi n'est chargé.
- Les valeurs surlignées en jaune sont à confirmer par Ivé.
- Page en `noindex, nofollow` et `robots.txt` en `Disallow: /`.
- La police Biotif est chargée depuis le site d'Ivé, elle n'est pas copiée dans ce dépôt.

## Republier

Source : `Convtek OS/05-Exports/ive-rituels-v2/index.html` (et `copy.md` pour le texte validé).

1. Copier `index.html` et les fichiers de `assets/` utilisés vers ce dossier (`05-Exports/ive-rituels-v2-preview/`).
2. Dans la copie : URL des polices Biotif vers `https://ive-paris.com/cdn/shop/t/30/assets/`, balise `robots` en `noindex, nofollow`, bandeau « Maquette de travail » en haut de page.
3. Réduire les images à 900 px de large maximum.
4. `git add -A && git commit -m "..." && git push` depuis ce dossier, avec le compte GitHub Convtek.
