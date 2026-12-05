# Automotion : faisabilité

J'ai vérifié les chiffres et les règles ci-dessous le 4 décembre 2026, sur les sources en lien. Je ne choisis pas de stack : je liste ce que le problème impose et les options possibles. L'équipe choisira en phase 2.

## Technique

Pour faire une vidéo, l'outil doit :

1. Récupérer le produit du client. On peut capturer son site dans un navigateur sans interface, analyser ses captures avec un modèle de vision, ou le laisser importer ses images. Ça bloque pour les sites derrière une connexion, les captures floues, et les interfaces trop chargées pour un écran vertical.
2. Transformer la phrase du client en animation. Un LLM peut écrire l'animation en code (HTML/CSS), on peut aussi préparer une bibliothèque de scènes à paramétrer, ou mélanger les deux. Un LLM seul donne une qualité qui varie d'une fois à l'autre, donc il faudra vérifier chaque rendu image par image.
3. Rendre la vidéo image par image, pour obtenir le même résultat à chaque fois et sans saccade. Il existe des moteurs qui transforment du HTML en MP4 : HyperFrames (licence Apache 2.0), Remotion (payant au-delà de 3 personnes), ou une solution maison. Le temps de rendu, les animations CSS que le moteur ne contrôle pas, les polices et les flous coûtent cher en calcul.
4. Encoder en 9:16, de 15 à 60 s, aux formats acceptés par chaque réseau. FFmpeg fait ça. Chaque réseau a ses limites de poids et de débit.
5. Publier directement, en option. Là, les API des réseaux posent leurs propres limites :
   - TikTok : tant que TikTok n'a pas audité l'application, tout ce qu'elle publie reste privé ([doc](https://developers.tiktok.com/doc/content-posting-api-get-started)).
   - Instagram : un compte pro peut publier des Reels par API, au plus 100 publications par compte sur 24 h glissantes ([doc](https://developers.facebook.com/docs/instagram-platform/content-publishing)).
   - YouTube : un envoi coûte 1 unité de quota, avec un plafond de 100 envois par jour ([doc](https://developers.google.com/youtube/v3/determine_quota_cost)).

On dépend aussi d'un fournisseur de LLM : ses prix, sa disponibilité, et ce qu'il fait des données qu'on lui envoie.

Pas besoin de matériel spécial, un processeur classique suffit pour le rendu. Le vrai risque technique, c'est d'obtenir une animation de bonne qualité à chaque fois, sans qu'un humain repasse derrière.

## Juridique

**Données personnelles.** Pour les comptes clients (nom, e-mail, facturation), Automotion est responsable de traitement, et la base légale serait l'exécution du contrat (article 6.1.b du RGPD). C'est mon interprétation, je la ferai relire. Les captures envoyées par les clients peuvent contenir des données de tiers (noms, avatars, messages). Pour celles-là, Automotion est sous-traitant : il faut un contrat selon l'article 28 et dire au client quels sous-traitants on utilise nous-mêmes, comme l'hébergeur ou le fournisseur de LLM ([CNIL](https://www.cnil.fr/fr/rgpd-comment-bien-identifier-son-role)). Si on réutilisait ces captures pour entraîner un modèle, on deviendrait responsable de traitement, donc on ne le fera pas sans cadre clair. En pratique : proposer de flouter les zones sensibles, et supprimer vite les fichiers importés.

**AI Act, article 50.** Celui qui fournit un système qui génère de la vidéo doit marquer ce qu'il produit dans un format lisible par une machine, sauf s'il s'agit d'un simple outil d'aide à l'édition. L'obligation s'applique depuis le 2 août 2026. L'Omnibus IA (règlement (UE) 2026/1744) n'a pas repoussé cette date, il a juste laissé jusqu'au 2 décembre 2026 aux systèmes déjà sur le marché ([texte consolidé](https://artificialintelligenceact.eu/article/50/)). Je ne sais pas encore si animer une vraie interface compte comme de la génération ou comme de l'aide à l'édition. Dans le doute, je prévois le marquage dans les métadonnées dès le départ.

**Licences.** La licence gratuite de GSAP interdit de l'utiliser dans un outil qui permet de créer des animations sans code, ou qui concurrence Webflow ([licence](https://gsap.com/community/standard-license/)). C'est exactement ce que fait Automotion, donc GSAP gratuit est exclu. HyperFrames est sous Apache 2.0. Remotion est gratuit jusqu'à 3 personnes, puis l'offre « Automators » coûte 0,01 $ par rendu avec un minimum de 100 $ par mois ([tarifs](https://www.remotion.dev/docs/license/pricing)).

Pour la musique, un compte TikTok business ne peut utiliser que la Commercial Music Library, pas la musique populaire ([TikTok](https://ads.tiktok.com/help/article?aid=10005905)). Il faudra une bibliothèque libre de droits ou sous licence. Les polices sous licence OFL (celles de Google Fonts) peuvent servir en vidéo ([OFL FAQ](https://openfontlicense.org/ofl-faq/)). Pour les polices de sa marque, et plus largement pour tout ce qu'il importe, c'est le client qui garantit avoir les droits, et les CGU devront le dire.

## Économique

Coût variable d'une vidéo, en ordre de grandeur :

- LLM : environ 200 000 tokens en entrée et 40 000 en sortie par essai, avec un modèle de gamme intermédiaire à 2 $ / 10 $ par million de tokens (tarifs publics relevés le 04/12/2026). Ça fait environ 0,8 $ par essai, donc environ 2,4 $ pour 3 essais.
- Rendu : une vidéo de 30 s à 30 images par seconde demande à peu près 1 heure de vCPU par essai. À environ 0,024 € l'heure de vCPU ([Hetzner](https://www.hetzner.com/cloud/general-purpose/)), ça fait environ 0,1 €.
- Stockage et bande passante : des fichiers de moins de 100 Mo gardés 30 jours, c'est négligeable.

Total : 2 à 3 € par vidéo, presque tout en LLM.

Hors infrastructure, le plus gros poste reste l'équipe. Il faut ajouter le support, l'acquisition (publicité, contenu), le juridique (CGU, contrat de sous-traitance), les licences (moteur de rendu, musique) et l'audit TikTok.

Pour les revenus, voici les prix du marché : un freelance demande environ 230 à 500 € pour 30 s de motion design ([Codeur](https://www.codeur.com/pages/combien-coute-video-promotionnelle-motion-design)). Canva Pro coûte environ 12 € par mois, CapCut Pro environ 24 €, HeyGen de 29 à 149 $ ([HeyGen](https://www.heygen.com/pricing)). J'imagine un abonnement à 29 ou 49 € par mois pour environ 8 vidéos, soit 3,6 à 6 € la vidéo. Avec 3 essais par vidéo, la marge brute passerait au-dessus de 50 %. Ce prix reste une hypothèse : les observations montrent que les fondateurs hésitent à payer (voir le cadrage), et je dois le tester en entretien.

Côté demande, 48,6 % des marketeurs interrogés par HubSpot placent la vidéo courte en tête des formats pour le retour sur investissement (State of Marketing 2026).

## Ce qui relie les trois

La clause de GSAP est une contrainte juridique, mais elle oblige à prendre un moteur sous licence libre ou payante, ce qui change la technique et le coût. Le marquage imposé par l'AI Act et le contrat de sous-traitance RGPD ont un coût de mise en place que le prix devra couvrir. Sans audit TikTok, l'utilisateur publie lui-même, et il gagne moins de temps. Enfin, le nombre d'essais du LLM fait l'essentiel du coût d'une vidéo : si le premier jet est bon, la marge tient, sinon elle disparaît.

## L'hypothèse la plus risquée

« L'utilisateur trouve la vidéo publiable en 3 essais au maximum. »

Si c'est faux, une vidéo coûte plus cher que ce qu'on la vend, et l'utilisateur ne gagne plus de temps. Une observation va déjà contre : une développeuse a donné un cahier des charges de plusieurs pages à une IA et a obtenu quelque chose qui ressemblait à un PowerPoint animé (obs06).

Comment je compte la tester :

1. Maintenant, en entretien : montrer 3 vidéos de niveaux différents, sans parler de produit, pour savoir quel niveau les gens attendent.
2. En phase 2 : un test à l'aveugle sur 10 vrais produits. On considère que c'est validé si 7 vidéos sur 10 sont jugées publiables en 3 essais au plus, en mesurant le coût de chacune.
3. Si ça ne passe pas : revenir à une bibliothèque de scènes à paramétrer. C'est moins libre, mais plus fiable.
