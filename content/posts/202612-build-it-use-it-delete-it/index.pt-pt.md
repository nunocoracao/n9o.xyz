---
title: "Constrói, usa, apaga"
summary: "Deixei de usar duas ou três apps de saúde porque mandei construir a minha, e serve-me melhor. O software ficou barato ao ponto de se poder fazer para uma só pessoa, para uma só tarde, ou a partir de algo que já existe. Então, pelo que é que ainda vale a pena pagar, e o que é que precisamos de construir a seguir?"
description: "O software ficou barato ao ponto de se poder construir para uma pessoa, para um momento, ou a partir de algo que já existe. O que isso faz às apps, que barreiras sobram, e as camadas que alguém ainda tem de construir."
categories: ["IA", "Tecnologia"]
tags: ["IA", "agentes", "software", "vibe coding", "engenharia inversa", "produto"]
date: 2026-12-29
alt: "Duas mãos seguram um pequeno dispositivo artesanal com arcos de progresso coloridos, enquanto um pequeno robô azul aperta o último parafuso. À volta, na secretária, estão um modelo da Terra e do Sol, um carro de brincar, um cesto de aparelhos descartados e um frasco de contas brilhantes."
---

Em abril construí 30 apps em 30 dias, e pareceu-me uma proeza sem grande utilidade. Agora, no fim do ano, é assim que resolvo a maior parte dos meus pequenos problemas.

{{< article link="/posts/202604-vibe30/wrapup/" showSummary=true compactSummary=true >}}

Muito disto deve-se aos modelos. A METR, um grupo de investigação que testa sistemas de IA, [mede](https://metr.org/time-horizons/) quão longa pode ser uma tarefa de software, no tempo que demora a um especialista humano, até uma IA falhar metade das vezes. Em março de 2022, o melhor modelo que testaram chegava a cerca de 36 segundos. Em fevereiro de 2026, chegava a cerca de 12 horas.

{{< timehorizon caption="A tarefa de software mais longa que o melhor modelo de IA conseguia terminar metade das vezes, medida no tempo que demora a uma pessoa. Passa por cima do gráfico para veres cada modelo. A linha tracejada é o dia em que [o ChatGPT foi lançado](https://openai.com/index/chatgpt/). As margens são largas, por isso confia mais na direção do que em qualquer número isolado. Dados: [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

O gráfico para em abril porque os modelos ficaram grandes demais para o teste. A METR diz que o [saturaram](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) em menos de um ano, e já não atualiza essa página.

Os modelos não pararam. Este mês trouxe o [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) e o [Claude Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). No Terminal-Bench 4.1, um teste mais recente e mais difícil, resolvem [67,3% e 73,0%](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) das tarefas. Estes números vêm da Anthropic, que faz um dos dois.

A maior parte do software de que preciso é muito mais pequena do que aquilo que esses testes medem. Por isso, comecei a pedi-lo.

## Deixei de usar as minhas apps de saúde

Eu acompanhava os meus objetivos de saúde em várias apps, entre elas o Zero para o jejum e o MyFitnessPal para a comida. Para o uso que lhes dava, eram contadores com uma interface bonita. E estavam sempre a chatear-me, com anúncios ou com mais uma subscrição. Na App Store dos EUA, um ano de Zero Plus [custa 69,99 dólares](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) e um ano de MyFitnessPal Premium [custa 79,99](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), sendo o *«registo sem anúncios»* uma das coisas que se paga.

Por isso, mandei construir a minha. Chama-se Soma, e corre no meu iPhone e no meu Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Ecrã inicial da Soma: nível 1, cinco anéis de progresso concêntricos a 59%, e um jejum que decorre há 14 horas" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Cartão de exercício da Soma, com flexões, elevações, abdominais, agachamentos e minutos de treino, cada um com um botão para acrescentar mais" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Dois widgets da Soma no ecrã principal de um iPhone, um para o nível e outro para os anéis" />
{{< /gallery >}}

O primeiro commit foi a 23 de dezembro. Cinco dias depois, regista jejum, água, exercício, sono, comida, suplementos e peso. Tem widgets, Siri, níveis e medalhas. Não tem anúncios, nem conta, nem servidor.

Quando quero algo novo, mando uma mensagem no Telegram ao [Watchfire](https://watchfire.io), a ferramenta que desenvolvo para gerir sessões de agentes de programação, e um agente constrói-o. Queria dias de descanso que não me estragassem a sequência. Agora tenho-os. Com as apps antigas, isso seria um pedido de funcionalidade, e depois uma espera.

Já deixei de usar duas ou três apps. A minha serve-me melhor, porque só tem de me servir a mim.

Quando precisava de uma ferramenta, costumava perguntar qual devia comprar. Agora pergunto primeiro se posso simplesmente mandá-la construir. O programa acabado era a parte cara. Agora é o resultado, e vejo isso a acontecer de três formas.

## Software para uma pessoa

A Soma é a primeira. Uma app para milhões de pessoas é um compromisso entre todas elas, e a página de definições é onde as discussões foram parar. Uma app para uma pessoa não tem com quem fazer compromissos.

A ideia é mais antiga do que os agentes. Em fevereiro de 2020, o escritor Robin Sloan [descreveu](https://robinsloan.com/notes/home-cooked-app/) uma app de mensagens que fez para a família: *«É implacavelmente simples; adoramo-la; mais ninguém a vai usar.»* Chamou a si próprio *«o equivalente, em programação, a um cozinheiro caseiro.»*

O Sloan sabe programar. O que mudou é que já não é preciso saber. A 14 de dezembro, a Anthropic [lançou uma beta](https://claude.com/changelog/home-screen-widgets-from-claude) em que *«já podes pedir ao Claude um widget pessoal para o ecrã principal»* na sua app de telemóvel. Em menos de um dia, Federico Viticci, do MacStories, [tinha feito](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) um leitor de RSS, um monitor para os seus Macs e um iPod classic que controla o Spotify. É uma beta em planos pagos, com limites a sério. É também software para exatamente uma pessoa, e obtém-se pedindo.

## Software para um momento

A minha filha queria perceber os equinócios e os solstícios. Só fazem sentido quando se consegue ver o planeta, a sua inclinação e a sua órbita ao mesmo tempo. Há uns anos, teria ido à procura de um vídeo ou de um globo. Desta vez, pedi a um agente um modelo da Terra com que ela pudesse brincar. Demorou uns minutos. Ela brincou, percebeu e seguiu em frente. Nunca mais o pediu.

Uns meses depois, estava a comprar um carro e mandei fazer um pequeno site para comparar os modelos e os preços que os vários stands me davam. Depois de comprar o carro, nunca mais o abri.

Há três anos não teria construído nenhum dos dois, porque não valiam um fim de semana. Valiam uns minutos. O mesmo se aplica a uma apresentação, que agora pode ser um pequeno site que existe para uma única reunião.

## Software a partir de outro software

A terceira forma começa em algo que já existe.

O [REA](https://github.com/morluto/rea), abreviatura de Reverse Engineer Anything, é uma ferramenta open source que permite a um agente de programação controlar descompiladores e inspecionar apps. O seu [pacote npm](https://www.npmjs.com/package/rea-agents) foi descarregado cerca de 5500 vezes no total entre julho e setembro. Em outubro, foi descarregado cerca de 2 milhões de vezes. O programa que tens no computador nunca foi feito para ser lido. Agora, um agente consegue ler uma boa parte dele.

{{< github repo="morluto/rea" >}}

Nem sequer é preciso abri-lo. O programador Brandon Thomas lançou versões open source de sete apps da Adobe, incluindo o Photoshop, o Premiere e o Lightroom, escritas com o Claude, como [noticiou o Notebookcheck](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). O projeto diz ter *«[um cuidado especial em não tocar no Ghidra](https://news.ycombinator.com/item?id=50029182)»*, um descompilador popular. Copia o que as apps fazem, não o código delas. Estão no início e ainda não estão ao nível da Adobe, mas observar um programa pode bastar para começar a reconstruí-lo.

Depois há o GTA VI. Saiu em novembro para consolas, sem data para PC. Em poucos dias, havia pessoas a [usar IA para tentar pô-lo a correr no PC](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). Este é, para mim, o exemplo mais útil, porque mostra o limite. Esses projetos não são um jogo novo. [Pegam na versão da Xbox e recompilam-na](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), e precisam dos ficheiros do jogo, que a editora, a Take-Two, diz terem sido roubados. O GitHub aplicou esse único pedido de remoção a 3007 repositórios. Questionado sobre a tendência, o CEO da Take-Two disse que [não vê uma ameaça financeira](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

O código abriu-se, mesmo compilado. O mundo, a arte e os direitos não.

Por isso, também tentei o contrário: um jogo 3D de raiz, com o seu próprio mundo e as suas próprias criaturas. Os resultados são incríveis. Esta é uma delas, a correr num browser:

{{< figure src="creature.webp" alt="Uma pequena criatura 3D de quatro patas, com enormes olhos escuros contornados a azul-esverdeado, hastes que parecem ramos, um manto de folhas e pelo claro, e patas com garras, sob uma luz quente de estúdio" caption="Ninguém modelou esta criatura. Os agentes escreveram código que a faz crescer, das hastes às folhas do pelo." >}}

Não há nenhum ficheiro de modelo 3D por trás, nem um pacote de recursos feito por um artista. O corpo, o pelo, as folhas e os olhos são todos gerados por código, tal como a forma como se move. Até a eclosão é código:

{{< video src="hatching.mp4" poster="hatching.webp" ratio="1080/862" autoplay=true loop=true muted=true caption="Um ovo a eclodir no browser. O ovo, o ninho e o recém-nascido são todos desenhados por código." >}}

Ainda não é um jogo acabado, e torná-lo divertido continua a ser comigo. Mas não esperava chegar tão longe só a pedir.

## Não serve só para brinquedos

Podes dizer que tudo isto são coisas pequenas, para mim e para a minha família. Por isso, aqui está o software que faço para outras pessoas.

O [Blowfish](https://blowfish.page), o meu tema open source para sites, tem [quase 3000 estrelas](https://github.com/nunocoracao/blowfish) no GitHub, e este blog corre em cima dele. Ontem lancei a [versão 3.16](https://blowfish.page/blog/202612-blowfish-v3-16/), a maior atualização desde a versão 3. A página inicial da documentação passou de 2,2 MB para 190 KB e, num telemóvel simulado, o conteúdo principal aparece agora em 2,3 segundos em vez de 12,9. Um agente fez toda a minha parte [dessa versão](https://github.com/nunocoracao/blowfish/releases/tag/v3.16.0), e da versão correspondente do projeto irmão, o [Blowfish Tools](https://github.com/nunocoracao/blowfish-tools/releases/tag/v3.16.0). O resto veio de pessoas que usam o tema e enviaram correções.

{{< github repo="nunocoracao/blowfish" >}}

Também acabei de lançar a [versão 12 do Watchfire](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed), que foi construída inteiramente com o Watchfire: os agentes escreveram-na em sessões que a versão anterior geria. A maior mudança é que o trabalho terminado pode agora ser verificado antes de ser integrado. Se um teste falhar, o agente recebe o erro e tem até três tentativas para o corrigir, e se mesmo assim não conseguir, a tarefa fica à minha espera. Há também uma caixa de entrada única para tudo o que precisa da minha atenção, uma página para rever as alterações e devolver comentários ao agente, e execuções que retomam onde estavam depois de uma falha ou de um limite de utilização.

{{< github repo="watchfire-io/watchfire" >}}

Estes não se apagam. Há sites de outras pessoas a correr em Blowfish e, quando uma versão estraga um deles, é comigo que vêm ter, não com o agente. Escrever ficou barato. Ser a pessoa com quem vêm ter, não.

## O que não fica barato

Os investidores já estão a perguntar pelo que é que ainda valerá a pena pagar. A Chegg, que vende ajuda para os trabalhos de casa, [perdeu 48% do valor das ações](https://fortune.com/2025/10/28/chegg-layoffs-ceo-dan-rosensweig-poster-child-ai-slashing-staff-shares/) num só dia em 2023, quando avisou que o ChatGPT estava a prejudicar o seu crescimento. Dois anos depois, cortou 45% do pessoal e culpou as *«novas realidades da IA»*. Este ano, o medo chegou a empresas muito maiores. No início de dezembro, a Adobe, a Intuit, a Salesforce e a ServiceNow tinham [perdido 298,6 mil milhões de dólares em valor de mercado](https://stockdecider.com/research/software-stocks-ai-sell-off-2026) entre as quatro, quase 44% do que valiam no início do ano.

Mas as vendas delas não caíram. A mesma análise mostra a receita combinada das quatro a crescer 13,6%, e a Adobe acabou de anunciar [um ano recorde](https://news.adobe.com/news/2026/12/adobe-q4fy26-financial-results), embora [espere crescer mais devagar](https://ppc.land/adobes-recurring-revenue-growth-to-slow-to-3-as-ai-reroutes-its-buyers/) no próximo. A Chegg perdeu clientes. As outras quatro perderam o benefício da dúvida.

Se uma app é só uma interface por cima de meia dúzia de contadores, já não pago por ela. Não acho que o software pago desapareça, porque pedir continua a dar trabalho e o resultado nem sempre está certo. Mas a lista de coisas pelas quais vale a pena pagar está a encolher. Isto é o que acho que fica nela, do mais forte para o mais fraco.

**Risco.** Às vezes pagas para que alguém seja responsável quando a coisa avaria. Ninguém quer que um sistema de salários caseiro, ou uma deteção de fraude caseira, falhe sem aviso.

**As outras pessoas.** Consigo refazer uma app de chat. Não consigo refazer o facto de toda a gente que conheço já estar numa. E se cada um de nós tiver uma versão diferente de uma ferramenta, já não partilhamos uma ferramenta. O mesmo se aplica à colaboração em documentos, projetos ou qualquer recurso partilhado.

**Dados.** As sugestões de comida da Soma vêm de uma lista de 97 alimentos. O MyFitnessPal tem [20,5 milhões](https://www.myfitnesspal.com/). Se precisasse deles, ainda estaria a pagar. Vale a pena pagar por dados proprietários, porque não é fácil reconstruí-los.

**Manutenção.** Na Soma quase não conta, porque basta pedir outra vez. Quando outras pessoas dependem de algo, conta muito. Também ainda não é claro quanto deste software se vai estragar à medida que os sistemas se atualizam e chegam correções de segurança.

**Capacidade de computação.** Há coisas que precisam de muita. Podes alugá-la, mas depois tens uma fatura e uma dependência para gerir. Os maiores modelos de IA são o exemplo óbvio: hoje não os consegues correr em casa sem gastar muito em hardware.

Há mais uma, e é menos confortável. Deixei de alugar apps, mas agora dependo da empresa cujo modelo as constrói. O Futurism [relata](https://futurism.com/future-society/gta-publisher-concerned-ai-pc) que a Anthropic deu instruções aos seus modelos para não recriarem jogos existentes. Podes concordar com essa regra, e eu percebo porque existe, e ainda assim reparar em quem a pode escrever.

## O que precisa de existir agora

São essas as barreiras. Lê a mesma lista outra vez e é também uma lista do que falta. É também o que toda a gente parece estar a construir neste momento. São espaços cheios, com muitos a tentar resolver os mesmos problemas. Não acho que algum deles esteja resolvido.

{{< inlinesvg src="layers.svg" alt="Diagrama animado. No topo, uma fila de pequenos ícones de apps que vão aparecendo e desaparecendo. Por baixo, quatro camadas sólidas que ficam no lugar: trabalhar em conjunto, confiança, manutenção e os teus dados." caption="As apps vêm e vão. As camadas por baixo têm de ficar." >}}

**Os teus dados têm de viver fora da app.** Se as apps são descartáveis, os dados não podem ser. Hoje, a maioria das apps guarda a sua própria cópia, por isso apagar a app pode significar apagar o teu histórico com ela. Devia ser ao contrário: os dados ficam num só sítio que tu controlas, e cada app nova pede autorização para os usar. A app Saúde da Apple já faz isto para os dados de saúde. A maior parte do resto da tua vida não tem nada parecido.

**Alguém tem de manter tudo isto a funcionar.** O sistema de um telemóvel atualiza-se, uma API muda, e cem apps minúsculas avariam sem que ninguém dê por isso. Uma app de iPhone assinada com uma conta gratuita da Apple [deixa de funcionar ao fim de 7 dias](https://developer.apple.com/support/compare-memberships/). As plataformas não foram pensadas para software com um só utilizador.

**Alguém tem de o verificar.** A maioria das pessoas nunca vai ler o código do software que pede, nem devia ter de o fazer. Mas esse software vai ver a saúde, o dinheiro e as mensagens delas. Algo tem de o testar, limitar aquilo em que pode mexer e dizer em palavras simples o que faz.

**A minha versão tem de funcionar com a tua.** Se cada pessoa de uma equipa tiver a sua própria ferramenta, continuam a precisar de trabalhar no mesmo projeto. As apps podem ser todas diferentes, desde que aquilo que partilham não o seja: os mesmos dados, as mesmas permissões e o mesmo histórico.

E alguém tem de acompanhar o trabalho. Quando tens vários agentes a trabalhar ao mesmo tempo, precisas de ver o que cada um está a fazer, qual está à tua espera e o que já está terminado. É nessa que eu trabalho, por isso sou suspeito. O Watchfire não faz os agentes. Gere as sessões em que eles trabalham.

As empresas dos modelos vão ficar com algumas destas camadas. Os widgets do Claude já constroem a coisa e põem-na no teu telemóvel. Mas eu não queria que a mesma empresa escrevesse o meu software, o verificasse e guardasse todos os dados com que ele funciona. Essas camadas deviam ser neutras. O espaço está cheio, mas acho que essa parte continua em aberto.

## O que vale a pena fazer

Tudo isso é sobre produtos. Mas quando fazer algo é caro, é preciso uma razão que o pague: clientes, um mercado, um plano. Quando é fácil, a razão pode ser qualquer uma.

Pode ser arte. Gosto das minhas criaturas, e continuaria a fazê-las mesmo que nunca ninguém jogasse o jogo. Pode ser uma forma de dizer algo que nunca tiveste as competências para dizer. Pode ser algo para partilhar, como [a companheira de IA que construí com a minha filha]({{< ref "posts/202601-building-eva" >}}). E pode ser ajuda. Um modelo da Terra é um péssimo negócio e uma resposta muito boa à pergunta de um filho. O Blowfish é gratuito, e outras pessoas constroem com ele o seu próprio lugar na internet.

Nada disto sobreviveria a um plano de negócios, e já não precisa. Se qualquer pessoa consegue fazer quase tudo, ser capaz de o fazer diz muito pouco. Porque o fizeste, e para quem, diz muito mais.

Se tivesse de fazer uma previsão, diria que a indústria do software está prestes a mudar muito, e em breve. Uns poucos grandes vencedores vão ficar com as partes caras, como os modelos e a cloud. À volta deles haverá muito mais ferramentas pequenas, feitas por muito mais pessoas. E as apps no meio, as que são sobretudo uma interface, vão passar um mau bocado.

O que deves fazer em relação a isto? Não sei. É entusiasmante e existencial ao mesmo tempo, muitas vezes no mesmo dia. O que funciona para mim é manter a curiosidade, aprender as ferramentas e experimentar.

Por isso, constrói, usa, apaga. E se não fores capaz de apagar, é provável que tenhas feito algo que vale a pena guardar.
