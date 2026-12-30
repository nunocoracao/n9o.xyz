---
title: "Constrúyelo, úsalo, bórralo"
summary: "Dejé de usar dos o tres apps de salud porque encargué la mía, y me encaja mejor. El software se ha abaratado lo suficiente como para hacerlo para una sola persona, para una sola tarde o a partir de algo que ya existe. Entonces, ¿por qué sigue valiendo la pena pagar, y qué tenemos que construir ahora?"
description: "El software se ha abaratado lo suficiente como para construirlo para una persona, para un momento o a partir de algo que ya existe. Qué les hace eso a las apps, qué barreras quedan y qué capas tiene que construir alguien todavía."
categories: ["IA", "Tecnología"]
tags: ["IA", "agentes", "software", "vibe coding", "ingeniería inversa", "producto"]
date: 2026-12-29
alt: "Dos manos sostienen un pequeño dispositivo artesanal con arcos de progreso de colores mientras un robotito azul aprieta el último tornillo. Alrededor, en el escritorio, hay un modelo de la Tierra y el Sol, un coche de juguete, una cesta de aparatos desechados y un tarro de cuentas brillantes."
---

En abril construí 30 apps en 30 días, y me pareció una proeza sin mucha utilidad. Ahora, a finales de año, es como resuelvo la mayoría de mis pequeños problemas.

{{< article link="/posts/202604-vibe30/wrapup/" showSummary=true compactSummary=true >}}

Buena parte se debe a los modelos. METR, un grupo de investigación que evalúa sistemas de IA, [mide](https://metr.org/time-horizons/) lo larga que puede ser una tarea de software, en el tiempo que le lleva a un experto humano, antes de que una IA falle la mitad de las veces. En marzo de 2022, el mejor modelo que probaron llegaba a unos 36 segundos. En febrero de 2026, llegaba a unas 12 horas.

{{< timehorizon caption="La tarea de software más larga que el mejor modelo de IA podía terminar la mitad de las veces, medida en el tiempo que le lleva a una persona. Pasa por encima del gráfico para ver cada modelo. La línea discontinua es el día en que [se lanzó ChatGPT](https://openai.com/index/chatgpt/). Los márgenes son amplios, así que fíate más de la dirección que de cualquier número concreto. Datos: [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

El gráfico se detiene en abril porque a los modelos se les quedó pequeña la prueba. METR dice que la habían [saturado](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) en menos de un año, y ya no actualiza esa página.

Los modelos no se detuvieron. Este mes han llegado [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) y [Claude Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). En Terminal-Bench 4.1, una prueba más nueva y más difícil, resuelven el [67,3% y el 73,0%](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) de las tareas. Esas cifras vienen de Anthropic, que fabrica uno de los dos.

La mayor parte del software que necesito es mucho más pequeña que lo que miden esas pruebas. Así que empecé a pedirlo.

## Dejé de usar mis apps de salud

Llevaba mis objetivos de salud en varias apps, entre ellas Zero para el ayuno y MyFitnessPal para la comida. Para el uso que les daba, eran contadores con una interfaz bonita. Y no paraban de darme la lata, con anuncios o con una suscripción más. En la App Store de EE. UU., un año de Zero Plus [cuesta 69,99 dólares](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) y un año de MyFitnessPal Premium [cuesta 79,99](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), y el *«registro sin anuncios»* es una de las cosas por las que pagas.

Así que encargué la mía. Se llama Soma, y funciona en mi iPhone y en mi Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Pantalla de inicio de Soma: nivel 1, cinco anillos de progreso concéntricos al 59% y un ayuno que lleva 14 horas en marcha" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Tarjeta de ejercicio de Soma, con flexiones, dominadas, abdominales, sentadillas y minutos de entrenamiento, cada uno con un botón para añadir más" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Dos widgets de Soma en la pantalla de inicio de un iPhone, uno para el nivel y otro para los anillos" />
{{< /gallery >}}

El primer commit fue el 23 de diciembre. Cinco días después, registra ayuno, agua, ejercicio, sueño, comida, suplementos y peso. Tiene widgets, Siri, niveles e insignias. No tiene anuncios, ni cuenta, ni servidor.

Cuando quiero algo nuevo, le mando un mensaje por Telegram a [Watchfire](https://watchfire.io), la herramienta que desarrollo para gestionar sesiones de agentes de programación, y un agente lo construye. Quería días de descanso que no me rompieran la racha. Ahora los tengo. Con las apps de antes, eso habría sido una petición de funcionalidad, y luego una espera.

Ya he dejado de usar dos o tres apps. La mía me encaja mejor, porque solo tiene que encajarme a mí.

Cuando necesitaba una herramienta, solía preguntarme cuál comprar. Ahora me pregunto primero si puedo simplemente encargarla. Antes, lo caro era el programa terminado. Ahora es el resultado, y veo que ocurre de tres maneras.

## Software para una persona

Soma es la primera. Una app para millones de personas es un compromiso entre todas ellas, y la página de ajustes es donde acabaron las discusiones. Una app para una persona no tiene con quién llegar a un compromiso.

La idea es más antigua que los agentes. En febrero de 2020, el escritor Robin Sloan [describió](https://robinsloan.com/notes/home-cooked-app/) una app de mensajería que hizo para su familia: *«Es implacablemente simple; nos encanta; nadie más la usará jamás.»* Se definió como *«el equivalente en programación de un cocinero casero.»*

Sloan sabe programar. Lo que ha cambiado es que ya no hace falta. El 14 de diciembre, Anthropic [lanzó una beta](https://claude.com/changelog/home-screen-widgets-from-claude) en la que *«ya puedes pedirle a Claude un widget personal para la pantalla de inicio»* en su app móvil. En menos de un día, Federico Viticci, de MacStories, [había hecho](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) un lector de RSS, un monitor para sus Macs y un iPod classic que controla Spotify. Es una beta en planes de pago, con límites reales. También es software para exactamente una persona, y se consigue pidiéndolo.

## Software para un momento

Mi hija quería entender los equinoccios y los solsticios. Solo tienen sentido cuando puedes ver el planeta, su inclinación y su órbita a la vez. Hace unos años habría buscado un vídeo o un globo terráqueo. Esta vez le pedí a un agente un modelo de la Tierra con el que ella pudiera jugar. Tardó unos minutos. Jugó con él, lo entendió y pasó a otra cosa. Nunca volvió a pedirlo.

Un par de meses después estaba comprando un coche, y encargué una pequeña web para comparar los modelos y los precios que me daban distintos concesionarios. Una vez comprado el coche, no volví a abrirla.

Hace tres años no habría construido ninguna de las dos cosas, porque no merecían un fin de semana. Merecían unos minutos. Lo mismo pasa con una presentación, que ahora puede ser una pequeña web que existe para una sola reunión.

## Software a partir de otro software

La tercera manera parte de algo que ya existe.

[REA](https://github.com/morluto/rea), abreviatura de Reverse Engineer Anything, es una herramienta de código abierto que permite a un agente de programación manejar descompiladores e inspeccionar apps. Su [paquete de npm](https://www.npmjs.com/package/rea-agents) se descargó unas 5500 veces en total de julio a septiembre. En octubre se descargó unos 2 millones de veces. El programa que tienes en el ordenador nunca se hizo para ser leído. Ahora un agente puede leer buena parte de él.

{{< github repo="morluto/rea" >}}

Ni siquiera hace falta abrirlo. El desarrollador Brandon Thomas publicó versiones de código abierto de siete apps de Adobe, entre ellas Photoshop, Premiere y Lightroom, escritas con Claude, según [informó Notebookcheck](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). Su proyecto dice tener *«[especial cuidado en no tocar Ghidra](https://news.ycombinator.com/item?id=50029182)»*, un descompilador popular. Copia lo que hacen las apps, no su código. Están en una fase temprana y todavía no igualan a Adobe, pero observar un programa puede bastar para empezar a reconstruirlo.

Y luego está GTA VI. Salió en noviembre para consolas, sin fecha para PC. En pocos días había gente [usando IA para intentar que funcionara en PC](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). Este me parece el ejemplo más útil, porque muestra el límite. Esos proyectos no son un juego nuevo. [Toman la versión de Xbox y la recompilan](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), y necesitan sus archivos, que su editora, Take-Two, dice que fueron robados. GitHub aplicó ese único aviso de retirada a 3007 repositorios. Preguntado por la tendencia, el CEO de Take-Two dijo que [no ve una amenaza económica](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

El código se abrió, incluso compilado. El mundo, el arte y los derechos no.

Así que también probé lo contrario: un juego 3D desde cero, con su propio mundo y sus propias criaturas. Los resultados son increíbles. Esta es una de ellas, funcionando en un navegador:

{{< figure src="creature.webp" alt="Una pequeña criatura 3D de cuatro patas con enormes ojos oscuros bordeados de verde azulado, astas que parecen ramas, un manto de hojas y pelaje claro, y patas con garras, bajo una cálida luz de estudio" caption="Nadie modeló esta criatura. Los agentes escribieron código que la hace crecer, desde las astas hasta las hojas de su pelaje." >}}

No hay ningún archivo de modelo 3D detrás, ni un paquete de recursos de un artista. El cuerpo, el pelaje, las hojas y los ojos se generan por código, igual que su forma de moverse. Hasta la eclosión es código:

{{< video src="hatching.mp4" poster="hatching.webp" ratio="1080/862" autoplay=true loop=true muted=true caption="Un huevo eclosionando en el navegador. El huevo, el nido y la cría están dibujados por código." >}}

Todavía no es un juego terminado, y hacerlo divertido sigue siendo cosa mía. Pero no esperaba llegar tan lejos solo pidiendo.

## No solo para juguetes

Podrías decir que todo esto son cosas pequeñas, para mí y mi familia. Así que aquí está el software que hago para otras personas.

[Blowfish](https://blowfish.page), mi tema de código abierto para sitios web, tiene [casi 3000 estrellas](https://github.com/nunocoracao/blowfish) en GitHub, y este blog funciona con él. Ayer publiqué la [versión 3.16](https://blowfish.page/blog/202612-blowfish-v3-16/), la mayor actualización desde la versión 3. La página de inicio de su documentación pasó de 2,2 MB a 190 KB y, en un móvil simulado, su contenido principal aparece ahora en 2,3 segundos en lugar de 12,9. Un agente hizo toda mi parte de [esa versión](https://github.com/nunocoracao/blowfish/releases/tag/v3.16.0), y de la correspondiente de su proyecto hermano, [Blowfish Tools](https://github.com/nunocoracao/blowfish-tools/releases/tag/v3.16.0). El resto vino de personas que usan el tema y enviaron correcciones.

{{< github repo="nunocoracao/blowfish" >}}

También acabo de publicar la [versión 12 de Watchfire](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed), construida por completo con Watchfire: los agentes la escribieron en sesiones que gestionaba la versión anterior. El mayor cambio es que el trabajo terminado ahora se puede comprobar antes de integrarse. Si falla una prueba, el agente recibe el error y tiene hasta tres intentos para arreglarlo, y si aun así no puede, la tarea me espera. También hay una única bandeja de entrada para todo lo que necesita mi atención, una página para revisar los cambios y devolver comentarios al agente, y ejecuciones que retoman donde estaban tras un fallo o un límite de uso.

{{< github repo="watchfire-io/watchfire" >}}

Estos no se borran. Hay webs de otras personas que funcionan con Blowfish, y cuando una versión rompe una de ellas, acuden a mí, no al agente. Escribir se ha abaratado. Ser la persona a la que acuden, no.

## Lo que no se abarata

Los inversores ya se preguntan por qué seguirá valiendo la pena pagar. Chegg, que vende ayuda con los deberes, [perdió el 48% del valor de sus acciones](https://fortune.com/2025/10/28/chegg-layoffs-ceo-dan-rosensweig-poster-child-ai-slashing-staff-shares/) en un día en 2023, cuando avisó de que ChatGPT estaba perjudicando su crecimiento. Dos años después recortó el 45% de su plantilla y culpó a las *«nuevas realidades de la IA»*. Este año, el miedo ha llegado a empresas mucho más grandes. A principios de diciembre, Adobe, Intuit, Salesforce y ServiceNow habían [perdido 298.600 millones de dólares de valor en bolsa](https://stockdecider.com/research/software-stocks-ai-sell-off-2026) entre las cuatro, casi el 44% de lo que valían a principios de año.

Pero sus ventas no han caído. El mismo análisis muestra que los ingresos conjuntos de las cuatro crecen un 13,6%, y Adobe acaba de anunciar [un año récord](https://news.adobe.com/news/2026/12/adobe-q4fy26-financial-results), aunque [espera crecer más despacio](https://ppc.land/adobes-recurring-revenue-growth-to-slow-to-3-as-ai-reroutes-its-buyers/) en el próximo. Chegg perdió clientes. Las otras cuatro han perdido el beneficio de la duda.

Si una app es solo una interfaz sobre unos cuantos contadores, ya no pago por ella. No creo que el software de pago desaparezca, porque pedir sigue costando esfuerzo y el resultado no siempre es correcto. Pero la lista de cosas por las que vale la pena pagar se acorta. Esto es lo que creo que sigue en ella, de lo más fuerte a lo más débil.

**Riesgo.** A veces pagas para que alguien sea responsable cuando algo se rompe. Nadie quiere que un sistema de nóminas casero, o una detección de fraude casera, le falle sin avisar.

**Los demás.** Puedo rehacer una app de chat. No puedo rehacer el hecho de que todos mis conocidos ya estén en una. Y si cada uno tiene una versión distinta de una herramienta, ya no compartimos una herramienta. Lo mismo vale para la colaboración en documentos, proyectos o cualquier recurso compartido.

**Datos.** Las sugerencias de comida de Soma salen de una lista de 97 alimentos. MyFitnessPal tiene [20,5 millones](https://www.myfitnesspal.com/). Si los necesitara, seguiría pagando. Vale la pena pagar por los datos propios de una empresa, porque no se pueden reconstruir fácilmente.

**Mantenimiento.** En Soma apenas cuenta, porque simplemente vuelvo a pedir. En cuanto otras personas dependen de algo, cuenta mucho. Tampoco está claro todavía cuánto de este software se romperá a medida que se actualicen los sistemas y lleguen parches de seguridad.

**Capacidad de cómputo.** Algunas cosas necesitan mucha. Puedes alquilarla, pero entonces tienes una factura y una dependencia que gestionar. Los modelos de IA más grandes son el ejemplo evidente: hoy no puedes ejecutarlos en casa sin gastar mucho en hardware.

Hay una más, y es menos cómoda. Dejé de alquilar apps, pero ahora dependo de la empresa cuyo modelo las construye. Futurism [cuenta](https://futurism.com/future-society/gta-publisher-concerned-ai-pc) que Anthropic ha dado instrucciones a sus modelos para que no recreen juegos existentes. Puedes estar de acuerdo con esa regla, y yo entiendo por qué existe, y aun así fijarte en quién puede escribirla.

## Lo que tiene que existir ahora

Esas son las barreras. Lee otra vez la misma lista y es también una lista de lo que falta. Es también lo que todo el mundo parece estar construyendo en este momento. Son espacios abarrotados, con muchos actores detrás de los mismos problemas. No creo que ninguno esté resuelto.

{{< inlinesvg src="layers.svg" alt="Diagrama animado. Arriba, una fila de pequeños iconos de apps que aparecen y se desvanecen sin parar. Debajo, cuatro capas sólidas que permanecen en su sitio: trabajar juntos, confianza, mantenimiento y tus datos." caption="Las apps van y vienen. Las capas que hay debajo tienen que quedarse." >}}

**Tus datos tienen que vivir fuera de la app.** Si las apps son desechables, los datos no pueden serlo. Hoy la mayoría de las apps guarda su propia copia, así que borrar la app puede significar borrar tu historial con ella. Debería ser al revés: los datos se quedan en un único lugar que tú controlas, y cada app nueva pide permiso para usarlos. Salud de Apple ya hace esto con los datos de salud. La mayor parte del resto de tu vida no tiene nada parecido.

**Alguien tiene que mantener todo esto en marcha.** El sistema de un móvil se actualiza, una API cambia y cien apps diminutas se rompen sin que nadie se dé cuenta. Una app de iPhone firmada con una cuenta gratuita de Apple [deja de funcionar a los 7 días](https://developer.apple.com/support/compare-memberships/). Las plataformas no se diseñaron para software con un solo usuario.

**Alguien tiene que comprobarlo.** La mayoría de la gente nunca leerá el código del software que pide, y no debería tener que hacerlo. Pero ese software verá su salud, su dinero y sus mensajes. Algo tiene que probarlo, limitar lo que puede tocar y decir con palabras sencillas qué hace.

**Mi versión tiene que funcionar con la tuya.** Si cada persona de un equipo tiene su propia herramienta, siguen necesitando trabajar en el mismo proyecto. Las apps pueden ser todas distintas, siempre que lo que comparten no lo sea: los mismos datos, los mismos permisos y el mismo historial.

Y alguien tiene que seguir la pista del trabajo. Cuando tienes varios agentes en marcha a la vez, necesitas ver qué hace cada uno, cuál te está esperando y qué está terminado. En esa es en la que trabajo yo, así que no soy imparcial. Watchfire no fabrica los agentes. Gestiona las sesiones en las que trabajan.

Las empresas de modelos se quedarán con algunas de estas capas. Los widgets de Claude ya construyen la cosa y te la ponen en el móvil. Pero yo no querría que la misma empresa escribiera mi software, lo comprobara y guardara todos los datos con los que funciona. Esas capas deberían ser neutrales. El espacio está abarrotado, pero creo que esa parte sigue abierta.

## Lo que vale la pena hacer

Todo eso trata de productos. Pero cuando hacer algo es caro, necesita una razón que lo pague: clientes, un mercado, un plan. Cuando es fácil, la razón puede ser cualquiera.

Puede ser arte. Me gustan mis criaturas, y seguiría haciéndolas aunque nadie jugara nunca al juego. Puede ser una forma de decir algo que nunca tuviste las habilidades para decir. Puede ser algo que compartir, como [la compañera de IA que construí con mi hija]({{< ref "posts/202601-building-eva" >}}). Y puede ser ayuda. Un modelo de la Tierra es un negocio pésimo y una respuesta muy buena a la pregunta de una hija o un hijo. Blowfish es gratis, y otras personas construyen con él su propio lugar en internet.

Nada de esto sobreviviría a un plan de negocio, y ya no hace falta. Si cualquiera puede hacer casi cualquier cosa, ser capaz de hacerla dice muy poco. Por qué la hiciste, y para quién, dice mucho más.

Si tuviera que hacer una predicción, es que la industria del software está a punto de cambiar mucho, y pronto. Unos pocos grandes ganadores se quedarán con las partes caras, como los modelos y la nube. A su alrededor habrá muchas más herramientas pequeñas, hechas por mucha más gente. Y las apps del medio, las que son sobre todo una interfaz, lo van a pasar mal.

¿Qué deberías hacer al respecto? No lo sé. Es emocionante y existencial al mismo tiempo, a menudo el mismo día. A mí me funciona mantener la curiosidad, aprender las herramientas y probar cosas.

Así que constrúyelo, úsalo, bórralo. Y si no eres capaz de borrarlo, probablemente hiciste algo que vale la pena conservar.
