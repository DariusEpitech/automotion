# Observation obs05 (source publique)

- **Date** : 2026-04-01 (date de publication)
- **Forme** : observation de source publique (post-mortem d'un fondateur sur une newsletter)
- **Segment** : fondateur (a construit un générateur automatique de démos vidéo)
- **Profil anonymisé** : fondateur qui visait les avant-vente (sales engineers) qui refilment leurs démos à chaque version
- **Consentement** : sans objet, publication publique ; auteur non identifié ici, source gardée hors dépôt

## Ce que je supposais avant

- Hypothèse risquée : une vidéo générée automatiquement peut être produite vite et sans retouche.

## Ce que j'ai observé (faits)

- Son agent IA pilotait le navigateur en direct et réfléchissait 8 à 12 s par action : la vidéo saccadait, il l'a jugée inutilisable.
- En deux passes (exploration puis rejeu), il produisait une vidéo en 3 à 8 minutes.
- Pendant ce temps, les outils de démo interactive, qui copient l'interface en HTML, ont contourné ces problèmes.

## Ce que ça change

- Hypothèse risquée : nuancée. La latence et la concurrence des démos HTML l'ont freiné plus que le rendu.
- Faisabilité : on évite de piloter le produit en direct et on part d'une reconstitution HTML de l'interface, rendue image par image.
