# Ivé, page Rituels v2 : aperçu de maquette

Aperçu partageable de la maquette HTML de la nouvelle page Rituels d'Ivé (ive-paris.com/pages/protocoles), préparée par Convtek.

- En ligne : https://convtek.github.io/lp-ive-rituels/
- Ce n'est pas la boutique : le panier est simulé, aucune donnée n'est collectée, aucun suivi n'est chargé.
- Les valeurs surlignées en jaune sont à confirmer par Ivé.
- Page en `noindex, nofollow` et `robots.txt` en `Disallow: /`.
- La police Biotif est chargée depuis le site d'Ivé, elle n'est pas copiée dans ce dépôt.

## Republier

Source : `Convtek OS/05-Exports/ive-rituels-v2/index.html` (et `copy.md` pour le texte validé).

1. Depuis `05-Exports/ive-rituels-v2/` : `python -I apercu.py` (copie la page, met les polices Biotif sur le CDN d'Ivé, ajoute `noindex` et le bandeau « Maquette de travail », réduit les images à 900 px).
2. Depuis `05-Exports/ive-rituels-v2-preview/` : `git add -A`, `git commit`, `git push`, avec le compte GitHub Convtek.
