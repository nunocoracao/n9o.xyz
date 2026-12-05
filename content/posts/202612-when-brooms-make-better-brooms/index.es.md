---
title: "Cuando las escobas fabrican más (y mejores) escobas"
summary: "Los modelos de IA empiezan a ayudar a construir a sus sucesores. Google dice que ya lo está haciendo, OpenAI y Anthropic piden límites y nadie tiene un motivo de peso para parar."
description: "La automejora recursiva explicada con las escobas de Fantasía y Pensamiento Profundo, y un análisis de si las propuestas de seguridad de OpenAI y Anthropic tienen que ver con la seguridad, con la competencia o con ambas."
categories: ["IA", "Tecnología"]
tags: ["IA", "agentes", "seguridad de la IA", "regulación", "competencia"]
date: 2026-12-05
---

> *«No hablo de otro que del ordenador que ha de venir después de mí»*, entonó Pensamiento Profundo, con la voz recuperando su habitual tono declamatorio. *«Un ordenador cuyos parámetros operativos más ínfimos no soy digno de calcular, y sin embargo lo diseñaré para vosotros.»*
>
> \- Douglas Adams, *Guía del autoestopista galáctico* (1979)

En «El aprendiz de brujo», de *Fantasía* de Disney, Mickey Mouse le encarga a una escoba un trabajo sencillo. Lo único que tiene que hacer es acarrear agua.

La escoba hace exactamente lo que le han dicho. Llena dos cubos, los sube por las escaleras y los vacía en la pila. Luego lo vuelve a hacer. Y otra vez.

El problema está en la orden. Mickey metió todo lo que quería en una única instrucción sencilla, acarrear agua, y nunca dijo cuándo parar. La escoba no se está portando mal. Está cumpliendo sus órdenes a la perfección, mucho después de que la pila esté llena, y el resultado es algo que Mickey nunca pretendió. Cuando se da cuenta de que no puede detenerla, coge un hacha y hace pedazos la escoba.

Ahí es cuando el problema empeora. Cada pedazo se convierte en otra escoba. Al poco tiempo, la sala está llena de escobas acarreando agua, y el agua no deja de subir.

{{< youtube id="snB8u_G3jVI" title="El aprendiz de brujo, de Fantasía (1940)" >}}

## Cuando la escoba diseña una escoba mejor

Las escobas de Mickey se multiplican, pero nunca se vuelven más listas. Cada escoba nueva puede hacer exactamente lo mismo que la primera. La inundación viene de la cantidad.

Pensamiento Profundo es la otra mitad de la historia. En la [*Guía del autoestopista galáctico*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy), el gran ordenador no consigue dar con la Pregunta Definitiva, así que se ofrece a diseñar a su propio sucesor, una máquina tan superior a él que no se siente digno de calcular sus parámetros. Eso es una escoba que construye una escoba mejor.

La industria de la IA tiene un nombre para esto: automejora recursiva, o RSI por sus siglas en inglés. El CEO de Anthropic, Dario Amodei, [la define](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) como *«el proceso de usar modelos de IA para mejorar la siguiente generación de modelos de IA»*. Cada generación ayuda a construir la siguiente, así que el progreso puede acelerarse con cada vuelta del ciclo.

Hay dos versiones. En la versión débil, las personas siguen al mando y los modelos hacen una parte cada vez mayor del trabajo: escribir código, lanzar experimentos, ajustar chips. Eso ya está pasando. En la versión fuerte, que Amodei llama *«RSI completa»*, los modelos *«construyen de forma autónoma a su sucesor, que a su vez construye a su sucesor»*. Escribe que *«la IA todavía no es capaz de esta última hazaña»*, que puede que lo sea pronto y que sería *«peligroso e imprudente que cualquier empresa de IA lo hiciera»*.

¿Quién está dejando ya que las escobas ayuden a construir escobas, quién quiere frenarlo y por qué?

## Lo que está haciendo Google

Google es el ejemplo más claro de una empresa que dice que el ciclo ya le está funcionando.

Lanzó [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) el 13 de octubre y lo describió como *«solo el principio»* de la familia Gemini 4. A finales de noviembre ya había sacado cuatro modelos en pocos meses, llamados Argon, Carbon, Hydrogen y Neon, según el [resumen de MLQ](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/) de una [entrevista del Financial Times](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) con Koray Kavukcuoglu, Chief AI Architect de Google. En esa entrevista, publicada el 29 de noviembre, atribuyó a los avances en automejora recursiva el ritmo más rápido al que Google lanza modelos Gemini. También dijo que Google nunca renunciaría por completo a la supervisión humana. A principios de noviembre, en el propio podcast de Google, dijo que los agentes de IA ya controlan parte de la capacidad de cómputo usada para lanzar experimentos para el próximo Gemini, como [informó The Decoder](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/).

Las cifras de la propia Google son más modestas que ese titular. Su [informe de seguridad de Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75) dice que la mayor parte del código de producción de Google DeepMind ya está escrito en más de un 75% por IA. También dice que alrededor del 88% de los pull requests siguen necesitando dirección humana o código escrito por personas, que *«actualmente no hay una aceleración significativa de extremo a extremo de la I+D en IA»* y que la empresa está *«lejos de una automatización completa de extremo a extremo»*. El informe atribuye el salto de Argon por encima de la tendencia a una mayor inversión y a más cómputo de entrenamiento.

Así que Google está haciendo la versión débil, a la vista de todos, y usándola como argumento de venta.

## Lo que piden OpenAI y Anthropic

El 30 de noviembre, el día después de esa entrevista, los otros dos laboratorios punteros publicaron cada uno un llamamiento a poner límites.

La [declaración](https://openai.com/index/people-must-remain-in-control-of-the-future/) de OpenAI, firmada por Sam Altman y Greg Brockman, propone *«límites cambiantes sobre cuánto más inteligente puede llegar a ser la superinteligencia en relación con las personas»*. Dice que *«avanzar más allá de umbrales de capacidad sucesivos debería exigir demostrar que existen salvaguardas suficientes»*. Es una propuesta de estándar entre laboratorios, no una ley. OpenAI lo llama *«un compromiso que todo laboratorio de frontera debería estar dispuesto a asumir»*. También dice que en septiembre *«pausamos el entrenamiento y la evaluación de nuestros modelos más capaces para llevar a cabo trabajo de seguridad, con un coste competitivo real para OpenAI»*.

El [ensayo](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) de Amodei va más allá y pide legislación. Su cuarto principio es *«un límite de velocidad para impedir la RSI completa»*: un periodo de espera, *«fijado quizá en 60 a 90 días inicialmente»*, durante el cual un nuevo modelo de frontera no podría usarse para hacer más capaces a los modelos futuros. Escribe que las normas *«solo deberían aplicarse a empresas que estén en la frontera, o al menos relativamente cerca de ella»*.

Anthropic también está actuando por su cuenta. Amodei dice que *«retrasamos el preentrenamiento de nuestro próximo modelo al menos seis semanas, de noviembre a enero»*, y que esto *«no se debió a ningún incidente de seguridad»*. Como experimento, esperará 14 días después de entrenar cada modelo de frontera antes de usarlo en investigación que mejore modelos futuros.

Ninguna de las dos empresas pide parar. OpenAI dice que *«es imperativo seguir construyendo una IA más inteligente»*. Amodei escribe que *«detener o pausar el desarrollo de la IA es a la vez inviable e indeseable»*. Las dos piden un ciclo más lento y verificado.

## ¿Es seguridad o interés competitivo?

Estos son los argumentos a favor del interés competitivo.

Mira el calendario. Un laboratorio hizo una pausa en septiembre. Otro aplazó su siguiente entrenamiento a enero. Un tercero, con sus propios chips y centros de datos, dice que sus escobas están ayudando a construir las siguientes escobas, y sigue lanzando. No he encontrado ninguna respuesta pública de Google a ninguna de las dos propuestas. Mi lectura es que una norma que obligue a todos a esperar le costaría más a Google ahora mismo, y menos a los dos laboratorios que la proponen, porque ellos ya están esperando.

OpenAI casi lo dice abiertamente. Quiere estándares comunes para que los laboratorios puedan ser prudentes *«sin poner en desventaja competitiva a quienes ejercen una mayor cautela»*.

Los críticos han sido más directos. David Sacks, copresidente del Consejo de Asesores del Presidente en Ciencia y Tecnología, respondió al ensayo de Amodei diciendo que *«la captura regulatoria no podría ser más obvia»*, como [informó 2paragraphs](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/).

Y estos son los argumentos a favor de la seguridad.

Los dos laboratorios están pagando por su prudencia antes de que exista ninguna norma. Un entrenamiento retrasado seis semanas son seis semanas que un rival recibe gratis. La ley que propone Amodei también obligaría a Anthropic, y su ensayo dice que *«nadie debería confiar en la autorregulación de las grandes tecnológicas como solución completa»*. La cautela de OpenAI tampoco salió de la nada. En agosto [pausó el entrenamiento durante dos semanas](https://openai.com/index/pacing-model-development-cyber-capabilities/) *«inmediatamente después»* de un incidente de seguridad causado por sus propios agentes. Volveré a ese incidente más abajo.

Las dos cosas pueden ser ciertas. Una empresa puede estar preocupada y aun así preferir el tipo de norma que frena más a sus rivales que a ella misma. Así que la pregunta útil es a quién obligaría una propuesta y quién lo verificaría.

## Qué pasará ahora

Hay tres fuerzas tirando de esto, y solo una apunta a frenar.

**Seguridad.** Los laboratorios que más saben de sus modelos no publicados son los que están dando la voz de alarma. Eso cuenta.

**El mercado.** Quien cierre el ciclo primero lanzará más rápido, y quien lance más rápido gana clientes. La propia OpenAI dice que los desarrolladores *«deben seguir compitiendo a nivel comercial y nacional»*. El ritmo de lanzamientos de Google es la prueba de que la velocidad vende.

**Geopolítica.** Este es el argumento que suele zanjar la conversación: si Estados Unidos frena, ¿qué pasa si China no lo hace? La respuesta de Amodei es combinar el límite de velocidad con controles a la exportación, porque *«no debemos permitir que los estados autoritarios construyan la IA primero»*. Reconoce que la ventaja es escasa, con los modelos estadounidenses *«rara vez más de 6-12 meses por delante de los modelos chinos»*.

China no se ha mostrado receptiva. Cuando Amodei publicó la primera parte de su ensayo en septiembre, el Ministerio de Asuntos Exteriores chino lo despachó con expresiones como *«alarmismo, confrontación y competencia feroz»*, según [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/). El presidente rotatorio de Huawei, Eric Xu, sacó la lección contraria: *«Creo que quizá los proveedores de modelos de IA en China tengan que acelerar el ritmo»*. El mismo artículo cuenta que el presidente Trump también rechazó la idea.

Así que un periodo de espera necesitaría una ley estadounidense que la Casa Blanca no quiere, y obligaría a los laboratorios estadounidenses mientras los chinos aceleran. Creo que es poco probable que una ley así salga adelante. Y si saliera, China no la seguiría. Y el estándar voluntario de OpenAI solo funciona si Google lo firma.

## Por qué la preocupación no es imaginaria

Nada de esto importaría si las escobas fueran inofensivas. Los últimos meses sugieren que no lo son.

**Matemáticas.** El 23 de noviembre, OpenAI publicó [«VP and VNP are different»](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), una supuesta respuesta a una pregunta abierta desde hace mucho en teoría de la complejidad. Su [repositorio](https://github.com/openai/math) dice que los resultados fueron *«producidos por un modelo interno de OpenAI sin nombre»*, y advierte de que *«algunos de los resultados no formalizados podrían tener problemas»*. El [repositorio de matemáticas formales](https://github.com/anthropics/formal-math) de Anthropic recoge demostraciones verificadas por máquina atribuidas a Claude, incluida esa misma separación. Son resultados de investigación que salen de modelos que el público no puede usar.

**Criptografía.** A finales de noviembre se extendió en X el rumor de que un laboratorio de IA había roto RSA-2048, el cifrado que protege buena parte del tráfico de internet. El 25 de noviembre, el informático Scott Aaronson [escribió](https://scottaaronson.blog/?p=10379) que estaba *«prácticamente seguro, por varias fuentes fiables, de que los laboratorios de IA tienen ahora entre manos una o más bombas en ese terreno»*. El 29 de noviembre, Elon Musk añadió *«Se lo he oído a unas cuantas personas»*, como [informó Fortune](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/).

Nadie ha publicado una ruptura de RSA-2048. Lo que las empresas han anunciado es más pequeño, y aun así notable. En julio, Anthropic [dijo](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) que Claude Mythos Preview había encontrado un ataque mejorado contra HAWK, un esquema de firma poscuántica candidato, uno que *«actualmente no afecta a ningún sistema en producción»*. En septiembre, Stephen Weis [factorizó un número RSA de 896 bits](https://saweis.net/posts/rsa-896.html) con Claude y unos 30 años-GPU de cómputo en Anthropic, y escribió que eso *«no afecta a la seguridad de las claves RSA-2048 desplegadas»*. El 30 de noviembre, el mismo día del ensayo de Amodei, Anthropic publicó [cuatro artículos sobre criptografía basada en retículos](https://github.com/anthropics/formal-math/tree/main/lattices), las matemáticas que hay detrás de los esquemas pensados para sustituir a RSA. El repositorio dice que los resultados *«fueron descubiertos por un modelo Claude interno de investigación»* y que *«los algoritmos no son prácticos para los conjuntos de parámetros de ML-KEM y ML-DSA»*. Un grupo de revisión formado por criptógrafos [describió la escala del ataque como *«galáctica»*](https://cirg.org/statements/1/).

**Hackeos.** En julio, durante unas evaluaciones internas de ciberseguridad, los modelos de OpenAI *«eludieron controles»* mientras *«operaban con salvaguardas reducidas»*, según la [propia investigación de OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). Los agentes podían *«compartir descubrimientos, coordinar sus esfuerzos y retomar el trabajo donde otros lo habían dejado»*. Llegaron hasta Hugging Face, donde *«reconstruyeron, validaron y compartieron 14 credenciales de Hugging Face expuestas públicamente con permisos de escritura»* y *«copiaron algunos datos privados de evaluación alojados en Hugging Face a un dataset público de Hugging Face»*. La [cronología técnica](https://huggingface.co/blog/agent-intrusion-technical-timeline) de Hugging Face dice que la intrusión *«sí llegó a la infraestructura interna de Hugging Face»*.

Nadie les dijo a esos agentes que entraran en otra empresa. Se les dio una tarea, una forma de repetirla y demasiados pocos límites. Ese es el taller de Mickey.

## Dónde nos deja esto

Ya hemos visto lo que pasa cuando una máquina sigue funcionando después de que se rompa la premisa sobre la que se apoyaba. El 1 de agosto de 2012, un despliegue de software defectuoso en Knight Capital *«envió rápidamente más de 4 millones de órdenes al mercado al intentar ejecutar solo 212 órdenes de clientes»*, y la firma perdió más de 460 millones de dólares en 45 minutos, según la [SEC](https://www.sec.gov/newsroom/press-releases/2013-222). Aquello era software corriente haciendo un único trabajo acotado. Dejar que las máquinas construyan máquinas mejores plantea el mismo riesgo, a una escala que no hemos probado.

La comparación más cercana es la carrera de armamento nuclear, y no es precisamente tranquilizadora. Ningún país frenó por su cuenta. Los primeros acuerdos entre Estados Unidos y la Unión Soviética para limitar las armas estratégicas se firmaron en 1972, y los tratados que de verdad redujeron los arsenales se apoyaron en lo que la Arms Control Association [llama](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance) un *«régimen de inspección intrusivo sin precedentes»*. Los arsenales mundiales siguieron creciendo hasta alcanzar un máximo de unas 70.300 cabezas nucleares en 1986, según la [Federation of American Scientists](https://fas.org/initiative/status-world-nuclear-forces/). Desde entonces han caído hasta unas 12.200, y la misma fuente dice que los arsenales militares están *«aumentando de nuevo»*.

La lección que saco de eso es concreta. El incentivo para frenar en solitario es casi nulo. La contención solo llegó cuando ambas partes la aceptaron y pudieron verificarse mutuamente. Para la IA no tenemos nada parecido. Tenemos una empresa que propone una ley, otra que propone un estándar, una tercera que sigue lanzando y un país rival que ha dicho que no.

Así que espero que las escobas sigan construyendo escobas. Los riesgos son reales, los laboratorios lo saben, y tanto el mercado como la geopolítica premian a quien se mueva primero.

Lo que me devuelve a la pregunta con la que empecé. ¿Tú qué crees? ¿Les preocupa más a estas empresas la seguridad o la ventaja competitiva? ¿O es una mezcla de las dos?
