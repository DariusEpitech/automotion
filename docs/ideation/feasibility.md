# Automotion : étude de faisabilité

> Brouillon du 04/12/2026. Faits vérifiés le 04/12 sur les sources citées ; à revérifier avant la soutenance. Aucun choix de stack ici : on liste ce que le problème impose et les options qu'il laisse ouvertes (le choix appartient à la phase 2).

## 1. Faisabilité technique

### Ce que le problème impose
| Besoin | Pourquoi | Options ouvertes | Points de blocage possibles |
|---|---|---|---|
| Lire le produit du client (site, captures, croquis) | La vidéo doit montrer **son** interface, pas une interface inventée | Capture du site dans un navigateur sans interface ; analyse d'image par un modèle de vision ; import manuel | Sites derrière une connexion, captures de mauvaise qualité, interfaces denses illisibles en 9:16 |
| Transformer une intention en animation | Cœur de la valeur | Un LLM qui écrit l'animation sous forme de code (HTML/CSS) ; bibliothèque de scènes paramétrées ; mélange des deux | Qualité variable d'un LLM ; il faut vérifier chaque rendu automatiquement (comparaison image par image) |
| Rendre une vidéo image par image | Rendu identique à chaque fois, sans saccade | Moteurs de rendu HTML → MP4 : HyperFrames (Apache 2.0), Remotion (licence payante au-delà de 3 personnes), solution maison | Temps de rendu ; animations CSS non pilotées par le temps ; polices et flous coûteux |
| Encodage et formats | 9:16, 15–60 s, compatible avec chaque réseau | FFmpeg | Contraintes de poids et de débit par réseau |
| Publication (option) | Gagner du temps à l'utilisateur | API TikTok, Instagram, YouTube | Voir §2 : contraintes d'audit et de quotas |

### Dépendances externes et leurs limites (vérifiées)
- **TikTok Content Posting API** : tant que l'application n'est pas auditée par TikTok, tout ce qu'elle publie reste **privé** ([doc](https://developers.tiktok.com/doc/content-posting-api-get-started)).
- **Instagram** : Reels publiables par API pour les comptes professionnels, **100 publications par API sur 24 h glissantes** par compte ([doc](https://developers.facebook.com/docs/instagram-platform/content-publishing)).
- **YouTube Data API** : un envoi coûte 1 unité, avec une limite propre de 100 envois par jour ([doc](https://developers.google.com/youtube/v3/determine_quota_cost)).
- **API de LLM** : dépendance à un fournisseur (prix, disponibilité, conditions d'usage des données).

Conclusion technique : faisable sans matériel spécifique (rendu CPU possible). Le vrai verrou est la **qualité constante** d'une animation générée automatiquement, pas la puissance de calcul.

## 2. Faisabilité juridique et réglementaire

### Données personnelles (RGPD)
- **Comptes clients** (nom, e-mail, facturation) : Automotion est responsable de traitement, base légale probable = exécution du contrat (art. 6.1.b). _Interprétation à faire valider._
- **Captures et sites des clients** : ils peuvent contenir des données de tiers (noms, avatars, messages). Automotion agit alors comme **sous-traitant** : contrat art. 28 obligatoire, sous-traitants ultérieurs (hébergeur, API de LLM) déclarés au client ([CNIL](https://www.cnil.fr/fr/rgpd-comment-bien-identifier-son-role)). Si Automotion réutilisait ces captures pour entraîner un modèle, il deviendrait responsable de traitement : à exclure ou à encadrer.
- Mesures : floutage automatique proposé sur les zones sensibles, durée de conservation courte des médias importés.

### IA : règlement européen (AI Act), article 50
- Le fournisseur d'un système qui génère de la vidéo doit **marquer ses sorties dans un format lisible par machine** ; un outil d'aide à l'édition standard en est exempté. Application depuis le **2 août 2026** ; l'Omnibus IA (règl. (UE) 2026/1744) n'a pas décalé cette date, seulement accordé jusqu'au 2/12/2026 aux systèmes déjà sur le marché ([texte consolidé](https://artificialintelligenceact.eu/article/50/)).
- Question ouverte : une animation d'interface réelle relève-t-elle de « l'aide à l'édition » ou de la génération ? Par prudence, prévoir le marquage (métadonnées) dès le départ.

### Droits sur ce que l'on utilise
- **Bibliothèques d'animation** : la licence gratuite de GSAP **interdit** son usage dans un outil qui permet de créer des animations sans code ou qui concurrence Webflow ([licence](https://gsap.com/community/standard-license/)). C'est exactement notre cas : GSAP gratuit est exclu.
- **Moteurs de rendu** : HyperFrames sous Apache 2.0 ; Remotion gratuit jusqu'à 3 personnes, puis offre « Automators » à 0,01 $/rendu, minimum 100 $/mois ([tarifs](https://www.remotion.dev/docs/license/pricing)).
- **Musique** : un compte TikTok business n'a droit qu'à la Commercial Music Library ; la musique populaire est exclue ([TikTok](https://ads.tiktok.com/help/article?aid=10005905)). Il faut une bibliothèque libre de droits ou sous licence.
- **Polices** : les polices OFL (Google Fonts) sont utilisables en vidéo ([OFL FAQ](https://openfontlicense.org/ofl-faq/)). Les polices propres à la marque du client sont sous sa responsabilité.
- **Marques et contenus du client** : il garantit détenir les droits sur ce qu'il importe (clause des CGU).

## 3. Viabilité économique

### Coût variable par vidéo (ordres de grandeur, hypothèses explicites)
| Poste | Hypothèse | Coût |
|---|---|---|
| LLM | ~200 k tokens en entrée + 40 k en sortie par itération, modèle de gamme intermédiaire à 2 $ / 10 $ par million (tarifs publics consultés le 04/12/2026), 3 itérations | ≈ 0,8 $ × 3 ≈ **2,4 $** |
| Rendu | 30 s à 30 i/s ≈ 1 vCPU-heure par itération, ≈ 0,024 €/vCPU-h ([Hetzner](https://www.hetzner.com/cloud/general-purpose/)) | ≈ **0,1 €** |
| Stockage, bande passante | médias < 100 Mo, conservés 30 jours | négligeable |
| **Total variable** | | **≈ 2 à 3 € par vidéo**, dominé par le LLM |

### Coûts hors infrastructure
- Équipe (le premier poste, de loin), support, acquisition (publicité, contenu), juridique (CGU, contrat de sous-traitance), licences (moteur de rendu, musique), audit TikTok.

### Revenus
- Repères de prix du marché : freelance motion design ≈ 230 à 500 € pour 30 s ([Codeur](https://www.codeur.com/pages/combien-coute-video-promotionnelle-motion-design)) ; Canva Pro ≈ 12 €/mois ; CapCut Pro ≈ 24 €/mois ; HeyGen 29 à 149 $/mois ([HeyGen](https://www.heygen.com/pricing)).
- Hypothèse : abonnement **29 à 49 €/mois pour ~8 vidéos**, soit 3,6 à 6 €/vidéo. Marge brute visée > 50 % si l'on tient 3 itérations par vidéo. **(H5, à valider sur le terrain)**
- Signal de marché : la vidéo courte est le format n° 1 en retour sur investissement pour 48,6 % des marketeurs (HubSpot State of Marketing 2026).

## 4. Comment les trois axes se tiennent

- La clause GSAP (juridique) impose un moteur d'animation sous licence permissive ou payante (technique), ce qui pèse sur le coût (économique).
- Le marquage AI Act et le contrat de sous-traitance RGPD ont un coût de mise en conformité, à intégrer au prix.
- L'audit TikTok conditionne la publication directe : sans lui, l'export manuel reste la seule option, ce qui réduit la promesse « gain de temps ».
- Le coût par vidéo dépend surtout du **nombre d'itérations** du LLM : la qualité du premier jet décide de la marge.

## 5. Hypothèse la plus risquée

**« Une vidéo générée automatiquement est jugée publiable par l'utilisateur en 3 itérations maximum. »**
Si c'est faux, le coût par vidéo explose (marge négative) et la promesse de gain de temps tombe.

Comment on la traite :
1. Phase 1 (maintenant) : vérifier sur le terrain le niveau de qualité attendu (montrer 3 vidéos de niveaux différents aux personnes interrogées, sans présenter de produit).
2. Phase 2 : test à l'aveugle sur 10 produits réels, critère de réussite = 7 sur 10 jugés publiables en ≤ 3 itérations, coût mesuré par vidéo.
3. Plan B si l'hypothèse tombe : bibliothèque de scènes paramétrées (moins libre, plus fiable).
