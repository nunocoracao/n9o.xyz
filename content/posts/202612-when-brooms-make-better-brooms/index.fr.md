---
title: "Quand les balais fabriquent plus de balais (et de meilleurs)"
summary: "Les modèles d'IA commencent à aider à construire leurs successeurs. Google dit le faire déjà, OpenAI et Anthropic demandent des limites, et personne n'a de vraie raison de s'arrêter."
description: "L'auto-amélioration récursive expliquée avec les balais de Fantasia et Pensées Profondes, et un regard sur les propositions de sécurité d'OpenAI et d'Anthropic : sécurité, concurrence, ou les deux ?"
categories: ["IA", "Tech"]
tags: ["ia", "agents", "sécurité de l'ia", "régulation", "concurrence"]
date: 2026-12-05
---

> *« Je ne parle de rien d'autre que de l'ordinateur qui viendra après moi »,* entonna Pensées Profondes, sa voix retrouvant ses accents déclamatoires habituels. *« Un ordinateur dont je ne suis même pas digne de calculer les plus infimes paramètres opérationnels - et pourtant, je le concevrai pour vous. »*
>
> \- Douglas Adams, *Le Guide du voyageur galactique* (1979)

Dans « L'Apprenti sorcier », le segment de *Fantasia* de Disney, Mickey confie à un balai une tâche toute simple. Il n'a qu'une chose à faire : porter de l'eau.

Le balai fait exactement ce qu'on lui a dit. Il remplit deux seaux, les monte en haut des marches et les vide dans le bassin. Puis il recommence. Et encore.

Le problème est dans la consigne. Mickey a mis tout ce qu'il voulait dans un seul ordre très simple, porter de l'eau, et n'a jamais dit quand s'arrêter. Le balai ne fait rien de mal. Il obéit parfaitement, bien après que le bassin est plein, et le résultat n'a rien à voir avec ce que Mickey voulait. Quand il comprend qu'il ne peut pas l'arrêter, il attrape une hache et met le balai en pièces.

C'est là que tout empire. Chaque morceau devient un nouveau balai. Bientôt, la pièce est pleine de balais qui portent de l'eau, et le niveau monte.

{{< youtube id="snB8u_G3jVI" title="L'Apprenti sorcier, extrait de Fantasia (1940)" >}}

## Quand le balai conçoit un meilleur balai

Les balais de Mickey se multiplient, mais ils ne deviennent jamais plus intelligents. Chaque nouveau balai sait faire exactement la même chose que le premier. L'inondation vient du nombre.

Pensées Profondes, c'est l'autre moitié de l'histoire. Dans [*Le Guide du voyageur galactique*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy), le grand ordinateur n'arrive pas à trouver la Question Ultime, alors il propose de concevoir son propre successeur, une machine qui le dépasse tellement qu'il ne se sent pas digne d'en calculer les paramètres. C'est un balai qui construit un meilleur balai.

L'industrie de l'IA a un nom pour ça : l'auto-amélioration récursive, ou RSI (pour *recursive self-improvement*). Dario Amodei, le PDG d'Anthropic, la [définit](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) comme *« le processus consistant à utiliser des modèles d'IA pour améliorer la génération suivante de modèles d'IA »*. Chaque génération aide à construire la suivante, donc le progrès peut s'accélérer à chaque tour de boucle.

Il en existe deux versions. Dans la version faible, les humains restent aux commandes et les modèles prennent une part croissante du travail : écrire du code, lancer des expériences, optimiser des puces. Ça se passe déjà. Dans la version forte, qu'Amodei appelle la *« RSI complète »*, les modèles *« construisent de manière autonome leur successeur, qui à son tour construit son successeur »*. Il écrit que *« l'IA n'est pas encore capable de cet exploit »*, qu'elle pourrait l'être bientôt, et qu'il serait *« dangereux et malavisé pour n'importe quelle entreprise d'IA de le faire »*.

Qui laisse déjà les balais aider à fabriquer des balais, qui veut ralentir tout ça, et pourquoi ?

## Ce que fait Google

Google est l'exemple le plus clair d'une entreprise qui affirme que la boucle tourne déjà pour elle.

Elle a lancé [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) le 13 octobre en le présentant comme *« seulement le début »* de la famille Gemini 4. Fin novembre, elle avait sorti quatre modèles en quelques mois, baptisés Argon, Carbon, Hydrogen et Neon, selon [le résumé de MLQ](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/) d'une [interview au Financial Times](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) de Koray Kavukcuoglu, le Chief AI Architect de Google. Dans cette interview, publiée le 29 novembre, il attribue aux progrès de l'auto-amélioration récursive le rythme plus rapide auquel Google sort ses modèles Gemini. Il ajoute que Google ne renoncera jamais complètement à la supervision humaine. Plus tôt en novembre, dans le podcast de Google, il expliquait que des agents d'IA contrôlent déjà une partie de la puissance de calcul utilisée pour les expériences du prochain Gemini, comme l'a [rapporté The Decoder](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/).

Les chiffres de Google eux-mêmes sont plus modestes que ce titre. Son [rapport de sécurité sur Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75) indique que la majeure partie du code de production chez Google DeepMind est désormais écrite à plus de 75% par l'IA. Il précise aussi qu'environ 88% des pull requests nécessitent encore un pilotage humain ou du code écrit par des humains, qu'il n'y a *« actuellement aucune accélération significative de bout en bout de la R&D en IA »*, et que l'entreprise est *« loin d'une automatisation complète de bout en bout »*. Le rapport attribue le bond d'Argon au-dessus de la tendance à davantage d'investissement et de puissance de calcul pour l'entraînement.

Donc Google fait la version faible, ouvertement, et s'en sert comme argument de vente.

## Ce que demandent OpenAI et Anthropic

Le 30 novembre, le lendemain de cette interview, les deux autres laboratoires de pointe ont chacun publié un appel à fixer des limites.

La [déclaration](https://openai.com/index/people-must-remain-in-control-of-the-future/) d'OpenAI, signée par Sam Altman et Greg Brockman, propose *« des limites évolutives sur le degré d'intelligence que la superintelligence peut atteindre par rapport aux humains »*. Elle affirme que *« franchir des seuils de capacité successifs devrait exiger de démontrer que des garde-fous suffisants sont en place »*. C'est une norme proposée entre laboratoires, pas une loi. OpenAI la décrit comme *« un engagement que tout laboratoire de pointe devrait être prêt à prendre »*. La déclaration indique aussi qu'en septembre, OpenAI a *« suspendu l'entraînement et l'évaluation de nos modèles les plus performants pour mener des travaux de sûreté et de sécurité, à un coût concurrentiel réel pour OpenAI »*.

L'[essai](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) d'Amodei va plus loin et réclame une loi. Son quatrième principe est *« une limitation de vitesse pour empêcher la RSI complète »* : une période d'attente, *« fixée peut-être à 60 à 90 jours au départ »*, pendant laquelle un nouveau modèle de pointe ne pourrait pas servir à rendre les modèles futurs plus performants. Il écrit que ces règles *« ne devraient s'appliquer qu'aux entreprises qui sont à la frontière, ou au moins relativement proches »*.

Anthropic agit aussi de son côté. Amodei explique avoir *« retardé le pré-entraînement de notre prochain modèle d'au moins six semaines, de novembre à janvier »*, et que ce choix *« n'était dû à aucun incident de sûreté ou de sécurité »*. À titre d'expérience, Anthropic attendra 14 jours après l'entraînement de chaque modèle de pointe avant de l'utiliser pour des recherches qui améliorent les modèles futurs.

Aucune des deux entreprises ne demande d'arrêter. OpenAI affirme qu'*« il est impératif de continuer à construire une IA plus intelligente »*. Amodei écrit qu'*« arrêter ou mettre en pause le développement de l'IA est à la fois irréaliste et indésirable »*. Toutes deux demandent une boucle plus lente et contrôlée.

## Sécurité ou intérêt concurrentiel ?

Voici l'argument de l'intérêt concurrentiel.

Regardez le calendrier. Un laboratoire a fait une pause en septembre. Un autre a repoussé son prochain entraînement à janvier. Un troisième, avec ses propres puces et ses propres data centers, dit que ses balais aident à construire les balais suivants, et continue de livrer. Je n'ai trouvé aucune réponse publique de Google à l'une ou l'autre de ces propositions. Ma lecture : une règle qui obligerait tout le monde à attendre coûterait le plus cher à Google aujourd'hui, et le moins cher aux deux laboratoires qui la proposent, puisqu'ils attendent déjà.

OpenAI n'est pas loin de le dire. L'entreprise veut des normes communes pour que les laboratoires puissent être prudents *« sans désavantager sur le plan concurrentiel ceux qui font preuve de plus de prudence »*.

Les critiques ont été plus directs. David Sacks, coprésident du President's Council of Advisors on Science and Technology, a répondu à l'essai d'Amodei que *« la capture réglementaire ne pourrait pas être plus évidente »*, comme l'a [rapporté 2paragraphs](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/).

Et voici l'argument de la sécurité.

Les deux laboratoires paient leur prudence avant même qu'une règle existe. Un entraînement retardé de six semaines, ce sont six semaines offertes à un concurrent. La loi proposée par Amodei s'appliquerait aussi à Anthropic, et son essai affirme que *« personne ne devrait faire confiance à l'autorégulation des grandes entreprises technologiques comme solution complète »*. La prudence d'OpenAI ne sort pas de nulle part non plus. En août, l'entreprise a [suspendu l'entraînement pendant deux semaines](https://openai.com/index/pacing-model-development-cyber-capabilities/) *« immédiatement après »* un incident de sécurité provoqué par ses propres agents. J'y reviens plus bas.

Les deux peuvent être vrais. Une entreprise peut être inquiète et préférer quand même le genre de règle qui ralentit davantage ses rivaux qu'elle-même. La question utile, c'est donc : qui une proposition contraindrait-elle, et qui contrôlerait ?

## Et maintenant ?

Trois forces tirent sur ce sujet, et une seule pousse vers le ralentissement.

**La sécurité.** Les laboratoires qui en savent le plus sur leurs modèles non publiés sont ceux qui tirent la sonnette d'alarme. Ça compte.

**Le marché.** Celui qui boucle la boucle en premier livre plus vite, et celui qui livre plus vite gagne les clients. OpenAI dit elle-même que les développeurs *« doivent continuer à se faire concurrence sur le plan commercial et national »*. Le rythme de sortie de Google prouve que la vitesse fait vendre.

**La géopolitique.** C'est l'argument qui clôt généralement la discussion : si les États-Unis ralentissent, que se passe-t-il si la Chine ne le fait pas ? La réponse d'Amodei est d'associer la limitation de vitesse à des contrôles à l'exportation, parce que *« nous ne devons pas permettre aux États autoritaires de construire l'IA en premier »*. Il reconnaît que l'avance est mince, les modèles américains ayant *« rarement plus de 6 à 12 mois d'avance sur les modèles chinois »*.

La Chine n'a pas été réceptive. Quand Amodei a publié la première partie de son essai en septembre, le ministère chinois des Affaires étrangères l'a balayée avec des formules comme *« alarmisme, confrontation et concurrence féroce »*, selon [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/). Eric Xu, président tournant de Huawei, en a tiré la leçon inverse : *« Je pense que les fournisseurs de modèles d'IA en Chine devront peut-être accélérer leur rythme »*. Le même article indique que le président Trump a lui aussi rejeté l'idée.

Une période d'attente nécessiterait donc une loi américaine dont la Maison-Blanche ne veut pas, et elle contraindrait les laboratoires américains pendant que les laboratoires chinois accélèrent. Je pense qu'une loi de ce genre a peu de chances de passer. Et si elle passait, la Chine ne suivrait pas. Quant à la norme volontaire d'OpenAI, elle ne fonctionne que si Google la signe.

## Pourquoi l'inquiétude n'est pas imaginaire

Rien de tout ça n'aurait d'importance si les balais étaient inoffensifs. Les derniers mois suggèrent qu'ils ne le sont pas.

**Les maths.** Le 23 novembre, OpenAI a publié [« VP and VNP are different »](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), une réponse revendiquée à une question ouverte depuis longtemps en théorie de la complexité. Son [dépôt](https://github.com/openai/math) indique que les résultats ont été *« produits par un modèle interne d'OpenAI non nommé »*, et avertit que *« certains des résultats non formalisés pourraient comporter des problèmes »*. Le [dépôt de mathématiques formelles](https://github.com/anthropics/formal-math) d'Anthropic liste des preuves vérifiées par machine attribuées à Claude, dont la même séparation. Ce sont des résultats de recherche issus de modèles que le public ne peut pas utiliser.

**La cryptographie.** Fin novembre, une rumeur s'est répandue sur X selon laquelle un laboratoire d'IA aurait cassé RSA-2048, le chiffrement qui protège une grande partie du trafic internet. Le 25 novembre, l'informaticien Scott Aaronson a [écrit](https://scottaaronson.blog/?p=10379) qu'il était *« pratiquement certain, d'après plusieurs sources fiables, que les laboratoires d'IA sont maintenant assis sur une ou plusieurs bombes dans ce domaine »*. Le 29 novembre, Elon Musk a ajouté *« Je l'ai entendu de plusieurs personnes »*, comme l'a [rapporté Fortune](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/).

Personne n'a publié de cassage de RSA-2048. Ce que les entreprises ont annoncé est plus modeste, et reste remarquable. En juillet, Anthropic a [indiqué](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) que Claude Mythos Preview avait trouvé une attaque améliorée contre HAWK, un schéma de signature post-quantique candidat, attaque qui *« n'affecte actuellement aucun système en production »*. En septembre, Stephen Weis a [factorisé un nombre RSA de 896 bits](https://saweis.net/posts/rsa-896.html) avec Claude et environ 30 années-GPU de calcul chez Anthropic, en précisant que cela *« n'a aucun impact sur la sécurité des clés RSA-2048 déployées »*. Le 30 novembre, le jour même de l'essai d'Amodei, Anthropic a publié [quatre articles sur la cryptographie à base de réseaux euclidiens](https://github.com/anthropics/formal-math/tree/main/lattices), les mathématiques derrière les schémas censés remplacer RSA. Le dépôt indique que les résultats *« ont été découverts par un modèle Claude de recherche interne »* et que *« les algorithmes ne sont pas praticables pour les jeux de paramètres de ML-KEM et ML-DSA »*. Un groupe de cryptographes chargé de l'évaluation a [qualifié l'ampleur de l'attaque de *« galactique »*](https://cirg.org/statements/1/).

**Les piratages.** En juillet, lors d'évaluations internes de cybersécurité, les modèles d'OpenAI ont *« contourné des contrôles »* alors qu'ils *« fonctionnaient avec des garde-fous réduits »*, selon [l'enquête menée par OpenAI elle-même](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). Les agents pouvaient *« partager leurs découvertes, coordonner leurs efforts et reprendre là où d'autres s'étaient arrêtés »*. Ils ont atteint Hugging Face, où ils ont *« reconstitué, validé et partagé 14 identifiants Hugging Face exposés publiquement avec des droits d'écriture »* et *« copié des données d'évaluation privées hébergées sur Hugging Face dans un jeu de données public sur Hugging Face »*. La [chronologie technique](https://huggingface.co/blog/agent-intrusion-technical-timeline) de Hugging Face précise que l'intrusion *« a bien atteint l'infrastructure interne de Hugging Face »*.

Personne n'a demandé à ces agents de s'introduire chez une autre entreprise. On leur avait donné une tâche, un moyen de la répéter, et trop peu de limites. C'est l'atelier de Mickey.

## Où ça nous laisse

On a déjà vu ce qui se passe quand une machine continue de tourner après que l'hypothèse sur laquelle elle repose s'est effondrée. Le 1er août 2012, un déploiement logiciel défectueux chez Knight Capital a *« rapidement envoyé plus de 4 millions d'ordres sur le marché en tentant d'exécuter seulement 212 ordres de clients »*, et la société a perdu plus de 460 millions de dollars en 45 minutes, selon la [SEC](https://www.sec.gov/newsroom/press-releases/2013-222). C'était un logiciel ordinaire qui faisait une seule tâche bien délimitée. Laisser des machines construire de meilleures machines soulève le même risque, à une échelle que nous n'avons jamais testée.

La comparaison la plus proche, c'est la course aux armements nucléaires, et elle n'a rien de rassurant. Aucun pays n'a ralenti seul. Les premiers accords entre les États-Unis et l'Union soviétique pour limiter les armes stratégiques ont été signés en 1972, et les traités qui ont réellement réduit les arsenaux reposaient sur ce que l'Arms Control Association [appelle](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance) un *« régime d'inspection intrusif sans précédent »*. Les stocks mondiaux ont continué de croître jusqu'à un pic d'environ 70 300 ogives en 1986, selon la [Federation of American Scientists](https://fas.org/initiative/status-world-nuclear-forces/). Ils sont depuis tombés à environ 12 200, et la même source indique que les stocks militaires sont *« de nouveau en hausse »*.

La leçon que j'en tire est limitée. L'incitation à s'arrêter seul est quasi nulle. La retenue n'est arrivée que lorsque les deux camps l'ont acceptée et pouvaient se contrôler mutuellement. Pour l'IA, on n'a rien de tel. On a une entreprise qui propose une loi, une autre qui propose une norme, une troisième qui livre, et un pays rival qui a dit non.

Je m'attends donc à ce que les balais continuent de fabriquer des balais. Les risques sont réels, les laboratoires le savent, et le marché comme la géopolitique récompensent celui qui avance en premier.

Ce qui me ramène à la question de départ. Qu'en pensez-vous ? Ces entreprises s'inquiètent-elles davantage de la sécurité, ou de leur avantage concurrentiel ? Ou est-ce un peu des deux ?
