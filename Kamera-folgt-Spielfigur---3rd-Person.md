## Problem
Wie kann die Kamera dazu gebracht werden der Spielfigur zu folgen? Dabei soll eine 3rd Person Perspektive erreicht werden.
## Lösung
### Einfacher Weg
Kamera per Drag-n-Drop auf das Player-Objekt ziehen -> Kamera wird zum "Kind"-Objekt des Players.
### Resultat
Die Kamera bewegt sich nun relativ zum "Parent"-Objekt und führt im Spiel die gleichen Transformationen aus d.h. sie bewegt sich mit dem Spieler.
### Schwieriger Weg
