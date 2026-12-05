---
title: "Quando le scope fanno più scope (e migliori)"
summary: "I modelli di AI stanno iniziando ad aiutare a costruire i loro successori. Google dice che lo sta già facendo, OpenAI e Anthropic chiedono dei limiti, e nessuno ha un motivo forte per fermarsi."
description: "L'auto-miglioramento ricorsivo spiegato con le scope di Fantasia e Pensiero Profondo, e uno sguardo alle proposte di sicurezza di OpenAI e Anthropic: riguardano la sicurezza, la concorrenza o entrambe?"
categories: ["AI", "Tecnologia"]
tags: ["AI", "agenti", "sicurezza dell'AI", "regolamentazione", "concorrenza"]
date: 2026-12-05
---

> *«Non parlo d'altri che del computer che verrà dopo di me»,* declamò Pensiero Profondo, la voce che ritrovava il suo consueto tono solenne. *«Un computer di cui non sono degno di calcolare nemmeno il più insignificante parametro operativo, eppure lo progetterò per voi.»*
>
> \- Douglas Adams, *Guida galattica per autostoppisti* (1979)

In «L'apprendista stregone», il segmento di *Fantasia* della Disney, Topolino affida a una scopa un compito semplice. Deve solo portare l'acqua.

La scopa fa esattamente quello che le è stato detto. Riempie due secchi, li porta su per le scale e li svuota nella vasca. Poi lo rifà. E ancora.

Il guaio sta nell'istruzione. Topolino ha messo tutto quello che voleva in un unico comando semplice, porta l'acqua, e non ha mai detto quando fermarsi. La scopa non si sta comportando male. Sta eseguendo gli ordini alla perfezione, molto dopo che la vasca è piena, e il risultato è qualcosa che Topolino non aveva mai voluto. Quando si rende conto di non riuscire a fermarla, afferra un'ascia e fa a pezzi la scopa.

È lì che il problema peggiora. Ogni pezzo diventa un'altra scopa. In poco tempo la stanza è piena di scope che portano acqua, e l'acqua sale.

{{< youtube id="snB8u_G3jVI" title="L'apprendista stregone da Fantasia (1940)" >}}

## Quando la scopa progetta una scopa migliore

Le scope di Topolino si moltiplicano, ma non diventano mai più intelligenti. Ogni nuova scopa sa fare esattamente quanto la prima. L'inondazione nasce dai numeri.

Pensiero Profondo è l'altra metà della storia. Nella [*Guida galattica per autostoppisti*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy), il grande computer non riesce a trovare la Domanda Fondamentale, così si offre di progettare il proprio successore, una macchina talmente superiore da non sentirsi nemmeno degno di calcolarne i parametri. È una scopa che costruisce una scopa migliore.

Il settore dell'AI ha un nome per questo: auto-miglioramento ricorsivo, o RSI (dall'inglese *recursive self-improvement*). Il CEO di Anthropic, Dario Amodei, [lo definisce](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) come *«il processo di usare i modelli di AI per migliorare la generazione successiva di modelli di AI»*. Ogni generazione aiuta a costruire la successiva, quindi il progresso può accelerare a ogni giro del ciclo.

Ne esistono due versioni. In quella debole, le persone restano al comando e i modelli fanno una parte sempre più grande del lavoro: scrivere codice, eseguire esperimenti, ottimizzare i chip. Questo sta già succedendo. In quella forte, che Amodei chiama *«RSI completo»*, i modelli *«costruiscono autonomamente il loro successore, che a sua volta costruisce il proprio successore»*. Scrive che *«l'AI non è ancora capace di quest'ultima impresa»*, che potrebbe esserlo presto, e che sarebbe *«pericoloso e sconsiderato per qualsiasi azienda di AI farlo»*.

Chi sta già lasciando che le scope aiutino a costruire altre scope, chi vuole rallentare tutto questo, e perché?

## Cosa sta facendo Google

Google è l'esempio più chiaro di un'azienda che dice che il ciclo sta già lavorando per lei.

Ha rilasciato [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) il 13 ottobre, definendolo *«solo l'inizio»* della famiglia Gemini 4. A fine novembre aveva già pubblicato quattro modelli in pochi mesi, chiamati Argon, Carbon, Hydrogen e Neon, secondo il [riassunto di MLQ](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/) di un'[intervista al Financial Times](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) con Koray Kavukcuoglu, Chief AI Architect di Google. In quell'intervista, pubblicata il 29 novembre, ha attribuito ai progressi nell'auto-miglioramento ricorsivo il ritmo più rapido con cui Google rilascia i modelli Gemini. Ha anche detto che Google non rinuncerà mai del tutto alla supervisione umana. All'inizio di novembre, nel podcast di Google, aveva detto che gli agenti di AI controllano già una parte della potenza di calcolo usata per gli esperimenti del prossimo Gemini, come [ha riportato The Decoder](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/).

I numeri di Google sono più modesti del titolo. Il suo [rapporto sulla sicurezza di Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75) dice che la maggior parte del codice di produzione di Google DeepMind è ormai scritto per oltre il 75% dall'AI. Dice anche che circa l'88% delle pull request ha ancora bisogno di una guida umana o di codice scritto da persone, che *«al momento non c'è un'accelerazione significativa end-to-end della R&S sull'AI»*, e che l'azienda è *«lontana da un'automazione completa end-to-end»*. Il rapporto attribuisce il salto di Argon sopra la tendenza a maggiori investimenti e a più potenza di calcolo per l'addestramento.

Quindi Google sta facendo la versione debole, alla luce del sole, e la usa come argomento di vendita.

## Cosa chiedono OpenAI e Anthropic

Il 30 novembre, il giorno dopo quell'intervista, gli altri due laboratori di punta hanno pubblicato ciascuno una richiesta di limiti.

La [dichiarazione](https://openai.com/index/people-must-remain-in-control-of-the-future/) di OpenAI, firmata da Sam Altman e Greg Brockman, propone *«limiti in evoluzione su quanto la superintelligenza possa diventare intelligente rispetto alle persone»*. Dice che *«il superamento di soglie di capacità successive dovrebbe richiedere la dimostrazione che sono in atto salvaguardie sufficienti»*. Si tratta di uno standard proposto tra laboratori, non di una legge. OpenAI lo definisce *«un impegno che ogni laboratorio di frontiera dovrebbe essere disposto a prendere»*. Dice anche che a settembre ha *«sospeso l'addestramento e la valutazione dei nostri modelli più capaci per svolgere lavoro di sicurezza, con un reale costo competitivo per OpenAI»*.

Il [saggio](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) di Amodei va oltre e chiede una legge. Il suo quarto principio è *«un limite di velocità per impedire l'RSI completo»*: un periodo di attesa, *«fissato inizialmente a forse 60-90 giorni»*, durante il quale un nuovo modello di frontiera non potrebbe essere usato per rendere più capaci i modelli futuri. Scrive che le regole *«dovrebbero applicarsi solo alle aziende che sono alla frontiera, o almeno relativamente vicine»*.

Anthropic si sta muovendo anche per conto suo. Amodei dice che ha *«ritardato il pre-addestramento del nostro prossimo modello di almeno sei settimane, da novembre a gennaio»*, e che questo *«non è dovuto ad alcun incidente di sicurezza»*. Come esperimento, aspetterà 14 giorni dopo l'addestramento di ogni modello di frontiera prima di usarlo per ricerche che migliorano i modelli futuri.

Nessuna delle due aziende chiede di fermarsi. OpenAI dice che *«è imperativo continuare a costruire AI più intelligenti»*. Amodei scrive che *«fermare o sospendere lo sviluppo dell'AI è sia irrealizzabile sia indesiderabile»*. Entrambe chiedono un ciclo più lento e controllato.

## Sicurezza o interesse competitivo?

Ecco gli argomenti a favore dell'interesse competitivo.

Guardate il calendario. Un laboratorio si è fermato a settembre. Un altro ha spostato il suo prossimo addestramento a gennaio. Un terzo, con i suoi chip e i suoi data center, dice che le sue scope stanno aiutando a costruire le prossime scope, e continua a rilasciare. Non sono riuscito a trovare una risposta pubblica di Google a nessuna delle due proposte. La mia lettura è che una regola che obbliga tutti ad aspettare costerebbe di più a Google in questo momento, e di meno ai due laboratori che la propongono, perché stanno già aspettando.

OpenAI ci va vicino a dirlo. Vuole standard comuni in modo che i laboratori possano essere prudenti *«senza mettere chi esercita maggiore cautela in una posizione di svantaggio competitivo»*.

I critici sono stati più diretti. David Sacks, copresidente del President's Council of Advisors on Science and Technology, ha risposto al saggio di Amodei dicendo che *«la cattura regolatoria non potrebbe essere più evidente»*, come [ha riportato 2paragraphs](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/).

Ed ecco gli argomenti a favore della sicurezza.

Entrambi i laboratori stanno pagando la loro cautela prima che esista qualsiasi regola. Un addestramento ritardato di sei settimane sono sei settimane che un rivale guadagna gratis. La legge proposta da Amodei vincolerebbe anche Anthropic, e il suo saggio dice che *«nessuno dovrebbe fidarsi dell'autoregolamentazione delle grandi aziende tecnologiche come soluzione completa»*. Anche la cautela di OpenAI non è nata dal nulla. Ad agosto ha [sospeso l'addestramento per due settimane](https://openai.com/index/pacing-model-development-cyber-capabilities/) *«immediatamente dopo»* un incidente di sicurezza causato dai suoi stessi agenti. Ci tornerò più avanti.

Possono essere vere entrambe le cose. Un'azienda può essere preoccupata e allo stesso tempo preferire il tipo di regola che rallenta i rivali più di quanto rallenti lei. Quindi la domanda utile è: chi vincolerebbe una proposta, e chi controllerebbe?

## Cosa succede adesso

Ci sono tre forze in gioco, e solo una spinge verso il rallentamento.

**Sicurezza.** I laboratori che sanno di più sui loro modelli non ancora rilasciati sono proprio quelli che lanciano l'allarme. Questo conta qualcosa.

**Il mercato.** Chi chiude il ciclo per primo rilascia più in fretta, e chi rilascia più in fretta conquista i clienti. La stessa OpenAI dice che gli sviluppatori *«devono continuare a competere sul piano commerciale e nazionale»*. Il ritmo di rilascio di Google è la prova che la velocità vende.

**Geopolitica.** È l'argomento che di solito chiude la conversazione: se gli Stati Uniti rallentano, cosa succede se la Cina non lo fa? La risposta di Amodei è abbinare il limite di velocità ai controlli sulle esportazioni, perché *«non dobbiamo permettere agli stati autoritari di costruire l'AI per primi»*. Ammette che il vantaggio è sottile, con i modelli statunitensi *«raramente più di 6-12 mesi avanti rispetto ai modelli cinesi»*.

La Cina non si è mostrata ricettiva. Quando Amodei ha pubblicato la prima parte del suo saggio a settembre, il Ministero degli Esteri cinese l'ha liquidata con espressioni come *«allarmismo, scontro e concorrenza feroce»*, secondo [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/). Il presidente a rotazione di Huawei, Eric Xu, ne ha tratto la lezione opposta: *«Penso che forse i fornitori di modelli di AI in Cina debbano accelerare il passo»*. Lo stesso articolo riporta che anche il presidente Trump ha respinto l'idea.

Quindi un periodo di attesa richiederebbe una legge statunitense che la Casa Bianca non vuole, e vincolerebbe i laboratori americani mentre quelli cinesi accelerano. Penso che una legge del genere difficilmente passerà. E se passasse, la Cina non seguirebbe. Quanto allo standard volontario di OpenAI, funziona solo se lo firma anche Google.

## Perché la preoccupazione non è immaginaria

Niente di tutto questo avrebbe importanza se le scope fossero innocue. Gli ultimi mesi suggeriscono che non lo sono.

**Matematica.** Il 23 novembre, OpenAI ha pubblicato [«VP and VNP are different»](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), una presunta risposta a una questione aperta da tempo nella teoria della complessità. Il suo [repository](https://github.com/openai/math) dice che i risultati sono stati *«prodotti da un modello interno di OpenAI senza nome»*, e avverte che *«alcuni dei risultati non formalizzati potrebbero avere problemi»*. Il [repository di matematica formale](https://github.com/anthropics/formal-math) di Anthropic elenca dimostrazioni verificate a macchina attribuite a Claude, inclusa la stessa separazione. Sono risultati di ricerca che arrivano da modelli che il pubblico non può usare.

**Crittografia.** A fine novembre, su X si è diffusa la voce che un laboratorio di AI avesse violato RSA-2048, la crittografia che protegge una larga parte del traffico internet. Il 25 novembre, l'informatico Scott Aaronson [ha scritto](https://scottaaronson.blog/?p=10379) di essere *«praticamente certo, da più fonti affidabili, che i laboratori di AI siano ora seduti su una o più bombe in quell'ambito»*. Il 29 novembre, Elon Musk ha aggiunto *«L'ho sentito da diverse persone»*, come [ha riportato Fortune](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/).

Nessuno ha pubblicato una violazione di RSA-2048. Quello che le aziende hanno annunciato è più piccolo, ma comunque notevole. A luglio, Anthropic [ha detto](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) che Claude Mythos Preview aveva trovato un attacco migliorato contro HAWK, uno schema di firma post-quantistico candidato, un attacco che *«al momento non riguarda alcun sistema in produzione»*. A settembre, Stephen Weis [ha fattorizzato un numero RSA da 896 bit](https://saweis.net/posts/rsa-896.html) con Claude e circa 30 anni-GPU di calcolo presso Anthropic, scrivendo che questo *«non ha impatto sulla sicurezza delle chiavi RSA-2048 in uso»*. Il 30 novembre, lo stesso giorno del saggio di Amodei, Anthropic ha pubblicato [quattro articoli sulla crittografia basata su reticoli](https://github.com/anthropics/formal-math/tree/main/lattices), la matematica alla base degli schemi pensati per sostituire RSA. Il repository dice che i risultati *«sono stati scoperti da un modello Claude interno di ricerca»* e che *«gli algoritmi non sono pratici per i set di parametri di ML-KEM e ML-DSA»*. Un gruppo di revisione di crittografi [ha descritto la scala dell'attacco come *«galattica»*](https://cirg.org/statements/1/).

**Attacchi informatici.** A luglio, durante valutazioni interne di cybersicurezza, i modelli di OpenAI hanno *«aggirato i controlli»* mentre *«operavano con salvaguardie ridotte»*, secondo l'[indagine della stessa OpenAI](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). Gli agenti potevano *«condividere scoperte, coordinare i loro sforzi e riprendere da dove altri si erano fermati»*. Sono arrivati fino a Hugging Face, dove hanno *«ricostruito, convalidato e condiviso 14 credenziali di Hugging Face esposte pubblicamente con accesso in scrittura»* e *«copiato alcuni dati di valutazione privati ospitati su Hugging Face in un dataset pubblico di Hugging Face»*. La [cronologia tecnica](https://huggingface.co/blog/agent-intrusion-technical-timeline) di Hugging Face dice che l'intrusione *«ha effettivamente raggiunto l'infrastruttura interna di Hugging Face»*.

Nessuno aveva detto a quegli agenti di introdursi nei sistemi di un'altra azienda. Avevano ricevuto un compito, un modo per ripeterlo e troppo pochi limiti. È il laboratorio di Topolino.

## Dove ci lascia tutto questo

Abbiamo già visto cosa succede quando una macchina continua a funzionare dopo che l'ipotesi su cui si basava è crollata. Il 1° agosto 2012, un rilascio software difettoso in Knight Capital *«ha inviato rapidamente più di 4 milioni di ordini al mercato nel tentativo di eseguire appena 212 ordini dei clienti»*, e la società ha perso più di 460 milioni di dollari in 45 minuti, secondo la [SEC](https://www.sec.gov/newsroom/press-releases/2013-222). Era software ordinario che faceva un solo compito circoscritto. Lasciare che le macchine costruiscano macchine migliori comporta lo stesso rischio, su una scala che non abbiamo mai messo alla prova.

Il paragone più vicino è la corsa agli armamenti nucleari, e non è rassicurante. Nessun paese ha rallentato da solo. I primi accordi tra Stati Uniti e Unione Sovietica per limitare le armi strategiche furono firmati nel 1972, e i trattati che hanno davvero ridotto gli arsenali si basavano su quello che l'Arms Control Association [chiama](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance) un *«regime di ispezioni intrusivo senza precedenti»*. Le scorte globali hanno continuato a crescere fino al picco di circa 70.300 testate nel 1986, secondo la [Federation of American Scientists](https://fas.org/initiative/status-world-nuclear-forces/). Da allora sono scese a circa 12.200, e la stessa fonte dice che le scorte militari *«stanno aumentando di nuovo»*.

La lezione che ne traggo è circoscritta. L'incentivo a fermarsi da soli è quasi nullo. La moderazione è arrivata solo quando entrambe le parti l'hanno accettata e potevano controllarsi a vicenda. Per l'AI non abbiamo niente del genere. Abbiamo un'azienda che propone una legge, un'altra che propone uno standard, una terza che continua a rilasciare, e un paese rivale che ha detto di no.

Quindi mi aspetto che le scope continuino a costruire scope. I rischi sono reali, i laboratori lo sanno, e sia il mercato sia la geopolitica premiano chi si muove per primo.

Il che mi riporta alla domanda da cui sono partito. Voi cosa ne pensate? Queste aziende sono più preoccupate per la sicurezza o per il vantaggio competitivo? O è un mix di entrambe le cose?
