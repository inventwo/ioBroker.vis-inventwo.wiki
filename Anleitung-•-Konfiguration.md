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

Unsere Icons findet ihr unter dem folgendem Pfad:
<br>**/vis/widgets/vis-inventwo/icons/**
<br>_(Die Icons lassen sich im VIS Editor ganz einfach per von Schwarz auf Weiss umstellen)_

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Icons.png)

Unsere Backgrounds findet ihr unter dem folgendem Pfad:
<br>**/vis/widgets/vis-inventwo/background/**

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Backgrounds.png)

Eingegeben wird der Hintergrund in folgendem Stil:

**url("http://192.168.178.12:8082//vis/widgets/vis-inventwo/background/20.jpg**
<br>(IP und Port muss natürlich durch Eure Angaben ersetzt werden!)

![Icons](https://github.com/inventwo/ioBroker.vis-inventwo/blob/master/admin/Backgrounds2.png)

Viel Spaß mit unserem Design Adpater wünscht das Team von [inventwo](www.inventwo.com) (jkvarel & skvarel)