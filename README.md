# TodoApp - Aufgabenverwaltung mit neuem Layout
Eine einfache Anwendung zur Verwaltung von Aufgaben.
Dieses Projekt dient zum praktischen Lernen von Git und GitHub.

1.
Was ist der Unterschied zwischen Working Directory, Staging Area und Repository?
Working Directory: eigener Arbeitsbereich, lokal
Staging Area: Zwischenspeicher, Dateien vorgemerkt, die beim nächsten Commit gespeichert werden sollen
Repository: Git speichert hier commits - versionen

Warum müssen Dateien vor einem Commit mit Git Add vorgemerkt werden?
Damit Git weiß welche Änderungen im nächsten Commit gespeichert werden sollen.
Man kann damit gezielt einzelne Dateien auswählen.

Welche Informationen werden in einem Commit gespeichert?
Ein Commit speichert einen Schnappschuss des Projektzustands (genauer: den Verweis auf den
gespeicherten Dateiinhalt), eine eindeutige Commit-ID, den Autor und Committer mit Zeitangaben, eine
Commit-Nachricht sowie den oder die Vorgänger-Commits. 

2.
Was zeigt git diff an?
git diff zeigt standardmäßig die noch nicht zur Staging Area hinzugefügten Änderungen zwischen dem
aktuellen Arbeitsverzeichnis und der Staging Area.

Worin unterscheiden sich git diff und git diff --staged?
git diff zeigt Änderungen, die noch nicht gestaged wurden (Working Directory gegenüber Staging Area).
git diff --staged zeigt dagegen die bereits gestagten Änderungen im Vergleich zum letzten Commit
(Staging Area gegenüber HEAD)

Warum sind aussagekräftige Commit-Nachrichten wichtig?
Sie beschreiben kurz und verständlich, welchen Zweck eine Änderung hat. Das erleichtert die
Orientierung in der Commit-Historie, die Fehlersuche, Code-Reviews und das spätere Zurücknehmen
oder Nachvollziehen einzelner Änderungen.

3.
Was ist der Unterschied zwischen git restore und git restore --staged?
git restore: Verwirft nicht vorgemerkte Änderungen im Working Directory
git restore --staged: Entfernt Änderungen aus der Staging Area, behält sie aber in der Datei.

Welche Änderungen gehen beim Wiederherstellen einer Datei verloren?
Beim Wiederherstellen mit git restore datei gehen die nicht gestagten Änderungen in dieser Datei
verloren, weil der Inhalt aus der Staging Area wiederhergestellt wird. 

4.
Warum verwendet man Branches?
Branches ermöglichen es, an einer Funktion oder Fehlerbehebung unabhängig vom
Hauptentwicklungszweig zu arbeiten. Die Entwicklung kann dadurch getrennt, ausprobiert und überprüft
werden, ohne den stabilen Stand in main sofort zu verändern.

Was passiert mit den Dateien beim Wechsel zwischen Branches?
Git passt die Dateien im Working Directory an den Stand des jeweiligen Branches an.
Beispiel:
- Wechsel zu main: Dateien zeigen den Stand von main.
- Wechsel zu feature-priorities: Dateien zeigen den Stand des Feature-Branches.

Welche Vorteile bietet die Entwicklung neuer Funktionen in eigenen Branches?
- Unabhängige Entwicklung neuer Funktionen.
- Keine direkten Veränderungen am Hauptzweig.
- Einfachere Zusammenarbeit im Team.
- Änderungen können vor der Übernahme getestet werden.
- Fehler lassen sich leichter isolieren.
  
5.

Was passiert bei einem Merge?
Bei einem Merge werden die Änderungen eines Branches in einen anderen Branch integriert.
Wir befinden uns auf main und führen Folgendes aus:
git merge feature-priorities
Die Änderungen aus feature-priorities werden in main übernommen.

Was versteht man unter einem Fast-Forward-Merge?
Ein Fast-Forward-Merge ist eine einfache Zusammenführung, bei der Git den Branch-Zeiger von main einfach nach vorne verschiebt.
Das funktioniert, wenn main seit der Abzweigung keine eigenen neuen Commits erhalten hat.
Es wird dabei kein zusätzlicher Merge-Commit benötigt.

Warum kann ein Branch nach einem erfolgreichen Merge gelöscht werden?
Weil seine Änderungen bereits in den Hauptbranch übernommen wurden.
Der Branch wird nicht mehr benötigt und kann gelöscht werden.
Die übernommenen Commits bleiben in der Git-Historie erhalten.

6.

Wann entsteht ein Merge-Konflikt?
Ein Merge-Konflikt entsteht, wenn zwei Branches dieselbe Stelle einer Datei unterschiedlich verändern und Git diese Änderungen nicht automatisch zusammenführen kann.

Wie kennzeichnet Git widersprüchliche Änderungen?
Git verwendet drei Konfliktmarkierungen:
<<<<<<< HEAD
Änderung auf main
=======
Änderung auf feature-layout
>>>>>>> feature-layout

- <<<<<<< markiert den Anfang.
- ======= trennt die Änderungen.
- >>>>>>> markiert das Ende.

Wie kann ein Merge-Konflikt aufgelöst werden?
Ein Merge-Konflikt wird manuell gelöst:
1. Betroffene Datei öffnen.
2. Entscheiden, welche Änderungen übernommen werden sollen.
3. Konfliktmarkierungen entfernen.
4. Datei speichern.
5. Mit git add vormerken.
6. Mit git commit den Merge abschließen.

7.

Wie funktioniert git revert?
git revert macht die Änderungen eines bereits erstellten Commits rückgängig.
Dabei erstellt Git einen neuen Commit, der die ursprünglichen Änderungen umkehrt.

Warum wird beim Revert ein neuer Commit erzeugt?
Damit die Versionsgeschichte vollständig erhalten bleibt.
Man kann jederzeit nachvollziehen:
- Welche Änderung ursprünglich gemacht wurde.
- Wann der Fehler korrigiert wurde.
- Wer die Korrektur vorgenommen hat.

Was ist der Unterschied zwischen git revert und git reset?
git revert	                              git reset
Erstellt einen neuen Commit.	            Verschiebt den aktuellen Branch-Zeiger.
Behält die alte Historie.	                Kann Commits aus der aktuellen Historie entfernen.
Sicher für gemeinsam genutzte Branches.	  Vorsicht bei gemeinsam genutzten Branches.
Macht Änderungen rückgängig.	            Setzt den Branch auf einen früheren Stand zurück.
- git revert = Fehler korrigieren, Historie behalten.
- git reset = Zu einem früheren Stand zurücksetzen.

8.

Wozu dient git stash?
git stash speichert unfertige Änderungen vorübergehend, ohne dass ein Commit erstellt werden muss.
Dadurch kann man beispielsweise problemlos zu einem anderen Branch wechseln.

Wann ist Stashing sinnvoll?

Stashing ist sinnvoll, wenn:
- Man gerade an einer unfertigen Funktion arbeitet.
- Man kurzfristig den Branch wechseln muss.
- Man einen dringenden Fehler beheben soll.
- Man Änderungen noch nicht committen möchte.

Was ist der Unterschied zwischen git stash apply und git stash pop?
Befehl	Funktion
git stash apply	Stellt Änderungen wieder her, behält sie aber in der Stash-Liste.
git stash pop	Stellt Änderungen wieder her und entfernt den verwendeten Eintrag aus der Stash-Liste.
- apply = Wiederherstellen und behalten.
- pop = Wiederherstellen und entfernen.


9.

Was ist der Unterschied zwischen einem lokalen und einem Remote-Repository?
- Lokales Repository: Befindet sich auf dem eigenen Computer.
- Remote-Repository: Befindet sich auf einem Server, beispielsweise GitHub.

Worin unterscheiden sich git fetch und git pull?
git fetch	                                        git pull
Lädt neue Informationen herunter.	                Lädt Änderungen herunter und integriert sie.
Verändert nicht direkt den aktuellen Branch.	    Aktualisiert den aktuellen Branch.
Änderungen können zuerst geprüft werden.	        Änderungen werden direkt integriert.

Was passiert bei git push?
git push überträgt lokale Commits zum Remote-Repository, beispielsweise zu GitHub.

10.

Wie können mehrere Entwickler gleichzeitig an einem Projekt arbeiten?
- Jeder Entwickler arbeitet auf einem eigenen Branch.
- Mehrere Funktionen können parallel entwickelt werden.
- Änderungen werden regelmäßig committet und auf GitHub übertragen.
- Die Branches werden später zusammengeführt.

Welche Aufgabe haben Pull Requests bzw. Merge Requests?

Pull Requests bzw. Merge Requests dienen dazu, Änderungen vor der Übernahme in den Hauptbranch zu überprüfen.
- Andere Entwickler können den Code kontrollieren.
- Verbesserungsvorschläge können gemacht werden.
- Fehler können vor dem Merge erkannt werden.
- Änderungen werden anschließend in main übernommen.

Warum sollte der Hauptbranch möglichst stabil bleiben?
Der Hauptbranch sollte möglichst fehlerfrei und funktionsfähig bleiben.
- Andere Entwickler können zuverlässig damit arbeiten.
- Fehler im Hauptcode werden vermieden.
- Neue Funktionen können sicher integriert werden.
- Das Projekt bleibt übersichtlich und stabil.


