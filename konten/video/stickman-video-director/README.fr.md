[🇺🇸 EN](README.en.md) · [🇨🇳 简中](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇰🇷 한국어](README.ko.md) · [**🇫🇷 FR**](README.fr.md) · [🇧🇷 PT-BR](README.pt-BR.md) · [🇹🇷 TR](README.tr.md) · [🇮🇩 ID](README.id.md)

# 🎬 Stickman Video Director

Transformez un sujet, un article ou un script en vidéo d’animation stickman pour une chaîne YouTube sans visage : visuels, voix off, sous-titres et effets sonores orchestrés jusqu’à une vidéo prête à publier. Gratuit et open source sous licence MIT — vous ne payez que les API tierces que vous choisissez de connecter (par exemple Google Gemini, Claude ou ElevenLabs). Pensé pour la vulgarisation scientifique, la psychologie sombre, les fables technologiques, les récits viraux et le storytelling.

**11 styles visuels** — A1–A6 pour le Director Mode, B1–B5 pour l’Autopilot Mode, A7 bientôt. Les galeries complètes avec GIF/MP4 d’aperçu sont dans les fichiers de détail en fin de document ; le Skill opérationnel est `skills/directing-stickman-videos/SKILL.md` dans ce dépôt.

Amont : https://github.com/kaomei/stickman-video-director

<a id="creation-modes"></a>

## Deux façons de créer vos vidéos

**Vous voulez maîtriser chaque plan ? A · Director Mode. Vous voulez une vidéo terminée sans assembler les scènes vous-même ? B · Autopilot Mode.** Un projet, deux méthodes de production.

|  | A · Director Mode | B · Autopilot Mode |
|:---|:---|:---|
| Principe | Vous gardez la main, l’IA prépare la mise en scène : découpage et prompts, puis vous contrôlez génération et montage. | Donnez un sujet ou un objectif, récupérez une vidéo : illustrations, voix off, sous-titres, micro-animations et assemblage sont automatisés. |
| Durée | Idéal pour les formats courts, 30 secondes à 3 minutes ; plus long, séquence par séquence. | Pensé pour les formats longs, notamment les vidéos avec voix off de 10 minutes et plus ; convient aussi aux formats courts et aux séries narratives. |
| Outils | Assistant IA compatible avec les Skills pour préparer les plans ; génération dans Google Flow, Runway, Luma, Kling, etc. ; assemblage dans CapCut ou Premiere. | Agent de développement IA comme Codex ou Claude Code, capable de lire/écrire des fichiers, d’appeler des outils et d’exécuter des commandes. |
| Rendu | Séquences animées générées une par une : gestes, mise en scène, interactions entre personnages. | Illustrations de storyboard + animations locales : expressions, réactions et mouvements d’objets accompagnent la narration, avec coupes, zooms et panoramiques. Les seuls mouvements de caméra ou apparitions de texte ne comptent pas comme animation de la scène. |
| Livrable | Proposition de réalisation, storyboard, prompts vidéo par séquence et indications sonores. | Un fichier vidéo complet avec voix off, sous-titres et micro-animations. |

Les deux méthodes partent d’un sujet brut, d’un lien web ou d’un script complet. Format (9:16, 16:9, 1:1), langue de narration et voix off sont libres ; les durées ci-dessus sont des recommandations, pas des limites strictes. Le Director Mode fonctionne dans les fenêtres de conversation IA classiques ; l’Autopilot exige un agent ayant accès aux fichiers et au terminal (Claude Code, OpenAI Codex, Cursor).

Pour vous rapprocher au mieux des exemples, l’auteur recommande **Codex** : ses exemples ont été créés et testés avec Codex. Le Skill s’installe aussi dans Claude Code, Cursor, Antigravity ou d’autres agents ayant accès aux fichiers et au terminal, mais modèles, configuration des outils et mode d’exécution peuvent produire des résultats différents.

Des partenaires API (SJolt, APIMart, Renoise) sont présentés dans le fichier de détail sponsors/feuille de route.

<a id="quick-start"></a>

## Bien démarrer

Envoyez le message suivant à votre assistant IA :

```text
Installe ce Skill pour moi :
https://github.com/kaomei/stickman-video-director

Une fois l’installation réussie, lis immédiatement le fichier SKILL.md installé.
Explique simplement les livrables, les outils nécessaires et le déroulement des deux modes.
Donne-moi des exemples de demandes prêts à l’emploi.
Selon mon projet, indique ce qui manque encore et la prochaine étape concrète.
```

<a id="director-start"></a>

### A · Director Mode : des prompts de storyboard, séquence par séquence

```text
Utilise Director / le mode A pour transformer le sujet, le texte ou le besoin ci-dessous
en vidéo stickman :
[Indique le sujet, colle ton texte ou décris directement ton besoin]

Format : paysage 16:9, style A3 « Préhistoire et cavernes », 30 secondes pour commencer.
Présente-moi d’abord une proposition de réalisation.
Après ma validation, fournis les prompts vidéo de chaque séquence.
```

Parcours : sujet et besoins → scénario → validation des trois vues du personnage si nécessaire → prompts de storyboard détaillés → génération des séquences et montage manuels. La proposition comprend structure du récit, voix off par séquence, actions, plans et travail sonore. Copiez ensuite les prompts un par un dans [Google Flow](https://flow.google.com/) ou un autre outil de génération vidéo, puis ajoutez les sous-titres et finalisez dans CapCut ou un logiciel similaire. Pour une première vidéo : [guide visuel de production sur X](https://x.com/CrazyKaomei/status/2102311241046008268) (fil avec démonstrations vidéo étape par étape).

<a id="autopilot-start"></a>

### B · Autopilot Mode : d’une demande à une vidéo longue

```text
Utilise Autopilot / le mode B pour transformer le sujet, l’article, le post,
l’actualité ou le besoin ci-dessous en une vidéo accrocheuse pour YouTube :
[Colle le contenu ou le lien, ou décris ton objectif de promotion]

Format : 5 à 10 minutes, paysage 16:9, style B1 « Trait minimaliste »,
avec voix off, sous-titres et effets sonores.

Vérifie d’abord la configuration de la génération d’images, de la voix et de l’assemblage vidéo.
Propose ensuite un scénario et un aperçu vidéo de 20 secondes avec le son.
Après ma validation, réalise automatiquement la vidéo complète en calant les visuels
sur le rythme de la voix off. Livre le fichier vidéo final, sans assemblage manuel de ma part.
```

Parcours : sujet, contenu ou objectif → validation du scénario → validation d’un aperçu vidéo de 20 secondes avec le son → production automatique → livraison de la vidéo complète. L’assistant adapte le storyboard, génère visuels et narration, ajoute sous-titres et effets sonores, puis assemble au rythme de la voix off ; votre rôle consiste surtout à valider scénario et aperçu. Au premier lancement, il vérifie la configuration requise et explique étape par étape ce qui manque et comment le compléter. Si une image ou une voix ne convient pas, retouchez seulement la séquence concernée et conservez ce qui est déjà validé.

**Finition facultative, deux modes :** une fois la vidéo finale validée, passez au kit de miniature et de publication ci-dessous, ou terminez là. Aucun changement de mode ni réinstallation nécessaire.

<a id="style-gallery"></a>

## Les styles en un coup d’œil

### A · Director Mode (séquences animées générées)

- **A1 Noir et blanc classique** — encre noire sur blanc ou blanc sur noir, quelques touches vives ; métaphores visuelles (l’anxiété devient une cage, l’attention une batterie à plat). Science, psychologie, développement personnel, décryptages économiques, concepts abstraits. Variantes A1.1 noir sur blanc, A1.2 blanc sur noir.
- **A2 Pop moderne** — personnage reconnaissable au bonnet rouge et t-shirt jaune. A2.1 Tech minimaliste : espace blanc, quadrillage discret, interfaces vitrées, lueurs cyan. A2.2 Récit en couleurs : décors colorés, profondeur, lumière cinématographique. Outils d’IA, produits tech, tutoriels, progrès personnels, aventures, quotidien.
- **A3 Préhistoire et cavernes** — traits bruts, tons terreux, réactions exagérées ; nos problèmes transposés au milieu des feux de camp et des peaux de bêtes (inspiré de @Zenn0009). Satire du travail, nature humaine, scénarios préhistoriques, humour noir, fables, histoires d’anglais pour enfants.
- **A4 Histoires réconfortantes** — décors colorés du quotidien (gare, chambre, café), lumière douce, gestes discrets, gros plans émotionnels. Relations, émotions, habitudes, développement personnel, récits chaleureux qui accueillent aussi l’épuisement.
- **A5 Cartoon historique** — têtes rondes blanches, contours affirmés, décors d’époque colorés ; costumes et bâtiments situent l’action (samouraï d’Edo, Égypte antique). Histoire du monde, civilisations, vie quotidienne d’autrefois, personnages historiques, anecdotes. Contribution style/prompts : Lawal Ridwan / @leksautomate.
- **A6 Amber Noir** — silhouette en sweat orange, reflets ambrés, ombres prune, villes en profondeur, caméra retenue (inspiré de @IfverseTales). Scénarios hypothétiques (« et si tout coûtait 10 000 fois moins cher ? »), fables modernes, psychologie, découvertes insolites, retournements.
- **A7 Bientôt** — nouveaux styles Director en cours d’entraînement ; l’amont prévoit de les débloquer à 5 000 étoiles GitHub.

### B · Autopilot Mode (illustrations + micro-animations locales, série maintenue séparément des A)

- **B1 Trait minimaliste** — papier presque blanc, traits noirs vivants, quelques accessoires colorés, titres utiles ; visages expressifs. Vulgarisation YouTube, éducation, psychologie, développement personnel, travail, présentations de produits.
- **B2 Dessin à la main en couleur** — traits fins, couleurs douces, papier chaleureux, sous-titres sur papier ivoire, métaphores illustrées (inspiré de @PsychToonsHQ). Psychologie quotidienne, sommeil, habitudes, attention, développement personnel.
- **B3 Style TV rétro** — personnages blancs et gris arrondis sur fond sombre, halo discret, fines lignes de balayage, texte blanc épuré (inspiré de @BradikininVideos). Science du quotidien, psychologie, comportement animal, curiosités, petits mystères.
- **B4 Thriller de survie** — têtes rondes blanches, gants blancs, ouvertures à demi dans l’ombre, gros plans troublants, menaces surgissant du noir ; narration « Brian », ambiance discrète continue, effets liés au récit sans couvrir la voix (inspiré de @BeanieSurvives). Règles de survie, légendes urbaines, évasions face au désastre, suspense à retournement.
- **B5 Explications par un personnage** — présentateur distinctif dans un coin qui raconte pendant que les stickmen jouent l’idée ; papier aux tons chauds, mots-clés noirs et rouges, poids exagéré, rebonds, accessoires qui se transforment ; lèvres, expressions et sous-titres suivent la voix, effets sur les gestes, musique discrète. Vulgarisation, psychologie du quotidien, observations, culture populaire, commentaires pleins d’humour. Utiliser un personnage connu comme présentateur nécessite une autorisation.

<a id="thumbnail-publishing-kit"></a>

## Kit de miniatures à fort taux de clic et de publication (finition facultative)

Pour les deux modes, dans le même workflow une fois l’animation terminée : miniature assortie au personnage et au style validés, titres à fort potentiel de clic, accroches de participation et métadonnées YouTube prêtes à publier. Après validation de la vidéo finale, l’assistant propose ce pack ; acceptez ou passez l’étape sans retarder la livraison, sans prompt à copier. Vous pouvez aussi le demander directement (prompt dans le fichier de détail miniature/FAQ).

- **Image de miniature** : couverture horizontale 16:9 adaptée au personnage, au style, à la palette et au conflit approuvés ; générée directement si un outil d’image adapté est disponible et si les frais éventuels sont autorisés, sinon l’assistant explique la limite et livre le texte.
- **5 variantes de titres** : intention de recherche, ressorts de curiosité, large public.
- **Description YouTube Studio et SEO** : résumé du sujet, tags pertinents, repères temporels fondés sur le montage final ou une timeline vérifiée.
- **Accroche pour le commentaire épinglé** : une question invitant à une vraie discussion.
- **Checklist avant publication** : zones de sécurité mobile, contraste, exactitude du contenu, état de vérification des droits. Aucune garantie de validation Content ID ni d’éligibilité à la monétisation.

Principe de conception : contradictions visuelles fortes, silhouettes nettes, typographie lisible sur mobile. Une demande anticipée sur la base du script approuvé produit des brouillons ; les contrôles dépendant du montage final restent en attente. Aucun envoi ni publication automatique : téléchargez la miniature et copiez le texte dans YouTube Studio ou TikTok.

<a id="faq"></a>

## Questions fréquentes

**Vraiment gratuit ?** Oui : gratuit et open source sous MIT, usage personnel et commercial, aucun abonnement (contrairement aux SaaS à 30–60 $/mois cités par l’amont). Vous payez uniquement votre consommation d’API tierces selon les modèles connectés.

**Cohérence des personnages ?** En Autopilot, les images du personnage sont créées avant la production puis réutilisées dans les scènes, donc l’apparence reste relativement stable. En Director, la génération repose surtout sur le texte : si coiffure, vêtements ou autres traits sont complexes, ajoutez une image de référence du personnage et réutilisez-la pour les clips suivants.

**Quels outils, quel modèle d’image ?** Pas besoin de coder. Les exemples utilisent le modèle d’image intégré à GPT, sans API supplémentaire ; avec un autre agent, utilisez les outils d’image de son environnement. Un présentateur B5 représentant une personne réelle ou un personnage complexe exige une image générée ou validée, pas un visage de remplacement dessiné par code. Les crédits vocaux des exemples n’imposent aucun fournisseur : faites configurer le service choisi et validez un court extrait avant la vidéo complète. Les styles prédéfinis sont des points de départ, pas des restrictions — polices, effets de texte, langue et mise en page s’adaptent sur demande.

**Sans script déjà rédigé ?** Oui : idée brute, réflexion spontanée, lien d’actualité ou article entier. L’IA extrait le conflit central, écrit une accroche de 3 secondes et adapte récit et plans au sujet, à la durée visée et au style, avec rythme comique et indications de voix off.

**Comment éviter l’ennui ?** Accroche des 3 secondes (contradiction visuelle immédiate ou question intrigante), métaphores visuelles (anxiété = roue de hamster qui rétrécit, épuisement = batterie à 1 %), rythme et pauses comiques avec plans de réaction et indications d’effets sonores, dans l’esprit de Casually Explained.

**Monétisation YouTube/TikTok ?** L’amont affirme que des arcs narratifs sur mesure, un rythme unique et des mises en scène originales donnent un résultat original, et que des centaines de chaînes stickman monétisent via le YouTube Partner Program. Ce n’est pas une garantie : le kit ci-dessus dit explicitement que Content ID et éligibilité à la monétisation ne sont pas garantis.

**Faut-il programmer ou un GPU coûteux ?** Non, ni RTX haut de gamme ni programmation. Director : conversation dans tout assistant compatible Skills. Autopilot : agents comme Claude Code, Codex ou Cursor, en demandes en langage courant ; la génération visuelle lourde passe par des API cloud légères ou un rendu procédural, pas par votre matériel local.

<a id="community"></a>

## Communauté et licence

Communauté Telegram : https://telegram.me/stickmanskill — proposez un style (lien de référence visuelle + niche) ou présentez une vidéo réalisée avec l’outil pour le README et la chaîne YouTube officielle. Sur X, [@CrazyKaomei](https://x.com/CrazyKaomei) publie workflows vidéo quotidiens, outils d’automatisation et procédures de croissance de chaîne. Feuille de route par paliers d’étoiles et styles prévus : voir le fichier de détail sponsors/feuille de route.

Licence [MIT](https://github.com/kaomei/stickman-video-director/blob/main/LICENSE) : utilisation, modification, distribution et exploitation commerciale autorisées, en conservant mention de droit d’auteur et licence lors d’une distribution du projet ou d’une partie substantielle. Fourni « en l’état », sans garantie.

## Detail Files

- `~/workspace/custom-skills/video/stickman-video-director-fr-styles-a-detail.md` — galerie A1–A7 complète : rendus, usages, exemples, crédits d’inspiration, GIF/MP4 d’aperçu. À ouvrir avec `muse.read` pour choisir ou construire un style Director.
- `~/workspace/custom-skills/video/stickman-video-director-fr-styles-b-detail.md` — galerie B1–B5 complète : rendus, son, usages, exemples, voix des exemples, GIF/MP4. À ouvrir avec `muse.read` pour choisir ou construire un style Autopilot.
- `~/workspace/custom-skills/video/stickman-video-director-fr-thumbnail-faq-detail.md` — 6 exemples de miniatures avec légendes, prompt de lancement du kit, FAQ amont complète. À ouvrir avec `muse.read` pour produire le kit ou citer une réponse exacte.
- `~/workspace/custom-skills/video/stickman-video-director-fr-sponsors-roadmap-detail.md` — partenaires API (SJolt, APIMart, Renoise : offres et prix annoncés), feuille de route 1 000–10 000 étoiles, styles visuels prévus. À ouvrir avec `muse.read` pour ces sujets seulement.
