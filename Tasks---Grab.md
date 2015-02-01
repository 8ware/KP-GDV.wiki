# Grab the Ball

Wir verwenden aktuell den Linksklick zum bewegen des Arms. Das sollte so bleiben, zumindest bis wir fertig sind.
Also nehmen wir am besten den Rechtsklick zum greifen (und hinlegen?) und den Linksklick zum rumfahren.

ZIEL: Ball aufheben und an anderer Stelle wieder ablegen.

Schrittfolge aufnehmen:

1. Nach Rechtsklick über das Objekt navigieren. (in kartesischem Koordinatensystem) (Von Kinect validieren lassen, dass ein Object (Ball) an der Stelle liegt)

2. Finger weit öffnen, Handrotation nachjustieren (von oben greifen)

3. Sehr langsam mit virtueller Joysticksteuerung nach unten fahren, bis die Höhe stimmt. Die Höhe stimmt, wenn die Handposition <= Höhe des Klicks+eventueller Offset gilt.

4. Finger schließen.

5. nach oben fahren und hoffen, dass das Objekt tatsächlich gegriffen wurde.

Schrittfolge ablegen:

1. Rechtsklicken auf eine Position (Hand der Person die den Ball nimmt/ Tischplatte)

2. Jaco fährt über diese Position, erst Z Wert, dann den Rest, damit der Arm möglichst nicht durch die Hand fährt... oder wir bauen noch eine Dynamische Deadzone, damit die Hand nicht getroffen wird.

3. Nun, da Jaco nur wenige Zentimeter über dem Ziel ist lässt er den Ball fallen -> Finger öffnen