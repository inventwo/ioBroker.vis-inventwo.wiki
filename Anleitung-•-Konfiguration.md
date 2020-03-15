Beim installieren einer Adapter-Instanz werden drei Datenpunkte angelegt.

![Config](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Config.png)

![Datempunkte](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Data.png)

Diese Datenpunkte können im VIS Editor für die Farbangaben genutzt werden. Im Fall von der Instanz '0', kann der gewünschte Datenpunkt inkl. der geschweiften Klammer eingeben werden.
_(Solltest Du eine andere Instanznummer gewählt haben, muss die 0 natürlich gegen Deine Nummer ausgetauscht werden.)_

Beispiel für die Farben:
<br>**{vis-inventwo.0.CSS.Button}**
<br>**{vis-inventwo.0.CSS.Active}**
<br>**{vis-inventwo.0.CSS.Text}**

Für die gestreifeten Flächen, kann folgender Code in das Farbfeld eingetragen werden:
<br>**repeating-linear-gradient(-45deg, #333333 0px, #333333 15px, #393939 15px, #393939 30px, #333333 30px)**

![Button_CSS](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Button_CSS.png)

So lassen sich die Farben in der VIS auch per Blockly/JavaScript ändern. Zum Beispiel ein zeitabhängiger Farbwechsel

Beispiel für ein Blockly:

![Blockly](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Blockly.png)

Im Abschnitt 'CSS Font & Text' haben wir die Punkte 'color' und 'font-size' gesperrt _(da diese Einstellungen über 'CSS inventwo Button' vorgenommen werden)_. Alle anderen Einstellungen wie die Ausrichtung oder der Stil können aber weiter hier gemacht werden.

![CSS_Allgemein](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/CSS-text.png)

Hier findet ihr eine Übersicht über alle inkludierten Icons und Backgrounds: **->** [Icon-Set](https://inventwo.com/vis/) **<-**

Diese URL bitte nicht für die VIS verwenden!
Die Icons werden alle instaliert und sind unter folgendem Pfad zu finden:
<br>**/vis/widgets/vis-inventwo/set/icons/**
<br>_(Die Icons lassen sich im VIS Editor ganz einfach per Checkbox von Schwarz auf Weiss umstellen)_

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/icons.png)

Unsere Backgrounds findet ihr unter dem folgendem Pfad:
<br>**/vis/widgets/vis-inventwo/set/backgrounds/**

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/backgrounds.png)

Eingegeben wird der Hintergrund in folgendem Stil:

**url("/vis/widgets/vis-inventwo/set/backgrounds/41.jpg")**

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/BackgroundUrl.png)

Viel Spaß mit unserem Design Adpater wünscht das Team von [inventwo](https://inventwo.com) (jkvarel & skvarel)