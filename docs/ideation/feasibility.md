# Automotion : étude de faisabilité

> Brouillon du 04/12/2026. J'ai vérifié les faits le 04/12 sur les sources citées ; je les revérifie avant la soutenance. Je ne choisis aucune stack ici : je liste ce que le problème impose et les options qu'il laisse ouvertes. L'équipe choisira en phase 2.

## 1. Faisabilité technique

### Ce que le problème impose
| Besoin | Pourquoi | Options ouvertes | Points de blocage possibles |
|---|---|---|---|
| Lire le produit du client (site, captures, croquis) | La vidéo doit montrer **son** interface | Capture du site dans un navigateur sans interface ; analyse d'image par un modèle de vision ; import manuel | Sites derrière une connexion, captures floues, interfaces trop denses pour un écran 9:16 |
| Transformer une intention en animation | C'est le cœur de la valeur | Un LLM écrit l'animation en code (HTML/CSS) ; une bibliothèque de scènes paramétrées ; un mélange des deux | Le LLM produit une qualité variable ; il faut vérifier chaque rendu automatiquement, image par image |
| Rendre la vidéo image par image | Même résultat à chaque rendu, sans saccade | Moteurs HTML vers MP4 : HyperFrames (Apache 2.0), Remotion (payant au-delà de 3 personnes), solution maison | Temps de rendu ; animations CSS que le moteur ne pilote pas ; polices et flous coûteux |
| Encoder aux bons formats | 9:16, 15 à 60 s, accepté par chaque réseau | FFmpeg | Poids et débit maximum propres à chaque réseau |
| Publier (option) | Faire gagner du temps à l'utilisateur | API TikTok, Instagram, YouTube | Audit et quotas, détaillés ci-dessous |

### Dépendances externes et leurs limites (vérifiées)
- **TikTok Content Posting API** : tant que TikTok n'a pas audité l'application, tout ce qu'elle publie reste **privé** ([doc](https://developers.tiktok.com/doc/content-posting-api-get-started)).
- **Instagram** : un compte professionnel peut publier des Reels par API, dans la limite de **100 publications par compte sur 24 h glissantes** ([doc](https://developers.facebook.com/docs/instagram-platform/content-publishing)).
- **YouTube Data API** : un envoi coûte 1 unité, avec un plafond propre de 100 envois par jour ([doc](https://developers.google.com/youtube/v3/determine_quota_cost)).
- **API de LLM** : le service dépend d'un fournisseur, de ses prix, de sa disponibilité et de ses conditions d'usage des données.

Conclusion technique : un rendu sur processeur classique suffit, sans matériel spécifique. Le verrou tient à la **qualité constante** d'une animation générée automatiquement ; la puissance de calcul ne pose pas de problème.

## 2. Faisabilité juridique et réglementaire

### Données personnelles (RGPD)
- **Comptes clients** (nom, e-mail, facturation) : Automotion est responsable de traitement. Base légale probable : exécution du contrat (art. 6.1.b). _Interprétation à faire valider._
- **Captures et sites des clients** : ils peuvent contenir des données de tiers (noms, avatars, messages). Automotion agit alors en **sous-traitant** : il signe un contrat art. 28 et déclare au client ses propres sous-traitants (hébergeur, API de LLM) ([CNIL](https://www.cnil.fr/fr/rgpd-comment-bien-identifier-son-role)). S'il réutilisait ces captures pour entraîner un modèle, il deviendrait responsable de traitement ; je l'exclus ou je l'encadre.
- Mesures : Automotion propose de flouter les zones sensibles et supprime vite les médias importés.

### IA : règlement européen (AI Act), article 50
- Le fournisseur d'un système qui génère de la vidéo doit **marquer ses sorties dans un format lisible par machine**. Un outil d'aide à l'édition standard en est exempté. L'obligation s'applique depuis le **2 août 2026**. L'Omnibus IA (règl. (UE) 2026/1744) n'a pas décalé cette date ; il a seulement laissé jusqu'au 2/12/2026 aux systèmes déjà sur le marché ([texte consolidé](https://artificialintelligenceact.eu/article/50/)).
- Question ouverte : animer une interface réelle relève-t-il de l'aide à l'édition ou de la génération ? Par prudence, je prévois le marquage (métadonnées) dès le départ.

### Droits sur ce que l'on utilise
- **Bibliothèques d'animation** : la licence gratuite de GSAP **interdit** de l'utiliser dans un outil qui permet de créer des animations sans code ou qui concurrence Webflow ([licence](https://gsap.com/community/standard-license/)). Automotion entre dans ce cas : GSAP gratuit est exclu.
- **Moteurs de rendu** : HyperFrames est sous Apache 2.0. Remotion reste gratuit jusqu'à 3 personnes ; au-delà, l'offre « Automators » coûte 0,01 $ par rendu, avec un minimum de 100 $/mois ([tarifs](https://www.remotion.dev/docs/license/pricing)).
- **Musique** : un compte TikTok business n'a droit qu'à la Commercial Music Library, sans la musique populaire ([TikTok](https://ads.tiktok.com/help/article?aid=10005905)). Il faut une bibliothèque libre de droits ou sous licence.
- **Polices** : les polices OFL (Google Fonts) s'utilisent en vidéo ([OFL FAQ](https://openfontlicense.org/ofl-faq/)). Le client répond des polices propres à sa marque.
- **Marques et contenus du client** : les CGU lui font garantir qu'il détient les droits sur ce qu'il importe.

## 3. Viabilité économique

### Coût variable par vidéo (ordres de grandeur, hypothèses explicites)
| Poste | Hypothèse | Coût |
|---|---|---|
| LLM | ~200 k tokens en entrée et 40 k en sortie par itération ; API de LLM de gamme intermédiaire à 2 $ / 10 $ par million de tokens, tarifs publics consultés le 04/12/2026 ; 3 itérations | ≈ 0,8 $ × 3 ≈ **2,4 $** |
| Rendu | 30 s à 30 i/s ≈ 1 vCPU-heure par itération, à ≈ 0,024 €/vCPU-h ([Hetzner](https://www.hetzner.com/cloud/general-purpose/)) | ≈ **0,1 €** |
| Stockage, bande passante | Médias de moins de 100 Mo, gardés 30 jours | négligeable |
| **Total variable** | | **≈ 2 à 3 € par vidéo**, surtout en LLM |

### Coûts hors infrastructure
- Équipe (de loin le premier poste), support, acquisition (publicité, contenu), juridique (CGU, contrat de sous-traitance), licences (moteur de rendu, musique), audit TikTok.

### Revenus
- Repères de prix : un freelance motion design facture environ 230 à 500 € les 30 s ([Codeur](https://www.codeur.com/pages/combien-coute-video-promotionnelle-motion-design)) ; Canva Pro coûte environ 12 €/mois, CapCut Pro environ 24 €/mois, HeyGen de 29 à 149 $/mois ([HeyGen](https://www.heygen.com/pricing)).
- Hypothèse : un abonnement de **29 à 49 €/mois pour environ 8 vidéos**, soit 3,6 à 6 € la vidéo. Avec 3 itérations par vidéo, la marge brute dépasserait 50 %. **(H5, à valider sur le terrain)**
- Signal de marché : 48,6 % des marketeurs placent la vidéo courte en tête des formats pour le retour sur investissement (HubSpot State of Marketing 2026).

## 4. Comment les trois axes se tiennent

- La clause GSAP (juridique) impose un moteur d'animation sous licence permissive ou payante (technique), et ce choix pèse sur le coût (économique).
- Le marquage AI Act et le contrat de sous-traitance RGPD coûtent à mettre en place ; le prix doit les absorber.
- Sans audit TikTok, l'utilisateur doit exporter et publier lui-même, et la promesse de gain de temps rétrécit.
- Le nombre d'itérations du LLM fixe l'essentiel du coût par vidéo : la qualité du premier jet décide de la marge.

## 5. Hypothèse la plus risquée

**« L'utilisateur juge publiable une vidéo générée automatiquement en 3 itérations maximum. »**
Si l'hypothèse tombe, le coût par vidéo dépasse le prix et l'utilisateur ne gagne plus de temps.

Plan pour la tester :
1. Phase 1 (maintenant) : je montre aux personnes interrogées 3 vidéos de niveaux différents, sans présenter de produit, pour mesurer le niveau de qualité qu'elles attendent.
2. Phase 2 : test à l'aveugle sur 10 produits réels. Critère de réussite : 7 vidéos sur 10 jugées publiables en 3 itérations au plus, avec le coût mesuré pour chacune.
3. Plan B si l'hypothèse tombe : une bibliothèque de scènes paramétrées, moins libre et plus fiable.
