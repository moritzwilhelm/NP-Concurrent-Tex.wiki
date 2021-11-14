# Meilenstein OMEGA

## Projekt Aufbau

Die Units laufen nebenläufig zueinander (als Threads).
Pro Unit wird der Parser als Thread nebenläufig zum restlichen Teil des Algorithmus ausgeführt.
Während der Algorithmus auf BlockElemente ausgeführt wird, werden bereits vollständige Segmente auf Seiten aufgeteilt sowie gerendert und falls möglich das Drucken begonnen.

Dies erreichen wir dadurch, dass der Parser, welcher durch den UnitThread (per `metadata.startParser()`) als Thread gestartet wird, die jeweils fertig geparsten Elemente als Tasks (Runnables), welche diese Elemente nun während des weiteren Parsens bearbeiten, durch das ConcurrentDocument an einen `FixedSizeThreadPool` (ExecutorService) submittet.

Dabei ist zu beachten, dass "PageBreak"Tasks direkt submittet werden, wobei "Paragraph"Tasks erst submittet werden, sobald der Parser `Paragraph.finish()` aufruft. Damit dies funktioniert, erweitert die Klasse ConcurrentParagraph die Klasse Paragraph und überschreibt die `finish()` Methode, sodass dort der entsprechende BlockElementTask submittet wird.

Ein solcher ExecutorService hat bei uns `Runtime.getRuntime().availableProcessors()` (anzahl der Cores) viele Threads, auf denen er die submitteten Tasks ausführt. 
Hierbei hat er eine Queue für alle wartenden Tasks, sodass jeweils ein weiterer ausgeführt werden kann, sobald einer der Threads des ThreadPools frei wird (d.h. ein Task terminiert ist).

Ebenjene BlockElementTasks führen den Algorithmus aus und übernehmen, falls das zugehörige Segment komplett ist, die Rolle eines SegmentTasks, d.h. sie teilen es auf Seiten auf und rendern, ansonsten terminieren sie.
Falls dieses Segment die ID des nächsten zu druckenden Segmentes (`printIndex`, initial 0) hat, übernimmt der Task solange das Drucken, wie noch weitere Seiten in der richtigen Reihenfolge vorhanden sind. 
Sind keine mehr vorhanden, so wird der `printIndex` auf das nächste zu druckende Segment gesetzt, und der Task terminiert.


## Terminierung

Ein einzelner `UnitThread` wartet nach Parserstart auf das Terminierungssignal.
Dieses wird in zwei Fällen gesendet:
1. Ein Task ist auf einen Error gestoßen.

2. Der Printer hat erfolgreich alle Seiten gedruckt.

Im ersten Fall wird zunächst eine ErrorFlag auf true gesetzt (`Metadata.setBroken()`) und der Executor durch den Task, welcher auf den Error gestoßen ist, geshutdownet und der Parser per `Parser.abort()` gestoppt (durch einen Aufruf an `Metadata.initiateTermination()`), um die Submission von weiteren Tasks durch den Parser zu verhindern.
Dann signalisiert der Task genau dies dem UnitThread und terminiert. 
Der UnitThread wird durch dieses `signal()` entsprechend geweckt und führt `shutdownNow()` aus, um die Ausführung von Tasks, welche in der TaskQueue des Executors warten, zu verhindern. Anschließend prüft er, ob ein Fehler vorlag (was hier der Fall ist) und druckt die ErrorPage bevor er schließlich terminiert.
Alle anderen aktuell ausgeführten Tasks werden also höchstens ihre aktuelle Aufgabe beenden (Rendern etc), jedoch daran gehindert die Aufgabe eines neuen Segment- oder PrinterTasks zu übernehmen. Der aktuell laufende PrinterTask (sofern es einen gibt) wird auch nach dem aktuell laufenden Druckvorgang gestoppt.

*Somit wird möglichst effektiv jegliche unnötige Arbeit verhindert.*

Der zweite Fall läuft komplett analog ab, jedoch wird hier nicht die ErrorFlag gesetzt und entsprechende ErrorPage gedruckt. Der PrinterTask signalisiert dem UnitThread also nachdem er alle Seiten gedruckt hat, dass er terminieren kann. (shutdown und -Now dienen hier lediglich um den Executor zu terminieren, da sobald der Printer alles gedruckt hat, jegliche andere Arbeit bereits erledigt ist, d.h. keine anderen Tasks mehr existieren).


## Shared Memory

Jeder Task hat Zugriff auf die jeweilige Metadata seiner Unit sowie auf sein zugehöriges Segment. Entsprechend werden also die Metadata von allen Tasks genutzt und die Segmente jeweils von ihren zugehörigen Tasks sowie vom Parser, da letzterer die finale Größe des Segmentes setzt. 
Dies stellt jedoch kein Problem dar, da Metadata ein (fast) komplett *synchronisierter* Monitor ist. Die einzige Ausnahme sind 2 Getter für unit und executor, jedoch sind beide Attribute final und es kann (bis auf die Initialisierung) kein Schreiben geben, somit haben wir dort auch kein *Data Race*. Auch `startParser()` (in Metadata) ist nicht `synchronized`, wird aber nur einmal aufgerufen und arbeitet nicht auf gemeinsamen Daten.

Segment ist ein komplett *synchronisierter* Monitor und entsprechend ist jeglicher Zugriff hierauf unproblematisch.

Die gerenderten Pages sind in einer `ConcurrentHashMap` organisiert.
Dies ist der Fall, da der SegmentTask in ebenjene HashMap Pages einfügen muss, während nebenläufig ggf. ein PrinterTask entsprechende Seiten ausließt und druckt.
Dieses *Data Race* wird allerdings durch die `ConcurrentHashMap` verhindert, da die Map laut Doc bei `get()` nur Werte lesen kann, die durch `put()` vollständig geupdated wurden, selbiges gilt für `containsKey()`.
Genauer, das Doc besagt "Retrievals reflect the results of the most recently completed update operations holding upon their onset", also gibt es hier keine *Data Races*.

Im PrinterTask und im UnitThread befindet sich um das Drucken ein `synchronized`. Dies ist nur, damit bei einem Fehler versichert werden kann, dass während die ErrorPage gedruckt wird, gerade keine
andere Seite gedruckt werden kann (der Printer kann nicht zwei Aufträge gleichzeitig ausführen).

Keines der `synchronized` kann verklemmen, da in keinem ein `wait()`/`await()` oder Schleifen passieren, es terminiert also immer.
Das einzige explizite Lock wird im UnitThread und MetaData genutzt, dabei wartet ersterer auf das Terminierungssignal per await auf der Condition.
Es wird aber sowohl bei jedem möglichen Fehler als auch nachdem alle Seiten gedruckt wurden ein `signal()` auf die Condition ausgeführt (signal reicht da pro Unit nur der UnitThread wartet,
und jede Unit hat ihre eigene Condition, wodurch die WaitSets unabhängig sind).

Die Monitormethode `isCompleteAfterPut()` wird benötigt, damit nicht mehrere Tasks dasselbe Segment (mehrmals) rendern, sondern nur ein zugehöriger Task in einen SegmentTask übergeht.

Eine weitere interessante Stelle ist die Organisation des Druckens per `printIndex`:

Das Drucken wird von einem SegmentTask genau dann gestartet, wenn die ID des Segments gleich dem `printIndex` ist. 
Ebenjener ist initial 0 und wird, sofern der Printer aktuell keine weitere Page drucken kann, auf die aktuelle segmentID gesetzt.
Das Segment mit ebenjener ID wird den Printer dann also nach dem Rendern erneut starten.
Hierbei konnte es allerdings zu einem Problem kommen:

Der Printer hätte bemerken können, dass er keine weitere Page drucken kann, und würde nun den `printIndex` auf ebenjene ID setzen wollen. 
Würde nun allerdings genau zwischen diesen zwei Schritten ebenjener SegmentTask die gerenderten Pages einfügen und den `printIndex` überprüfen, bevor der Printer ebenjenen gesetzt hat, hätten wir eine Situation, in der kein Printer mehr gestartet wird.
Der SegmentTask würde keinen Printer starten, da seine ID noch nicht dem `printIndex `entspricht und der Printer würde nach Setzen des `printIndex` terminieren.

Dieses Problem allerdings wird durch die Metadatamethoden `isNextToBePrinted()` und `updatePrintIndex()` gelöst:

Beide Methoden sind synchronized. `IsNextToBePrinted()` überprüft, ob die ID des Segments gleich dem `printIndex` ist, gibt das Ergebnis zurück und fügt zusätzlich, falls segmentID != printIndex ebenjene SegmentID einem Set hinzu, welches die IDs aller fertig gerenderten Segmente enthält, welche bereits terminiert sind und keinen Printer gestartet haben. `updatePrintIndex()` setzt den `printIndex` auf den übergebenen Wert und prüft, ob das Segment, auf dessen ID der `printIndex` gesetzt wurde, zwischen Schleifenterminierung im Printer und `updatePrintIndex()` fertig gerendert wurde, jedoch keinen Printer gestartet hat.

Entsprechend fangen beide Methoden also genau diesen seltenen Fall ab. 

*Damit ist die Korrektheit des Programms garantiert.*


## Metadata

Die Metadata Klasse bildet eine gebündelte Ansicht aller relevanten gemeinsamen Daten aller Tasks (bis auf die Pages) beispw. die Unit, Anzahl an Segmente u.a..
Zudem bietet die Metadata Methoden für das Steuern des übergreifenden Control Flows, wie beispielsweise `initiateTermination()`, welches dafür sorgt, dass die Unit komplett terminiert oder auch den `boolean broken`, welcher angibt, ob ein Error gefunden wurde.
Weiterhin kann per Metadata der Parser gestartet werden.


## Tasks

Die gesamte Verarbeitung der BlockElemente, Segmente, Pages (bis auf das Parsen selbst) passiert in sogenannten Tasks. Jeder Task muss dabei nur wissen, zu welchem Segment er gehört (Ausnahme: PrinterTask). 
Diese Klassenhierarchie sorgt für einen eindeutigen Überblick über die Teilschritte der Dokumentverarbeitung:

*  BlockElementTasks übernehmen den 1. Schritt des Algorithmus, ergo das BlockElement auf Zeilen aufteilen.

*  SegmentTasks übernehmen den 2. Schritt des Algorithmus, also das Setzen und Rendern der Seiten.

*  PrinterTask(s) sind für das Drucken der Seiten des Dokumentes zuständig.

BlockElementTasks können in SegmentTasks übergehen, um deren Aufgabe zu übernehmen, und SegmentTasks entsprechend können schließlich zum aktuellen PrinterTask werden.


## Effektive Nebenläufigkeit

Die Implementierung ermöglicht ein frühestmögliches Drucken fertig gesetzter Seiten, indem der letzte BlockElementTask eines Segments in einen SegmentTask übergeht, die Seiten entsprechend setzt und rendert, und ggf. das Drucken beginnt. Der SegmentTask mit ID 0 wird den Printer als Erstes starten, womit also, sobald das Segment 0 vollständig ist, dieses sofort gesetzt, gerendert und gedruckt wird und anschließend, falls möglich, weitere Seiten druckt oder das Segment mit der nächsthöheren ID das Drucken übernehmen wird (Ausnahme siehe oben).

Ein schnelleres Drucken ist nicht möglich.

Allgemein ist die Implementierung möglichst effektiv, da sobald ein Segment vollständig ist, ebenjener BlockElementTask, welcher das Segment vervollständigt hat, den SegmentTask für ebenjenes Segment übernimmt. Es kommt also zu keiner Verzögerung zwischen Vervollständigung des Segments sowie Setzen und Rendern der Seiten (und ggf. dem Drucken) dieses Segmentes.

*Zuletzt ist zu bemerken, dass unsere Implementierung auch auf einem Single Core System effektiv nebenläufig arbeitet und, nach den Ergebnissen von Mission Control, keinerlei Overhead einbüßen muss.*