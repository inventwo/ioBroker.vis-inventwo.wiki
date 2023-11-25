![Multi](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/162e50c7-4ce7-4527-b600-005b38045a16)

Mit dem Widget kannst du Datenpunkte schalten, durch Views schalten oder einfach nur Text, Bilder und/oder Werte anzeigen

![preview_universal_widget](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/1a854f4b-e229-4344-9f41-a686829c0444)

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung
<br> **Widget Typ:** Verhalten des Widgets (Switch, State, Navigation, Background, Wert erhöhen oder verringern View in PopUp, HTTP)
<br> **Objekt ID:** Pfad des Datenpunktes
<br> **Typ:** Typ des Datenpunktwertes (boolean oder string)
<br> **Vergleichsoperator:** Ob Wert gleich, größer, kleiner sein muss, damit das Widget den Wahr-Zustand erhält
<br> **Wert falsch/wahr:** Werte die zum Schalten des Datenpunktes und zum Prüfen des Zustands genutzt werden
<br> **Beschriftung falsch:** Text der beim Zustand falsch angezeigt wird
<br> **Bild falsch:** Bild das beim Zustand falsch angezeigt wird
<br> **Anzahl Zustände:** Anzahl der Zustände die zu prüfen sind

### Zustand[0, 1, 2, ...]

>**Prüfe auf:** Auswahl ob auf Datenpunkt oder View geprüft werden soll (Standard ist abhängig vom Widget Typ. Bei Navigation und ViewInPopUp wird auf die View geprüft, bei den anderen auf einen Wert eines Datenpunktes.)
<br>**Objekt ID:** Pfad des Datenpunktes auf dessen Wert geprüft werden soll
<br> **Vergleichsoperator:** Ob Wert gleich, größer, kleiner sein muss, damit das Widget den Wahr-Zustand erhält
<br>**Wert:** Wert der angibt, dass der Zustand wahr ist
<br>**View:** View die angibt, dass der Zustand wahr ist
<br>**Beschriftung wahr:** Beschriftung, die bei Zustand wahr angezeigt wird

**Hintergrund:**
> **Hintergrund Aktiv:** Hintergrundfarbe des Widgets bei Zustand wahr

**Text:**
> **Farbe Aktiv:** Textfarbe bei Zustand wahr

**Schatten außen**
> **Farbe Aktiv:** Farbe des Schattens bei Zustand wahr

**Schatten innen**
> **Farbe Aktiv:** Farbe des Schattens bei Zustand wahr

**Schatten Text**
> **Farbe Aktiv:** Farbe des Schattens bei Zustand wahr

**Umrandungen**
> **Farbe Aktiv:** Farbe für die Umrandung bei Zustand wahr

**Bild**
> **Bild wahr:** Bild das beim Zustand wahrangezeigt wird
<br> **Bild wahr Blinkintervall:** Bild wahr blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br> **Farbe wahr:** Bild einfärben (**HEX-Code** notwendig!)
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wunschfarbe passt.)_
<br> **Farbe invertieren:** Kehrt die Farbe des Bildes um. _Wenn weiße Icons gewünscht sind und diese schwarz sind empfehlen wir diesen Haken zu setzen und keine Farbe anzugeben für besser Performance_


### CSS inventwo Widget

**Hintergrund**

> **Farbe:** Hintergrundfarbe des Widgets
<br> **Farbe Hover:** Hintergrundfarbe wenn Cursor über dem Widgets ist (funktioniert nicht auf mobilen Geräten)
<br> **Transparenz:** Transparenz des Hintergrunds sowie Schatten, sofern eingestellt

**Ecken**

> **Abrundungen:** Rundung der jeweiligen Ecke des Widgets

**Inhalt**

> **Stil:** Ausrichtung des Inhalts (horizontal/vertikal)
<br> **Ausrichtung:** Ausrichtung zwischen den Inhaltselementen (Anfang/Mitte/Ende des Widgets, Platz dazwischen)
<br>**Reihenfolge:** Text vor oder nach Bild oder anderem Element
<br>**Inhalt Transparenz:** Transparenz des Inhalts
<br>**Inhalts Typ:** Auswahl zwischen Bild Uhr analog oder digital und HTML/Text. [Weiter Informationen](https://github.com/inventwo/ioBroker.vis-inventwo/wiki/Universal-&-Multi-Widget-Inhaltstypen)

**Text**

> **Farbe:** Textfarbe
<br> **Farbe Aktiv:** Textfarbe bei Zustand wahr
<br> **Größe.** Schriftgröße in px
<br> **Position:** Ausrichtung der Textes. Anfang - Mitte - Ende, innerhalb des Widgets
<br> **Textdekoration:** Text unterstreichen, durchstreichen oder Linie über dem Text
<br> **Abstände:** Freies verschieben des Textes

**Bild**

> **Größe:** Bildgröße in px
<br> **Position:** Ausrichtung des Bildes/Icons. Anfang - Mitte - Ende, innerhalb des Widgets
<br> **Abstände:** Freies verschieben des Bildes
<br> **Drehung:** Bild drehen
<br> **Spiegeln:** Horizontales Spiegeln des Bildes.
<br> **Blinkintervall falsch:** Bild bei falsch blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br> **Farbe falsch:** Bild einfärben (**HEX-Code** notwendig!)
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wunschfarbe passt.)_
<br> **Farbe invertieren:** Kehrt die Farbe des Bildes um. _Wenn weiße Icons gewünscht sind und diese schwarz sind empfehlen wir diesen Haken zu setzen und keine Farbe anzugeben für besser Performance_

**Schatten außen**

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Härte des Schattens. Je höher, desto weicher
<br>**Größe:** Größe des Schattens in px
<br>**Farbe:** Farbe des Schattens
<br> **Farbe Hover:** Farbe wenn Cursor über dem Widgets ist (funktioniert nicht auf mobilen Geräten)

**Schatten innen**

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Härte des Schattens. Je höher, desto weicher
<br>**Größe:** Größe des Schattens in px
<br>**Farbe:** Farbe des Schattens
<br> **Farbe Hover:** Farbe wenn Cursor über dem Widgets ist (funktioniert nicht auf mobilen Geräten)

**Schatten Text**

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Härte des Schattens. Je höher, desto weicher
<br>**Farbe:** Farbe des Schattens

**Umrandungen**

> **Breite:** Stärke der Umrandung in px
<br> **Stil:** Stil der Umrandung. Solid - Dotted - Groove u.v.m
<br> **Farbe:** Farbe der Umrandung.
<br> **Farbe Aktiv:** Farbe für die Umrandung bei Zustand wahr
<br> **Farbe Hover:** Farbe wenn Cursor über dem Widgets ist (funktioniert nicht auf mobilen Geräten)

***

Zum nächsten Widget: [Simple Slider](https://github.com/inventwo/ioBroker.vis-inventwo/wiki/Simple-Slider)