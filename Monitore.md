Diese Monitor Klasse speichert ermöglicht die Synchronisation zwischen zwei Patches, indem sie zwei Personenspeicher anbietet und zwei Überlappungs-Rectangles speichert.

Hierbei werden die entsprechenden Überlappungs-Rectangles vor Beginn der Simualtion von Rocket sequentiell in jeden Monitor geschrieben, und danach von Patches nur und ausschließlich gelesen, was uns erlaubt die dazugehörigen Getter und Setter nicht mit Locks versehen zu müssen.

Die PatchWait Klasse, die auch ein Monitor ist und von der ein jeder Patch ein eigenes Objekt hat, wird im unteren auch angesprochen.

**get/set Population**

Will ein Patch aus dem Monitor lesen beziehungsweise schreiben, überprüft er zunächst mit canRead/Write ob er das darf, wobei damit man schreiben darf jemand davor gelesen haben muss (außer beim ersten Mal), und damit man lesen darf jemand davor geschrieben haben muss. Für diese Abfrage nutzen wir zwei durch den impliziten Lock geschützte boolean Variabeln - eine für jedes Population Feld - die entsprechend beim Lesen/Schreiben modifiziert werden.

Darf der Patch nun lesen/schreiben, meldet er sich mit seiner id an (um Zugriff auf die korrekte Personenliste zu bekommen), wonach beim Lesen eine Liste aus aus dem Monitor Speicher raus geklonten Personen erstellt und returned wird, beziehungsweise beim Schreiben die dem Monitor übergebene Personen Liste Klon für Klon in den Monitor Speicher geschrieben wird.

Nachdem die Personen gelesen/geschrieben wurden, wird der entsprechende lokale Boolean Wert gesetzt (pop1Full/pop2Full) und die signalWrite()/signalRead() Methode des *anderen* Patches (also unseres Nachbarns) aufgerufen.

Dieser Aufruf wird über das Patch zu dem Patch-internem PatchWait'er weitergeleitet, wo ein notify() auf dem impliziten Lock des PatchWait Objektes ausgelöst wird. Dieses notify() weckt dabei unseren Nachbarn auf, falls er in seinem PatchWait am wait()'en war (weil irgendein canRead/canWrite false für ihn false ausgab).

Hierbei hat ein jedes PatchWait Objekt auch zwei lokale, durch seinen impliziten Lock geschützte Boolean Felder: canWriteB und canReadB. Diese dienen dazu um das Problem von verpassten notify()'s zu umgehen: Angenommen ein Patch will aus den Monitoren a und b lesen. a sagt dem Patch er kann nicht lesen, also liest er b, und genau zu dem Zeitpunkt wo er b liest kommt von a das notify(), dass a jetzt zum Lesen bereit wäre. Dieses geht (unserem Wissen nach) verloren, sodass wenn der Patch nach dem Lesen von b mit wait() warten geht, eine Deadlock Gefahr entsteht. Um diese zu vermeiden wird also der Eingang eines read/write Notify's von PatchWait in einem entsprechendem Boolean abgespeichert, das vor dem wait()'en gehen überprüft (und auf false zurückgesetzt) wird.