## Welcome to the soldiers-game wiki!

* Zum Schießen auf Ziel zielen. (Auto-Fire) Nach Tod des Ziels hört Auto-Fire auf zu schießen; wenn außerhalb der Reichweite wird nur "pausiert".

### Bewegung
* Weg-Kommando kann aus mehreren Wegpunkten bestehen
* Abbrechbare Wege
* Laufen beim Schießen - :question: werden sie langsamer?

### Wegfindung:
* Es gibt blockiertes Terrain, z.B. Fabriken, Wände oder Wasser (nur für Panzer).
* :question: Wie sieht der Default-Pathfinder-Algorithmus aus? A-star, verdummt (?). 
   * :question: Was tut der Pathfinder wenn Player mehrere Wegpunkte übergibt? Falls Spiel nicht rundenbasiert, muss Pathfinder immer den Spieler unterstützen (weil Player nicht den aktuellen Stand hat)
   * :question: Was tun wenn Ziel in blockiertem Terrain liegt?

### Fabriken:
* Produziert Sachen, Gegner weiß nicht was. Nur Restzeit ist bekannt.
  * Restzeit hängt von Anzahl der eroberten Flaggen ab? 

### Eroberung:
* Es gibt Gruppen an {Flagge, Gebäude*} die zusammen eingenommen werden.
* Flagge einnehmen, drauf laufen, Eroberung ist instant.
* Flagge wird eingenommen wenn Überschneidung zwischen Flagge und Einheit.
* [ ] :question: Was wenn mehrere gleichzeitig auf der Flagge sind?

### Einheiten:
* Roboter: Maschinengewehr, Granate, (??Bazooka, Sniper, Flammenwerfen)
* Panzer: Klein, Groß
* ?? Jeep
* Erstmal keine Einheiten zu Erobern (kein leerer Panzer).

### Schussgenauigkeit:
 * Wenn Zielen auf Position, dann Treffer "Pixelgenau" (Vorteil wenn Feind stehen bleibt/dort geht)
 * Wenn Zielen auf Einheit, dann Treffer mit zufälliger Genauigkeit (Nachteil wenn Feind stehen bleibt weil Positionsschuss Treffsicher, einfacher bei sich bewegende Ziele)
 * Treffsicherheit abhängig zu der Distanz. Eventuell Abhängigkeit zur Anzahl der vorherigen Treffer (Skill).
 * [ ] :question: Was wenn jemand im Weg steht?
 * Waffen haben ein Cooldown
 * Eventuell doch ermöglichen dass die Kugel jemanden trifft der vor dem Ziel steht?
 * Friendly fire?

### Schaden
 * Verschiedene Schadenmodelle? z.B. Granaten gut gegen Panzer, Maschinengewehr aber schwach --> JA
 * Alle Spiele sehen den Health aller anderen Figuren/Fahrzeuge.

### Geschwindigkeit, Reichweite der Munition
 * [ ] :question: Wenn zu schnell, kein Dodgen möglich. Auf einer "üblichen Schussweite" müssen mehrere "Game-Ticks" verstreichen.

### Wie groß ist die Einheit?
* Keine Kollision zwischen Einheiten
* Munition ist instant (nicht aber Granaten). 

### Spiel-Ende für Spieler
* Keine Einheiten und keine (produzierenden) Gebäude mehr vorhanden.

### Physiksimulation
* Die Simulation läuft in Tick-Längen von 100ms (=10 pro Sekunde), und wird in dieser Häufigkeit an alle Clients (Spieler + Observer) gesendet.