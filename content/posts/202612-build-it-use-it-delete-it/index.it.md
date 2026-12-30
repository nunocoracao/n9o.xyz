---
title: "Costruiscilo, usalo, cancellalo"
summary: "Ho smesso di usare due o tre app per la salute perché mi sono fatto costruire la mia, e mi calza meglio. Il software costa ormai così poco che si può fare per una sola persona, per un solo pomeriggio o a partire da qualcosa che esiste già. Allora per cosa vale ancora la pena pagare, e cosa dobbiamo costruire adesso?"
description: "Il software costa ormai così poco che si può costruire per una persona, per un momento o a partire da qualcosa che esiste già. Che cosa cambia per le app, quali barriere restano e quali strati qualcuno deve ancora costruire."
categories: ["AI", "Tecnologia"]
tags: ["AI", "agenti", "software", "vibe coding", "reverse engineering", "prodotto"]
date: 2026-12-29
alt: "Due mani reggono un piccolo dispositivo artigianale con archi di avanzamento colorati, mentre un robottino blu stringe l'ultima vite. Intorno, sulla scrivania, ci sono un modello della Terra e del Sole, una macchinina, un cesto di gadget scartati e un barattolo di perline luminose."
---

Ad aprile ho costruito 30 app in 30 giorni, e mi sembrava una bravata. Adesso, a fine anno, è così che risolvo la maggior parte dei miei piccoli problemi.

{{< article link="/posts/202604-vibe30/wrapup/" showSummary=true compactSummary=true >}}

Gran parte del merito è dei modelli. METR, un gruppo di ricerca che mette alla prova i sistemi di AI, [misura](https://metr.org/time-horizons/) quanto può essere lungo un compito software, nel tempo che serve a un esperto umano, prima che un'AI fallisca metà delle volte. A marzo 2022 il miglior modello testato arrivava a circa 36 secondi. A febbraio 2026 arrivava a circa 12 ore.

{{< timehorizon caption="Il compito software più lungo che il miglior modello di AI riusciva a completare metà delle volte, misurato nel tempo che serve a una persona. Passa sul grafico per vedere ogni modello. La linea tratteggiata è il giorno in cui [è uscito ChatGPT](https://openai.com/index/chatgpt/). I margini sono ampi, quindi fidati della direzione più che di un singolo numero. Dati: [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

Il grafico si ferma ad aprile perché i modelli hanno superato il test. METR dice che lo avevano [saturato](https://metr.org/blog/2026-11-20-q4-2026-capability-update/) nel giro di un anno, e non aggiorna più quella pagina.

I modelli non si sono fermati. Questo mese sono arrivati [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) e [Claude Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). Su Terminal-Bench 4.1, un test più recente e più difficile, risolvono il [67,3% e il 73,0%](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) dei compiti. Quei numeri vengono da Anthropic, che produce uno dei due.

La maggior parte del software che mi serve è molto più piccola di ciò che misurano quei test. Così ho iniziato a chiederlo.

## Ho smesso di usare le mie app per la salute

Seguivo i miei obiettivi di salute in diverse app, tra cui Zero per il digiuno e MyFitnessPal per il cibo. Per come le usavo io, erano contatori con una bella interfaccia. E continuavano ad assillarmi, con la pubblicità o con un altro abbonamento. Sull'App Store statunitense, un anno di Zero Plus è [in listino a 69,99 dollari](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) e un anno di MyFitnessPal Premium [a 79,99](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), e la *«registrazione senza pubblicità»* è una delle cose per cui si paga.

Così mi sono fatto costruire la mia. Si chiama Soma, e gira sul mio iPhone e sul mio Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Schermata iniziale di Soma: livello 1, cinque anelli di avanzamento concentrici al 59% e un digiuno in corso da 14 ore" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Scheda esercizi di Soma, con flessioni, trazioni, addominali, squat e minuti di allenamento, ognuno con un pulsante per aggiungerne altri" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Due widget di Soma sulla schermata Home di un iPhone, uno per il livello e uno per gli anelli" />
{{< /gallery >}}

Il primo commit è del 23 dicembre. Cinque giorni dopo tiene traccia di digiuno, acqua, esercizio, sonno, cibo, integratori e peso. Ha widget, Siri, livelli e badge. Non ha pubblicità, né account, né server.

Quando voglio qualcosa di nuovo, mando un messaggio su Telegram a [Watchfire](https://watchfire.io), lo strumento che sviluppo per gestire sessioni di agenti di coding, e un agente lo costruisce. Volevo giorni di riposo che non interrompessero la mia serie. Adesso li ho. Con le vecchie app sarebbe stata una richiesta di funzionalità, e poi un'attesa.

Ho già smesso di usare due o tre app. La mia mi calza meglio, perché deve calzare solo a me.

Quando mi serviva uno strumento, mi chiedevo quale comprare. Adesso mi chiedo prima se posso semplicemente farmelo costruire. Il programma finito era la parte costosa. Adesso è il risultato, e lo vedo succedere in tre modi.

## Software per una persona

Soma è il primo. Un'app per milioni di persone è un compromesso tra tutte loro, e la pagina delle impostazioni è il posto dove sono finite le discussioni. Un'app per una persona non ha nessuno con cui scendere a compromessi.

L'idea è più vecchia degli agenti. A febbraio 2020 lo scrittore Robin Sloan [descriveva](https://robinsloan.com/notes/home-cooked-app/) un'app di messaggistica fatta per la sua famiglia: *«È spietatamente semplice; la adoriamo; nessun altro la userà mai.»* Definiva se stesso *«l'equivalente, nella programmazione, di un cuoco casalingo.»*

Sloan sa programmare. Quello che è cambiato è che non serve più saperlo fare. Il 14 dicembre Anthropic [ha lanciato una beta](https://claude.com/changelog/home-screen-widgets-from-claude) in cui *«ora puoi chiedere a Claude un widget personale per la schermata Home»* nella sua app per telefono. Nel giro di un giorno Federico Viticci di MacStories [aveva creato](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/) un lettore RSS, un monitor per i suoi Mac e un iPod classic che controlla Spotify. È una beta riservata ai piani a pagamento, con limiti reali. È anche software per esattamente una persona, e lo si ottiene chiedendolo.

## Software per un momento

Mia figlia voleva capire equinozi e solstizi. Hanno senso solo quando si vedono insieme il pianeta, la sua inclinazione e la sua orbita. Qualche anno fa avrei cercato un video o un mappamondo. Questa volta ho chiesto a un agente un modello della Terra con cui lei potesse giocare. Ci sono voluti pochi minuti. Ci ha giocato, ha capito ed è passata ad altro. Non lo ha mai più chiesto.

Un paio di mesi dopo stavo comprando un'auto, e mi sono fatto costruire un piccolo sito per confrontare i modelli e i prezzi che mi proponevano i vari concessionari. Una volta comprata l'auto, non l'ho più aperto.

Tre anni fa non avrei costruito nessuno dei due, perché non valevano un weekend. Valevano pochi minuti. Lo stesso vale per una presentazione, che oggi può essere un piccolo sito che esiste per una sola riunione.

## Software da altro software

Il terzo modo parte da qualcosa che esiste già.

[REA](https://github.com/morluto/rea), abbreviazione di Reverse Engineer Anything, è uno strumento open source che permette a un agente di coding di pilotare decompilatori e ispezionare app. Il suo [pacchetto npm](https://www.npmjs.com/package/rea-agents) è stato scaricato circa 5.500 volte in totale da luglio a settembre. A ottobre è stato scaricato circa 2 milioni di volte. Il programma sul tuo computer non è mai stato pensato per essere letto. Adesso un agente può leggerne una buona parte.

{{< github repo="morluto/rea" >}}

Non serve nemmeno aprirlo. Lo sviluppatore Brandon Thomas ha pubblicato versioni open source di sette app Adobe, tra cui Photoshop, Premiere e Lightroom, scritte con Claude, come [ha riportato Notebookcheck](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). Il suo progetto dice di fare *«[particolare attenzione a non toccare Ghidra](https://news.ycombinator.com/item?id=50029182)»*, un popolare decompilatore. Copia quello che fanno le app, non il loro codice. Sono agli inizi e non sono ancora al livello di Adobe, ma osservare un programma può bastare per iniziare a ricostruirlo.

Poi c'è GTA VI. È uscito a novembre per console, senza una data per PC. Nel giro di pochi giorni c'era chi [usava l'AI per provare a farlo girare su PC](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). Questo lo trovo il caso più utile, perché mostra il limite. Quei progetti non sono un gioco nuovo. [Prendono la versione Xbox e la ricompilano](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), e hanno bisogno dei suoi file, che secondo l'editore, Take-Two, sono stati rubati. GitHub ha applicato quell'unica richiesta di rimozione a 3.007 repository. Interpellato su questa tendenza, il CEO di Take-Two ha detto di [non vedere una minaccia economica](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

Il codice si è aperto, anche in forma compilata. Il mondo, l'arte e i diritti no.

Così ho provato anche il contrario: un gioco 3D da zero, con un suo mondo e le sue creature. I risultati sono incredibili. Questa è una di loro, in esecuzione in un browser:

{{< figure src="creature.webp" alt="Una piccola creatura 3D a quattro zampe con enormi occhi scuri bordati di verde acqua, corna simili a rami, un manto di foglie e pelo chiaro e zampe con artigli, sotto una calda luce da studio" caption="Nessuno ha modellato questa creatura. Gli agenti hanno scritto il codice che la fa crescere, dalle corna alle foglie del manto." >}}

Dietro non c'è nessun file di modello 3D, né un pacchetto di risorse fatto da un artista. Corpo, pelo, foglie e occhi sono tutti generati dal codice, e lo è anche il modo in cui si muove. Persino la schiusa è codice:

{{< video src="hatching.mp4" poster="hatching.webp" ratio="1080/862" autoplay=true loop=true muted=true caption="Un uovo che si schiude nel browser. L'uovo, il nido e il cucciolo sono tutti disegnati dal codice." >}}

Non è ancora un gioco finito, e renderlo divertente spetta ancora a me. Ma non mi aspettavo di arrivare fin qui semplicemente chiedendo.

## Non solo per i giocattoli

Potresti dire che sono tutte piccole cose, per me e la mia famiglia. Allora ecco il software che faccio per gli altri.

[Blowfish](https://blowfish.page), il mio tema open source per siti web, ha [quasi 3.000 stelle](https://github.com/nunocoracao/blowfish) su GitHub, e questo blog ci gira sopra. Ieri ho pubblicato la [versione 3.16](https://blowfish.page/blog/202612-blowfish-v3-16/), il più grande aggiornamento dalla versione 3. La home page della documentazione è passata da 2,2 MB a 190 KB e, su un telefono simulato, il contenuto principale ora compare in 2,3 secondi invece di 12,9. Un agente ha fatto tutta la mia parte di [quella release](https://github.com/nunocoracao/blowfish/releases/tag/v3.16.0), e di quella corrispondente del progetto gemello, [Blowfish Tools](https://github.com/nunocoracao/blowfish-tools/releases/tag/v3.16.0). Il resto è arrivato da persone che usano il tema e hanno inviato correzioni.

{{< github repo="nunocoracao/blowfish" >}}

Ho anche appena pubblicato la [versione 12 di Watchfire](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed), costruita interamente con Watchfire: gli agenti l'hanno scritta in sessioni gestite dalla versione precedente. Il cambiamento più grande è che il lavoro finito ora può essere controllato prima di essere integrato. Se un test fallisce, l'agente riceve l'errore e ha fino a tre tentativi per correggerlo, e se ancora non ci riesce, l'attività aspetta me. Ci sono anche un'unica casella per tutto ciò che richiede la mia attenzione, una pagina per rivedere le modifiche e rimandare commenti all'agente, ed esecuzioni che riprendono da dove erano dopo un crash o un limite di utilizzo.

{{< github repo="watchfire-io/watchfire" >}}

Questi non si cancellano. I siti di altre persone girano su Blowfish, e quando una release ne rompe uno, vengono da me, non dall'agente. Scrivere è diventato economico. Essere la persona da cui vengono, no.

## Quello che non diventa economico

Gli investitori si chiedono già per cosa varrà ancora la pena pagare. Chegg, che vende aiuto per i compiti, [ha perso il 48% del valore delle azioni](https://fortune.com/2025/10/28/chegg-layoffs-ceo-dan-rosensweig-poster-child-ai-slashing-staff-shares/) in un giorno nel 2023, quando ha avvertito che ChatGPT stava danneggiando la sua crescita. Due anni dopo ha tagliato il 45% del personale e ha dato la colpa alle *«nuove realtà dell'AI»*. Quest'anno la paura ha raggiunto aziende molto più grandi. A inizio dicembre Adobe, Intuit, Salesforce e ServiceNow avevano [perso 298,6 miliardi di dollari di valore di mercato](https://stockdecider.com/research/software-stocks-ai-sell-off-2026) in totale, quasi il 44% di quanto valevano a inizio anno.

Ma le loro vendite non sono calate. La stessa analisi mostra che i ricavi complessivi delle quattro crescono del 13,6%, e Adobe ha appena annunciato [un anno record](https://news.adobe.com/news/2026/12/adobe-q4fy26-financial-results), anche se nel prossimo [prevede di crescere più lentamente](https://ppc.land/adobes-recurring-revenue-growth-to-slow-to-3-as-ai-reroutes-its-buyers/). Chegg ha perso clienti. Le altre quattro hanno perso il beneficio del dubbio.

Se un'app è solo un'interfaccia sopra qualche contatore, ho smesso di pagarla. Non credo che il software a pagamento sparirà, perché chiedere richiede ancora impegno e il risultato non è sempre giusto. Ma la lista delle cose per cui vale la pena pagare si accorcia. Ecco cosa penso che ci resti, dalla più forte alla più debole.

**Rischio.** A volte paghi perché qualcuno sia responsabile quando qualcosa si rompe. Nessuno vuole che un sistema di buste paga fatto in casa, o un rilevamento frodi fatto in casa, lo tradisca senza preavviso.

**Le altre persone.** Posso rifare un'app di chat. Non posso rifare il fatto che tutti quelli che conosco siano già su una di esse. E se ognuno di noi ha una versione diversa di uno strumento, non condividiamo più uno strumento. Lo stesso vale per la collaborazione su documenti, progetti o qualsiasi risorsa condivisa.

**Dati.** Le idee per i pasti di Soma vengono da una lista di 97 alimenti. MyFitnessPal ne ha [20,5 milioni](https://www.myfitnesspal.com/). Se mi servissero, starei ancora pagando. Per i dati proprietari vale la pena pagare, perché non si possono ricostruire facilmente.

**Manutenzione.** Per Soma conta appena, perché basta chiedere di nuovo. Quando altre persone dipendono da qualcosa, conta molto. Non è ancora chiaro nemmeno quanto di questo software si romperà con gli aggiornamenti dei sistemi e l'arrivo delle patch di sicurezza.

**Potenza di calcolo.** Alcune cose ne richiedono molta. Puoi noleggiarla, ma poi hai una bolletta e una dipendenza da gestire. I modelli di AI più grandi sono l'esempio ovvio: oggi non puoi farli girare a casa senza spendere molto in hardware.

Ce n'è ancora una, ed è meno comoda. Ho smesso di affittare app, ma ora dipendo dall'azienda il cui modello le costruisce. Futurism [riporta](https://futurism.com/future-society/gta-publisher-concerned-ai-pc) che Anthropic ha istruito i suoi modelli a non ricreare giochi esistenti. Puoi essere d'accordo con quella regola, e io capisco perché esiste, e comunque notare chi ha il potere di scriverla.

## Quello che deve esistere adesso

Queste sono le barriere. Rileggi la stessa lista ed è anche una lista di ciò che manca. È anche quello che tutti sembrano costruire in questo momento. Sono spazi affollati, con molti che inseguono gli stessi problemi. Non credo che qualcuno di essi sia risolto.

{{< inlinesvg src="layers.svg" alt="Diagramma animato. In alto, una fila di piccole icone di app che continuano ad apparire e svanire. Sotto, quattro strati solidi che restano al loro posto: lavorare insieme, fiducia, manutenzione e i tuoi dati." caption="Le app vanno e vengono. Gli strati sotto devono restare." >}}

**I tuoi dati devono vivere fuori dall'app.** Se le app sono usa e getta, i dati non possono esserlo. Oggi la maggior parte delle app conserva la propria copia, quindi cancellare l'app può voler dire cancellare anche il tuo storico. Dovrebbe funzionare al contrario: i dati restano in un unico posto che controlli tu, e ogni nuova app chiede il permesso di usarli. Apple Salute lo fa già per i dati sanitari. Gran parte del resto della tua vita non ha nulla di simile.

**Qualcuno deve far funzionare tutto questo.** Il sistema di un telefono si aggiorna, un'API cambia, e cento minuscole app si rompono senza che nessuno se ne accorga. Un'app per iPhone firmata con un account Apple gratuito [smette di funzionare dopo 7 giorni](https://developer.apple.com/support/compare-memberships/). Le piattaforme non sono state progettate per software con un solo utente.

**Qualcuno deve controllarlo.** La maggior parte delle persone non leggerà mai il codice del software che chiede, e non dovrebbe doverlo fare. Ma quel software vedrà la loro salute, i loro soldi e i loro messaggi. Qualcosa deve testarlo, limitare ciò che può toccare e dire in parole semplici che cosa fa.

**La mia versione deve funzionare con la tua.** Se in un team ognuno ha il proprio strumento, bisogna comunque lavorare sullo stesso progetto. Le app possono essere tutte diverse, purché non lo sia ciò che condividono: gli stessi dati, gli stessi permessi e la stessa cronologia.

E qualcuno deve tenere traccia del lavoro. Quando hai diversi agenti attivi nello stesso momento, devi vedere che cosa sta facendo ognuno, quale sta aspettando te e che cosa è finito. È quello su cui lavoro io, quindi sono di parte. Watchfire non crea gli agenti. Gestisce le sessioni in cui lavorano.

Le aziende dei modelli si prenderanno alcuni di questi strati. I widget di Claude costruiscono già la cosa e te la mettono sul telefono. Ma non vorrei che la stessa azienda scrivesse il mio software, lo controllasse e custodisse tutti i dati con cui funziona. Quegli strati dovrebbero essere neutrali. Lo spazio è affollato, ma credo che quella parte sia ancora aperta.

## Quello che vale la pena fare

Tutto questo riguarda i prodotti. Ma quando fare qualcosa è costoso, serve un motivo che lo ripaghi: clienti, un mercato, un piano. Quando è facile, il motivo può essere qualsiasi cosa.

Può essere arte. Mi piacciono le mie creature, e continuerei a farle anche se nessuno giocasse mai al gioco. Può essere un modo per dire qualcosa che non hai mai avuto le capacità di dire. Può essere qualcosa da condividere, come [la compagna AI che ho costruito con mia figlia]({{< ref "posts/202601-building-eva" >}}). E può essere un aiuto. Un modello della Terra è un pessimo affare e un'ottima risposta alla domanda di un bambino. Blowfish è gratuito, e altre persone ci costruiscono il proprio posto su internet.

Niente di tutto questo sopravviverebbe a un business plan, e non ce n'è più bisogno. Se chiunque può fare quasi qualsiasi cosa, essere capaci di farla dice molto poco. Perché l'hai fatta, e per chi, dice molto di più.

Se dovessi fare una previsione, è che l'industria del software sta per cambiare molto, e presto. Pochi grandi vincitori possederanno le parti costose, come i modelli e il cloud. Intorno a loro ci saranno molti più strumenti piccoli, fatti da molte più persone. E le app nel mezzo, quelle che sono soprattutto un'interfaccia, avranno vita dura.

Che cosa dovresti fare? Non lo so. È entusiasmante ed esistenziale allo stesso tempo, spesso nello stesso giorno. Per me funziona restare curioso, imparare gli strumenti e provare le cose.

Quindi costruiscilo, usalo, cancellalo. E se non riesci proprio a cancellarlo, probabilmente hai fatto qualcosa che vale la pena tenere.
