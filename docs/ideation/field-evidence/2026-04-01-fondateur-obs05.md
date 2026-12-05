# Observation obs05 (source publique)

- **Date** : 2026-04-01 (date de publication)
- **Forme** : observation de source publique (post-mortem d'un fondateur sur une newsletter)
- **Segment** : fondateur (a construit un générateur automatique de démos vidéo)
- **Profil anonymisé** : fondateur qui visait les avant-vente (sales engineers) qui refilment leurs démos à chaque version
- **Consentement** : sans objet, publication publique ; auteur non identifié ici, source gardée hors dépôt

## Ce que je supposais avant

- Hypothèse risquée : une vidéo générée automatiquement peut être produite vite et sans retouche.

## Ce que j'ai observé (faits, pas opinions)

- Un agent IA qui pilote le navigateur en direct donne une vidéo saccadée (8 à 12 s de réflexion par action) : inutilisable.
- Avec deux passes (exploration puis rejeu), une vidéo prend 3 à 8 minutes à produire.
- Pendant ce temps, les outils de démo interactive (copie HTML de l'interface) ont progressé et contournent ces problèmes.

## Ce que ça change

- Hypothèse risquée : nuancée. Le rendu n'est pas forcément le goulot, la latence et la concurrence des démos HTML le sont.
- Faisabilité : ne pas piloter le produit en direct ; partir d'une reconstitution HTML de l'interface, rendue image par image.
