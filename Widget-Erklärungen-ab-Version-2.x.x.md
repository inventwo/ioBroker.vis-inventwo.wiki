### Hier möchten wir Euch die Unterschiede der einzelnen Widgets aufzeigen.

<hr>

**Vorab möchten wir Euch kurz die Unterschiede zwischen den Widget-Typen beim Universal- & Multi-Widget erläutern:**

<img align="right" src="http://resources.inventwo.com/github/inventwo/new/Type.png">

> **Switch:** Ein einfacher Schalter. Er kann wahlweise true/false (boolean) oder auch jeden x-beliebigen Wert schalten.
<br><br>**Button/State:** Ein einfacher Taster. Dieses Widgets funktioniert ähnlich wie die Powertaste einer Fernbedienung oder der Klingelknopf. Beim Betätigen wird ein x-beliebiger Wert gesendet. Bei jedem Push, der selbe Wert! Da dieses Widget ein Taster ist, gibt es keine Rückmeldung zum Status!
<br><br>**Navigation:** Mit diesem Widget schaltet ihr zwischen den verschiedenen VIEWS
<br><br>**Background:** Dieses Widget kann nur lesen und nichts schalten! Ich nutze es zum Beispiel als Hintergrund für die Value Widgets (Bordmittel) oder für die Slider. So erhalte ich ein einheitliches Design der VIS. Man kann dieses Widget auch zum Anzeigen von Zuständen nutzen. Z.B. für die Erreichbarkeit von Netzwerkgeräten o.Ä., da hier nichts geschaltet werden muss.
<br><br>**Wert erhöhen oder verringern:** ... (Beschreibung folgt)
<br><br>**View in PopUp:** Eine Möglichkeit, eine ganze View als PopUp anzuzeigen um ggf. weiter Navigationen zu vermeiden.

Diese Typen können beim Universal- und auch beim Multi-Widget jeder Zeit geändert werden und werden im Feld **Widget Typ:** definiert.


<hr>

### Das Universal Widget:

![Universal](http://resources.inventwo.com/github/inventwo/new/Unviversal.gif)

Ein Widget für die Navigation, als Button, als Schalter oder als Background. Dieses Widget lässt sich im Nachhinein auf den passenden Typen umstellen, ohne die CSS Einstellungen zu verlieren. Das macht das 'Copy & Paste' sehr einfach. Man erstellt sich einmal ein Widget mit dem gewünschtem Layout und man kann es ohne Probleme durch 'Kopieren und Einfügen' auf seiner View (oder im Projekt) verteilen. Danach stellt man den passenden Typ (Switch, State, Navigation, Background) ein und haucht dem Widget Leben ein.

<img align="right" src="http://resources.inventwo.com/github/inventwo/new/Universal_Wiki_new.png">

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung

> **Widget Typ:** Switch, State, Navigation, Background _(Erklärung siehe oben)_
<br>**Objekt ID:** Der Pfad zum Datenpunkt
<br>**Typ:** Boolean oder String
<br>**Wert falsch/wahr:** Hier wird der gewünschte Wert, der beim Schalten genutzt werden soll, eingetragen. Bei 'Boolean ist keine Eingabe nötig, es wird automatisch 'true/false' geschaltet (oder geprüft)
<br>**Beschriftung falsch/wahr:** Hier wird die Bezeichnung, die im Widget angezeigt werden soll, eingetragen.
<br>**Bild falsch/wahr:** Die Pfade zum Bild/Icon

### CSS inventwo Widget

**Hintergrund**<br>

> **Farbe:** Hier wird die Hintergrundfarbe des Widgets eingesetzt.
<br> **Farbe Aktiv:** Hier wird die Hintergrundfarbe für ein aktives Widgets eingesetzt.
<br> **Transparenz:** Die Tranzparenz in diesen Feld bezieht sich nur auf das Widget selbst (inkl. Schatten und Umrandungen) und nicht auf den Inhalt! 0 ist ausgeblendet, 1 ist voll sichtbar. Zwischenwerte werden mit . eingeben. Beispiel: 0.5 für 50% Deckkraft.

**Ecken**<br>

> **Abrundungen:** Hier können alle Ecken des Widgets einzeln abgerundet werden

**Inhalt**<br>

> **Stil:** Die Ausrichtung des Inhaltes, ob es ein horizontales oder vertikales Widget sein soll.
<br>**Ausrichtung:** Hier wird die Ausrichtung des Inhalts festgelegt. Anfang - Mitte -Ende (mit oder ohne Abstand zwischen Txte und Icon), innerhalb des Widgets
<br>**Reihenfolge:** Hier wird festgelgt ob der Text vor oder nach dem Icon angezeigt werden soll
<br>**Inhalt Transparenz:** Die Tranzparenz in diesen Feld bezieht sich nur auf den Inhalt des Widget (Text und Icon)! 0 ist ausgeblendet, 1 ist voll sichtbar. Zwischenwerte werden mit . eingeben. Beispiel: 0.5 für 50% Deckkraft.

**Text**<br>

> **Farbe:** Textfarbe
<br>**Größe.** Schriftgröße in px
<br>**Position:** Ausrichtung der Beschriftung. Anfang - Mitte - Ende, innerhalb des Widgets
<br>**Abstände:** Hier könnt ihr feste Abstände der Beschrifftung zum Rand des Widgets festlegen.

**Bild**<br>

> **Größe:** Hier wird die Bildgröße in px festgelegt
<br>**Position:** Ausrichtung des Bildes/Icons. Anfang - Mitte - Ende, innerhalb des Widgets
<br>**Abstände:** Hier könnt ihr feste Abstände für das Bild zum Rand des Widgets festlegen.
<br>**Drehung:** Das Bild lässt sich in jeder Richtung drehen. Angegeben wird der Wert in Grad, ohne Einheit. Auch negative Zahlen sind möglich.
<br>**Spiegeln:** Horizontales Spiegeln des Bildes.
<br>**Blinkintervall falsch/wahr:** Bild bei falsch oder wahr blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br>**Farbe falsch/wahr:** Hier können Icons in Wunschfarbe eingefärbt werden. **HEX-Code** notwendig!
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte Dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wünschfarbe passt.)_

**Schatten außen**<br>

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Dieser Wert steuert die Härte des Schattens. Je größer der Wert, desto weicher der Schatten
<br>**Größe:** Die Größe des Schattens in px
<br>**Farbe:** Hier wird die Farbe des Schatten eingesetzt.
<br> **Farbe Aktiv:** Hier wird die Farbe für den Schatten eines aktiven Widgets eingesetzt.

**Schatten innen**<br>

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Dieser Wert steuert die Härte des Schattens. Je größer der Wert, desto weicher der Schatten
<br>**Größe:** Die Größe des Schattens in px
<br>**Farbe:** Hier wird die Farbe des Schatten eingesetzt.
<br> **Farbe Aktiv:** Hier wird die Farbe für den Schatten eines aktiven Widgets eingesetzt.

**Umrandungen**<br>

> **Breite:** Stärke der Umrandung in px
<br>**Stil:** Stil der Umrandung. Solid - Dotted - Groove u.v.m
<br>**Farbe:** Hier wird die Farbe der Umrandung eingesetzt.
<br>**Farbe Aktiv:** Hier wird die Farbe für die Umrandung eines aktiven Widgets eingesetzt.

<hr>

### Das Multi Widget:

![Multi](http://resources.inventwo.com/github/inventwo/new/Multi.gif)

Ein Widget für die Navigation, als Button, als Schalter oder als Background. Dieses Widget lässt sich im Nachhinein auf den passenden Typen umstellen, ohne die CSS Einstellungen zu verlieren. Das macht das 'Copy & Paste' sehr einfach. Man erstellt sich einmal ein Widget mit dem gewünschtem Layout und man kann es ohne Probleme durch 'Kopieren und Einfügen' auf seiner View (oder im Projekt) verteilen. Danach stellt man den passenden Typ (Switch, State, Navigation, Background) ein und haucht dem Widget Leben ein.

**Der Unterschied zum oben erklärtem Universal-Widget, das Widget kann auf mehrere States prüfen!**

<img align="right" src="http://resources.inventwo.com/github/inventwo/new/Multi_Wiki_new.png">

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung

> **Widget Typ:** Switch, State, Navigation, Background _(Erklärung siehe oben)_
<br>**Objekt ID:** Der Pfad zum Datenpunkt der geschaltet werden soll.
<br>**Typ:** Boolean oder String
<br>**Wert falsch/wahr:** Hier wird der gewünschte Wert, der beim Schalten genutzt werden soll, eingetragen. Bei 'Boolean ist keine Eingabe nötig, es wird automatisch 'true/false' geschaltet
<br>**Beschriftung falsch:** Hier wird die Bezeichnung, die im Widget angezeigt werden soll, eingetragen.
<br>**Bild falsch:** Die Pfade zum Bild/Icon
<br>**Anzahl der Zustände:** Hier wird die Anzahl der zu prüfenden Zustände festgelegt.

### Zustand[0,1,2 usw.]

>**Objekt ID:** Der Pfad zum Datenpunkt der geprüft werden soll.
<br>**Wert wahr:** Hier wird der gewünschte Wert, auf den geprüft werden soll, eingetragen.
<br>**Beschriftung wahr:** Hier wird die Bezeichnung, die im Widget angezeigt werden soll, eingetragen.
<br>**Bild wahr:** Die Pfade zum Bild/Icon
<br>**Blinkintervall wahr:** Bild bei 'wahr' blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br>**Hintergrund Aktiv:** Hier wird die Hintergrundfarbe für ein aktives Widgets eingesetzt.
<br>**Schatten aussen aktiv:** Hier wird die Farbe für den Schatten eines aktiven Widgets eingesetzt.
<br>**Schatten innen aktiv:** Hier wird die Farbe für den Schatten eines aktiven Widgets eingesetzt.
<br>**Umrandung aktiv:** Hier wird die Farbe für die Umrandung eines aktiven Widgets eingesetzt.
<br>**Farbe wahr:** Hier können Icons in Wunschfarbe eingefärbt werden. **HEX-Code** notwendig!
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte Dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wünschfarbe passt.)_

### CSS inventwo Widget

**Hintergrund**<br>

> **Farbe:** Hier wird die Hintergrundfarbe des Widgets eingesetzt.
<br> **Transparenz:** Die Tranzparenz in diesen Feld bezieht sich nur auf das Widget selbst (inkl. Schatten und Umrandungen) und nicht auf den Inhalt! 0 ist ausgeblendet, 1 ist voll sichtbar. Zwischenwerte werden mit . eingeben. Beispiel: 0.5 für 50% Deckkraft.

**Ecken**<br>

> **Abrundungen:** Hier können alle Ecken des Widgets einzeln abgerundet werden

**Inhalt**<br>

> **Stil:** Die Ausrichtung des Inhaltes, ob es ein horizontales oder vertikales Widget sein soll.
<br>**Ausrichtung:** Hier wird die Ausrichtung des Inhalts festgelegt. Anfang - Mitte -Ende (mit oder ohne Abstand zwischen Txte und Icon), innerhalb des Widgets
<br>**Reihenfolge:** Hier wird festgelgt ob der Text vor oder nach dem Icon angezeigt werden soll
<br>**Inhalt Transparenz:** Die Tranzparenz in diesen Feld bezieht sich nur auf den Inhalt des Widget (Text und Icon)! 0 ist ausgeblendet, 1 ist voll sichtbar. Zwischenwerte werden mit . eingeben. Beispiel: 0.5 für 50% Deckkraft.

**Text**<br>

> **Farbe:** Textfarbe
<br>**Größe.** Schriftgröße in px
<br>**Position:** Ausrichtung der Beschriftung. Anfang - Mitte - Ende, innerhalb des Widgets
<br>**Abstände:** Hier könnt ihr feste Abstände der Beschrifftung zum Rand des Widgets festlegen.

**Bild**<br>

> **Größe:** Hier wird die Bildgröße in px festgelegt
<br>**Position:** Ausrichtung des Bildes/Icons. Anfang - Mitte - Ende, innerhalb des Widgets
<br>**Abstände:** Hier könnt ihr feste Abstände für das Bild zum Rand des Widgets festlegen.
<br>**Drehung:** Das Bild lässt sich in jeder Richtung drehen. Angegeben wird der Wert in Grad, ohne Einheit. Auch negative Zahlen sind möglich.
<br>**Spiegeln:** Horizontales Spiegeln des Bildes.
<br>**Blinkintervall falsch:** Bild bei falsch blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br>**Farbe falsch:** Hier können Icons in Wunschfarbe eingefärbt werden. **HEX-Code** notwendig!
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte Dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wünschfarbe passt.)_

**Schatten außen**<br>

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Dieser Wert steuert die Härte des Schatten. Je größer der Wert, desto weicher der Schatten
<br>**Größe:** Die Größe des Schattens in px
<br>**Farbe:** Hier wird die Farbe des Schattens eingesetzt.

**Schatten innen**<br>

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Dieser Wert steuert die Härte des Schatten. Je größer der Wert, desto weicher der Schatten
<br>**Größe:** Die Größe des Schattens in px
<br>**Farbe:** Hier wird die Farbe des Schattens eingesetzt.

**Umrandungen**<br>

> **Breite:** Stärke der Umrandung in px
<br>**Stil:** Stil der Umrandung. Solid - Dotted - Groove u.v.m
<br>**Farbe:** Hier wird die Farbe der Umrandung eingesetzt.

<hr>

### Das Image Widget:

![Img](http://resources.inventwo.com/github/inventwo/new/Image.png)

Ein Widget um einfach nur ein Bild anzuzeigen. Außerdem können abhängig vom Wert eines Datenpunktes zwei unterschiedliche Bilder angezeigt werden.

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung

>**Objekt ID:** Der Pfad zum Datenpunkt der geschaltet werden soll.<br>
**Wert:** Hier wird der gewünschte Wert, auf den geprüft werden soll, eingetragen.<br>
**Bild falsch/wahr:** Die Pfade zum Bild/Icon<br>
**Klick durchlassen?** Wenn ausgewählt, kann durch das Widget durchgeklickt werden um zum Beispiel einen dahinterliegenden Schalter zu betätigen<br>

### CSS inventwo Widget
**Ecken**<br>

>**Abrundungen:** Hier können alle Ecken des Widgets einzeln abgerundet werden

**Bild**<br>

>**Drehung:** Das Bild lässt sich in jeder Richtung drehen. Angegeben wird der Wert in Grad, ohne Einheit. Auch negative Zahlen sind möglich.
<br>**Spiegeln:** Horizontales Spiegeln des Bildes.
<br>**Inhalt Transparenz:** Die Tranzparenz in diesen Feld bezieht sich nur auf den Inhalt des Widget (Text und Icon)! 0 ist ausgeblendet, 1 ist voll sichtbar. Zwischenwerte werden mit . eingeben. Beispiel: 0.5 für 50% Deckkraft.
<br>**Blinkintervall falsch/wahr:** Bild bei falsch oder wahr blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br>**Farbe falsch/wahr:** Hier können Icons in Wunschfarbe eingefärbt werden. **HEX-Code** notwendig!
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte Dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wünschfarbe passt.)_

**Schatten außen**<br>

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Größe:** Die Größe des Schattens in px
<br>**Größe innen:** Die Größe des Bereich hinter dem Bild. Nutze diese Einstellung bei größeren Bildern um den Schatten weiter nach außen zu schieben.
<br>**Farbe:** Hier wird die Farbe des Schatten eingesetzt.
<br> **Farbe Aktiv:** Hier wird die Farbe für den Schatten eines aktiven Widgets eingesetzt.

<hr>

### Die Simple Slider Widgets:

![Slider1](http://resources.inventwo.com/github/inventwo/new/Slider1.gif) ![Slider2](http://resources.inventwo.com/github/inventwo/new/Slider2.gif)

Die Slider. Das Besondere an unseren Slidern, es lassen sich alle relevanten Daten ein- und ausblenden. Die Größen der Balken und Knöpfe und die Radien lassen sich einstellen. Ein Highlight, jeder Slider lässt sich stufenlos um -45°/45° drehen. (Folgende Einstellungen sind bei beiden Widgets identisch)

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung

> **Objekt ID:** Der Pfad zum Datenpunkt
<br>**Min. Wert:** Minimum Wert des Sliders
<br>**Max. Wert:** Maximum Wert des Sliders
<br>**Schritt:** Gebe hier an in welchen Schritten/Stufen du den Slider bewegen möchtest
<br>**Ausrichtung:** Hier kann der Slider um 45 Grad in beide Richtungen gekippt werden
<br>**Beschriftung:** Text, der unter dem Slider steht
<br>**Text voranstellen:** Text, der vor dem Wert stehen soll
<br>**Text anhängen:** Text, der hinter dem Wert stehen soll
<br>**Zeige Min/Max Wert** Wenn ausgewählt, wird der Minimum- und Maximum-Wert angezeigt
<br>**Zeige Wert** Wenn ausgewählt, wird der aktuelle Wert angezeigt
<br>**Wert erst beim loslassen setzen:** Wenn ausgewählt, wird der Wert erst beim loslassen in den Datenpunkt geschrieben
<br>**Invertiere Min/Max:** Wenn ausgewählt, wird der Slider gespiegelt. Minimum- und Maximum-Wert tauschen die Seiten    

### CSS inventwo Widget

**Slider Balken**<br>
> **Größe:** Die Höhe/Breite des Balkens in px
<br> **Farbe:** Farbe des Balkens
<br> **Rundung:** Hiermit können die Ecken des Balkens abgerundet werden

**Slider Regler**<br>
> **Größe:** Die Größe des Reglers in px
<br> **Farbe:** Farbe des Reglers
<br> **Rundung:** Hiermit können die Ecken des Reglers abgerundet werden

**Text**<br>
> **Farbe:** Farbe der Texte
<br> **Wert Farbe:** Farbe des aktuellen Werts
<br> **Größe:** Die Schriftgröße

<hr>

### Das Radio Button Widget:

![Img](http://resources.inventwo.com/github/inventwo/new/Radio.gif)

Ein ..
<hr>

### Das JSON Table Widget:

![Img](http://resources.inventwo.com/github/inventwo/new/Table.png)

Ein Widget um sich ein JSON als Tabelle anzeigen zu lassen. Die Tabelle bietet für einzelne Spalten verschiedene frei konfigurierbare Formatierungen wie Zahlen, Datum & Uhrzeit, Bild und Boolean. Außerdem kann per Klick auf die Spaltenüberschrift die Tabelle sortiert werden.

**Achtung: Ein Eintrag im Feld 'Attribut in JSON' ist bei unserem Widget zwingend nötig. Ihr könnt sie euch über den 'Tabellenkopf' anzeigen lassen und dann in das Feld 'Attribut in JSON' eintragen.**

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung

>**Objekt ID:** Der Pfad zum Datenpunkt
<br>**Tabellenkopf:** Wenn ausgewählt, wird der Tabellenkopf angezeigt
<br>**Tabellenkopf fixieren:** Wenn ausgewählt, bleibt der Tabellenkopf beim scrollen immer oben sichtbar
<br>**Zeilenlimit:** Anzahl der anzuzeigenden Zeilen
<br>**Scrollen vertikal:** Wenn ausgewählt, kann vertikal gescrollt werden
<br>**Scrollen horizontal:** Wenn ausgewählt, kann horizontal gescrollt werden
<br>**Aktualisierung (Sekunden):** Gebe hier ein Intervall ein um die Tabelle zu aktualisieren. 0 = bei Datenpunktänderung. (Funktioniert nicht Datenpunkttyp ein Object ist. Gebe dann ein Intervall ein)  
<br>**Überschrift, wenn JSON leer ist (...):** Hier kannst du eigene Spaltenüberschriften eintragen, wenn das JSON leer ist
<br>**Spaltenanzahl:** Anzahl der Spalten  

### Tabellenspalte[0,1,2,usw.]
> **Zeige Spalte:** Wenn ausgewählt, wird die Spalte angezeigt.
<br>**Spaltenüberschrift:** Setze hier eine Überschrift für die Spalte. Ersetzt den Attributnamen im Tabellenkopf.
<br>**Attribut in JSON:** Trage hier das Attribut aus dem JSON ein, welches in dieser Spalte angezeigt werden soll. So kannst du die Reihenfolge der Spalten beeinflussen.
<br>**Platzhalter wenn Zeile leer ist:** Zeige einen alternativen Text, wenn der Wert leer ist.
<br>**Spaltenbreite:** Gebe der Spalte eine feste Breite, damit diese immer die gleiche Größe behält, wenn sich der Inhalt ändert.
<br>**Textausrichtung:** Horizontale Ausrichtung des Textes innerhalb der Spalte
<br>**Format:** Formatiere den Wert

**Format =  datetime**
> **Datum/Zeit Format:** Trage hier das Format des Datums und/oder der Zeit ein
<br>**Format Hilfe:** H = Stunden, i = Minuten, s = Sekunden, S = Millisekunden, d = Tag, M = Monat, m = Monatszahl, y = Jahr  

**Format =  image**
> **Bildgröße:** Größe des Bilds in px

**Format =  boolean**
> **Zeige als Checkbox:** Boolesche Werte werden als Checkbox angezeigt
<br>**Farbe falsch/wahr:** Farbe der Checkbox

**Format =  number**
> **Nackommastellen:** Anzahl Nachkommastellen
<br>**Dezimaltrennzeichen:** Ändere hier das Dezimaltrennzeichen
<br>**Tausendertrennzeichen:** Ändere hier das Tausendertrennzeichen
<br>**Coming soon**
<br>**Schwellenwerte aus Dp:** Hier Datenpunkt eintrage, um Objekt aus Datenpunkt zu nehmen
<br>**Schwellenwert aus Text:** Trage hier die Schwellenwerte ein
<br><br>
Mit Schwellenwerte kannst du den Werd und/oder den Hintergrund der ganzen Zeile einfärben. Beachte beim erstellen die Reihenfolge. Sobald eine Prüfung zutrifft werden die restlichen ignoriert!
Das Objekt für die Schwellenwerte ist bei beiden das gleiche:
`[
{"comparator":"<=",
"value":2,
"color":"#ff0000",
"background":"#333333"},
{"comparator":"<=",
"value":2,
"color":"#ffff00"}
]`
<br>**comparator:** Gebe hier den Vergleichsoperator an (Zulässige Operatoren: ==, <=, >=, <, >, !=)
<br>**value:** Der Wert, bei dem der Zustand wahr ist.
<br>**color:** Textfarbe für den Wert.
<br>**background:** Hintergrundfarbe für die ganze Zeile.

<hr>

### Das Marquee Widget:

![Img](http://resources.inventwo.com/github/inventwo/new/Marquee.gif)

Ein ..
<hr>
