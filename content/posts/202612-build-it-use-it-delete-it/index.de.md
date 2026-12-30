---
title: "Bau es, nutz es, lösch es"
summary: "Ich habe aufgehört, zwei oder drei Gesundheits-Apps zu nutzen, weil ich mir meine eigene habe bauen lassen, und die passt besser zu mir. Software ist billig genug geworden, um sie für eine einzige Person, für einen einzigen Nachmittag oder aus etwas zu machen, das es schon gibt. Wofür lohnt es sich also noch zu zahlen, und was müssen wir als Nächstes bauen?"
description: "Software ist billig genug geworden, um sie für eine Person, für einen Moment oder aus etwas zu bauen, das es schon gibt. Was das mit Apps macht, welche Burggräben bleiben und welche Schichten noch jemand bauen muss."
categories: ["KI", "Tech"]
tags: ["KI", "Agenten", "Software", "Vibe Coding", "Reverse Engineering", "Produkt"]
date: 2026-12-29
alt: "Zwei Hände halten ein kleines handgemachtes Gerät mit bunten Fortschrittsbögen, während ein kleiner blauer Roboter die letzte Schraube festzieht. Drumherum stehen auf dem Schreibtisch ein Modell von Erde und Sonne, ein Spielzeugauto, ein Korb mit ausrangierten Geräten und ein Glas mit leuchtenden Perlen."
---

Im April habe ich 30 Apps in 30 Tagen gebaut, und es fühlte sich an wie eine Showeinlage. Jetzt, am Ende des Jahres, löse ich so die meisten meiner kleinen Probleme.

{{< article link="/posts/202604-vibe30/wrapup/" showSummary=true compactSummary=true >}}

Viel davon liegt an den Modellen. METR, eine Forschungsgruppe, die KI-Systeme testet, [misst](https://metr.org/time-horizons/), wie lang eine Softwareaufgabe sein kann, gerechnet in der Zeit, die ein menschlicher Experte braucht, bevor eine KI in der Hälfte der Fälle scheitert. Im März 2022 kam das beste getestete Modell auf etwa 36 Sekunden. Im Februar 2026 waren es etwa 12 Stunden.

{{< timehorizon caption="Die längste Softwareaufgabe, die das beste KI-Modell in der Hälfte der Fälle schaffte, gemessen in der Zeit, die ein Mensch dafür braucht. Fahr über das Diagramm, um die einzelnen Modelle zu sehen. Die gestrichelte Linie ist der Tag, an dem [ChatGPT erschien](https://openai.com/index/chatgpt/). Die Spannen sind groß, also vertrau eher der Richtung als einer einzelnen Zahl. Daten: [METR, Time Horizon 1.1](https://metr.org/assets/benchmark_results_1_1.yaml)." >}}

Das Diagramm endet im April, weil die Modelle dem Test entwachsen sind. METR schreibt, sie hätten ihn innerhalb eines Jahres [ausgereizt](https://metr.org/blog/2026-11-20-q4-2026-capability-update/), und aktualisiert die Seite nicht mehr.

Die Modelle sind nicht stehen geblieben. Diesen Monat kamen [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) und [Claude Opus 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6). Bei Terminal-Bench 4.1, einem neueren und schwereren Test, lösen sie [67,3 % und 73,0 %](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) der Aufgaben. Diese Zahlen stammen von Anthropic, und Anthropic macht eines der beiden.

Die meiste Software, die ich brauche, ist viel kleiner als das, was diese Tests messen. Also habe ich angefangen, einfach darum zu bitten.

## Ich nutze meine Gesundheits-Apps nicht mehr

Ich habe meine Gesundheitsziele in mehreren Apps verfolgt, darunter Zero fürs Fasten und MyFitnessPal fürs Essen. So, wie ich sie genutzt habe, waren das Zähler mit einer schönen Oberfläche. Und sie haben ständig genervt, mit Werbung oder mit noch einem Abo. Im US-App-Store ist ein Jahr Zero Plus [mit 69,99 Dollar gelistet](https://apps.apple.com/us/app/zero-fasting-food-tracker/id1168348542) und ein Jahr MyFitnessPal Premium [mit 79,99 Dollar](https://apps.apple.com/us/app/myfitnesspal-calorie-counter/id341232718), und *„werbefreies Protokollieren“* gehört zu den Dingen, für die man zahlt.

Also habe ich mir meine eigene bauen lassen. Sie heißt Soma und läuft auf meinem iPhone und meiner Apple Watch.

{{< gallery >}}
  <img src="soma-home.webp" class="grid-w33" alt="Startbildschirm von Soma: Level 1, fünf ineinanderliegende Fortschrittsringe bei 59 % und ein Fasten, das seit 14 Stunden läuft" />
  <img src="soma-exercise.webp" class="grid-w33" alt="Trainingskarte von Soma mit Liegestützen, Klimmzügen, Sit-ups, Kniebeugen und Trainingsminuten, jeweils mit einem Knopf zum Hinzufügen" />
  <img src="soma-widgets.webp" class="grid-w33" alt="Zwei Soma-Widgets auf einem iPhone-Homescreen, eins für das Level und eins für die Ringe" />
{{< /gallery >}}

Der erste Commit war am 23. Dezember. Fünf Tage später erfasst sie Fasten, Wasser, Bewegung, Schlaf, Essen, Nahrungsergänzung und Gewicht. Sie hat Widgets, Siri, Level und Abzeichen. Sie hat keine Werbung, kein Konto und keinen Server.

Wenn ich etwas Neues will, schicke ich über Telegram eine Nachricht an [Watchfire](https://watchfire.io), das Tool, das ich entwickle, um Sitzungen von Coding-Agenten zu verwalten, und ein Agent baut es. Ich wollte Ruhetage, die meine Serie nicht unterbrechen. Jetzt habe ich sie. Bei den alten Apps wäre das ein Feature-Wunsch gewesen, und danach Warten.

Zwei oder drei Apps nutze ich schon nicht mehr. Meine passt besser zu mir, weil sie nur zu mir passen muss.

Wenn ich früher ein Werkzeug brauchte, habe ich gefragt, welches ich kaufen soll. Jetzt frage ich zuerst, ob ich es mir nicht einfach bauen lassen kann. Früher war das fertige Programm der teure Teil. Jetzt ist es das, was hinten herauskommt, und ich sehe das auf drei Arten passieren.

## Software für eine Person

Soma ist die erste. Eine App für Millionen Menschen ist ein Kompromiss zwischen ihnen allen, und die Einstellungsseite ist der Ort, an dem die Streitpunkte gelandet sind. Eine App für eine Person muss mit niemandem Kompromisse machen.

Die Idee ist älter als die Agenten. Im Februar 2020 [beschrieb](https://robinsloan.com/notes/home-cooked-app/) der Schriftsteller Robin Sloan eine Messaging-App, die er für seine Familie gemacht hatte: *„Sie ist gnadenlos einfach; wir lieben sie; niemand sonst wird sie je benutzen.“* Sich selbst nannte er *„das Programmier-Äquivalent eines Hobbykochs.“*

Sloan kann programmieren. Neu ist, dass man das nicht mehr können muss. Am 14. Dezember [startete Anthropic eine Beta](https://claude.com/changelog/home-screen-widgets-from-claude), in der *„du Claude jetzt um ein persönliches Homescreen-Widget bitten kannst“*, direkt in der Handy-App. Innerhalb eines Tages hatte Federico Viticci von MacStories einen RSS-Reader, eine Überwachung für seine Macs und einen iPod classic, der Spotify steuert, [gebaut](https://www.macstories.net/ios/a-closer-look-at-claudes-personal-widgets-for-ios/). Es ist eine Beta in Bezahltarifen, mit echten Grenzen. Es ist auch Software für genau eine Person, und man bekommt sie, indem man darum bittet.

## Software für einen Moment

Meine Tochter wollte Tagundnachtgleichen und Sonnenwenden verstehen. Die ergeben erst Sinn, wenn man den Planeten, seine Neigung und seine Umlaufbahn gleichzeitig sieht. Vor ein paar Jahren hätte ich nach einem Video oder einem Globus gesucht. Diesmal bat ich einen Agenten um ein Modell der Erde, mit dem sie spielen konnte. Es dauerte ein paar Minuten. Sie spielte damit, verstand es und machte mit etwas anderem weiter. Sie hat nie wieder danach gefragt.

Ein paar Monate später wollte ich ein Auto kaufen und ließ mir eine kleine Website bauen, um die Modelle und die Preise verschiedener Händler zu vergleichen. Als das Auto gekauft war, habe ich sie nie wieder geöffnet.

Vor drei Jahren hätte ich keins von beiden gebaut, weil sie kein Wochenende wert waren. Ein paar Minuten waren sie wert. Dasselbe gilt für eine Präsentation, die jetzt eine kleine Website sein kann, die nur für ein einziges Meeting existiert.

## Software aus anderer Software

Die dritte Art beginnt mit etwas, das es schon gibt.

[REA](https://github.com/morluto/rea), kurz für Reverse Engineer Anything, ist ein Open-Source-Tool, mit dem ein Coding-Agent Decompiler steuern und Apps untersuchen kann. Sein [npm-Paket](https://www.npmjs.com/package/rea-agents) wurde von Juli bis September insgesamt rund 5.500 Mal heruntergeladen. Im Oktober waren es rund 2 Millionen Mal. Das Programm auf deinem Computer war nie dazu gedacht, gelesen zu werden. Jetzt kann ein Agent einen guten Teil davon lesen.

{{< github repo="morluto/rea" >}}

Man muss es nicht einmal aufmachen. Der Entwickler Brandon Thomas veröffentlichte Open-Source-Versionen von sieben Adobe-Apps, darunter Photoshop, Premiere und Lightroom, geschrieben mit Claude, wie [Notebookcheck berichtete](https://www.notebookcheck.net/Photoshop-Premiere-more-Experienced-Rust-developer-recreates-Adobe-suite-with-AI-assistance-as-open-source.1419230.0.html). Sein Projekt achtet nach eigenen Angaben *„[besonders darauf, Ghidra nicht anzurühren](https://news.ycombinator.com/item?id=50029182)“*, einen beliebten Decompiler. Es kopiert, was die Apps tun, nicht ihren Code. Sie stehen noch am Anfang und reichen an Adobe noch nicht heran, aber einem Programm zuzusehen kann reichen, um mit dem Nachbau anzufangen.

Und dann ist da GTA VI. Es erschien im November für Konsolen, ohne Termin für den PC. Innerhalb weniger Tage [versuchten Leute, es mit KI dort zum Laufen zu bringen](https://superpowerdaily.com/posts/coders-use-ai-to-attempt-gta-vi-pc-ports-as-take-two-targets-github-projects). Dieses Beispiel finde ich am nützlichsten, weil es die Grenze zeigt. Diese Projekte sind kein neues Spiel. Sie [nehmen die Xbox-Version und kompilieren sie neu](https://github.com/github/dmca/blob/master/2026/11/2026-11-24-take-two.md), und sie brauchen deren Dateien, die laut dem Publisher Take-Two gestohlen wurden. GitHub wendete diese eine Löschaufforderung auf 3.007 Repositories an. Auf den Trend angesprochen, sagte der CEO von Take-Two, er [sehe keine finanzielle Bedrohung](https://futurism.com/future-society/gta-publisher-concerned-ai-pc).

Der Code hat sich geöffnet, selbst in kompilierter Form. Die Welt, die Kunst und die Rechte nicht.

Also habe ich auch das Gegenteil versucht: ein 3D-Spiel von Grund auf, mit eigener Welt und eigenen Kreaturen. Die Ergebnisse sind unglaublich. Das hier ist eine davon, sie läuft in einem Browser:

{{< figure src="creature.webp" alt="Eine kleine vierbeinige 3D-Kreatur mit riesigen dunklen, blaugrün umrandeten Augen, astähnlichem Geweih, einem Kleid aus Blättern und hellem Fell und Pfoten mit Krallen, in warmem Studiolicht" caption="Niemand hat diese Kreatur modelliert. Die Agenten haben Code geschrieben, der sie wachsen lässt, vom Geweih bis zu den Blättern in ihrem Fell." >}}

Dahinter steckt keine 3D-Modelldatei und kein Asset-Paket von einem Künstler. Körper, Fell, Blätter und Augen werden alle per Code erzeugt, genauso wie die Art, wie sie sich bewegt. Selbst das Schlüpfen ist Code:

{{< video src="hatching.mp4" poster="hatching.webp" ratio="1080/862" autoplay=true loop=true muted=true caption="Ein Ei schlüpft im Browser. Das Ei, das Nest und das Neugeborene werden alle per Code gezeichnet." >}}

Es ist noch kein fertiges Spiel, und dafür zu sorgen, dass es Spaß macht, bleibt meine Aufgabe. Aber ich hätte nicht erwartet, allein durch Bitten so weit zu kommen.

## Nicht nur für Spielereien

Man könnte sagen, das ist alles Kleinkram für mich und meine Familie. Also hier die Software, die ich für andere mache.

[Blowfish](https://blowfish.page), mein Open-Source-Theme für Websites, hat [fast 3.000 Sterne](https://github.com/nunocoracao/blowfish) auf GitHub, und dieser Blog läuft damit. Gestern habe ich [Version 3.16](https://blowfish.page/blog/202612-blowfish-v3-16/) veröffentlicht, das größte Update seit Version 3. Die Startseite der Dokumentation schrumpfte von 2,2 MB auf 190 KB, und auf einem simulierten Handy erscheint ihr Hauptinhalt jetzt nach 2,3 statt 12,9 Sekunden. Ein Agent hat meinen gesamten Anteil an [diesem Release](https://github.com/nunocoracao/blowfish/releases/tag/v3.16.0) erledigt, und an dem passenden Release des Schwesterprojekts [Blowfish Tools](https://github.com/nunocoracao/blowfish-tools/releases/tag/v3.16.0). Der Rest kam von Leuten, die das Theme nutzen und Korrekturen geschickt haben.

{{< github repo="nunocoracao/blowfish" >}}

Außerdem habe ich gerade [Version 12 von Watchfire](https://watchfire.io/blog/2026-12-30-crucible-12-0-work-that-passed) veröffentlicht, und die ist komplett mit Watchfire entstanden: Agenten haben sie in Sitzungen geschrieben, die die vorherige Version verwaltet hat. Die größte Änderung ist, dass fertige Arbeit jetzt geprüft werden kann, bevor sie übernommen wird. Schlägt ein Test fehl, bekommt der Agent den Fehler und bis zu drei Versuche, ihn zu beheben, und wenn er es dann immer noch nicht schafft, wartet die Aufgabe auf mich. Dazu kommen ein gemeinsamer Posteingang für alles, was meine Aufmerksamkeit braucht, eine Seite, auf der ich Änderungen prüfe und dem Agenten Kommentare zurückschicke, und Läufe, die nach einem Absturz oder einem Nutzungslimit dort weitermachen, wo sie waren.

{{< github repo="watchfire-io/watchfire" >}}

Diese hier werden nicht gelöscht. Die Websites anderer Leute laufen mit Blowfish, und wenn ein Release eine davon kaputt macht, kommen sie zu mir, nicht zum Agenten. Das Schreiben ist billig geworden. Derjenige zu sein, zu dem sie kommen, nicht.

## Was nicht billig wird

Investoren fragen sich schon, wofür es sich künftig noch zu zahlen lohnt. Chegg, das Hausaufgabenhilfe verkauft, [verlor 2023 an einem Tag 48 % seines Aktienkurses](https://fortune.com/2025/10/28/chegg-layoffs-ceo-dan-rosensweig-poster-child-ai-slashing-staff-shares/), als es warnte, dass ChatGPT sein Wachstum bremst. Zwei Jahre später strich es 45 % der Stellen und machte die *„neuen Realitäten der KI“* dafür verantwortlich. Dieses Jahr hat die Angst viel größere Firmen erreicht. Anfang Dezember hatten Adobe, Intuit, Salesforce und ServiceNow zusammen [298,6 Milliarden Dollar an Börsenwert verloren](https://stockdecider.com/research/software-stocks-ai-sell-off-2026), fast 44 % dessen, was sie zu Jahresbeginn wert waren.

Aber ihre Umsätze sind nicht gesunken. Dieselbe Analyse zeigt, dass der gemeinsame Umsatz der vier um 13,6 % wächst, und Adobe hat gerade [ein Rekordjahr](https://news.adobe.com/news/2026/12/adobe-q4fy26-financial-results) gemeldet, auch wenn es im nächsten [langsamer wachsen will](https://ppc.land/adobes-recurring-revenue-growth-to-slow-to-3-as-ai-reroutes-its-buyers/). Chegg hat Kunden verloren. Die anderen vier haben den Vertrauensvorschuss verloren.

Wenn eine App nur eine Oberfläche über ein paar Zählern ist, zahle ich nicht mehr dafür. Ich glaube nicht, dass bezahlte Software verschwindet, denn auch das Bitten macht noch Arbeit, und das Ergebnis stimmt nicht immer. Aber die Liste der Dinge, für die es sich zu zahlen lohnt, wird kürzer. Das hier bleibt meiner Meinung nach darauf, das Stärkste zuerst.

**Risiko.** Manchmal zahlt man, damit jemand verantwortlich ist, wenn etwas kaputtgeht. Niemand will, dass eine selbst gebastelte Lohnabrechnung oder Betrugserkennung ohne Vorwarnung ausfällt.

**Andere Menschen.** Eine Chat-App kann ich nachbauen. Dass alle, die ich kenne, schon in einer sind, kann ich nicht nachbauen. Und wenn jeder von uns eine andere Version eines Werkzeugs hat, teilen wir kein Werkzeug mehr. Dasselbe gilt für die Zusammenarbeit an Dokumenten, Projekten oder allem, was man gemeinsam nutzt.

**Daten.** Somas Essensvorschläge stammen aus einer Liste mit 97 Lebensmitteln. MyFitnessPal hat [20,5 Millionen](https://www.myfitnesspal.com/). Bräuchte ich die, würde ich immer noch zahlen. Für proprietäre Daten lohnt es sich zu zahlen, weil man sie nicht einfach rekonstruieren kann.

**Wartung.** Bei Soma zählt sie kaum, weil ich einfach noch einmal frage. Sobald andere von etwas abhängen, zählt sie viel. Es ist auch noch nicht klar, wie viel von dieser Software kaputtgeht, wenn Systeme aktualisiert werden und Sicherheitsupdates kommen.

**Rechenleistung.** Manches braucht sehr viel davon. Man kann sie mieten, aber dann hat man eine Rechnung und eine Abhängigkeit am Hals. Die größten KI-Modelle sind das naheliegende Beispiel: Zu Hause kann man sie heute nicht betreiben, ohne viel Geld für Hardware auszugeben.

Es gibt noch einen Punkt, und der ist unbequemer. Ich miete keine Apps mehr, aber jetzt hänge ich von der Firma ab, deren Modell sie baut. Futurism [berichtet](https://futurism.com/future-society/gta-publisher-concerned-ai-pc), dass Anthropic seine Modelle angewiesen hat, keine bestehenden Spiele nachzubauen. Man kann dieser Regel zustimmen, und ich verstehe, warum es sie gibt, und trotzdem bemerken, wer sie schreiben darf.

## Was es jetzt geben muss

Das sind die Burggräben. Lies dieselbe Liste noch einmal, und sie ist auch eine Liste dessen, was fehlt. Es ist auch das, woran gerade alle zu bauen scheinen. Es ist voll dort, und viele gehen dieselben Probleme an. Ich glaube nicht, dass irgendeines davon gelöst ist.

{{< inlinesvg src="layers.svg" alt="Animiertes Diagramm. Oben eine Reihe kleiner App-Symbole, die ständig auftauchen und wieder verblassen. Darunter vier feste Schichten, die an ihrem Platz bleiben: Zusammenarbeit, Vertrauen, Pflege und deine Daten." caption="Die Apps kommen und gehen. Die Schichten darunter müssen bleiben." >}}

**Deine Daten müssen außerhalb der App leben.** Wenn die Apps Wegwerfware sind, dürfen es die Daten nicht sein. Heute behalten die meisten Apps ihre eigene Kopie, also kann das Löschen der App auch deinen Verlauf löschen. Es sollte andersherum sein: Die Daten bleiben an einem Ort, den du kontrollierst, und jede neue App bittet um Erlaubnis, sie zu nutzen. Apple Health macht das für Gesundheitsdaten schon so. Für den Großteil deines restlichen Lebens gibt es nichts Vergleichbares.

**Jemand muss das alles am Laufen halten.** Ein Handysystem wird aktualisiert, eine API ändert sich, und hundert winzige Apps gehen kaputt, ohne dass es jemand merkt. Eine iPhone-App, die mit einem kostenlosen Apple-Konto signiert ist, [funktioniert nach 7 Tagen nicht mehr](https://developer.apple.com/support/compare-memberships/). Die Plattformen wurden nicht für Software mit einem einzigen Nutzer entworfen.

**Jemand muss sie prüfen.** Die meisten Menschen werden den Code der Software, um die sie bitten, nie lesen, und das sollten sie auch nicht müssen. Aber diese Software wird ihre Gesundheit, ihr Geld und ihre Nachrichten sehen. Irgendetwas muss sie testen, begrenzen, worauf sie zugreifen darf, und in einfachen Worten sagen, was sie tut.

**Meine Version muss mit deiner zusammenarbeiten.** Wenn in einem Team jeder sein eigenes Werkzeug hat, müssen trotzdem alle am selben Projekt arbeiten. Die Apps dürfen alle verschieden sein, solange das Gemeinsame es nicht ist: dieselben Daten, dieselben Berechtigungen und derselbe Verlauf.

Und jemand muss den Überblick über die Arbeit behalten. Sobald mehrere Agenten gleichzeitig laufen, muss man sehen, was jeder gerade tut, welcher auf einen wartet und was fertig ist. Das ist die Schicht, an der ich arbeite, also bin ich befangen. Watchfire macht nicht die Agenten. Es verwaltet die Sitzungen, in denen sie arbeiten.

Die Modellfirmen werden einige dieser Schichten übernehmen. Claudes Widgets bauen das Ding schon und legen es dir aufs Handy. Aber ich würde nicht wollen, dass dieselbe Firma meine Software schreibt, sie prüft und alle Daten hält, mit denen sie läuft. Diese Schichten sollten neutral sein. Es ist voll dort, aber ich glaube, dieser Teil ist noch offen.

## Was es wert ist, gemacht zu werden

Bei all dem geht es um Produkte. Aber wenn es teuer ist, etwas zu machen, braucht es einen Grund, der es bezahlt: Kunden, einen Markt, einen Plan. Wenn es leicht ist, kann der Grund alles sein.

Es kann Kunst sein. Ich mag meine Kreaturen, und ich würde weiter welche machen, auch wenn nie jemand das Spiel spielt. Es kann eine Art sein, etwas zu sagen, wofür dir immer das Können gefehlt hat. Es kann etwas zum Teilen sein, wie [die KI-Gefährtin, die ich mit meiner Tochter gebaut habe]({{< ref "posts/202601-building-eva" >}}). Und es kann Hilfe sein. Ein Modell der Erde ist ein miserables Geschäft und eine sehr gute Antwort auf eine Kinderfrage. Blowfish ist kostenlos, und andere bauen sich damit ihren eigenen Platz im Internet.

Nichts davon würde einen Businessplan überleben, und das muss es auch nicht mehr. Wenn jeder fast alles machen kann, sagt es sehr wenig aus, dass man es kann. Warum du es gemacht hast, und für wen, sagt viel mehr.

Wenn ich eine Vorhersage machen müsste, dann die, dass sich die Softwarebranche stark verändern wird, und zwar bald. Ein paar große Gewinner werden die teuren Teile besitzen, etwa die Modelle und die Cloud. Um sie herum wird es viel mehr kleine Werkzeuge geben, gemacht von viel mehr Menschen. Und die Apps in der Mitte, die vor allem Oberfläche sind, werden es schwer haben.

Was solltest du jetzt tun? Ich weiß es nicht. Es ist aufregend und existenziell zugleich, oft am selben Tag. Für mich funktioniert es, neugierig zu bleiben, die Werkzeuge zu lernen und Dinge auszuprobieren.

Also bau es, nutz es, lösch es. Und wenn du es nicht übers Herz bringst, es zu löschen, hast du wahrscheinlich etwas gemacht, das es wert ist, behalten zu werden.
