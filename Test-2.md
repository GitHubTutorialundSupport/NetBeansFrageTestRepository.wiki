### Teammitglieder
| Name               | Email                       | GitHub-Account          |
|--------------------|-----------------------------|-------------------------|
| Markus Kulas       | 42kuma1bil@hft-stuttgart.de | Informationslogistiker  |  
| Benjamin Wohlfarth | 42wobe1bil@hft-stuttgart.de | BenjaminWo              | 
| Kai Müller         | 42muka1bil@hft-stuttgart.de | Kai-EPC                 | 



## Inhaltsverzeichnis
1. [Einleitung](https://github.com/ibae/ILP2017/wiki/GitHub-Tutorial-und-Support#einleitung)  
2. [Warum man sich mit GitHub auseinandersetzen sollte]()  
3. [Aufgabenplanung und Dokumentation]()  
3.1 [Kanban Prinzip]()  
3.2 [ScrumPrinzip]()  
3.3 [Project-Board]()  
4. [Arbeiten mit GitHub]()  
4.1 [Grundlegende Begriffe der Benutzeroberfläche]()  
4.2 [gitignore]()  
5. [Prüfen und zusammenführen von Quellcode]()  
6. [Kennzeichnen eines freigegebenen Software-Stands (Release)]()  
6.1 [Git-Tags]()  
6.2 [Ablauf in GitHub]()  
7. [Umgang mit Fehlern]()  
8. [Überprüfen der Aktivität eines Projekts]()  
9. [Fragen der Kommilitonen]()  
9.1 [Wie fügt man Bilder in eine Wiki-Page ein?]()     
9.2 [Wie bringt man das Projekt in das Repository von github (Netbeans)?]()  
9.3 [Alternative (einfache) Möglichkeit zum hochladen des Source Code mit GitHub Desktop Client]()    
  


  
---
## 1. Einleitung:
In diesem Wiki findet ihr allerlei Informationen zur allgemeinen Verwendung von GItHub und Hilfestellungen für die erfolgreiche Bearbeitung des Semesterprojekts. Dieses Wiki werden wir im Laufe des Semesters kontinuierlich erweitern und unserem Empfinden nach sinnvolle Themen einbauen. Bei konkreten Fragen oder Vorschlägen zum Inhalt des Wikis könnt ihr euch gerne an uns wenden, damit wir die entsprechenden Themen für euch aufbereiten können.
Im Fragenpool nehmen wir die von euch gestellten Fragen auf und beantworten diese.
Zum Einstieg in GitHub haben wir euch ein Wörterbuch mit den gängigen GitHub Begriffen zusammengestellt.  
  

## 2. Warum man sich mit Github auseinander setzen sollte

Wer sich heutzutage im Berufsfeld IT bewegt wird zwangsweise mit der Plattform Github und den darauf aufbauenden Diensten konfrontiert werden. Das Unternehmen, das sich zu Zeiten der Gründung im Jahr 2008 noch „Logical Awesome“ nannte, hat sich im letzten Jahrzehnt zu einem Standard in der IT entwickelt, der mit großem Abstand zur Konkurrenz steht.

IT Giganten wie Microsoft oder Google die zunächst versuchten mithilfe eigener Codehostingdienste („Sourceplex“ & „Googlecode“) zu arbeiten, mussten sich der Konkurrenz von Github geschlagen geben und migrierten ihre Projekte größtenteils selber zu Github.

_Google Trends – Interesse am Begriff „Github“ 2004 - 2017_
![Klickpopularität](http://i.imgur.com/SqktF32.png)

Wenn man sich die erst kürzlich veröffentlichte Zahl von 21 Millionen monatlich aktiven Usern anschaut, wird einem der Stellenwert dieser Plattform bewusst. Zudem schätzen Studien die Anzahl der professionellen Entwickler weltweit auf einen ähnlich hohen Wert. Das bedeutet natürlich nicht dass jeder professioneller Entwickler mit Github arbeitet, allerdings ist es ein sehr starkes Indiz für die überaus große Marktrolle von GitHub in der IT-Branche. Somit ist davon auszugehen, dass diese Plattform einem Großteil der Entwickler bekannt sein sollte und aufgrund der Popularität einen großen Mehrwert für Firmen und Entwickler bietet. 

Es ist heutzutage also sehr bedeutend dieses Tool frühzeitig zu erlenen bzw. mindestens zu verstehen welche Möglichkeiten der freie Codehostingdienst GitHub dem Anwender bringt. Zudem sollte man sich mit der Bedienung vertraut machen, um zu verstehen welche Vorteile sich daraus für die kooperative Software Entwicklung ergeben können.   
   
## 3. Aufgabenplanung und Dokumentation   
### 3.1 Kanban Prinzip
Kanban ist eine Methode der Prozessoptimierung. Ziel ist es die Durchlaufzeiten zu verkürzen, die Qualität zu erhöhen und allgemeine kontinuierliche Verbesserung zu erreichen.
Die Anzahl paralleler Arbeit soll begrenzt werden und Probleme (Engpässe) sollen somit schnell sichtbar gemacht werden.
Veränderungen in Kanban erfolgen evolutionär, also in kleinen Schritten.

**1. Schritt - Wertschöpfungsprozess visualisieren**  
Wertschöpfungsprozess so visualisieren, wie er aktuell besteht. Dies geschieht für jeden sichtbar auf z.B. einem White-Board. Unterteilungen können nach Wahl vorgenommen werden. Es könnte zum Beispiel nach Anforderungsdefinition, Analyse, Entwicklung, Dokumentation, Test und Inbetriebnahme unterteilt werden.
Verschiedene Anforderungen werden festgehalten und durchlaufen nun die unterschiedlichen Schritte des Prozesses. Diese sogenannten Tickets wandern mit der Zeit von links nach rechts über das Kanban Board. Dadurch lässt sich erkennen, welche Tickets sich nicht bewegen, also wo sich Engpässe befinden.

**2.  Schritt - Pull-Prinzip**  
Das Pull-Prinzip wird etabliert. Die Menge an paralleler Arbeit wird begrenzt. D.h. Tickets dürfen nicht an nachgelagerte Prozessschritte übergeben werden, sondern müssen aus den vorgelagerten Stationen gezogen werden. Tickets dürfen nur gezogen werden, wenn vorher bestehende Tickets abgearbeitet wurden. Der Work in Progress sollte an jedem Prozessschritt stets konstant bleiben, somit wird gewährleistet,  dass alte Aufgaben erledigt werden, bevor mit neuen begonnen wird.

**3. Schritt - Kontinuierliche Verbesserung**  
Tägliche Stand-Up Meetings des Teams zur Beobachtung des Boards. In größeren Zeitabschnitten werden mit dem Management Retroperspektive durchgeführt und Verbesserungsmaßnahmen reflektiert.  
![Kanban](http://kanbanblog.com/explained/image/kanban-board-2.png)
###### Quelle: http://kanbanblog.com/explained/image/kanban-board-2.png   
   
### 3.2 Scrum
Scrum ist ein Vorgehensmodell des Projektmanagements. Es gibt drei verschiedene Rollen: Product-Owner, Scrum-Master und das Team.
Der **Product-Owner** stellt den Auftraggeber da. Er gibt die fachlichen Anforderungen die umgesetzt werden sollen vor und priorisiert diese.
Der **Scrum-Master** koordiniert das Team und ist für das Prozessmanagement verantwortlich. Er bildet quasi die Brücke zwischen dem Team und dem Product-Owner.
Das **Team** ist eine heterogene Gruppe ohne starre hierarchische Strukturen. Jeder hat seine individuellen Aufgaben, ist jedoch interdisziplinär ausgebildet und kann somit Aufgaben auch übernehmen.

Im ersten Schritt müssen die Anforderungen an das Produkt definiert und priorisiert werden. Diese Requirements werden in einer Liste, dem sogenannten **Product-Backlog** festgehalten.
Das **Product-Backlog** ist nicht starr, d.h. die Requirements können neu priorisiert werden und die Anforderungen können angepasst werden. Dies geschieht alles durch den Product-Owner. Aus dem Product-Backlog wird ein definiertes Arbeitspaket entnommen und in kleinere Tasks runtergebrochen. Somit entsteht der **Sprint-Backlog**.
Im Sprint-Backlog sind alle Aufgaben enthalten, die im nächsten Sprint erfüllt werden sollen.   
Ein Sprint kann zwischen 1-4 Wochen dauern. Das Team arbeitet ohne externe Störungen, d.h. während des Sprints kann der Product-Owner nicht in den Prozess eingreifen. Jeden Tag kommt es zu einem **Daily-Scrum** Meeting, in welchem das Team 15 Minuten darüber diskutiert, was getan werden muss, welche Probleme auftreten und wie weiter vorgegangen werden soll.  
Am Ende jedes Sprints präsentiert das Team in einem **Sprint-Review** dem Product-Owner den Fortschritt des Projekts. Es kommt ebenfalls zu einer **Sprint-Retroperspektive**, in welcher reflektiert wird, was aus dem abgeschlossenen Sprint gelernt wurde und was verbessert werden kann.  
Diese Sprints werden nun so oft wiederholt, bis der Product-Owner mit dem Ergebnis zufrieden ist.

![Scrum](http://i.imgur.com/iYomor5.png)
######  Quelle: https://upload.wikimedia.org/wikipedia/commons/thumb/a/ad/Scrum_process-de.svg/2000px-Scrum_process-de.svg.png   
   
### 3.3 Project-Board   
Um die oben beschriebenen Vorgehensweisen auch sauber umsetzen zu können, verfügt jedes Repository über einen Projects-Reiter in der Menüleiste, in dem sich beliebig viele separate Boards anlegen lassen. Diese lassen sich über “Open” und “Closed” Tags in laufende und bereits abgeschlossene Projekte organisieren, um alles übersichtlich darzustellen und Chaos zu vermeiden.   
Diese Funktion gibt es nicht nur für Repository in GitHub, sondern auch innerhalb von Organisationen.   
![Project Board image](http://i.imgur.com/qX87i2A.png)   
   
## 4. Arbeiten mit GitHub
### 4.1 Grundlegende Begriffe der Benutzeroberfläche:
**Repository:** Englisches Wort für Behälter/Lager, hier werden die Software-Projekte gespeichert und organisiert.  
 
**Watch:**  Aktiviert Benachrichtigungen für Änderungen/Events im ausgewählten Repository.

**Star:** Speichert das Repository im Star-Bereich des eigenen Profils. Kann beispielsweise als Lesezeichen, oder wie ein “Like-Button” auf Facebook verwendet werden. 

**Fork:** Erstellt eine eigene Kopie des Repositories (Klonen), in dem dann Änderungen durchgeführt werden können.  
• Kann entweder zum ergänzen/beisteuern verwendet werden, in diesem Fall wird der geänderte Code wieder mit dem ursprünglichen verbunden  
• oder um eine Codebasis zu erhalten, mit der separat gearbeitet wird, womöglich für ein ganz anderes Projekt (Schnellstart!).


**Issues:** Hier können bekannte Fehler/Bugs oder auch schon vorgenommene Verbesserungen dokumentiert werden. Außerdem ist es möglich andere Nutzer gezielt öffentlich zu benachrichtigen (@UserName).


**Pull Request:** Um die im geforkten Repository vorgenommenen Änderungen zu übernehmen, muss zunächst eine Anfrage gestellt und vom Besitzer/Admin angenommen werden. Dieser Schritt verhindert böswillige Manipulationen an öffentlichen Projekten, denn der Admin kann den neuen Code vor dem Annehmen ausführlich kontrollieren und gegebenenfalls auch Ablehnen.


**Projects:** Das Projekt-Board von GitHub hilft mit der frühen Organisation und Planung der Softwareentwicklung. Je nach Verwendung kann es eingesetzt werden um Prinzipien wie beispielsweise Kanban erfolgreich umzusetzen.

**Wiki:** Im Wiki des Repositories befinden sich ausführliche Dokumentationen über das jeweilige Projekt und dessen Ziele. Hier können sowohl Informationen für Außenstehende als auch für Helfer ausgeschrieben sein, oder auch Anleitungen für die eigentliche Verwendung.

**Pulse:** Das Pulse-Feature ist für die visuelle Darstellung von Aktivität im Repository zuständig. Hier sieht man wie viele Pull-Requests gestellt und angenommen wurden, sowie aufgetretene und beseitigte Issues.  

### 4.2 Gitignore
Es wird vermutlich einige Dateien im Projektverzeichnis geben, welche man nicht versionieren bzw. im Repository haben möchte. Darunter zum Beispiel automatisch generierte Dateien oder evtl. auch private Dateien, die man nicht veröffentlichen möchte. In solchen Fällen kann man in der Datei .gitignore alle Dateien oder Dateimuster angeben, die ignoriert werden sollen.

_Beispiel:_   
![](http://i.imgur.com/Lq7i6U3.jpg)


Die erste Zeile weist Git dazu an, alle Dateien zu ignorieren, die mit einem .o oder .a enden (also Objekt- und Archiv-Dateien). Die zweite Zeile bewirkt dass alle Dateien ignoriert werden, die mit einer Tilde (~) enden. Viele Texteditoren speichern ihre temporären Dateien auf diese Weise.  
Man kann hier außerdem Verzeichnisse wie log, tmp oder pid hinzufügen, automatisch erzeugte Dokumentationen und vieles mehr.

_Folgende Regeln gelten für eine .gitignore Datei:_
* Leere Zeilen oder Zeilen, die mit # beginnen, werden ignoriert
* Standard glob Muster funktionieren
* Man kann ein Muster mit einem Schrägstrich (/) abschließen, um ein Verzeichnis zu deklarieren
* Man kann ein Muster ablehnen, indem man ein Ausrufezeichen (!) voranstellt 

_Weiteres Beispiel für eine .gitignore Datei:_   
![](http://i.imgur.com/rizQggQ.jpg)


**gitignore.io**   
Da das erstellen einer eigenen -gitignore Datei recht kompliziert und zeitaufwendig ist, gibt es hierfür schon einige Tools und Webseiten, die uns diesen Schritt erleichtern:   
Bsp.:    https://www.gitignore.io/    

![](http://i.imgur.com/v7wgI4N.jpg)


Man gibt alle Dateien an, die man nicht in seinem Repository haben möchte und die eingesetzte Entwicklungsumgebung (Eclipse, etc.) / Sprache (Java, etc.) oder das System (Windows, etc.). Daraus erstellt die Webseite automatisch eine .gitignore Datei.

Z.B. will man die automatisch erstellten Metadaten einer Entwicklungsumgebung nicht committen, findet diese aber nicht so leicht in dem Dateiverzeichnis. Hier kann man sich diese Dateien einfach von gitignore.io in eine .gitignore Datei schreiben lassen, diese kommt in das Root Verzeichnis des Projektes und muss anschließend in das Repository committed werden.   
   
## 5. Prüfen und zusammenführen von Quellcode
**CLI (Command-Line Interface) vs GUI(Graphical User Interface)**

![GUIvsCLI](http://i.imgur.com/0z8NsjS.png)

### Einfach gesagt: 
Wenn man nicht sehr tief in die Materie von GitHub eindringen will und mit der GUI zufrieden ist, demnach alle persönlich benötigten Funktionen abdecken kann, so spricht wenig gegen die Nutzung des GitHub Desktop Clients.

### Allerdings bietet das CLI einige Vorteile
- Unabhängig von Repositories (egal ob: github, bitbucket oder andere git services)
- mehr Funktionen

### Basic Commands:
- status
- add
- commit
- push
- pull

### Vorgehensweise
Zum Starten sollte man zB. Die Git Shell öffnen und den ersten Command in die Zeile eintragen.
Dazu wäre der erste Befehl  **ls** (möglich ist auch pwd) um sich den aktuellen Pfad anzeigen zu lassen. Dies ist der Pfad in dem euer Repository lokal gespeichert wird. Um in einen Ordner tiefer zu gelangen (zB Ordner documents) gibt man ein **cd documents**. Um einen Ordner höher zu gelangen "**cd ..**" 

Der nächste Schritt ist nun das Repository das man haben möchte von GitHub.com zu clonen. Dazu benötigt man die URL des Repositories und folgenden Befehl: **git clone “URL”**
Beispiel: git clone “https://github.com/ibae/ILP2017”

Danach kann der Code im Projekt zB über Eclipse oder Netbeans modifiziert werden. Über **git status** kann nun eingesehen werden, dass ein untracked file existiert. Dieses muss über **git add filename** oder **git add -A** (für alle Dateien im Ordner) geaddet werden. Ein weiterer Check mit **git status** zeigt nun an, dass ein neues modified file zum committen bereit steht. 

Über **git commit -m “Text”** werden die changes committed und sind nun lokal gespeichert und versioniert. Mit dem Befehl **git push** werden die changes auf GitHub.com synchronisiert und sind nun von allen anderen Mitglieder einsehbar.

**Die Vorgehensweise mit Bildern erklärt**
Ordnerstruktur anzeigen lassen
![Bild 1](http://i.imgur.com/mW7p5vE.png)
über cd "Ordnername" in den richtigen Ordner gehen
und nochmals die Ordnerstruktur überprüfen
![Bild 2](http://i.imgur.com/RqBUcCs.png)
Git status: Liste der untracked files anzeigen
![Bild 3](http://i.imgur.com/WjcvCMp.png)
git add -A: Alles in diesem vorhandenen untracked files dem commit hinzufügen
![Bild 4](http://i.imgur.com/wWFPwhp.png)
git commit: Es wird automatisch der Editor geöffnet! Hier den Kommentar zum Change eintragen und anschließend speichern & schließen
![Bild 5](http://i.imgur.com/09XIyj3.png)
![Bild 6](http://i.imgur.com/kkiWQFG.png)
abschließend mit git push den commit mit Github synchronisieren.
   
## 6. Kennzeichnen eines freigegebenen Software-Stands (Release)  
Ab einem gewissen Zeitpunkt während des Projektes, möchte man den aktuellen Stand einer Software anderen Benutzern zur Verfügung stellen.   
Um den Prozess der Veröffentlichung zu vereinfachen, gibt es die Möglichkeit die Release Funktion von GitHub zu nutzen.  
Ein Release kann direkt aus dem Git-Repository heraus erzeugt werden. Zu jeder Veröffentlichung können Release-Notes angezeigt werden, z.B. die Änderungen die vorgenommen wurden. Außerdem werden die Releases mit Tags verknüpft. Dabei kann man bereits bestehende verwenden oder beim Release neue erzeugen. Möchte ein GitHub-Entwickler eine Alpha- oder Beta-Version veröffentlichen, reicht ein Klick aus, um die Veröffentlichung als Pre-Release zu kennzeichnen. Es ist ebenso möglich, neben dem Quellcode auch Binärdateien zum Download anzubieten. Somit können kompilierte Programme oder andere Dateien mitveröffentlicht werden.   
   
### 6.1 Git-Tags   
Git Tags bieten eine einfache Möglichkeit, um bestimmte Revisionen eines Repositories zu kennzeichnen. Sie können z.B. für die Kennzeichnung einer neuen Release-Version benutzt werden. Dadurch wird ein wichtiger Punkt der Entwicklung permanent markiert und ist einfach wieder zu erkennen.     
Um die in einem Repository vorhandenen Tags anzuzeigen, kann man den Befehl ‚git tag‘ ohne irgendwelche weiteren Optionen verwenden:    
![](http://i.imgur.com/rlqrhVH.jpg)

Es werden zwei Arten von Tags unterschieden:    
* Annotated Tags: Diese Tags resultieren immer in einem eigenen Commit und bringen Informationen wie Tagger, Email, Datum oder Signatur mit.    
* Lightweight Tags: Diese Art von Tags sind eine simple Referenz auf einen Commit (der Hash-Wert wird als tag referenziert). Extra-Informationen werden zu diesen Tags nicht hinzugefügt.  
         
Annotated Tags können überdies mit GNU Privacy Guard (GPG) signiert und verifiziert werden. Somit kann man sagen, es empfiehlt sich generell kommentierte Tags anzulegen.   
   
### 6.2 Ablauf in GitHub   
Am Beispiel eines eigens erstellten Repository.   
Auf der Übersichtsseite des Repository auf releases klicken:       
![](http://i.imgur.com/K3ApLAK.png)    
   
Hier können nun neue Releases veröffentlicht werden. Unter Draft a new release kann man einen neuen Release erstellen.   

![](http://i.imgur.com/PNUdzY1.jpg)      
  
Hier ist es nun notwendig den Release mit einer Versionsnummer zu versehen. Versionen basieren auf Git-Tags. Hier ist es sinnvoll eine logisch aufeinander aufbauende Nummerierung zu wählen. Für den Alpha Status der Software wäre hier z.B. eine Versionsnummer von 0.x zu wählen. Für den Beta-Status dann 1.x, für einen handfesten Release Kandidaten 2.x und für den fertigen Release 3.x.    
Es ist ebenso notwendig den Branch auszuwählen, der das Projekt enthält, welches man releasen möchte. Normalerweise will man hier erstmal nicht seinen Master-branch auswählen, außer man möchte eine Beta-Version des Projektes veröffentlichen.    
Des weiteren bestehen die Möglichkeiten dem Release einen Titel und eine kurze Beschreibung zu vergeben und wie oben beschrieben, verschiedene Binärdateien durch einfaches drag & drop zuzuordnen.    
Ist der Release noch nicht stabil genug, ist es wichtig die Auswahlbox This is a pre-release auszuwählen. Somit wird dem Nutzer mitgeteilt, dass dieser Softwarestand noch nicht bereit für den Gebrauch ist.     
Abschließend klickt man auf Publish Release um den Release zu veröffentlichen, oder auf save draft, um später daran weiterzuarbeiten.    
  
![](http://i.imgur.com/MZKVFCD.jpg)   
     
## 7. Umgang mit Fehlern   
Das Hervorheben und Dokumentieren von im Projekt gefundenen Fehlern ist ein wichtiger Prozess während der Entwicklung neuer Software. GitHub unterstützt uns hier mit dem issue-Feature, das Mitgliedern einen einfachen Weg für die Fehlermeldung zur Verfügung stellt. Gleichzeitig werden alle eingesendeten Meldungen übersichtlich in „bereits gelöst“ und „noch offen“ sortiert.   

Voraussetzung hier ist ein angemeldeter GitHub-Account und ein Repository mit aktiviertem issue-Feature:   
1. In der Menüleiste des Repositories den issues-Reiter auswählen.
2. Rechts oben auf den „New issue“-Button klicken.
![issues 01](http://i.imgur.com/ES9mDSV.png)   
3. Titel und Beschreibung des Fehlers eingeben. Es können auch Dateien per drag&drop beigefügt werden, um beispielsweise Screenshots anzuhängen.
4. Zusätzlich kann die Fehlermeldung spezifischen Mitgliedern des Repositories zugeteilt werden. Außerdem kann man ein Label setzen und sogar ein Project-Board zuordnen.
5. Abgeschickt wird die fertige Meldung mit einem Klick auf „Submit new issue“.   
![issues 02](http://i.imgur.com/wT01zEp.png)   
Behobene Fehler können dann von berechtigten Usern wieder geschlossen werden, damit alle Beteiligten wissen, dass er behoben wurde.   
Das Feature kann allerdings auch als eine Art „to-do“ Liste verwendet werden, indem man noch zu erledigende Sachverhalte, Tasks oder Prozessschritte als issue öffnet und sie nach erfolgreicher Bearbeitung wieder schließt.   
     
## 8. Überprüfen der Aktivitäten eins Projekts   
Um während der Bearbeitung von, unter Umständen sehr großen, open Source Projekten auch den Überblick zu bewahren, welcher User **was** genau, **wie viel** und zu **welchem Zeitpunkt** beigetragen hat, stellt uns GitHub eine Reihe von nützlichen Analyse-Tools zur Verfügung.    
Nachdem man in der Menüleiste des gewünschten Repository den **insights**-Reiter auswählt, erhält man Zugriff auf das **Pulse**- und **Graphs**-feature.    
![insights 01](http://i.imgur.com/1iv8Kxt.png)   
Über **Pulse** erhält man eine generelle Übersicht der aufgetretenen Aktivitäten in einem Zeitintervall. Hierbei hat man die Wahl zwischen den letzten 24 Stunden, 3 Tagen, einer Woche oder einem Monat.   
Es werden die durchgeführten und beantragten Pull-Requests angezeigt, sowie offene und bereits geschlossene issues-Meldungen. Die commits werden graphisch durch den Einsatz von einem Säulendiagramm dargestellt und darunter findet man eine Timeline, die oben genannte Aktivitäten noch einmal chronologisch abbildet.   
![insights 02](http://i.imgur.com/rrd11qt.png)   
Im **Graphs**-feature kann man die Aktivitäten dann noch etwas detaillierter analysieren. Hier gibt es eine Vielzahl an extra Reitern, beispielsweise **Code frequency**, Besucher-**Traffic** des Repository oder eine **Punch card** Darstellung, die Commits über Wochentage hinweg mit dazugehöriger Uhrzeit übersichtlich darstellt.    
![graphs](http://i.imgur.com/YLqtPx2.png)   

## 9. Aufgabenplanung und Dokumentation   
### 9.1 Wie fügt man Bilder in eine Wiki-Page ein?  
Beim Bearbeiten der Wiki-Page auf das Bild-Symbol der Toolbar klicken und die URL-Adresse einfügen.
Falls das zu verwendende Bild noch nicht online ist, sondern sich noch lokal auf eurem PC befindet, könnt ihr es vorher über Seiten wie z.B. [imgur](http://imgur.com/upload) uploaden.  
Alternativ könnt ihr die Bilder auch in ein GitHub-Repository stellen und dann diese URL verwenden.

![Text für Suchmaschinen](http://i.imgur.com/zpltWeI.png)  
--- 
### 9.2 Wie bringt man das Projekt in das Repository von github (Netbeans)?   
1. Die URL des Ziel-Repository kopieren.  
2. Rechtsklick auf das NetBeans-Projekt das hochgeladen werden soll und “Versioning - Initialize Git Repository” auswählen, um den Pfad für ein lokales Repository anzulegen.   
3. Noch einmal Rechtsklick und “Git - Commit” auswählen, um den Projekt-Code in das soeben angelegte lokale Repository zu pushen.  
4. Ein drittes Mal Rechtsklick auf das Projekt, “Git - Remote - Push”. Dann “Specify Git Repository Location” auswählen und die vorher kopierte URL des online-Repository eingeben.  
---
### 9.3 Alternative (einfache) Möglichkeit zum hochladen des Source Code mit GitHub Desktop Client   
1. GitHub Desktop Client installieren
2. Repository klonen über  
	"<> Code" -< "Clone or download"
	Lokal im gewünschten Ordner speichern von dem auch mit zB. Eclipse/NetBeans zugegriffen wird	
	![CloneRepository](http://i.imgur.com/kbjwUbD.png)
	
3. Code schreiben auf beliebiger Platform  
	Die Änderungen im Code werden automatisch vom GitHub Desktop Client erkannt
	![Changes](http://i.imgur.com/CjqmSuk.png)

4. GitHub Desktop Client  
	Commit Änderungen, Kommentar hinzufügen
	![Commit](http://i.imgur.com/gF6NdEm.png?1)

5. Sync  
![sync](http://i.imgur.com/9SqVmWe.png)
	Daten werden mit GitHub synchronisiert und können nun von den anderen Gruppenmitgliedern eingesehen werden
---

















  









   
   
   
## Fehler und Bugs melden


## Release Funktion in GitHub  
Ab einem gewissen Zeitpunkt während des Projektes, möchte man den aktuellen Stand einer Software anderen Benutzern zur Verfügung stellen.   
Um den Prozess der Veröffentlichung zu vereinfachen, gibt es die Möglichkeit die Release Funktion von GitHub zu nutzen.  
Ein Release kann direkt aus dem Git-Repository heraus erzeugt werden. Zu jeder Veröffentlichung können Release-Notes angezeigt werden, z.B. die Änderungen die vorgenommen wurden. Außerdem werden die Releases mit Tags verknüpft. Dabei kann man bereits bestehende verwenden oder beim Release neue erzeugen. Möchte ein GitHub-Entwickler eine Alpha- oder Beta-Version veröffentlichen, reicht ein Klick aus, um die Veröffentlichung als Pre-Release zu kennzeichnen. Es ist ebenso möglich, neben dem Quellcode auch Binärdateien zum Download anzubieten. Somit können kompilierte Programme oder andere Dateien mitveröffentlicht werden.




**Ablauf in GitHub:**
## Überprüfen der Aktivität eines Projekts   
   
 







---





## Fragen von Kommilitonen:
### Wie fügt man Bilder in eine Wiki-Page ein? 
Beim Bearbeiten der Wiki-Page auf das Bild-Symbol der Toolbar klicken und die URL-Adresse einfügen.
Falls das zu verwendende Bild noch nicht online ist, sondern sich noch lokal auf eurem PC befindet, könnt ihr es vorher über Seiten wie z.B. [imgur](http://imgur.com/upload) uploaden.  
Alternativ könnt ihr die Bilder auch in ein GitHub-Repository stellen und dann diese URL verwenden.

![Text für Suchmaschinen](http://i.imgur.com/zpltWeI.png)  
---
  
### Wie bringt man das Projekt in das Repository von github (Netbeans)? 
1. Die URL des Ziel-Repository kopieren.  
2. Rechtsklick auf das NetBeans-Projekt das hochgeladen werden soll und “Versioning - Initialize Git Repository” auswählen, um den Pfad für ein lokales Repository anzulegen.   
3. Noch einmal Rechtsklick und “Git - Commit” auswählen, um den Projekt-Code in das soeben angelegte lokale Repository zu pushen.  
4. Ein drittes Mal Rechtsklick auf das Projekt, “Git - Remote - Push”. Dann “Specify Git Repository Location” auswählen und die vorher kopierte URL des online-Repository eingeben.  
---
### Alternative (einfache) Möglichkeit zum hochladen des Source Code mit GitHub Desktop Client
1. GitHub Desktop Client installieren
2. Repository klonen über  
	"<> Code" -< "Clone or download"
	Lokal im gewünschten Ordner speichern von dem auch mit zB. Eclipse/NetBeans zugegriffen wird	
	![CloneRepository](http://i.imgur.com/kbjwUbD.png)
	
3. Code schreiben auf beliebiger Platform  
	Die Änderungen im Code werden automatisch vom GitHub Desktop Client erkannt
	![Changes](http://i.imgur.com/CjqmSuk.png)

4. GitHub Desktop Client  
	Commit Änderungen, Kommentar hinzufügen
	![Commit](http://i.imgur.com/gF6NdEm.png?1)

5. Sync  
![sync](http://i.imgur.com/9SqVmWe.png)
	Daten werden mit GitHub synchronisiert und können nun von den anderen Gruppenmitgliedern eingesehen werden
---    
