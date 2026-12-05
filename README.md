# Gardons-stats

Stats de hockey pour l'équipe Gardons. Application web installable (PWA), hébergée sur GitHub Pages, données dans Firebase.

- Lecture publique : toute personne ayant le lien voit les stats, sans connexion.
- Écriture : uniquement le compte Google admin (UID défini dans `index.html` et `firestore.rules`).
- Hors ligne : les saisies sont gardées sur l'appareil puis envoyées au retour du réseau.

## Fonctions

- Saisons, effectif par saison (import Excel), équipes adverses, suppression d'une saison (admin, depuis Modifier).
- Match en 5 contre 5 ou 4 contre 4 (pas de centre en 4v4), composition par lignes avec limites, gardiens titulaire et remplaçant, capitaine et assistants.
- Saisie en direct : tirs, buts, buts encaissés, arrêts, pénalités, hors-jeu, dégagements interdits, mises au jeu, tirs bloqués et replis défensifs (1 point défensif chacun). But et pénalité modifiables depuis le fil du match.
- Stats live par tier, résumé de match, stats de saison, fiche joueur par saison ou au total.
- Export Excel d'un match et de la saison.

## Fichiers

- `index.html` : toute l'application (HTML, CSS, JS).
- `export-match.js` : export Excel d'un match et de la saison.
- `sw.js`, `manifest.json`, icônes : mode hors ligne et installation sur l'iPad.
- `firestore.rules` : règles de sécurité de la base.

## Mise à jour

Pousser sur `main`. Après un déploiement (1 à 2 minutes), fermer et rouvrir l'application pour voir la nouvelle version.
