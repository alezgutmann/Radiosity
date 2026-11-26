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

Das Verfahren Radiosity basiert auf Ideen aus dem thermal engineering [quelle=original paper], wo die abstrahlung von wärme zwischen körpern berechnet wird. eine annahme bei der berechnung der radiosity eines raumes ist also folglich, dass die flächen perfekt diffus reflektieren, was in der realität kaum der fall ist. dennoch müssen die abweichungen gering sein, da radiosity für die berechnung diffuser reflexionen sonst nicht eingesetzt würde [quelle? oder brauche ich keine weil es logisch ist]. Cornell usw. beweisen tatsächlich anhand einer in echt nachgebauten cornell box, dass das radiosity verfahren akkurat ist [quelle cornell original paper] [hier bilder von deren cornell box und im original nachgebaute box] [hier gibt es 3 bilder auf seite 7 von https://www.realtimerendering.com/Cohen-Wallace_Radiosity_and_Realistic_Image_Synthesis.pdf].

Vor Radiosity wurde das Prinzip zur Berechnung der Wärmeübertragung durch die Wärmestrahlung eines Körpers auf einen anderen Körper genutzt.

Radiosity basiert auf dem Prinzip physikalischen Prinzip der Radiance. 

### 2.1 Radiometrische Größen

Um Licht als transportierte Energie zu beschreiben, reicht die Vorstellung eines einzelnen Strahls nicht aus; man benötigt die Lichtmenge, die eine Fläche durchquert, gemessen in Energie pro Fläche [VL 10]. Ausgehend vom **Strahlungsfluss** $\Phi = \mathrm{d}Q/\mathrm{d}t$ (in Watt) unterscheidet man zwei Flussdichten [VL 10]:

- **Irradiance** $E = \mathrm{d}\Phi / \mathrm{d}A$ – die pro Fläche *einfallende* Leistung,
- **Radiosity** $B = \mathrm{d}\Phi / \mathrm{d}A$ – die pro Fläche *abgegebene* Leistung (emittiert + reflektiert), jeweils in $\mathrm{W/m^2}$.

Die **Radiance** $L$ beschreibt zusätzlich die Richtungsabhängigkeit, also die Leistung pro projizierter Fläche und pro Raumwinkel ($\mathrm{W/(m^2\,sr)}$). Integriert man die ausgehende Radiance gewichtet mit dem Kosinus über die Hemisphäre, erhält man die Radiosity [VL 10]:

$$B = \int_{\Omega} L_o(P,\omega)\cos\theta \,\mathrm{d}\omega, \qquad \mathrm{d}\omega = \sin\theta\,\mathrm{d}\theta\,\mathrm{d}\varphi .$$

Berechnet wird für jede Fläche, oft auch Patch genannt, ihre Radiosity $B$.

### 2.2 Ideal diffuse Reflexion

Radiosity setzt voraus, dass alle Oberflächen **ideal diffus (lambertsch)** reflektieren. Bei diffuser Reflexion ist nur der Winkel zwischen Oberflächennormale und Lichtrichtung entscheidend, die Position des Betrachters spielt keine Rolle [VL 04b] [hier ein bild dazu]. Die einfallende Energie verteilt sich bei schrägem Einfall auf eine größere Fläche. Dies wird durch den Kosinusfaktor beschrieben [VL 04b] [hier ein bild dazu]. Für eine ideal diffuse Fläche ist die ausgehende Radiance in alle Richtungen gleich, und das Integral oben vereinfacht sich zu

$$B = \pi \, L_o .$$

[BRDF erklären]
Bi-directional Reflectance Distribution Functions (BRDF) 

Die zugehörige BRDF ist konstant: $f_r = \rho/\pi$, wobei $\rho \in [0,1]$ der **Reflexionsgrad** (*Albedo*) der Fläche ist. [wenn möglich hier bild zur erklärung der brdf] Diese BRDF erfüllt die drei Eigenschaften einer physikalisch plausiblen BRDF – Nicht-Negativität, Helmholtz-Reziprozität und Energieerhaltung [VL 10]. Genau hier liegt ein wichtiger Unterschied zum Phong-Modell: Phong lässt sich zwar als spezielle BRDF schreiben, verletzt aber die physikalischen Anforderungen – für lokale Beleuchtung unproblematisch, für globale Beleuchtung aber „sehr problematisch“ [VL 10], da sich bei Mehrfachreflexion Energie aufschaukeln könnte, also die reflektierte energie größer als 100% der hineingegebenen Energie wird.

### 2.3 Von der Rendergleichung zur Radiosity-Gleichung

Die **Rendergleichung** – 1986 von Kajiya sowie zeitgleich von Immel et al. eingeführt – beschreibt die im Gleichgewicht von einem Punkt ausgehende Radiance als Summe aus emittierter und reflektierter Radiance [3, 4].

$$L_v(\vec v) = L_e(\vec v) + \int_{\Omega} f_r(\vec l, \vec v)\, L_l(\vec l)\cos\theta_l \,\mathrm{d}\omega .$$

[formelzeichen bedeutung erklären + bild] [bild gibt es eins auf wikipedia was es so ein bisschen darstellt]

eine wichtige eigenschaft der rendergleichung ist, dass das licht, das von einem punkt ausgeht dem licht entspricht, das von anderen punkten auf diesen punkt einfällt. interessanterweise führt ein Lösungsansatz der Rendergleichung über Finite-Elemente-Methoden zum Radiosity-Algorithmus [4].

momentan steckt noch radiance in der gleichung, durch einsetzen der diffusen brdf wird radiance ungerichtet und so zu radiosity.

$$B(x) = E(x) + \rho(x) \int_{S} B(y)\, \frac{\cos\theta_x \cos\theta_y}{\pi\, r_{xy}^2}\, V(x,y)\,\mathrm{d}A_y .$$

Dabei ist $E(x)$ die Eigenemission, $r_{xy}$ der Abstand der Punkte, $\theta_x,\theta_y$ die Winkel zwischen Verbindungslinie und den jeweiligen Normalen und $V(x,y) \in \{0,1\}$ die Sichtbarkeit. Diese Gleichung ist der Ausgangspunkt der Radiosity-Methode.
[zur erklärung der gleichung bild generieren lassen]

## Verfahren zur Berechnung

### Optimierungen
- lightmap für eine szene einmal aufwändig berechnen und dann in texturen speichern


### Weitere Verfahren
neben der formfaktor berechnung gibt es noch (quelle: https://bowers.cornell.edu/cornell-box):
- Spherical Harmonics
- discontinuity meshing

## Simulation

- zwei flächen auswählbar und dann wird berechnung der radiosity zwischen denen über die verschiedenen verfahren gezeigt (hemispähre, hemicube, nusselt) und auch dass bei manchen verfahren keine okklusion möglich ist
- auch das shooting schritt für schritt zeigbar machen, und neben normaler radiosity berechnung anzeigen, um zu zeigen, dass das shooting schnell auch so aussieht wie das normale und so eigentlich eine steigerung des iterativen verfahren ist -> sieht man einen unterschied von stufe 3 jacobi iterativ vs stufe 3 shooting algorithmus? weil pro iterationsschritt müssen sie einmal über alle formafktoren/flächen gehen, sind also von gleicher komplexität, aber vielleicht sieht das eine schneller wie die globale lösung aus als das andere

## Diskussion
- Vergleich der unterschiedlichen Verfahren von Radiosity
- Vergleich zu Raytracing

### Vorteile

In lokalen Modellen hat selbst ein **Emissionslicht** normalerweise keinen Einfluss auf umliegende Objekte [VL 04b] – ein leuchtendes Objekt beleuchtet also seine Umgebung nicht.

### Nachteile

teilnehmende medien (rauch, nebel) in hier behandelten gleichungen noch nicht beachtet, aber dafür gibt es auch lösungen (siehe "spätere erweiterung [5]).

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
1. siehe discord
2. entwurf generieren lassen
3. simulation anhand dieses ersten entwurfs generieren lassen
4. ki entwurf durchgehen und interessante punkte nachgehen
5. eigenen entwurf in markdown schreiben mit plätzen wo bilder eingefügt werden sollen und in unwissenschaftlicher sprache zur schnelleren arbeit
6. ki nach bildern recherchieren lassen mit prompt:
7. simulation erweitern lassen mit neuen ideen zur veranschaulichung nun mit besserem verständnis welcher mathematischer teil wie erklärt werden kann
8. ki eigenes markdown paper ordentlich ausformulieren lassen-> dann vergleich der dateien und schauen ob die changes der KI auch die gelcieh semantik besitzen wie das umgangssprachliche vorher
9. ki das auf latex vorlage von ieee umsetzen lassen und schauen wie viele seiten es am ende werden
10. ggf. kürzen, wenn über 5 seiten
- pointless ohne auch selber die folien und das thema zu kennen 
- folien reingefüttert -> ki differenziert zwischen lokal un globalen beleuchtungsmodellen -> würde man ohne kenntnis der folien nicht verstehen