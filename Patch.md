Diese Klasse berechnet die Simulation für den ihr zugeschriebenen Teil der Karte (ihr Patch-Rectangle), führt die Synchronisation mit anderen Patches über [Monitore](Monitore) durch, und sammelt lokal die Statistiken und (gegebenenfalls) Traces zu ihrem Zuständigkeitsbereich.

**Initialisierung**

Zunächst befüllt ein Patch sein lokalen Personenspeicher mit den Personen die sich in seinem Patch-Rectangle Bereich befinden, indem die entsprechenden Personen aus der globalen Personenliste raus klont (siehe [Rocket](Rocket)).

Zusätzlich initialisiert der Patch sein lokalen Statistikspeicher, und erstellt die initialen Statistik und Trace Einträge mit Methoden die äquivalent zu denen in Slug sind.

**Ticks**

Ist die Initialisierung abgeschlossen, synchronisiert der Patch einmal mit seinen Padding-Nachbarn um die eigenen Paddings zu befüllen, und führt hiernach auf jeder der Personen in seinem lokalen Personenspeicher ihre Tick Methode aus. Hiernach wird der Infektionsausbreitungs-Algorithmus ausgeführt, der ohne semantische Änderungen von Slug übernommen wurde, und die Statistik und TraceEntryId Listen erweitert.

**Synchronisation**

Eines der Argumente die ein jeder Patch von Rocket erhält ist die Anzahl an erlaubten Ticks (allowedTicks) bis die nächste Synchronisation stattfinden muss, wegen der sich in den Paddings ausbreitender Uncertainty. Die Abfrage, ob gerade wieder die Zeit zum synchronisieren ist, geschieht hier am Anfang jedes Ticks mithilfe von allowedTicksCounter.

Muss eine Synchronisation ausgeführt werden, löscht die synchronize() Methode zunächst all die Personen aus dem lokalen Personenspeicher, die sich gerade in den Paddings (und somit in den Zuständigkeitsbereichen anderer Patch-Threads) befinden, und erstellt die Felder monitorsWritten und monitorsWrittenCount. Hierbei dient das erstere dazu, um sich zu speichern, in welche von unseren Monitoren wir bei dieser Synchronisation schon geschrieben haben und in welche wir noch schreiben müssen, und das zweite zum sicherstellen, dass wir so lange dort loop'en, bis alle unsere Monitore beschrieben wurden.

Wurde in ein Monitor noch nicht geschrieben, fragen wir ihn mit canWrite ob wir bereits in ihn schreiben dürfen - also ob, falls wir da schonmal was geschrieben haben, ob unser Nachbar das bereits ausgelesen hat. Ist das der Fall, lesen wir zunächst aus diesem das Überlappungs-Areal zwischen unserem Patch-Rectangle und dem enstprechendem Padding des Nachbarns aus, erstellen eine Liste mit den Personen aus unserem lokalen Personenspeicher die sich in dieser Überlappung befinden, und übergeben diese Liste dem Monitor, der dann von jeder Person ein Klon erstellt und ihn abspeichert (bis unser Nachbar Zeit hat diese zu lesen). Anschließend wird die entsprechende Stelle im monitorsWritten Array auf true gesetzt und der monitorsWrittenCounter um eins hochgezählt.

Sind wir alle Monitore in der for-Schleife durchgegangen, aber haben in manche nicht geschrieben (da irgendein Monitor zur Zeit nicht bereit war Personen aufzunehmen), warten wir in unserer Hilfsklasse PatchWait mit einem wait() Aufruf. Dort warten wir so lange, bis ein notify() kommt, wonach wir unsere Monitore nochmal durchgehen und versuchen den zu befüllen, der vorhin nicht bereit war (ist er immernoch nicht bereit werden wir natürlich wieder in PatchWait warten).

Mehr zu den notify()'s steht hierbei auf der [Monitor Seite](Monitore).

Haben wir nun alle Monitore beschrieben, versuchen wir von ihnen zu lesen, wobei das Prinzip bezüglich Array, Counter, und warten in PatchWait 1:1 äquivalent ist. Das tatsächliche Einlesen passiert indem wir die Personen, die uns ein Monitor gibt, zu unserem lokalen Personenspeicher hinzufügen und anschließend, nachdem wir von allen Monitoren gelesen haben, sortieren.