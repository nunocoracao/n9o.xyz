---
title: "Créez-le, utilisez-le, supprimez-le"
summary: "J'ai arrêté d'utiliser deux ou trois applis de santé parce que j'ai fait construire la mienne, et elle me va mieux. Le logiciel est devenu assez bon marché pour être créé pour une seule personne, pour un seul après-midi, ou à partir de quelque chose qui existe déjà. Alors, qu'est-ce qui vaut encore la peine d'être payé, et que faut-il construire ensuite ?"
description: "Le logiciel est devenu assez bon marché pour être créé pour une personne, pour un moment, ou à partir de quelque chose qui existe déjà. Ce que cela change pour les applis, les remparts qui restent, et les couches que quelqu'un doit encore construire."
categories: ["IA", "Tech"]
tags: ["ia", "agents", "logiciel", "vibe coding", "rétro-ingénierie", "produit"]
date: 2026-12-29
alt: "Deux mains tiennent un petit appareil artisanal affichant des arcs de progression colorés, tandis qu'un petit robot bleu serre la dernière vis. Autour, sur le bureau, un modèle de la Terre et du Soleil, une petite voiture, une corbeille de gadgets abandonnés et un bocal de perles lumineuses."
---

En avril, j'ai créé 30 applis en 30 jours, et cela ressemblait à un exploit gratuit. Aujourd'hui, en fin d'année, c'est ainsi que je règle la plupart de mes petits problèmes.

{{< article link="/posts/202604-vibe30/wrapup/" showSummary=true compactSummary=true >}}

Les modèles y sont pour beaucoup. METR, un groupe de recherche qui teste des systèmes d'IA, [mesure](https://metr.org/time-horizons/) la longueur que peut avoir une tâche logicielle, en temps nécessaire à un expert humain, avant qu'une IA n'échoue une fois sur deux. En mars 2022, le meilleur modèle testé atteignait environ 36 secondes. En février 2026, il atteignait environ 12 heures.

{{< timehorizon caption="La plus longue tâche logicielle que le meilleur modèle d'IA pouvait terminer une fois sur deux, mesurée en temps nécessaire à une personne. Survolez le graphique pour voir chaque modèle. La ligne en pointillés marque [le lancement de ChatGPT](https://openai.com/index/chatgpt/). Les marges sont larges, alors fiez-vous à la direction plus qu'à un chiffre isolé. Données : [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

Le graphique s'arrête en avril parce que les modèles ont dépassé le test. METR dit qu'ils l'avaient [saturé](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) en moins d'un an, et ne met plus cette page à jour.

Les modèles, eux, ne se sont pas arrêtés. Ce mois-ci a apporté [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) et [Claude Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). Sur Terminal-Bench 4.1, un test plus récent et plus difficile, ils résolvent [67,3 % et 73,0 %](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) des tâches. Ces chiffres viennent d'Anthropic, qui fabrique l'un des deux.

La plupart des logiciels dont j'ai besoin sont bien plus petits que ce que mesurent ces tests. Alors j'ai commencé à les demander.

## J'ai arrêté d'utiliser mes applis de santé

Je suivais mes objectifs de santé dans plusieurs applis, dont Zero pour le jeûne et MyFitnessPal pour l'alimentation. Pour l'usage que j'en faisais, c'étaient des compteurs avec une jolie interface. Et elles me harcelaient sans cesse, avec des publicités ou un abonnement de plus. Sur l'App Store américain, un an de Zero Plus est [affiché à 69,99 $](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) et un an de MyFitnessPal Premium [à 79,99 $](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), et le *« suivi sans publicité »* fait partie de ce que l'on paie.

Alors j'ai fait construire la mienne. Elle s'appelle Soma, et elle tourne sur mon iPhone et mon Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Écran d'accueil de Soma : niveau 1, cinq anneaux de progression concentriques à 59 %, et un jeûne en cours depuis 14 heures" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Carte d'exercice de Soma, avec pompes, tractions, abdos, squats et minutes d'entraînement, chacun avec un bouton pour en ajouter" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Deux widgets Soma sur l'écran d'accueil d'un iPhone, un pour le niveau et un pour les anneaux" />
{{< /gallery >}}

Le premier commit date du 23 décembre. Cinq jours plus tard, elle suit le jeûne, l'eau, l'exercice, le sommeil, l'alimentation, les compléments et le poids. Elle a des widgets, Siri, des niveaux et des badges. Elle n'a ni publicité, ni compte, ni serveur.

Quand je veux quelque chose de nouveau, j'envoie un message sur Telegram à [Watchfire](https://watchfire.io), l'outil que je développe pour gérer des sessions d'agents de programmation, et un agent le construit. Je voulais des jours de repos qui ne cassent pas ma série. Maintenant, je les ai. Avec les anciennes applis, il aurait fallu demander la fonctionnalité, puis attendre.

J'ai déjà arrêté d'utiliser deux ou trois applis. La mienne me va mieux, parce qu'elle n'a qu'à m'aller à moi.

Quand j'avais besoin d'un outil, je me demandais lequel acheter. Maintenant, je me demande d'abord si je peux simplement le faire construire. Avant, c'était le programme fini qui coûtait cher. Aujourd'hui, c'est ce qui sort de la machine, et je le vois se produire de trois façons.

## Un logiciel pour une personne

Soma en est le premier exemple. Une appli pour des millions de personnes est un compromis entre elles toutes, et la page des réglages est l'endroit où les désaccords ont fini. Une appli pour une seule personne n'a de compromis à faire avec personne.

L'idée est plus ancienne que les agents. En février 2020, l'écrivain Robin Sloan [décrivait](https://robinsloan.com/notes/home-cooked-app/) une appli de messagerie faite pour sa famille : *« Elle est impitoyablement simple ; nous l'adorons ; personne d'autre ne l'utilisera jamais. »* Il se présentait comme *« l'équivalent, en programmation, d'un cuisinier amateur. »*

Sloan sait programmer. Ce qui a changé, c'est que ce n'est plus nécessaire. Le 14 décembre, Anthropic [a lancé une bêta](https://claude.com/changelog/home-screen-widgets-from-claude) où *« vous pouvez désormais demander à Claude un widget personnel pour l'écran d'accueil »* dans son appli mobile. En moins d'une journée, Federico Viticci, de MacStories, [avait créé](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) un lecteur RSS, un moniteur pour ses Mac et un iPod classic qui contrôle Spotify. C'est une bêta réservée aux forfaits payants, avec de vraies limites. C'est aussi un logiciel pour exactement une personne, et on l'obtient en le demandant.

## Un logiciel pour un moment

Ma fille voulait comprendre les équinoxes et les solstices. Ils ne prennent sens que lorsqu'on voit en même temps la planète, son inclinaison et son orbite. Il y a quelques années, j'aurais cherché une vidéo ou un globe. Cette fois, j'ai demandé à un agent un modèle de la Terre avec lequel elle pourrait jouer. Cela a pris quelques minutes. Elle a joué avec, elle a compris, et elle est passée à autre chose. Elle ne l'a jamais redemandé.

Quelques mois plus tard, j'achetais une voiture, et j'ai fait construire un petit site pour comparer les modèles et les prix proposés par différents concessionnaires. Une fois la voiture achetée, je ne l'ai plus jamais ouvert.

Il y a trois ans, je n'aurais construit ni l'un ni l'autre, parce qu'ils ne valaient pas un week-end. Ils valaient quelques minutes. C'est pareil pour une présentation, qui peut désormais être un petit site qui n'existe que le temps d'une réunion.

## Un logiciel à partir d'un autre logiciel

La troisième façon part de quelque chose qui existe déjà.

[REA](https://github.com/morluto/rea), pour Reverse Engineer Anything, est un outil open source qui permet à un agent de programmation de piloter des décompilateurs et d'inspecter des applis. Son [paquet npm](https://www.npmjs.com/package/rea-agents) a été téléchargé environ 5 500 fois au total de juillet à septembre. En octobre, il l'a été environ 2 millions de fois. Le programme installé sur votre ordinateur n'a jamais été fait pour être lu. Désormais, un agent peut en lire une bonne partie.

{{< github repo="morluto/rea" >}}

Il n'est même pas nécessaire de l'ouvrir. Le développeur Brandon Thomas a publié des versions open source de sept applis Adobe, dont Photoshop, Premiere et Lightroom, écrites avec Claude, comme [l'a rapporté Notebookcheck](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). Son projet se dit *« [particulièrement attentif à ne pas toucher à Ghidra](https://news.ycombinator.com/item?id=50029182) »*, un décompilateur populaire. Il copie ce que font les applis, pas leur code. Elles en sont à leurs débuts et n'égalent pas encore Adobe, mais observer un programme peut suffire pour commencer à le reconstruire.

Et puis il y a GTA VI. Il est sorti en novembre sur consoles, sans date pour le PC. En quelques jours, des gens [utilisaient l'IA pour tenter de le faire tourner sur PC](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). C'est l'exemple que je trouve le plus utile, parce qu'il montre la limite. Ces projets ne sont pas un nouveau jeu. Ils [prennent la version Xbox et la recompilent](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), et ils ont besoin de ses fichiers, dont l'éditeur, Take-Two, affirme qu'ils ont été volés. GitHub a appliqué cette seule demande de retrait à 3 007 dépôts. Interrogé sur cette tendance, le PDG de Take-Two a dit qu'il [n'y voyait pas de menace financière](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

Le code s'est ouvert, même compilé. Le monde, l'art et les droits, non.

J'ai donc aussi essayé l'inverse : un jeu 3D à partir de zéro, avec son propre monde et ses propres créatures. Les résultats sont incroyables. Voici l'une d'elles, qui tourne dans un navigateur :

{{< figure src="creature.webp" alt="Une petite créature 3D à quatre pattes, avec d'immenses yeux sombres cerclés de bleu-vert, des bois semblables à des branches, un manteau de feuilles et de fourrure claire, et des pattes griffues, sous une lumière chaude de studio" caption="Personne n'a modélisé cette créature. Les agents ont écrit du code qui la fait pousser, des bois jusqu'aux feuilles de son pelage." >}}

Il n'y a derrière elle aucun fichier de modèle 3D, ni aucun pack de ressources d'artiste. Son corps, sa fourrure, ses feuilles et ses yeux sont tous générés par du code, tout comme sa façon de bouger. Même l'éclosion est du code :

{{< video src="hatching.mp4" poster="hatching.webp" ratio="1080/862" autoplay=true loop=true muted=true caption="Un œuf qui éclot dans le navigateur. L'œuf, le nid et le nouveau-né sont tous dessinés par du code." >}}

Ce n'est pas encore un jeu fini, et le rendre amusant reste mon travail. Mais je ne m'attendais pas à aller aussi loin simplement en demandant.

## Pas seulement pour des jouets

Vous pourriez dire que tout cela, ce sont de petites choses, pour ma famille et moi. Alors voici les logiciels que je fais pour les autres.

[Blowfish](https://blowfish.page), mon thème open source pour sites web, a [presque 3 000 étoiles](https://github.com/nunocoracao/blowfish) sur GitHub, et ce blog tourne dessus. Hier, j'ai publié la [version 3.16](https://blowfish.page/blog/202612-blowfish-v3-16/), la plus grosse mise à jour depuis la version 3. La page d'accueil de sa documentation est passée de 2,2 Mo à 190 Ko et, sur un téléphone simulé, son contenu principal s'affiche maintenant en 2,3 secondes au lieu de 12,9. Un agent a fait toute ma part de [cette version](https://github.com/nunocoracao/blowfish/releases/tag/v3.16.0), et de la version correspondante de son projet frère, [Blowfish Tools](https://github.com/nunocoracao/blowfish-tools/releases/tag/v3.16.0). Le reste est venu de personnes qui utilisent le thème et ont envoyé des correctifs.

{{< github repo="nunocoracao/blowfish" >}}

Je viens aussi de publier la [version 12 de Watchfire](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed), entièrement construite avec Watchfire : les agents l'ont écrite dans des sessions gérées par la version précédente. Le plus grand changement, c'est que le travail terminé peut maintenant être vérifié avant d'être intégré. Si un test échoue, l'agent reçoit l'erreur et a jusqu'à trois essais pour la corriger, et s'il n'y arrive toujours pas, la tâche m'attend. Il y a aussi une boîte de réception unique pour tout ce qui demande mon attention, une page pour relire les modifications et renvoyer des commentaires à l'agent, et des exécutions qui reprennent là où elles en étaient après un plantage ou une limite d'utilisation.

{{< github repo="watchfire-io/watchfire" >}}

Ceux-là ne se suppriment pas. Les sites d'autres personnes tournent avec Blowfish, et quand une version en casse un, c'est moi qu'elles viennent voir, pas l'agent. Écrire ne coûte presque plus rien. Être la personne qu'on vient voir, si.

## Ce qui ne devient pas bon marché

Les investisseurs se demandent déjà ce qui vaudra encore la peine d'être payé. Chegg, qui vend de l'aide aux devoirs, [a perdu 48 % de sa valeur en Bourse](https://fortune.com/2025/10/28/chegg-layoffs-ceo-dan-rosensweig-poster-child-ai-slashing-staff-shares/) en une journée en 2023, après avoir averti que ChatGPT freinait sa croissance. Deux ans plus tard, l'entreprise a supprimé 45 % de ses effectifs en invoquant les *« nouvelles réalités de l'IA »*. Cette année, la peur a gagné des entreprises bien plus grandes. Début décembre, Adobe, Intuit, Salesforce et ServiceNow avaient [perdu 298,6 milliards de dollars de valeur boursière](https://stockdecider.com/research/software-stocks-ai-sell-off-2026) à elles quatre, près de 44 % de ce qu'elles valaient en début d'année.

Mais leurs ventes n'ont pas baissé. La même analyse montre que le chiffre d'affaires cumulé des quatre augmente de 13,6 %, et Adobe vient d'annoncer [une année record](https://news.adobe.com/news/2026/12/adobe-q4fy26-financial-results), même si l'entreprise [prévoit une croissance plus lente](https://ppc.land/adobes-recurring-revenue-growth-to-slow-to-3-as-ai-reroutes-its-buyers/) pour la prochaine. Chegg a perdu des clients. Les quatre autres ont perdu le bénéfice du doute.

Si une appli n'est qu'une interface posée sur quelques compteurs, je ne paie plus pour elle. Je ne pense pas que le logiciel payant disparaisse, parce que demander exige encore un effort et que le résultat n'est pas toujours juste. Mais la liste des choses qui valent la peine d'être payées raccourcit. Voici ce qui, à mon avis, y reste, du plus solide au moins solide.

**Le risque.** Parfois, on paie pour que quelqu'un soit responsable quand ça casse. Personne ne veut qu'un système de paie fait maison, ou une détection de fraude faite maison, le lâche sans prévenir.

**Les autres.** Je peux refaire une appli de messagerie. Je ne peux pas refaire le fait que tous les gens que je connais soient déjà sur l'une d'elles. Et si chacun de nous a une version différente d'un outil, nous ne partageons plus un outil. Il en va de même pour la collaboration sur des documents, des projets ou toute ressource partagée.

**Les données.** Les idées de repas de Soma viennent d'une liste de 97 aliments. MyFitnessPal en a [20,5 millions](https://www.myfitnesspal.com/). Si j'en avais besoin, je paierais encore. Les données propriétaires valent la peine d'être payées, parce qu'on ne peut pas les reconstituer facilement.

**La maintenance.** Pour Soma, elle compte à peine, parce qu'il me suffit de redemander. Dès que d'autres personnes dépendent de quelque chose, elle compte beaucoup. On ne sait pas encore non plus quelle part de ces logiciels cassera au fil des mises à jour des systèmes et des correctifs de sécurité.

**La puissance de calcul.** Certaines choses en demandent beaucoup. On peut la louer, mais on a alors une facture et une dépendance à gérer. Les plus grands modèles d'IA en sont l'exemple évident : aujourd'hui, impossible de les faire tourner chez soi sans dépenser beaucoup en matériel.

Il y en a une autre, moins confortable. J'ai arrêté de louer des applis, mais je dépends maintenant de l'entreprise dont le modèle les construit. Futurism [rapporte](https://futurism.com/future-society/gta-publisher-concerned-ai-pc) qu'Anthropic a donné pour consigne à ses modèles de ne pas recréer de jeux existants. On peut être d'accord avec cette règle, et je comprends pourquoi elle existe, tout en remarquant qui a le pouvoir de l'écrire.

## Ce qui doit exister maintenant

Voilà les remparts. Relisez la même liste, et c'est aussi la liste de ce qui manque. C'est également ce que tout le monde semble construire en ce moment. Ce sont des espaces encombrés, où beaucoup d'acteurs s'attaquent aux mêmes problèmes. Je ne crois pas qu'un seul soit résolu.

{{< inlinesvg src="layers.svg" alt="Schéma animé. En haut, une rangée de petites icônes d'applis qui apparaissent et disparaissent sans cesse. En dessous, quatre couches solides qui restent en place : travailler ensemble, la confiance, l'entretien et vos données." caption="Les applis vont et viennent. Les couches en dessous doivent rester." >}}

**Vos données doivent vivre en dehors de l'appli.** Si les applis sont jetables, les données ne peuvent pas l'être. Aujourd'hui, la plupart des applis gardent leur propre copie, si bien que supprimer l'appli peut revenir à supprimer votre historique avec elle. Cela devrait être l'inverse : les données restent dans un seul endroit que vous contrôlez, et chaque nouvelle appli demande l'autorisation de s'en servir. L'app Santé d'Apple le fait déjà pour les données de santé. L'essentiel du reste de votre vie n'a rien de tel.

**Quelqu'un doit faire tourner tout cela.** Le système d'un téléphone est mis à jour, une API change, et une centaine de minuscules applis cassent sans que personne ne le remarque. Une appli iPhone signée avec un compte Apple gratuit [cesse de fonctionner au bout de 7 jours](https://developer.apple.com/support/compare-memberships/). Les plateformes n'ont pas été conçues pour des logiciels à un seul utilisateur.

**Quelqu'un doit les vérifier.** La plupart des gens ne liront jamais le code des logiciels qu'ils demandent, et ils ne devraient pas avoir à le faire. Mais ces logiciels verront leur santé, leur argent et leurs messages. Il faut quelque chose pour les tester, limiter ce à quoi ils peuvent toucher, et dire en mots simples ce qu'ils font.

**Ma version doit fonctionner avec la vôtre.** Si chaque membre d'une équipe a son propre outil, il faut quand même travailler sur le même projet. Les applis peuvent toutes être différentes, tant que ce qu'elles partagent ne l'est pas : les mêmes données, les mêmes autorisations et le même historique.

Et quelqu'un doit suivre le travail. Quand plusieurs agents avancent en même temps, il faut voir ce que fait chacun, lequel vous attend et ce qui est terminé. C'est sur cette couche que je travaille, donc je ne suis pas neutre. Watchfire ne fabrique pas les agents. Il gère les sessions dans lesquelles ils travaillent.

Les entreprises qui font les modèles prendront certaines de ces couches. Les widgets de Claude construisent déjà la chose et la mettent sur votre téléphone. Mais je ne voudrais pas que la même entreprise écrive mes logiciels, les vérifie et détienne toutes les données avec lesquelles ils fonctionnent. Ces couches devraient être neutres. L'espace est encombré, mais je pense que cette partie reste ouverte.

## Ce qui vaut la peine d'être fait

Tout cela parle de produits. Mais quand fabriquer quelque chose coûte cher, il faut une raison qui le paie : des clients, un marché, un plan. Quand c'est facile, la raison peut être n'importe laquelle.

Cela peut être de l'art. J'aime mes créatures, et je continuerais à en faire même si personne ne jouait jamais au jeu. Cela peut être une façon de dire quelque chose que vous n'avez jamais eu les compétences pour dire. Cela peut être quelque chose à partager, comme [la compagne IA que j'ai construite avec ma fille]({{< ref "posts/202601-building-eva" >}}). Et cela peut être de l'aide. Un modèle de la Terre est une très mauvaise affaire et une très bonne réponse à la question d'un enfant. Blowfish est gratuit, et d'autres construisent avec lui leur propre place sur internet.

Rien de tout cela ne survivrait à un business plan, et ce n'est plus nécessaire. Si n'importe qui peut fabriquer presque n'importe quoi, en être capable dit très peu de choses. Pourquoi vous l'avez fait, et pour qui, en dit bien plus.

Si je devais faire une prédiction, ce serait que l'industrie du logiciel est sur le point de beaucoup changer, et bientôt. Quelques grands gagnants posséderont les parties coûteuses, comme les modèles et le cloud. Autour d'eux, il y aura bien plus de petits outils, faits par bien plus de gens. Et les applis du milieu, celles qui sont surtout une interface, vont passer un mauvais moment.

Que devriez-vous faire ? Je ne sais pas. C'est enthousiasmant et existentiel à la fois, souvent le même jour. Ce qui marche pour moi, c'est de rester curieux, d'apprendre les outils et d'essayer des choses.

Alors créez-le, utilisez-le, supprimez-le. Et si vous n'arrivez pas à vous résoudre à le supprimer, c'est sans doute que vous avez fait quelque chose qui mérite d'être gardé.
