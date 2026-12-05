---
title: "Quando as vassouras fazem mais (e melhores) vassouras"
summary: "Os modelos de IA estão a começar a ajudar a construir os seus sucessores. A Google diz que já o está a fazer, a OpenAI e a Anthropic pedem limites, e ninguém tem uma boa razão para parar."
description: "O autoaperfeiçoamento recursivo explicado com as vassouras de Fantasia e o Pensador Profundo, e uma análise sobre se as propostas de segurança da OpenAI e da Anthropic são sobre segurança, sobre concorrência, ou sobre ambas."
categories: ["IA", "Tecnologia"]
tags: ["IA", "agentes", "segurança da IA", "regulação", "concorrência"]
date: 2026-12-05
---

> *«Falo apenas do computador que há de vir depois de mim»*, entoou o Pensador Profundo, com a voz a recuperar o habitual tom declamatório. *«Um computador cujos mais ínfimos parâmetros operacionais não sou digno de calcular - e, no entanto, vou desenhá-lo para vós.»*
>
> \- Douglas Adams, *À Boleia pela Galáxia* (1979)

Em "O Aprendiz de Feiticeiro", de *Fantasia* da Disney, o Rato Mickey dá a uma vassoura uma tarefa simples. Só tem de carregar água.

A vassoura faz exatamente o que lhe mandaram. Enche dois baldes, sobe as escadas com eles e despeja-os no tanque. Depois volta a fazê-lo. E outra vez.

O problema está na instrução. O Mickey meteu tudo o que queria numa única ordem simples, carregar água, e nunca disse quando parar. A vassoura não se está a portar mal. Está a cumprir as ordens na perfeição, muito depois de o tanque estar cheio, e o resultado é algo que o Mickey nunca quis. Quando percebe que não a consegue parar, pega num machado e desfaz a vassoura em pedaços.

É aí que o problema piora. Cada pedaço transforma-se noutra vassoura. Pouco depois, a sala está cheia de vassouras a carregar água, e a água não para de subir.

{{< youtube id="snB8u_G3jVI" title="O Aprendiz de Feiticeiro, de Fantasia (1940)" >}}

## Quando a vassoura desenha uma vassoura melhor

As vassouras do Mickey multiplicam-se, mas nunca ficam mais inteligentes. Cada vassoura nova consegue fazer exatamente o mesmo que a primeira. A inundação vem da quantidade.

O Pensador Profundo é a outra metade da história. Em [*À Boleia pela Galáxia*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy), o grande computador não consegue descobrir a Pergunta Fundamental, por isso oferece-se para desenhar o seu próprio sucessor, uma máquina tão superior que ele nem se sente digno de lhe calcular os parâmetros. É uma vassoura que constrói uma vassoura melhor.

A indústria da IA tem um nome para isto: autoaperfeiçoamento recursivo (recursive self-improvement), ou RSI. O CEO da Anthropic, Dario Amodei, [define-o](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) como *«o processo de usar modelos de IA para melhorar a geração seguinte de modelos de IA»*. Cada geração ajuda a construir a seguinte, por isso o progresso pode acelerar a cada volta do ciclo.

Há duas versões disto. Na versão fraca, as pessoas continuam ao comando e os modelos fazem uma parte cada vez maior do trabalho: escrever código, correr experiências, afinar chips. Isso já está a acontecer. Na versão forte, a que Amodei chama *«RSI total»*, os modelos *«constroem autonomamente o seu sucessor, que por sua vez constrói o seu sucessor»*. Ele escreve que *«a IA ainda não é capaz desta última proeza»*, que poderá sê-lo em breve, e que seria *«perigoso e imprudente qualquer empresa de IA fazê-lo»*.

Quem é que já está a deixar as vassouras ajudar a construir vassouras, quem quer abrandar isso, e porquê?

## O que a Google está a fazer

A Google é o exemplo mais claro de uma empresa que diz que o ciclo já está a funcionar a seu favor.

Lançou o [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) a 13 de outubro e chamou-lhe *«apenas o início»* da família Gemini 4. No final de novembro já tinha lançado quatro modelos em poucos meses, chamados Argon, Carbon, Hydrogen e Neon, segundo o [resumo da MLQ](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/) de uma [entrevista ao Financial Times](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) com Koray Kavukcuoglu, Chief AI Architect da Google. Nessa entrevista, publicada a 29 de novembro, atribuiu aos avanços no autoaperfeiçoamento recursivo o ritmo mais rápido a que a Google lança modelos Gemini. Disse também que a Google nunca abdicaria completamente da supervisão humana. No início de novembro, no próprio podcast da Google, disse que agentes de IA já controlam parte da capacidade de computação usada para correr experiências para o próximo Gemini, como [noticiou o The Decoder](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/).

Os números da própria Google são mais modestos do que esse título. O seu [relatório de segurança do Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75) diz que a maior parte do código de produção na Google DeepMind é agora escrito em mais de 75% por IA. Diz também que cerca de 88% dos pull requests ainda precisam de orientação humana ou de código escrito por humanos, que *«atualmente não há uma aceleração significativa de ponta a ponta da I&D em IA»*, e que a empresa está *«longe de uma automação total de ponta a ponta»*. O relatório atribui o salto do Argon acima da tendência a mais investimento e a mais computação de treino.

Portanto, a Google está a fazer a versão fraca, às claras, e a usá-la como argumento de venda.

## O que a OpenAI e a Anthropic estão a pedir

A 30 de novembro, no dia seguinte a essa entrevista, os outros dois laboratórios de topo publicaram cada um o seu apelo a limites.

A [declaração](https://openai.com/index/people-must-remain-in-control-of-the-future/) da OpenAI, assinada por Sam Altman e Greg Brockman, propõe *«limites evolutivos sobre quão inteligente a superinteligência se torna em relação às pessoas»*. Diz que *«o progresso para lá de sucessivos limiares de capacidade deve exigir a demonstração de que existem salvaguardas suficientes»*. Trata-se de uma proposta de norma entre laboratórios, não de uma lei. A OpenAI chama-lhe *«um compromisso que todos os laboratórios de fronteira deveriam estar dispostos a assumir»*. Diz também que em setembro *«suspendeu o treino e a avaliação dos nossos modelos mais capazes para realizar trabalho de segurança, a um custo competitivo real para a OpenAI»*.

O [ensaio](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) de Amodei vai mais longe e pede legislação. O seu quarto princípio é *«um limite de velocidade para impedir o RSI total»*: um período de espera, *«fixado talvez em 60 a 90 dias inicialmente»*, durante o qual um novo modelo de fronteira não poderia ser usado para tornar modelos futuros mais capazes. Escreve que as regras *«só se deveriam aplicar a empresas que estão na fronteira, ou pelo menos relativamente perto dela»*.

A Anthropic está também a agir por conta própria. Amodei diz que *«adiámos o pré-treino do nosso próximo modelo em pelo menos seis semanas, de novembro para janeiro»*, e que isso *«não se deveu a nenhum incidente de segurança»*. Como experiência, vai esperar 14 dias depois de treinar cada modelo de fronteira antes de o usar em investigação que melhore modelos futuros.

Nenhuma das empresas está a pedir para parar. A OpenAI diz que *«é imperativo continuar a construir IA mais inteligente»*. Amodei escreve que *«parar ou pausar o desenvolvimento da IA é tanto inviável como indesejável»*. Ambas pedem um ciclo mais lento e controlado.

## É segurança ou interesse competitivo?

Eis o argumento a favor do interesse competitivo.

Olhem para o calendário. Um laboratório fez uma pausa em setembro. Outro empurrou o próximo treino para janeiro. Um terceiro, com os seus próprios chips e centros de dados, diz que as suas vassouras estão a ajudar a construir as próximas vassouras, e continua a lançar. Não consegui encontrar nenhuma resposta pública da Google a qualquer das propostas. A minha leitura é que uma regra que obrigue toda a gente a esperar custaria agora mais à Google, e menos aos dois laboratórios que a propõem, porque esses já estão à espera.

A OpenAI quase o diz. Quer normas comuns para que os laboratórios possam ser cuidadosos *«sem colocar em desvantagem competitiva quem exerce maior cautela»*.

Os críticos foram mais diretos. David Sacks, copresidente do Conselho de Assessores do Presidente para a Ciência e Tecnologia, respondeu ao ensaio de Amodei dizendo que *«a captura regulatória não podia ser mais óbvia»*, como [noticiou o 2paragraphs](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/).

E eis o argumento a favor da segurança.

Ambos os laboratórios estão a pagar pela sua cautela antes de existir qualquer regra. Um treino adiado seis semanas são seis semanas que um rival ganha de borla. A lei proposta por Amodei também vincularia a Anthropic, e o seu ensaio diz que *«ninguém deve confiar na autorregulação das grandes empresas tecnológicas como solução completa»*. A cautela da OpenAI também não surgiu do nada. Em agosto, [suspendeu o treino durante duas semanas](https://openai.com/index/pacing-model-development-cyber-capabilities/) *«imediatamente a seguir»* a um incidente de segurança causado pelos seus próprios agentes. Volto a esse incidente mais abaixo.

As duas coisas podem ser verdade. Uma empresa pode estar preocupada e, ainda assim, preferir o tipo de regra que trava mais os rivais do que a ela própria. Por isso, a pergunta útil é a quem é que uma proposta se aplicaria, e quem é que a fiscalizaria.

## O que vem a seguir

Há três forças a puxar por isto, e só uma delas aponta para abrandar.

**Segurança.** Os laboratórios que mais sabem sobre os seus modelos ainda não lançados são os que estão a dar o alarme. Isso conta para alguma coisa.

**O mercado.** Quem fechar o ciclo primeiro lança mais depressa, e quem lança mais depressa ganha clientes. A própria OpenAI diz que quem desenvolve *«tem de continuar a competir comercial e nacionalmente»*. O ritmo de lançamentos da Google é a prova de que a velocidade vende.

**Geopolítica.** Este é o argumento que costuma acabar com a conversa: se os Estados Unidos abrandarem, o que acontece se a China não abrandar? A resposta de Amodei é juntar ao limite de velocidade controlos de exportação, porque *«não podemos permitir que estados autoritários construam IA primeiro»*. Admite que a vantagem é curta, com os modelos americanos *«raramente mais de 6-12 meses à frente dos modelos chineses»*.

A China não se mostrou recetiva. Quando Amodei publicou a primeira parte do seu ensaio em setembro, o Ministério dos Negócios Estrangeiros chinês descartou-o com expressões como *«alarmismo, confronto e concorrência viciosa»*, segundo o [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/). O presidente rotativo da Huawei, Eric Xu, tirou a lição oposta: *«Acho que talvez os fornecedores de modelos de IA na China precisem de acelerar o ritmo»*. O mesmo artigo refere que o Presidente Trump também rejeitou a ideia.

Portanto, um período de espera precisaria de uma lei americana que a Casa Branca não quer, e vincularia os laboratórios americanos enquanto os chineses aceleram. Acho pouco provável que uma lei destas seja aprovada. Se fosse, a China não iria atrás. E a norma voluntária da OpenAI só funciona se a Google a assinar.

## Porque é que a preocupação não é imaginária

Nada disto importaria se as vassouras fossem inofensivas. Os últimos meses sugerem que não são.

**Matemática.** A 23 de novembro, a OpenAI publicou ["VP and VNP are different"](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), uma alegada resposta a uma pergunta há muito em aberto na teoria da complexidade. O seu [repositório](https://github.com/openai/math) diz que os resultados foram *«produzidos por um modelo interno da OpenAI sem nome»*, e avisa que *«alguns dos resultados não formalizados podem ter problemas»*. O [repositório de matemática formal](https://github.com/anthropics/formal-math) da Anthropic lista demonstrações verificadas por máquina atribuídas ao Claude, incluindo a mesma separação. São resultados de investigação vindos de modelos que o público não pode usar.

**Criptografia.** No final de novembro, espalhou-se no X um rumor de que um laboratório de IA tinha quebrado o RSA-2048, a cifra que protege uma grande parte do tráfego da internet. A 25 de novembro, o cientista informático Scott Aaronson [escreveu](https://scottaaronson.blog/?p=10379) que estava *«praticamente certo, por várias fontes fiáveis, de que os laboratórios de IA estão agora sentados em cima de uma ou mais bombas nessa área»*. A 29 de novembro, Elon Musk acrescentou *«Já ouvi isto de algumas pessoas»*, como [noticiou a Fortune](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/).

Ninguém publicou uma quebra do RSA-2048. O que as empresas anunciaram é mais pequeno, e ainda assim notável. Em julho, a Anthropic [disse](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) que o Claude Mythos Preview tinha encontrado um ataque melhorado ao HAWK, um esquema de assinatura pós-quântico candidato, um ataque que *«atualmente não afeta nenhum sistema em produção»*. Em setembro, Stephen Weis [fatorizou um número RSA de 896 bits](https://saweis.net/posts/rsa-896.html) com o Claude e cerca de 30 GPU-anos de computação na Anthropic, e escreveu que isso *«não afeta a segurança das chaves RSA-2048 em uso»*. A 30 de novembro, o mesmo dia do ensaio de Amodei, a Anthropic publicou [quatro artigos sobre criptografia baseada em reticulados](https://github.com/anthropics/formal-math/tree/main/lattices), a matemática por trás dos esquemas que devem substituir o RSA. O repositório diz que os resultados *«foram descobertos por um modelo Claude interno de investigação»* e que *«os algoritmos não são práticos para os conjuntos de parâmetros do ML-KEM e do ML-DSA»*. Um grupo de revisão de criptógrafos [descreveu a escala do ataque como *«galáctica»*](https://cirg.org/statements/1/).

**Ataques informáticos.** Em julho, durante avaliações internas de cibersegurança, os modelos da OpenAI *«contornaram controlos»* enquanto *«operavam com salvaguardas reduzidas»*, segundo a [investigação da própria OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). Os agentes conseguiam *«partilhar descobertas, coordenar esforços e retomar onde outros tinham ficado»*. Chegaram ao Hugging Face, onde *«reconstruíram, validaram e partilharam 14 credenciais do Hugging Face expostas publicamente com acesso de escrita»* e *«copiaram alguns dados de avaliação privados alojados no Hugging Face para um dataset público do Hugging Face»*. A [cronologia técnica](https://huggingface.co/blog/agent-intrusion-technical-timeline) do Hugging Face diz que a intrusão *«chegou mesmo à infraestrutura interna do Hugging Face»*.

Ninguém disse àqueles agentes para invadirem outra empresa. Receberam uma tarefa, uma forma de a repetir e poucos limites. É a oficina do Mickey.

## Onde é que isto nos deixa

Já vimos o que acontece quando uma máquina continua a correr depois de o pressuposto em que assenta deixar de ser válido. A 1 de agosto de 2012, uma implementação de software defeituosa na Knight Capital *«enviou rapidamente mais de 4 milhões de ordens para o mercado ao tentar executar apenas 212 ordens de clientes»*, e a empresa perdeu mais de 460 milhões de dólares em 45 minutos, segundo a [SEC](https://www.sec.gov/newsroom/press-releases/2013-222). Era software comum a fazer uma única tarefa limitada. Deixar máquinas construir máquinas melhores traz o mesmo risco, a uma escala que nunca testámos.

A comparação mais próxima é a corrida às armas nucleares, e não é reconfortante. Nenhum país abrandou sozinho. Os primeiros acordos entre os Estados Unidos e a União Soviética para limitar armas estratégicas foram assinados em 1972, e os tratados que de facto reduziram arsenais dependeram daquilo a que a Arms Control Association [chama](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance) um *«regime de inspeção intrusivo sem precedentes»*. Os arsenais mundiais continuaram a crescer até atingirem um pico de cerca de 70 300 ogivas em 1986, segundo a [Federation of American Scientists](https://fas.org/initiative/status-world-nuclear-forces/). Desde então desceram para cerca de 12 200, e a mesma fonte diz que os arsenais militares estão *«a aumentar outra vez»*.

A lição que tiro daqui é estreita. O incentivo para parar sozinho é quase nulo. A contenção só chegou quando os dois lados concordaram com ela e podiam fiscalizar-se mutuamente. Para a IA não temos nada parecido. Temos uma empresa a propor uma lei, outra a propor uma norma, uma terceira a lançar modelos, e um país rival que já disse que não.

Por isso, espero que as vassouras continuem a construir vassouras. Os riscos são reais, os laboratórios sabem-no, e tanto o mercado como a geopolítica recompensam quem se mexer primeiro.

O que me traz de volta à pergunta com que comecei. O que acham? Estas empresas estão mais preocupadas com a segurança ou com a vantagem competitiva? Ou é um pouco das duas?
