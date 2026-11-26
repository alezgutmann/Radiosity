*(Dieses Paper muss noch in LaTeX überführt werden)*

# Radiosity

## Abstract

Lokale Beleuchtungsmodelle, wie das Phong-Beleuchtungsmodell, berechnen die Farbe einer Fläche (oder eines Vertices) anhand des direkt einfallenden Lichts. Das von anderen Oberflächen diffus abgestrahlte/reflektierte Licht wird hierbei nicht beachtet, oder durch ein konstantes ambientes Licht bei der Berechnung der Farbe einer Fläche approximiert.[quelle vorlesung]

Radiosity ist ein Verfahren zur Berechnung eines globalen Beleuchtungsmodell, das an Stelle der Approximation eines konstanten ambienten Lichts genutzt werden kann, um die diffusen Reflexionen aller Flächen einer Szene zu berechnen. [quelle?] In der Praxis jedoch wird der ambiente Anteil bei lokaler Beleuchtung oft weggelassen. [quelle vorlesung] 

Diese Arbeit erklärt die mathematischen und physikalischen Grundlagen hinter Radiosity und erläutert Verfahren zur Berechnung/Lösung der Radiosity einer Szene. Dies geschieht anhand einer interaktiven Simulation.

## Einleitung

Betrachtet man einen weiß gestrichenen Raum, der nur durch ein Fenster beleuchtet wird, so sind auch die Wandbereiche, die kein direktes Sonnenlicht erhalten, keineswegs schwarz. Sie werden durch Licht erhellt, das zuvor von Boden, Decke und anderen Wänden reflektiert wurde. Steht eine rote Wand in der Nähe, nehmen benachbarte weiße Flächen einen leicht rötlichen Ton an – ein Effekt, der als *Color Bleeding* bezeichnet wird.

Radiosity gehört neben den strahlbasierten Verfahren wie Ray Tracing und Photon Mapping zu den globalen Beleuchtungsmodellen.

## physikalische Grundlagen

Das Verfahren Radiosity basiert auf Ideen aus dem thermal engineering [quelle=original paper], wo die abstrahlung von wärme zwischen körpern berechnet wird. eine annahme bei der berechnung der radiosity eines raumes ist also folglich, dass die flächen perfekt diffus reflektieren, was in der realität kaum der fall ist. dennoch müssen die abweichungen gering sein, da radiosity für die berechnung diffuser reflexionen sonst nicht eingesetzt würde [quelle? oder brauche ich keine weil es logisch ist]. Cornell usw. beweisen tatsächlich anhand einer in echt nachgebauten cornell box, dass das radiosity verfahren akkurat ist [quelle cornell original paper] [hier bilder von deren cornell box und im original nachgebaute box].

Vor Radiosity wurde das Prinzip zur Berechnung der Wärmeübertragung durch die Wärmestrahlung eines Körpers auf einen anderen Körper genutzt.

Radiosity basiert auf dem Prinzip physikalischen Prinzip der Radiance. 



## Verfahren zur Berechnung

### Optimierungen
- lightmap für eine szene einmal aufwändig berechnen und dann in texturen speichern


### Weitere Verfahren
neben der formfaktor berechnung gibt es noch (quelle: https://bowers.cornell.edu/cornell-box):
- Spherical Harmonics
- discontinuity meshing

## Simulation

## Diskussion
- Vergleich der unterschiedlichen Verfahren von Radiosity
- Vergleich zu Raytracing

### Vorteile

In lokalen Modellen hat selbst ein **Emissionslicht** normalerweise keinen Einfluss auf umliegende Objekte [VL 04b] – ein leuchtendes Objekt beleuchtet also seine Umgebung nicht.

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