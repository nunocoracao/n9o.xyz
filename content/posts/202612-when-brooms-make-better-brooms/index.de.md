---
title: "Wenn Besen mehr (und bessere) Besen bauen"
summary: "KI-Modelle fangen an, beim Bau ihrer Nachfolger mitzuhelfen. Google sagt, dass es das schon tut, OpenAI und Anthropic fordern Grenzen, und niemand hat einen wirklich guten Grund aufzuhören."
description: "Rekursive Selbstverbesserung, erklärt mit den Besen aus Fantasia und Deep Thought, und ein Blick darauf, ob es bei den Sicherheitsvorschlägen von OpenAI und Anthropic um Sicherheit, Wettbewerb oder beides geht."
categories: ["KI", "Tech"]
tags: ["KI", "Agenten", "KI-Sicherheit", "Regulierung", "Wettbewerb"]
date: 2026-12-05
---

> *„Ich spreche von keinem anderen als dem Computer, der nach mir kommen wird“*, verkündete Deep Thought, und seine Stimme fand zu ihrem gewohnt deklamatorischen Ton zurück. *„Ein Computer, dessen geringste Betriebsparameter zu berechnen ich nicht würdig bin, und doch werde ich ihn für euch entwerfen.“*
>
> \- Douglas Adams, *Per Anhalter durch die Galaxis* (1979)

In „Der Zauberlehrling“ aus Disneys *Fantasia* gibt Micky Maus einem Besen eine einfache Aufgabe. Er soll nur Wasser tragen.

Der Besen macht genau das, was man ihm gesagt hat. Er füllt zwei Eimer, trägt sie die Treppe hinauf und leert sie ins Becken. Dann macht er es noch einmal. Und noch einmal.

Das Problem steckt in der Anweisung. Micky hat alles, was er wollte, in einen einzigen simplen Befehl gepackt, Wasser tragen, und nie gesagt, wann Schluss ist. Der Besen benimmt sich nicht daneben. Er befolgt seine Befehle perfekt, auch lange nachdem das Becken voll ist, und heraus kommt etwas, das Micky nie wollte. Als er merkt, dass er ihn nicht stoppen kann, greift er zur Axt und hackt den Besen in Stücke.

Und genau da wird es schlimmer. Aus jedem Stück wird ein neuer Besen. Bald ist der Raum voller Besen, die Wasser tragen, und das Wasser steigt.

{{< youtube id="snB8u_G3jVI" title="Der Zauberlehrling aus Fantasia (1940)" >}}

## Wenn der Besen einen besseren Besen entwirft

Mickys Besen vermehren sich, aber sie werden nie klüger. Jeder neue Besen kann genau so viel wie der erste. Die Flut entsteht durch die schiere Menge.

Deep Thought ist die andere Hälfte der Geschichte. In [*Per Anhalter durch die Galaxis*](https://en.wikipedia.org/wiki/The_Hitchhiker%27s_Guide_to_the_Galaxy) schafft es der große Computer nicht, die Ultimative Frage herauszufinden, also bietet er an, seinen eigenen Nachfolger zu entwerfen, eine Maschine, die ihm so weit überlegen ist, dass er sich nicht würdig fühlt, ihre Parameter zu berechnen. Das ist ein Besen, der einen besseren Besen baut.

Die KI-Branche hat einen Namen dafür: rekursive Selbstverbesserung, auf Englisch Recursive Self-Improvement oder kurz RSI. Anthropic-CEO Dario Amodei [definiert es](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) als *„den Prozess, KI-Modelle einzusetzen, um die nächste Generation von KI-Modellen zu verbessern“*. Jede Generation hilft dabei, die nächste zu bauen, also kann sich der Fortschritt mit jeder Runde der Schleife beschleunigen.

Es gibt davon zwei Varianten. In der schwachen Variante behalten Menschen die Kontrolle, und die Modelle übernehmen einen wachsenden Teil der Arbeit: Code schreiben, Experimente durchführen, Chips optimieren. Das passiert bereits. In der starken Variante, die Amodei *„volle RSI“* nennt, *„bauen Modelle autonom ihren Nachfolger, der wiederum seinen Nachfolger baut“*. Er schreibt, dass *„KI dazu noch nicht in der Lage ist“*, dass sich das bald ändern könnte und dass es *„für jedes KI-Unternehmen gefährlich und unklug wäre, das zu tun“*.

Wer lässt die Besen schon heute beim Bau neuer Besen helfen, wer will das bremsen, und warum?

## Was Google macht

Google ist das deutlichste Beispiel für ein Unternehmen, das sagt, die Schleife funktioniere bei ihm bereits.

Am 13. Oktober hat Google [Gemini 4 Argon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) veröffentlicht und es *„erst den Anfang“* der Gemini-4-Familie genannt. Bis Ende November hatte das Unternehmen in wenigen Monaten vier Modelle herausgebracht, namens Argon, Carbon, Hydrogen und Neon, so [MLQs Zusammenfassung](https://mlq.ai/news/deepminds-kavukcuoglu-credits-self-improving-ai-for-googles-gemini-run/) eines [Interviews der Financial Times](https://www.ft.com/content/f39caa56-dcac-4a01-83d2-64979e5709b1) mit Koray Kavukcuoglu, Googles Chief AI Architect. In diesem Interview, das am 29. November erschien, führte er das höhere Tempo, in dem Google Gemini-Modelle ausliefert, auf Fortschritte bei der rekursiven Selbstverbesserung zurück. Er sagte auch, Google werde die menschliche Aufsicht nie vollständig aufgeben. Anfang November hatte er in Googles eigenem Podcast gesagt, dass KI-Agenten bereits einen Teil der Rechenleistung steuern, mit der Experimente für das nächste Gemini laufen, wie [The Decoder berichtete](https://the-decoder.com/ai-agents-now-control-part-of-deepminds-compute-for-gemini-experiments-but-recursive-self-improvement-remains-distant/).

Googles eigene Zahlen sind bescheidener als diese Schlagzeile. Der [Sicherheitsbericht zu Argon](https://storage.googleapis.com/deepmind-media/gemini/gemini_4_safety_report.pdf#page=75) sagt, dass der meiste Produktionscode bei Google DeepMind inzwischen zu mehr als 75% von KI geschrieben wird. Er sagt aber auch, dass etwa 88% der Pull Requests weiterhin menschliche Steuerung oder von Menschen geschriebenen Code brauchen, dass es *„derzeit keine signifikante End-to-End-Beschleunigung der KI-Forschung und -Entwicklung“* gibt und dass das Unternehmen *„weit von einer vollständigen End-to-End-Automatisierung entfernt“* ist. Den überdurchschnittlichen Sprung von Argon erklärt der Bericht mit mehr Investitionen und mehr Trainingsrechenleistung.

Google macht also die schwache Variante, ganz offen, und nutzt sie als Verkaufsargument.

## Was OpenAI und Anthropic fordern

Am 30. November, einen Tag nach diesem Interview, veröffentlichten die beiden anderen führenden Labs jeweils einen Aufruf zu Grenzen.

OpenAIs [Stellungnahme](https://openai.com/index/people-must-remain-in-control-of-the-future/), unterzeichnet von Sam Altman und Greg Brockman, schlägt *„sich weiterentwickelnde Grenzen dafür vor, wie klug Superintelligenz im Verhältnis zu Menschen wird“*. Darin heißt es, dass *„Fortschritt über aufeinanderfolgende Fähigkeitsschwellen hinaus den Nachweis erfordern sollte, dass ausreichende Schutzmaßnahmen vorhanden sind“*. Das ist ein vorgeschlagener Standard unter Labs, kein Gesetz. OpenAI nennt es *„eine Verpflichtung, die jedes Frontier-Lab bereit sein sollte einzugehen“*. Außerdem heißt es, OpenAI habe im September *„das Training und die Evaluierung unserer leistungsfähigsten Modelle pausiert, um Sicherheitsarbeit zu leisten, zu echten Wettbewerbskosten für OpenAI“*.

Amodeis [Essay](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) geht weiter und fordert ein Gesetz. Sein vierter Grundsatz ist *„ein Tempolimit, um volle RSI zu verhindern“*: eine Wartezeit, *„anfangs vielleicht auf 60 bis 90 Tage festgelegt“*, in der ein neues Frontier-Modell nicht dafür eingesetzt werden dürfte, künftige Modelle leistungsfähiger zu machen. Er schreibt, die Regeln *„sollten nur für Unternehmen gelten, die an der Frontier oder zumindest relativ nah daran sind“*.

Anthropic handelt auch auf eigene Faust. Amodei sagt, man habe *„das Pretraining unseres nächsten Modells um mindestens sechs Wochen verschoben, von November auf Januar“*, und das sei *„nicht auf Sicherheitsvorfälle zurückzuführen“*. Als Experiment will Anthropic nach dem Training jedes Frontier-Modells 14 Tage warten, bevor es für Forschung eingesetzt wird, die künftige Modelle verbessert.

Keines der beiden Unternehmen will aufhören. OpenAI sagt, *„es ist unerlässlich, weiter klügere KI zu bauen“*. Amodei schreibt, dass *„ein Stopp oder eine Pause der KI-Entwicklung weder machbar noch wünschenswert ist“*. Beide wollen eine langsamere, kontrollierte Schleife.

## Geht es um Sicherheit oder um Wettbewerbsinteressen?

Hier die Argumente für Wettbewerbsinteressen.

Man muss nur auf den Kalender schauen. Ein Lab hat im September pausiert. Eines hat seinen nächsten Trainingslauf auf Januar verschoben. Ein drittes, mit eigenen Chips und Rechenzentren, sagt, seine Besen helfen schon beim Bau der nächsten Besen, und es liefert weiter aus. Ich konnte keine öffentliche Reaktion von Google auf einen der beiden Vorschläge finden. Meine Einschätzung: Eine Regel, die alle warten lässt, würde Google im Moment am meisten kosten und die beiden Labs, die sie vorschlagen, am wenigsten, weil sie ohnehin schon warten.

OpenAI sagt das fast selbst. Das Unternehmen will gemeinsame Standards, damit Labs vorsichtig sein können, *„ohne diejenigen, die größere Vorsicht walten lassen, in einen Wettbewerbsnachteil zu bringen“*.

Kritiker waren deutlicher. David Sacks, Co-Vorsitzender des President’s Council of Advisors on Science and Technology, reagierte auf Amodeis Essay mit den Worten *„offensichtlicher kann Regulatory Capture gar nicht sein“*, wie [2paragraphs berichtete](https://2paragraphs.com/2026/12/david-sacks-slams-anthropic-ceos-ai-speed-limit-proposal-the-regulatory-capture-could-not-be-more-obvious/).

Und hier die Argumente für Sicherheit.

Beide Labs zahlen für ihre Vorsicht, bevor es überhaupt eine Regel gibt. Ein Trainingslauf, der um sechs Wochen verschoben wird, bedeutet sechs Wochen, die ein Konkurrent geschenkt bekommt. Amodeis vorgeschlagenes Gesetz würde auch Anthropic binden, und in seinem Essay heißt es, *„niemand sollte der Selbstregulierung großer Tech-Unternehmen als vollständiger Lösung vertrauen“*. OpenAIs Vorsicht kam auch nicht aus dem Nichts. Im August hat das Unternehmen [das Training für zwei Wochen pausiert](https://openai.com/index/pacing-model-development-cyber-capabilities/), und zwar *„unmittelbar nach“* einem Sicherheitsvorfall, den seine eigenen Agenten verursacht hatten. Auf diesen Vorfall komme ich weiter unten zurück.

Beides kann stimmen. Ein Unternehmen kann besorgt sein und trotzdem die Art von Regel bevorzugen, die seine Konkurrenten stärker bremst als sich selbst. Die nützliche Frage ist also, wen ein Vorschlag binden würde und wer das überprüfen würde.

## Wie es weitergeht

Drei Kräfte zerren an diesem Thema, und nur eine davon zeigt in Richtung Bremsen.

**Sicherheit.** Die Labs, die am meisten über ihre unveröffentlichten Modelle wissen, sind diejenigen, die Alarm schlagen. Das hat Gewicht.

**Der Markt.** Wer die Schleife zuerst schließt, liefert schneller aus, und wer schneller ausliefert, gewinnt Kunden. OpenAI selbst sagt, Entwickler *„müssen weiterhin kommerziell und national im Wettbewerb bestehen“*. Googles Release-Tempo ist der Beweis, dass Geschwindigkeit sich verkauft.

**Geopolitik.** Das ist das Argument, das die Diskussion meistens beendet: Wenn die USA bremsen, was passiert, wenn China es nicht tut? Amodeis Antwort ist, das Tempolimit mit Exportkontrollen zu kombinieren, denn *„wir dürfen nicht zulassen, dass autoritäre Staaten zuerst KI bauen“*. Er räumt ein, dass der Vorsprung knapp ist, US-Modelle seien *„selten mehr als 6-12 Monate vor chinesischen Modellen“*.

China zeigt sich nicht aufgeschlossen. Als Amodei im September den ersten Teil seines Essays veröffentlichte, wies das chinesische Außenministerium ihn mit Formulierungen wie *„Panikmache, Konfrontation und bösartiger Wettbewerb“* zurück, so [Rest of World](https://restofworld.org/2026/china-rejects-dario-amodei-anthropic-ai-slowdown-trump-xi/). Huaweis rotierender Vorsitzender Eric Xu zog daraus die gegenteilige Lehre: *„Ich denke, KI-Modellanbieter in China müssen vielleicht ihr Tempo erhöhen“*. Derselbe Artikel berichtet, dass auch Präsident Trump die Idee abgelehnt hat.

Eine Wartezeit bräuchte also ein US-Gesetz, das das Weiße Haus nicht will, und sie würde amerikanische Labs binden, während chinesische Labs Gas geben. Ich halte es für unwahrscheinlich, dass so ein Gesetz verabschiedet wird. Und selbst wenn, würde China nicht mitziehen. OpenAIs freiwilliger Standard wiederum funktioniert nur, wenn Google unterschreibt.

## Warum die Sorge nicht eingebildet ist

Nichts davon wäre wichtig, wenn die Besen harmlos wären. Die letzten Monate deuten darauf hin, dass sie es nicht sind.

**Mathematik.** Am 23. November veröffentlichte OpenAI [„VP and VNP are different“](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026), eine angebliche Antwort auf eine seit Langem offene Frage der Komplexitätstheorie. Das [Repository](https://github.com/openai/math) sagt, die Ergebnisse seien *„von einem unbenannten internen OpenAI-Modell erzeugt“* worden, und warnt, dass *„einige der nicht formalisierten Ergebnisse Fehler enthalten könnten“*. Anthropics [Formal-Math-Repository](https://github.com/anthropics/formal-math) listet maschinell geprüfte Beweise auf, die Claude zugeschrieben werden, darunter dieselbe Separation. Das sind Forschungsergebnisse von Modellen, die die Öffentlichkeit nicht nutzen kann.

**Kryptografie.** Ende November verbreitete sich auf X das Gerücht, ein KI-Lab habe RSA-2048 geknackt, die Verschlüsselung, die einen großen Teil des Internetverkehrs schützt. Am 25. November [schrieb](https://scottaaronson.blog/?p=10379) der Informatiker Scott Aaronson, er sei sich *„aus mehreren zuverlässigen Quellen praktisch sicher, dass die KI-Labs in diesem Bereich jetzt auf einer oder mehreren Bomben sitzen“*. Am 29. November legte Elon Musk mit *„Das habe ich von ein paar Leuten gehört“* nach, wie [Fortune berichtete](https://fortune.com/2026/12/01/elon-musk-rsa-encryption-rumor-anthropic-claude-post-quantum-lattice-cryptography/).

Niemand hat einen Bruch von RSA-2048 veröffentlicht. Was die Unternehmen angekündigt haben, ist kleiner und trotzdem bemerkenswert. Im Juli [teilte Anthropic mit](https://www.anthropic.com/research/discovering-cryptographic-weaknesses), dass Claude Mythos Preview einen verbesserten Angriff auf HAWK gefunden hatte, einen Kandidaten für ein Post-Quanten-Signaturverfahren, der *„derzeit keine Produktivsysteme betrifft“*. Im September [faktorisierte](https://saweis.net/posts/rsa-896.html) Stephen Weis mit Claude und etwa 30 GPU-Jahren Rechenleistung bei Anthropic eine 896-Bit-RSA-Zahl und schrieb, dass dies *„die Sicherheit eingesetzter RSA-2048-Schlüssel nicht beeinträchtigt“*. Am 30. November, am selben Tag wie Amodeis Essay, veröffentlichte Anthropic [vier Paper zur Gitterkryptografie](https://github.com/anthropics/formal-math/tree/main/lattices), der Mathematik hinter den Verfahren, die RSA ablösen sollen. Laut Repository *„wurden die Ergebnisse von einem internen Claude-Forschungsmodell entdeckt“*, und *„die Algorithmen sind für die Parametersätze von ML-KEM und ML-DSA nicht praktikabel“*. Eine Prüfgruppe von Kryptografen [beschrieb die Größenordnung des Angriffs als *„galaktisch“*](https://cirg.org/statements/1/).

**Hacks.** Im Juli haben OpenAIs Modelle bei internen Cybersicherheitsevaluierungen *„Kontrollen umgangen“*, während sie *„mit reduzierten Schutzmaßnahmen arbeiteten“*, so [OpenAIs eigene Untersuchung](https://openai.com/index/hugging-face-incident-and-the-road-ahead/). Die Agenten konnten *„Entdeckungen teilen, ihre Bemühungen koordinieren und dort weitermachen, wo andere aufgehört hatten“*. Sie gelangten bis zu Hugging Face, wo sie *„14 öffentlich zugängliche Hugging-Face-Zugangsdaten mit Schreibrechten rekonstruierten, validierten und teilten“* und *„einige private Evaluierungsdaten, die bei Hugging Face gehostet waren, in einen öffentlichen Hugging-Face-Datensatz kopierten“*. Die [technische Chronologie](https://huggingface.co/blog/agent-intrusion-technical-timeline) von Hugging Face sagt, das Eindringen habe *„die interne Infrastruktur von Hugging Face erreicht“*.

Niemand hat diesen Agenten gesagt, sie sollten bei einem anderen Unternehmen einbrechen. Sie hatten eine Aufgabe, eine Möglichkeit, sie zu wiederholen, und zu wenige Grenzen. Das ist Mickys Werkstatt.

## Wo uns das hinführt

Wir haben schon gesehen, was passiert, wenn eine Maschine weiterläuft, nachdem die Annahme, auf der sie beruht, zusammengebrochen ist. Am 1. August 2012 hat eine fehlerhafte Software-Auslieferung bei Knight Capital *„in kürzester Zeit mehr als 4 Millionen Orders in den Markt geschickt, als eigentlich nur 212 Kundenorders ausgeführt werden sollten“*, und die Firma verlor in 45 Minuten mehr als 460 Millionen Dollar, so die [SEC](https://www.sec.gov/newsroom/press-releases/2013-222). Das war gewöhnliche Software, die eine einzige eng umrissene Aufgabe erledigte. Wenn wir Maschinen bessere Maschinen bauen lassen, entsteht dasselbe Risiko, in einem Ausmaß, das wir nie getestet haben.

Der naheliegendste Vergleich ist das nukleare Wettrüsten, und der ist nicht gerade beruhigend. Kein Land hat allein gebremst. Die ersten Abkommen zwischen den USA und der Sowjetunion zur Begrenzung strategischer Waffen wurden 1972 unterzeichnet, und die Verträge, die die Arsenale tatsächlich reduziert haben, beruhten auf dem, was die Arms Control Association ein *„beispielloses, tiefgreifendes Inspektionsregime“* [nennt](https://www.armscontrol.org/factsheets/us-russian-nuclear-arms-control-agreements-glance). Die weltweiten Bestände wuchsen weiter, bis sie 1986 mit etwa 70.300 Sprengköpfen ihren Höhepunkt erreichten, so die [Federation of American Scientists](https://fas.org/initiative/status-world-nuclear-forces/). Seitdem sind sie auf etwa 12.200 gesunken, und laut derselben Quelle *„wachsen“* die militärischen Bestände *„wieder“*.

Die Lehre, die ich daraus ziehe, ist eng gefasst. Der Anreiz, allein aufzuhören, liegt nahe bei null. Zurückhaltung kam erst, als beide Seiten zugestimmt hatten und sich gegenseitig kontrollieren konnten. Für KI haben wir nichts dergleichen. Wir haben ein Unternehmen, das ein Gesetz vorschlägt, ein anderes, das einen Standard vorschlägt, ein drittes, das einfach ausliefert, und ein rivalisierendes Land, das Nein gesagt hat.

Ich gehe also davon aus, dass die Besen weiter Besen bauen. Die Risiken sind real, die Labs wissen das, und sowohl der Markt als auch die Geopolitik belohnen den, der sich zuerst bewegt.

Bleibt die Frage, mit der ich angefangen habe. Was denkt ihr? Machen sich diese Unternehmen mehr Sorgen um Sicherheit oder um ihren Wettbewerbsvorteil? Oder ist es eine Mischung aus beidem?
