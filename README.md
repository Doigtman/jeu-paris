# Parivotes — Favori et Tokar et Favori

Prototype **local** jouable dans un navigateur : ouvrir `index.html` ou utiliser GitHub Pages après activation dans les paramètres du dépôt.

## Règles

- Le créateur définit des cases, des rangs gagnants, le caractère ordonné ou non, le nombre de manches, une commission et un plafond de mise (actif par défaut).
- **Favori** : rang 1. **Tokar et Favori** : rangs {1,n}, non ordonnés par défaut, ou ordonnés.
- Une mise sur plusieurs cases contribue au score de chacune, mais n'engage son montant qu'une seule fois dans la cagnotte.
- Les manches sont indépendantes. Les mises sont immobilisées et les gains ne sont crédités qu'après la dernière manche.
- La cagnotte globale nette est distribuée proportionnellement aux montants des mises gagnantes, toutes manches confondues.
- Une égalité de scores ou l'absence de mise gagnante suspend le règlement : **règles encore à définir**.
- Les comptes locaux reçoivent 1 000 parivotes fictifs au premier clic de validation de session de chaque journée.
- Les mises sont plafonnées par joueur et par manche par défaut ; mode non plafonné possible.

## Limites importantes

Ceci est une **démonstration mono-navigateur**, sans serveur ni authentification. Les mises ne sont **pas réellement secrètes** pour une personne ayant accès au stockage local ; ne pas utiliser pour une compétition publique ou pour de l'argent réel. Les soldes et parties sont stockés en `localStorage`. La gestion d'une nouvelle partie après clôture conserve les soldes ; une partie abandonnée avant règlement ne rembourse pas les mises.

À développer : comptes multi-appareils et authentification, serveur de confiance garantissant le secret, règles d'égalité et de non-gagnant, gestion des parties simultanées, images/liens/commentaires, tests automatisés, et éventuelle commission réelle uniquement après examen juridique.

## Essai rapide

1. Créer deux comptes et activer leur dotation quotidienne.
2. Créer une partie Favori ou Tokar et Favori avec plusieurs manches si souhaité.
3. Choisir chaque joueur, sélectionner les cases et miser.
4. Clôturer pour voir les scores et créditer les gains si le résultat est déterminé.

## Graphe des projets (passations possibles)

Mon GitHub est vu comme un graphe : chaque dépôt est un sommet, chaque ligne ci-dessous une arête, c'est-à-dire une **passation possible** (un projet peut passer la main à l'autre ou s'y brancher), pas une dépendance. Le graphe complet est dans [tronc-commun](https://github.com/Doigtman/tronc-commun) (`graphe.json`), avec une [carte visuelle](https://claude.ai/artifact/HRtNoghHWYWujpyvBt3zHp).

| Vers / depuis | Type | Pourquoi |
|---|---|---|
| ← [tronc-commun](https://github.com/Doigtman/tronc-commun) | sert | Tronc commun : carte, glossaire, conventions |

Aucune autre passation notée pour l'instant.
