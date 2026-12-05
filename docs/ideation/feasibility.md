# Automotion : faisabilité

J'ai vérifié les chiffres et les règles ci-dessous le 4 et le 5 décembre 2026, sur les sources en lien. Je ne choisis pas de stack : je liste ce que le problème impose et les options possibles. L'équipe choisira en phase 2.

## Technique

Pour faire une vidéo, l'outil doit :

1. Récupérer le produit du client. Options : capturer son site dans un navigateur sans interface, analyser ses captures avec un modèle de vision, ou le laisser importer ses images. Ça bloque pour les sites derrière une connexion, les captures floues, et les interfaces trop chargées pour un écran vertical.
2. Transformer la phrase du client en animation. Options : un LLM écrit l'animation en code, une bibliothèque de scènes à paramétrer, ou un mélange des deux. Un LLM seul revient à des formes génériques (obs06), donc il faudra des références, des gabarits et une vérification image par image. Piloter le vrai produit en direct avec un agent donne une vidéo saccadée (obs05) : mieux vaut reconstruire l'interface puis la rendre.
3. Rendre la vidéo image par image, pour obtenir le même résultat à chaque fois et sans saccade. Options : un moteur qui transforme du HTML en MP4, comme HyperFrames (licence Apache 2.0) ou Remotion (payant au-delà de 3 personnes), ou une solution maison. Le temps de rendu, les animations que le moteur ne contrôle pas, les polices et les flous coûtent cher en calcul.
4. Encoder en 9:16, de 15 à 60 s, aux formats acceptés par chaque réseau (par exemple avec FFmpeg). Chaque réseau a ses limites de poids et de débit.
5. Publier directement, en option. Les API des réseaux posent leurs propres limites :
   - TikTok : tant que TikTok n'a pas audité l'application, tout ce qu'elle publie reste privé ([doc](https://developers.tiktok.com/doc/content-posting-api-get-started)).
   - Instagram : un compte pro peut publier des Reels par API, au plus 100 publications par compte sur 24 h glissantes ([doc](https://developers.facebook.com/docs/instagram-platform/content-publishing)).
   - YouTube : un envoi coûte 1 unité de quota, avec un plafond de 100 envois par jour ([doc](https://developers.google.com/youtube/v3/determine_quota_cost)).

On dépend aussi d'un fournisseur de LLM : ses prix, sa disponibilité, et ce qu'il fait des données qu'on lui envoie.

Pas besoin de matériel spécial, un processeur classique suffit pour le rendu. Le risque technique principal : obtenir une animation de bonne qualité à chaque fois, sans qu'un humain repasse derrière (H6, plus bas).

## Juridique

**Données personnelles.** Pour les comptes clients (nom, e-mail, facturation), Automotion est responsable de traitement, et la base légale serait l'exécution du contrat (article 6.1.b du RGPD). C'est mon interprétation, je la ferai relire. Les captures envoyées par les clients peuvent contenir des données de tiers (noms, avatars, messages). Pour celles-là, Automotion est sous-traitant : il faut un contrat selon l'article 28 et dire au client quels sous-traitants on utilise nous-mêmes, comme l'hébergeur ou le fournisseur de LLM ([CNIL](https://www.cnil.fr/fr/rgpd-comment-bien-identifier-son-role)). Si on réutilisait ces captures pour entraîner un modèle, on deviendrait responsable de traitement, donc on ne le fera pas sans cadre clair.

**Données sensibles.** Un des fondateurs observés fait une app de santé (obs02). Ses captures pourraient montrer des données de santé, protégées par l'article 9 du RGPD. Mesures prévues : demander des données de démonstration, proposer de flouter les zones sensibles, supprimer vite les fichiers importés, et choisir un fournisseur de LLM qui n'entraîne pas ses modèles sur nos envois.

**AI Act, article 50.** Celui qui fournit un système qui génère de la vidéo doit marquer ce qu'il produit dans un format lisible par une machine, sauf s'il s'agit d'un simple outil d'aide à l'édition. L'obligation s'applique depuis le 2 août 2026 ([article 50](https://artificialintelligenceact.eu/article/50/)). L'Omnibus IA n'a pas repoussé cette date ; il a laissé jusqu'au 2 décembre 2026 aux systèmes déjà sur le marché ([FPF](https://fpf.org/blog/the-ai-act-implementation-timeline-what-changes-under-the-ai-omnibus)). Je ne sais pas encore si animer une vraie interface compte comme de la génération ou comme de l'aide à l'édition. Dans le doute, je prévois le marquage dans les métadonnées dès le départ.

**Droits sur les briques et les services tiers.** La licence gratuite de GSAP interdit de l'utiliser dans un outil qui permet de créer des animations sans code, ou qui concurrence Webflow ([licence](https://gsap.com/community/standard-license/)). C'est exactement ce que fait Automotion, donc GSAP gratuit est exclu. HyperFrames est sous Apache 2.0. Remotion est gratuit jusqu'à 3 personnes, puis l'offre « Automators » coûte 0,01 $ par rendu avec un minimum de 100 $ par mois ([tarifs](https://www.remotion.dev/docs/license/pricing)). Les conditions du fournisseur de LLM et des API des réseaux s'imposent aussi (usage des données envoyées, audit TikTok).

Pour la musique, un compte TikTok business ne peut utiliser que la Commercial Music Library ([TikTok](https://ads.tiktok.com/help/article?aid=10005905)). Il faudra une bibliothèque libre de droits ou sous licence. Les polices sous licence OFL (celles de Google Fonts) peuvent servir en vidéo ([OFL FAQ](https://openfontlicense.org/ofl-faq/)). Pour les polices de sa marque, ses captures et son site, c'est le client qui garantit avoir les droits, et les CGU devront le dire.

## Économique

Pour un ordre de grandeur, je compte 1 $ ≈ 1 €.

**Coût variable d'une vidéo.**

- LLM : hypothèse de 200 000 tokens en entrée (captures et consignes) et 40 000 en sortie par essai, avec un modèle de gamme intermédiaire à 2 $ / 10 $ par million de tokens (tarifs publics relevés le 04/12/2026). Environ 0,8 € par essai, à mesurer en phase 2.
- Rendu : hypothèse de 1 heure de vCPU par essai pour 30 s à 30 images par seconde (900 images à 4 s chacune). À environ 0,024 € l'heure de vCPU ([Hetzner](https://www.hetzner.com/cloud/general-purpose/)), environ 0,1 €.
- Stockage et bande passante : des fichiers de moins de 100 Mo gardés 30 jours, négligeable.

Total : environ 0,9 € par essai, donc 1 à 3 € par vidéo selon qu'il faut 1 ou 3 essais.

**Coûts hors infrastructure.**

- Équipe : pendant les phases 2 à 4, une équipe d'environ 7 étudiants, sans salaire. Après l'école, non chiffré.
- Licences : 0 € avec un moteur sous Apache 2.0, au moins 100 $ par mois avec Remotion au-delà de 3 personnes.
- Tests de phase 2 : 10 produits × 3 essais × 0,9 € ≈ 30 €.
- Acquisition : d'après obs01, environ 300 000 vues ont donné une centaine d'e-mails, souvent hors cible. Le contenu organique coûte donc surtout du temps, pour peu de contacts qualifiés.
- Juridique (relecture des CGU et du contrat de sous-traitance) et musique sous licence : non chiffrés à ce stade.

**Revenus.** Repères de prix : un monteur à 20 à 200 $ la vidéo courte (obs01), un freelance à environ 230 à 500 € pour 30 s de motion design ([Codeur](https://www.codeur.com/pages/combien-coute-video-promotionnelle-motion-design)), Canva Pro à environ 12 € par mois, CapCut Pro à environ 24 €, HeyGen de 29 à 149 $ ([HeyGen](https://www.heygen.com/pricing)).

Les fiches contredisent pour l'instant l'abonnement (H5 : obs04, obs08). Je compare donc plusieurs modèles, tous à tester :

| Modèle | Ce qu'il donne | Limite |
|---|---|---|
| Abonnement à 29 ou 49 € par mois pour environ 8 vidéos (3,6 à 6 € la vidéo) | marge brute d'environ 25 % à 29 € et 55 % à 49 € avec 3 essais, 75 à 85 % avec 1 essai | c'est ce que refusent les fondateurs d'obs08 tant que le canal n'a pas fait ses preuves |
| Paiement à la vidéo, entre le coût (1 à 3 €) et un monteur bas de gamme (20 $) | pas d'engagement, ce qui répond à l'objection d'obs08 | revenu irrégulier |
| Premières vidéos offertes | lève le doute sur la qualité | environ 3 € par vidéo offerte, à plafonner |
| Viser d'abord les équipes chez qui la vidéo ramène déjà des clients (piste d'obs08) | elles ont déjà un budget vidéo | segment plus étroit |

Financement : hypothèse, pendant l'école les coûts se limitent aux tests (environ 30 €) et aux éventuelles licences, payés par l'équipe. Au-delà, rien n'est prévu à ce stade.

## Ce qui relie les trois

La clause de GSAP est une contrainte juridique, mais elle oblige à prendre un moteur sous licence libre ou payante, ce qui change la technique et le coût. Le marquage imposé par l'AI Act, la protection des données de santé et le contrat de sous-traitance RGPD ont un coût de mise en place que le prix devra couvrir. Sans audit TikTok, l'utilisateur publie lui-même, et il gagne moins de temps. Le nombre d'essais fait l'essentiel du coût d'une vidéo : avec 3 essais, l'abonnement à 29 € laisse peu de marge, et chaque vidéo offerte coûte trois fois plus. La qualité technique (H6) et le modèle de revenu (H5) dépendent donc l'une de l'autre.

## L'hypothèse la plus risquée

H5 : « Une petite équipe paie pour recevoir régulièrement des vidéos fidèles à son produit. » Au départ, H5 parlait d'abonnement ; après obs04 et obs08, l'abonnement devient un modèle parmi d'autres.

C'est la plus risquée parce que le terrain la contredit déjà (obs04, obs08 ; obs07 la nuance), et que si elle est fausse, le projet tombe même avec un produit qui marche.

Comment je compte la traiter :

1. En phase 2, en entretien (pas d'entretien en T7, voir le cadrage) : avec le guide « The Mom Test », chercher qui a déjà payé pour une vidéo produit (monteur, agence, outil) et combien. Seuil fixé à l'avance : si moins d'un tiers des fondateurs interrogés ont déjà payé, je change de segment.
2. Puis un test de prix : une page qui présente les modèles du tableau avec leurs prix et un bouton de commande, et compter les clics par modèle. Seuil fixé à l'avance : si moins de 5 % des visiteurs ciblés cliquent sur un modèle payant, H5 est contredite.
3. Si personne ne paie : se tourner vers les agences et les freelances, qui facturent déjà des vidéos et pourraient utiliser Automotion pour produire plus vite.

**Deuxième risque, H6 :** « L'utilisateur trouve la vidéo publiable en 3 essais au maximum. » Une observation va déjà contre quand l'IA travaille seule : une développeuse a donné un cahier des charges de plusieurs pages et a obtenu quelque chose qui ressemblait à un PowerPoint animé (obs06). Test en phase 2 : un test à l'aveugle sur 10 vrais produits, validé si 7 vidéos sur 10 sont jugées publiables en 3 essais au plus, en mesurant le coût de chacune. Si ça ne passe pas : revenir à une bibliothèque de scènes à paramétrer, moins libre mais plus fiable.
