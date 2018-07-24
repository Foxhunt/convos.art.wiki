# Raum
![wasd](https://i.imgur.com/vx0Rhrk.png)
### Beschreibung
Ort an dem sich Nutzer eine Leinwand teilen.

Ein Raum kann von jedem Benutzer erstellt oder betreten werden, dabei gibt es aktuell keine Beschränkungen.

Es können beliebig viele Nutzer in einem Raum sein.

Den Raum durch seinen Ersteller konfigurierbar zu machen wäre ein nächster Schritt.

Dabei könnten folgende Eigenschaften konfiguriert werden:
* Zugang (offen, privat, eingeladen)
* Physik (Schwerkraft)
* Individualisierung der Gäste

***

### Aufgabe

Stellt eine abgegrentzte Umgebung zur Verfügung in der sich mehreren Nutzern eine Leinwand teilen.

Der Raum soll Kollaboration fördern **um aus meinem Bild unser Bild zu machen**.

*** 

### Implementation
Durch den Einsatz von socket.io "rooms" werden Räume voneinander getrennt.