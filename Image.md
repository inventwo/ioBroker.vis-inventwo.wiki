![Image](https://github.com/inventwo/ioBroker.vis-inventwo/assets/35769746/7bab8404-0c2a-4fd1-96c7-f56cb43f38da)


Mit dem Widget kannst du ein Bild in Abhängigkeit eines Datenpunktes anzeigen.

### Allgemein

> **Anleitung:** Über den Link kommt ihr jederzeit, aus dem VIS Editor zu dieser Anleitung
<br> **Objekt ID:** Pfad des Datenpunktes
<br> **Wert:** Wert bei dem das Widget den Zustand wahr erhält
<br> **Bild falsch/wahr:** Bild das beim jeweiligen Zustand angezeigt wird

### CSS inventwo Widget

**Ecken**

> **Abrundungen:** Rundung der jeweiligen Ecke des Widgets

**Bild**

> **Drehung:** Bild drehen
<br> **Spiegeln:** Horizontales Spiegeln des Bildes.
<br> **Blinkintervall falsch/wahr:** Bild bei falsch oder wahr blinken lassen. Eingabe in Millisekunden ohne Einheit.
<br> **Farbe falsch/wahr:** Bild einfärben (**HEX-Code** notwendig!)
<br>_(Da wir mit einem CSS Filter für Einfärbung arbeiten, gibt es die besten Ergebnisse, wenn das Icon in Schwarz vorliegt. Sollte dein Icon eine andere Ausgangsfarbe haben und die Einfärbung nicht passend aussehen, kannst Du einfach noch mal in das Farbfeld klicken und 'Enter' drücken ... so oft, bis die Wunschfarbe passt.)_
<br> **Farbe invertieren:** Kehrt die Farbe des Bildes um. _Wenn weiße Icons gewünscht sind und diese schwarz sind empfehlen wir diesen Haken zu setzen und keine Farbe anzugeben für besser Performance_
<br> **Art der Skalierung:** Bild Füllen, Wiederholen/Kacheln oder ohne einfach nur normal anzeigen 
<br> **Kachelgröße:** Wenn Art der Skalierung "Wiederholen" ist, Größe der einzelnen Bilder

**Schatten außen**

> **X Y Versatz:** Der Verstaz zum Rand des Widgets in px
<br>**Blur:** Härte des Schattens. Je höher, desto weicher
<br>**Größe:** Größe des Schattens in px
<br>**Farbe:** Farbe des Schattens
<br> **Farbe Aktiv:** Farbe des Schattens bei Zustand wahr
<br> **Farbe Hover:** Farbe wenn Cursor über dem Widgets ist (funktioniert nicht auf mobilen Geräten)

***

Zum nächsten Widget: [JSON Table](https://github.com/inventwo/ioBroker.vis-inventwo/wiki/JSON-Table)