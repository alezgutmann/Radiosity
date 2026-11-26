*(Dieses Paper muss noch in LaTeX überführt werden)*

# Radiosity

## Abstract

Lokale Beleuchtungsmodelle, wie das Phong-Beleuchtungsmodell, berechnen die Farbe einer Fläche (oder eines Vertices) anhand des direkt einfallenden Lichts. Das von anderen Oberflächen diffus abgestrahlte/reflektierte Licht wird hierbei nicht beachtet, oder durch ein konstantes ambientes Licht bei der Berechnung der Farbe einer Fläche approximiert.

Radiosity ist ein globales Beleuchtungsmodell, das an Stelle der Approximation eines konstanten ambienten Lichts genutzt werden kann, um die diffusen Reflexionen aller Flächen einer Szene exakt zu berechnen. 

Diese Arbeit erklärt die mathematischen und physikalischen Grundlagen hinter Radiosity und erläutert Verfahren zur Berechnung/Lösung der Radiosity einer Szene und deren Vor- und Nachteile. Dies geschieht anhand einer interaktiven Simulation.

## Einleitung

## physikalische Grundlagen

## Verfahren zur Berechnung

### Optimierungen
- lightmap für eine szene einmal aufwändig berechnen und dann in texturen speichern

## Simulation

## Diskussion
- Vergleich der unterschiedlichen Verfahren von Radiosity
- Vergleich zu Raytracing

### Vorteile

### Nachteile

## Klausuraufgaben
1. Konvergiert das iterative Verfahren bei der Berechnung von Radiosity zu ... . In anderen Worten: ist die iterative Berechnung von Radiosity ein Greedy-Algorithmus?
   
   Lösung: Ja die iterative Lösung des Gleichungssystems konvergiert zur globalen Lösung des Gleichungssystems.

2. Welche der folgenden Aussagen ist/sind korrekt:
   1. Radiosity muss pro Frame neu berechnet werden
   2. Radiosity muss bei jeder Bewegung der Kamera in einer Szene neu berechnet werden
   3. Radiosity muss bei jeder Veränderung der Szene neu berechnet werden
   4. Radiosity muss für eine starre Szene nur einmal berechnet werden

   Lösung: 3 und 4 sind korrekt

3. Unter welcher Voraussetzung lohnt es sich die Radiosity einer Szene in einer lightmap zu speichern und der Szene als "Textur" mitzugeben?

    Lösung: Es lohnt sich nur, wenn die Szene sich später nicht mehr verändert, da die Berechnungen sonst wiederholt werden müssten.
## KI-Nutzung
- pointless ohne auch selber die folien und das thema zu kennen 
- folien reingefüttert -> ki differenziert zwischen lokal un globalen beleuchtungsmodellen -> würde man ohne kenntnis der folien nicht verstehen