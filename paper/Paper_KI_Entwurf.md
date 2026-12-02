# Radiosity – Licht, das von Wänden zurückkommt

*Entwurf für die wissenschaftliche Kurzausarbeitung (max. 5 Seiten Haupttext) · Startpunkt für die spätere LaTeX-Fassung*

> **Hinweise zur Nutzung dieses Entwurfs**
> - Jeder Abschnitt besteht aus **Fließtext** (als Rohfassung für das Paper), einer Liste **„Zum Vertiefen“** und den **Quellen** des Abschnitts.
> - Querverweise auf die Vorlesungsfolien sind als **[VL xx]** markiert (Block-Berlitz, *Computergrafik*, SoSe 2026).
> - Formeln sind bereits in LaTeX-Syntax notiert (`$...$`), damit sie direkt übernommen werden können.
> - Die Gliederung folgt den Vorgaben: *Problemstellung → fachliche Grundlagen → Funktionsweise der Simulation → Ergebnisse → KI-Einsatz*. Abschnitte zur Simulation sind als Platzhalter angelegt, weil sie von der Umsetzung eurer Gruppe abhängen.
> - Der Entwurf ist bewusst etwas länger als 5 Seiten. Grobes Seitenbudget: Einleitung 0,5 · Grundlagen 1,5 · Methode 1,5 · Simulation 0,75 · Ergebnisse/Diskussion 0,5 · Fazit 0,25.

---

## Abstract

Lokale Beleuchtungsmodelle wie das Phong-Modell berechnen die Farbe eines Oberflächenpunkts ausschließlich aus dem direkt einfallenden Licht der Lichtquellen. Das Licht, das von anderen Oberflächen reflektiert wird, fehlt und wird üblicherweise durch einen konstanten ambienten Term ersetzt. Radiosity ist eine Methode der globalen Beleuchtung, die genau diesen Energieaustausch zwischen diffus reflektierenden Flächen physikalisch begründet berechnet. Dazu wird die Szene in kleine Flächenstücke (*Patches*) zerlegt; die geometrische Kopplung zweier Patches wird durch sogenannte *Formfaktoren* beschrieben, und das Gleichgewicht der Lichtenergie ergibt ein lineares Gleichungssystem. Diese Arbeit leitet die Radiosity-Gleichung aus der Rendergleichung her, erläutert Formfaktoren und Lösungsverfahren (Gauß-Seidel, Progressive Refinement), stellt eine interaktive Processing-Simulation vor und diskutiert Stärken, Grenzen und heutige Anwendungen des Verfahrens.

**Zum Vertiefen**
- Abstract erst ganz am Ende final schreiben – dann ist klar, welche Ergebnisse die Simulation tatsächlich zeigt.
- Kernaussage für den Science-Slam und das Paper abstimmen (z. B. „Jede Iteration ist ein weiterer Lichtabpraller“).

---

## 1 Einleitung und Problemstellung

Betrachtet man einen weiß gestrichenen Raum, der nur durch ein Fenster beleuchtet wird, so sind auch die Wandbereiche, die kein direktes Sonnenlicht erhalten, keineswegs schwarz. Sie werden durch Licht erhellt, das zuvor von Boden, Decke und anderen Wänden reflektiert wurde. Steht eine rote Wand in der Nähe, nehmen benachbarte weiße Flächen einen leicht rötlichen Ton an – ein Effekt, der als *Color Bleeding* bezeichnet wird.

Die in der Vorlesung behandelten **lokalen Beleuchtungsmodelle** berücksichtigen in der Regel nur die direkte Beleuchtung, aber keine Mehrfachreflexionen und kein indirektes Licht [VL 04a]. Das Phong-Modell kombiniert ambientes, diffuses und spekulares Licht [VL 04b]. Der ambiente Anteil ist dabei eine Notlösung: Ambientes Licht hat weder Position noch Richtung und hellt Schattenbereiche auf, ohne zusätzliche Struktur zu zeigen [VL 04b]. Lichtkünstler lehnen ihn deshalb häufig ab – Birn empfiehlt sinngemäß, ambientes Licht wenn möglich ganz auf Schwarz zu setzen und Struktur stattdessen über zusätzliche Lichtquellen zu erzeugen [VL 04a]. Ebenso bemerkenswert: In lokalen Modellen hat selbst ein **Emissionslicht** normalerweise keinen Einfluss auf umliegende Objekte [VL 04b] – ein leuchtendes Objekt beleuchtet also seine Umgebung nicht.

**Globale Beleuchtungsmodelle** dagegen lassen Licht mit mehreren Objekten interagieren, sind dafür aber meist sehr rechenaufwendig [VL 04a]. Neben strahlbasierten Verfahren wie Raytracing und Photon Mapping [VL 04a] ist **Radiosity** der klassische Vertreter dieser Klasse. Das Verfahren wurde 1984 von Goral, Torrance, Greenberg und Battaile an der Cornell University in die Computergrafik eingeführt; es basiert auf Methoden der Wärmeübertragung (*thermal engineering*) und erfasst sowohl ausgedehnte, diffuse Lichtquellen als auch Color-Bleeding-Effekte [1].

**Problemstellung dieser Arbeit:** Wie lässt sich der Lichtaustausch zwischen diffusen Oberflächen physikalisch korrekt, aber berechenbar modellieren – und wie kann man die Funktionsweise dieses Verfahrens in einer interaktiven Simulation sichtbar machen?

**Zum Vertiefen**
- Einstiegsbeispiel für Paper *und* Slam: Cornell Box (rot/grün) – mit und ohne indirektes Licht im Vergleich. Die Cornell Box stammt genau aus dem Radiosity-Paper von 1984 [2].
- Kontrast „ambientes Licht vs. Radiosity“: Radiosity ersetzt den willkürlichen Konstantwert durch eine physikalisch berechnete Größe. Spannend: Cohen et al. führen beim Progressive Refinement selbst wieder einen „ambienten Term“ ein, aber nur zur Anzeige von Zwischenständen [5, 6].
- Kontrast „Emissionslicht“: In [VL 04b] beleuchtet ein emittierendes Objekt seine Umgebung nicht – in Radiosity ist *jede* Lichtquelle einfach ein Patch mit $E_i > 0$, also automatisch eine Flächenlichtquelle („Area Light“, [VL 04a]).
- Historische Wurzel in der Wärmestrahlung (Strahlungsaustausch in Öfen, Satelliten) – unabhängig davon entwickelten auch Nishita und Nakamae (1985) ähnliche Verfahren [7].

**Quellen (Abschnitt 1)**
- [1] C. M. Goral, K. E. Torrance, D. P. Greenberg, B. Battaile: *Modeling the Interaction of Light Between Diffuse Surfaces.* ACM SIGGRAPH Computer Graphics 18(3), S. 213–222, 1984. DOI: 10.1145/964965.808601
- [2] Cornell University Program of Computer Graphics: *History of the Cornell Box.* https://www.graphics.cornell.edu/online/box/history.html
- [7] H. E. Rushmeier, K. E. Torrance: *Extending the Radiosity Method to Include Specularly Reflecting and Translucent Materials.* ACM Transactions on Graphics 9(1), 1990.
- [VL 04a] Block-Berlitz: *Einführung in lokale Lichtquellenmodelle* (globale vs. lokale Methoden, Photon Mapping, Birn-Zitat, Area Lights).
- [VL 04b] Block-Berlitz: *Elementare Beleuchtungsmodelle* (ambientes Licht, Lambert, Emissionslicht, Phong).

---

## 2 Physikalische Grundlagen

### 2.1 Radiometrische Größen

Um Licht als transportierte Energie zu beschreiben, reicht die Vorstellung eines einzelnen Strahls nicht aus; man benötigt die Lichtmenge, die eine Fläche durchquert, gemessen in Energie pro Fläche [VL 10]. Ausgehend vom **Strahlungsfluss** $\Phi = \mathrm{d}Q/\mathrm{d}t$ (in Watt) unterscheidet man zwei Flussdichten [VL 10]:

- **Irradiance** $E = \mathrm{d}\Phi / \mathrm{d}A$ – die pro Fläche *einfallende* Leistung,
- **Radiosity** $B = \mathrm{d}\Phi / \mathrm{d}A$ – die pro Fläche *abgegebene* Leistung (emittiert + reflektiert), jeweils in $\mathrm{W/m^2}$.

Die **Radiance** $L$ beschreibt zusätzlich die Richtungsabhängigkeit, also die Leistung pro projizierter Fläche und pro Raumwinkel ($\mathrm{W/(m^2\,sr)}$). Integriert man die ausgehende Radiance gewichtet mit dem Kosinus über die Hemisphäre, erhält man die Radiosity [VL 10]:

$$B = \int_{\Omega} L_o(P,\omega)\cos\theta \,\mathrm{d}\omega, \qquad \mathrm{d}\omega = \sin\theta\,\mathrm{d}\theta\,\mathrm{d}\varphi .$$

Der Name des Verfahrens ist also wörtlich zu nehmen: Berechnet wird für jede Fläche ihre Radiosity $B$.

### 2.2 Ideal diffuse Reflexion

Radiosity setzt voraus, dass alle Oberflächen **ideal diffus (lambertsch)** reflektieren. Bei diffuser Reflexion ist nur der Winkel zwischen Oberflächennormale und Lichtrichtung entscheidend, die Position des Betrachters spielt keine Rolle [VL 04b]; die einfallende Energie verteilt sich bei schrägem Einfall auf eine größere Fläche, was durch den Kosinusfaktor beschrieben wird [VL 04b]. Für eine ideal diffuse Fläche ist die ausgehende Radiance in alle Richtungen gleich, und das Integral oben vereinfacht sich zu

$$B = \pi \, L_o .$$

Die zugehörige BRDF ist konstant: $f_r = \rho/\pi$, wobei $\rho \in [0,1]$ der **Reflexionsgrad** (*Albedo*) der Fläche ist. Diese BRDF erfüllt die drei Eigenschaften einer physikalisch plausiblen BRDF – Nicht-Negativität, Helmholtz-Reziprozität und Energieerhaltung [VL 10]. Genau hier liegt ein wichtiger Unterschied zum Phong-Modell: Phong lässt sich zwar als spezielle BRDF schreiben, verletzt aber die physikalischen Anforderungen – für lokale Beleuchtung unproblematisch, für globale Beleuchtung aber „sehr problematisch“ [VL 10], da sich bei Mehrfachreflexion Energie aufschaukeln könnte.

### 2.3 Von der Rendergleichung zur Radiosity-Gleichung

Die **Rendergleichung** – 1986 von Kajiya sowie zeitgleich von Immel et al. eingeführt – beschreibt die im Gleichgewicht von einem Punkt ausgehende Radiance als Summe aus emittierter und reflektierter Radiance [3, 4]. In der Notation der Vorlesung [VL 10]:

$$L_v(\vec v) = L_e(\vec v) + \int_{\Omega} f_r(\vec l, \vec v)\, L_l(\vec l)\cos\theta_l \,\mathrm{d}\omega .$$

Das Entscheidende für globale Beleuchtung: Das einfallende Licht $L_l$ an einem Punkt ist das *ausgehende* Licht eines anderen Punktes. Die gesuchte Größe steht damit auf beiden Seiten der Gleichung – es handelt sich um eine Integralgleichung. Kajiya selbst merkt an, dass seine Gleichung ganz im Geiste der Radiosity-Gleichung steht, da beide Energieflüsse zwischen Oberflächenpunkten bilanzieren [3]. Ein Lösungsansatz der Rendergleichung über Finite-Elemente-Methoden führt direkt zum Radiosity-Algorithmus [4].

Setzt man die diffuse BRDF $f_r = \rho/\pi$ ein, wird die Gleichung richtungsunabhängig, und man kann sie statt mit Radiance mit Radiosity formulieren:

$$B(x) = E(x) + \rho(x) \int_{S} B(y)\, \frac{\cos\theta_x \cos\theta_y}{\pi\, r_{xy}^2}\, V(x,y)\,\mathrm{d}A_y .$$

Dabei ist $E(x)$ die Eigenemission, $r_{xy}$ der Abstand der Punkte, $\theta_x,\theta_y$ die Winkel zwischen Verbindungslinie und den jeweiligen Normalen und $V(x,y) \in \{0,1\}$ die Sichtbarkeit. Diese Gleichung ist der Ausgangspunkt der Radiosity-Methode.

**Zum Vertiefen**
- Begriffsklärung lohnt sich im Paper: *Radiosity* ist sowohl die physikalische Größe $B$ als auch der Name des Verfahrens. Die Vorlesung übersetzt $B$ als „Strahlungsdichte für ausgehendes Licht“ [VL 10].
- Herleitung $B = \pi L$: Integral $\int_\Omega \cos\theta\,\mathrm{d}\omega = \int_0^{2\pi}\!\int_0^{\pi/2}\cos\theta\sin\theta\,\mathrm{d}\theta\,\mathrm{d}\varphi = \pi$ – schöne kurze Rechnung, die direkt an Raumwinkel und Polarkoordinaten aus [VL 10] anknüpft (gute Klausuraufgabe!).
- Kontinuierliche vs. diskrete Rendergleichung [VL 10]: Die Vorlesung ersetzt das Integral für endlich viele Punktlichtquellen durch eine Summe. Radiosity diskretisiert dagegen die *Flächen* der Szene – jede Fläche wird zur Lichtquelle.
- Warum Phong in globaler Beleuchtung problematisch ist: Energieerhaltung prüfen (Aufgabe aus [VL 10]).
- Annahme „Lichttransport im Vakuum“ – Lichtinteraktion nur an Oberflächen [VL 03, Folie „Sichtbares Licht“]; Radiosity mit teilnehmenden Medien (Nebel, Rauch) ist eine spätere Erweiterung [5].

**Quellen (Abschnitt 2)**
- [3] J. T. Kajiya: *The Rendering Equation.* ACM SIGGRAPH Computer Graphics 20(4), S. 143–150, 1986.
- [4] Wikipedia: *Rendering equation.* https://en.wikipedia.org/wiki/Rendering_equation (für Überblick; im Paper besser Primärquellen [3] und Immel et al. 1986 zitieren)
- [5] M. F. Cohen, J. R. Wallace: *Radiosity and Realistic Image Synthesis.* Academic Press, 1993. **Seit 2023 frei verfügbar (CC BY 4.0):** https://www.realtimerendering.com/Cohen-Wallace_Radiosity_and_Realistic_Image_Synthesis.pdf
- [VL 10] Block-Berlitz: *Die Suche nach dem heiligen Gral* (Radiometrie, Irradiance/Radiosity, Raumwinkel, Rendergleichung, BRDF-Eigenschaften, Phong vs. BRDF).
- [VL 04b] Block-Berlitz: *Elementare Beleuchtungsmodelle* (Lambert-Reflexion, Kosinus und Energieverteilung).

---

## 3 Die Radiosity-Methode

### 3.1 Diskretisierung in Patches

Die kontinuierliche Gleichung ist nicht geschlossen lösbar (quelle?). Daher wird die Szene in $n$ kleine, ebene Flächenstücke (**Patches**) zerlegt, auf denen Radiosity und Reflexionsgrad jeweils als konstant angenommen werden. Für jedes Patch $i$ mit Fläche $A_i$ gilt dann die **diskrete Radiosity-Gleichung**:

$$B_i = E_i + \rho_i \sum_{j=1}^{n} F_{ij}\, B_j \qquad (i = 1,\dots,n).$$

(quelle?)

In Worten: Was ein Patch abstrahlt, ist das, was es selbst emittiert, plus der reflektierte Anteil dessen, was von allen anderen Patches bei ihm ankommt. Lichtquellen sind Patches mit $E_i > 0$, für alle anderen gilt $E_i = 0$ [8]. Die Gleichung wird in der Praxis pro Farbkanal (R, G, B) gelöst – analog zur Vorlesung, in der die Reflexionsfunktion für jeden Farbkanal separat ausgewertet wird [VL 10].

Für die geometrische Grundlage der Patches werden Werkzeuge aus [VL 03] benötigt (wozu werden die benötigt ???): Das **Kreuzprodukt** liefert Normale und Flächeninhalt eines Patches, das **Skalarprodukt** normierter Vektoren den Kosinus der Winkel $\theta_i, \theta_j$ [VL 03]. Ein negatives Skalarprodukt zeigt an, dass zwei Patches in unterschiedlichen Halbräumen liegen und sich nicht „sehen“ können [VL 03] – ein einfacher, aber wichtiger Test bei der Formfaktorberechnung.

### 3.2 Formfaktoren

Der **Formfaktor** $F_{ij}$ gibt an, welcher Anteil der Energie, die Patch $i$ verlässt, auf Patch $j$ trifft [9]. Er hängt ausschließlich von der Geometrie ab – nicht von Material oder Licht – und kann daher vor dem Lösen der Gleichung berechnet werden:

$$F_{ij} = \frac{1}{A_i} \int_{A_i}\int_{A_j} \frac{\cos\theta_i \cos\theta_j}{\pi\, r^2}\, V_{ij}\,\mathrm{d}A_j\,\mathrm{d}A_i .$$

Formfaktoren besitzen zwei wichtige Eigenschaften:

1. **Reziprozität:** $A_i F_{ij} = A_j F_{ji}$. Es muss also nur etwa die Hälfte der Formfaktoren berechnet werden [10].
2. **Summenregel:** In einer geschlossenen Umgebung gilt $\sum_j F_{ij} = 1$, weil die gesamte abgestrahlte Energie irgendwo ankommen muss [9, 11]. Für ebene Patches gilt außerdem $F_{ij} = 0$.

Eine anschauliche Interpretation liefert die **Nusselt-Analogie**: Man projiziert Patch $j$ zunächst auf eine Einheitshalbkugel über Patch $i$ und diese Projektion anschließend senkrecht auf die Grundfläche der Halbkugel. Der Formfaktor entspricht dem Anteil der Kreisfläche (Fläche $\pi$), der von dieser Projektion bedeckt wird [11]. Die Projektion auf die Halbkugel erfasst dabei den Raumwinkel (also $\cos\theta_j / r^2$), die Projektion auf den Kreis den Faktor $\cos\theta_i$ und die Normierung durch $\pi$ [11].

Darauf baut der **Hemicube** von Cohen und Greenberg (1985) auf: Statt einer Halbkugel wird ein halber Würfel um das Patch gelegt, dessen Seiten in Pixelzellen unterteilt sind. Alle anderen Patches werden mit einem Z-Buffer auf diese Seiten gerendert; die Summe der vorberechneten „Delta-Formfaktoren“ der belegten Zellen ergibt den Formfaktor [10, 12]. Der große Vorteil: Sichtbarkeit und Verdeckung werden mit Rasterisierungs-Hardware gelöst, wodurch auch Schatten durch verdeckende Objekte berechenbar wurden [2]. Im Original von 1984 waren die Formfaktoren noch analytisch berechnet worden, weshalb dort keine verdeckenden Objekte in der Box standen [2]. Das Prinzip ähnelt dem **Shadow Mapping** aus [VL 12]: Auch dort wird die Szene aus einer anderen Position als der Kamera gerendert und der Z-Buffer zur Sichtbarkeitsentscheidung genutzt [VL 12]. Für das Hemicube-Rendering werden – wie bei einer Kamera – Sicht- und Projektionstransformationen benötigt [VL 08, VL 09].

### 3.3 Das lineare Gleichungssystem

Schreibt man die $n$ Gleichungen untereinander, entsteht ein lineares Gleichungssystem:

$$
\underbrace{\begin{pmatrix}
1-\rho_1F_{11} & -\rho_1F_{12} & \cdots & -\rho_1F_{1n}\\
-\rho_2F_{21} & 1-\rho_2F_{22} & \cdots & -\rho_2F_{2n}\\
\vdots & & \ddots & \vdots\\
-\rho_nF_{n1} & \cdots & & 1-\rho_nF_{nn}
\end{pmatrix}}_{M = I - RF}
\begin{pmatrix}B_1\\B_2\\\vdots\\B_n\end{pmatrix}
=
\begin{pmatrix}E_1\\E_2\\\vdots\\E_n\end{pmatrix}
$$

Formal ist die Lösung $\vec B = (I - RF)^{-1}\vec E$ – ein direkter Anwendungsfall der Matrixinversion bzw. des Gaußschen Eliminationsverfahrens aus [VL 07]. Für große $n$ ist das jedoch unpraktisch: Die direkte Lösung kostet $O(n^3)$ Operationen, und schon die Matrix benötigt $n^2$ Einträge.

Glücklicherweise ist die Matrix **diagonaldominant**, weil kein Patch mehr Licht reflektieren kann, als es empfängt ($\rho_i < 1$) und die Formfaktoren einer Zeile höchstens zu 1 summieren [13, 14]. Damit konvergieren **iterative Verfahren** wie Jacobi- oder Gauß-Seidel-Iteration garantiert [13, 14]:

$$B_i^{(k+1)} = E_i + \rho_i \sum_{j} F_{ij}\, B_j^{(k)} .$$

Diese Iteration hat eine schöne physikalische Deutung: Beginnt man mit $\vec B^{(0)} = \vec E$, so enthält $\vec B^{(1)}$ das direkte Licht, $\vec B^{(2)}$ zusätzlich einmal reflektiertes Licht usw. **Jede Iteration entspricht einem weiteren Lichtabpraller** (mathematisch: Neumann-Reihe $\vec B = \sum_k (RF)^k \vec E$). Da $\rho < 1$ ist, wird jeder Beitrag kleiner, und die Reihe konvergiert.

**Rechenbeispiel (zwei Patches).** Patch 1 ist eine Lichtquelle ($E_1 = 1$, $\rho_1 = 0{,}5$), Patch 2 eine Wand ($E_2 = 0$, $\rho_2 = 0{,}8$) mit doppelter Fläche. Gegeben sei $F_{12} = 0{,}4$; aus der Reziprozität folgt $F_{21} = F_{12}\,A_1/A_2 = 0{,}2$. Das System lautet $B_1 = 1 + 0{,}2\,B_2$ und $B_2 = 0{,}16\,B_1$, mit der exakten Lösung $B_1 \approx 1{,}0331$, $B_2 \approx 0{,}1653$. Die Jacobi-Iteration liefert:

| Iteration $k$ | $B_1^{(k)}$ | $B_2^{(k)}$ | Deutung |
|---|---|---|---|
| 0 | 1,000 | 0,000 | nur Emission |
| 1 | 1,000 | 0,160 | direktes Licht auf die Wand |
| 2 | 1,032 | 0,160 | Wand beleuchtet die Lampe zurück |
| 3 | 1,032 | 0,16512 | zweiter Abpraller |
| 5 | 1,033024 | 0,16528 | nahe an der exakten Lösung |

*(Werte mit einem kurzen Python-Skript nachgerechnet.)*

### 3.4 Progressive Refinement: „Shooting“ statt „Gathering“

Die Gauß-Seidel-Iteration entspricht dem schrittweisen **Einsammeln** (*Gathering*) von Licht: Jedes Patch fragt alle anderen, was bei ihm ankommt. Dafür müssen alle Formfaktoren vorab berechnet und gespeichert werden. Cohen et al. rechnen vor, dass eine Szene mit 50.000 Patches selbst bei 90 % dünn besetzter Matrix etwa ein Gigabyte Speicher allein für die Formfaktoren benötigen würde [6].

Das **Progressive-Refinement-Verfahren** (Cohen, Chen, Wallace, Greenberg 1988) dreht den Prozess um: In jedem Schritt wird das Patch mit der größten noch nicht verteilten („unshot“) Energie ausgewählt, und dieses **verschießt** (*Shooting*) seine Energie an alle anderen Patches. Formfaktoren werden dabei nur für dieses eine Patch „on the fly“ berechnet [6]. Der Algorithmus liefert fast sofort ein brauchbares Bild, das sich kontinuierlich der vollständigen Lösung annähert [6]. Später wurde gezeigt, dass dieses Vorgehen einem bekannten numerischen Verfahren, der Southwell-Relaxation, entspricht – inklusive Konvergenzbeweis [15].

```
für alle Patches i:  B_i = E_i ;  ΔB_i = E_i          // ΔB = noch nicht verteilte Radiosity
solange max(ΔB_i · A_i) > ε:
    i = Patch mit größter ungeschossener Energie ΔB_i · A_i
    für alle Patches j ≠ i:
        Δrad = ρ_j · F_ji · ΔB_i                       // mit F_ji = F_ij · A_i / A_j
        ΔB_j += Δrad
        B_j  += Δrad
    ΔB_i = 0
```

### 3.5 Darstellung des Ergebnisses

Das Ergebnis ist ein Radiosity-Wert pro Patch, also zunächst ein „Flat-Shading“-Bild mit einem Farbwert pro Fläche [VL 05]. Für ein glattes Bild werden die Werte auf die Eckpunkte gemittelt und dann – wie beim **Gouraud-Shading** – über die Flächen interpoliert [VL 05]. Dabei können **Mach-Bänder** sichtbar werden: An den Übergängen zwischen Flächen unterschiedlicher Helligkeit verstärkt die laterale Hemmung der Retina den Kontrast, sodass man helle und dunkle Streifen wahrnimmt, die im Bild gar nicht vorhanden sind [VL 05]. Lischinski et al. nennen Mach-Bänder ausdrücklich unter den typischen Artefakten von Radiosity-Bildern – neben Licht- und Schattenlecks, gezackten Schattengrenzen und fehlenden Schatten [16].

Da die Lösung **blickpunktunabhängig** ist, muss sie nur einmal berechnet werden; anschließend kann man sich frei durch die Szene bewegen. Das macht Radiosity ideal für **vorberechnete Beleuchtung**: Die Ergebnisse können in Texturen gespeichert werden (*Lightmaps*), die zur Laufzeit mit den Farbtexturen multipliziert werden – eine Verbindung zu [VL 06]. Quake II nutzte beispielsweise im Gegensatz zu Quake I Radiosity und farbiges Licht zur Vorberechnung seiner Lightmaps [17].

**Zum Vertiefen**
- **Formfaktor zweier Punkte selbst herleiten:** $\mathrm{d}F = \cos\theta_i\cos\theta_j/(\pi r^2)\,\mathrm{d}A_j$ – warum steht $\pi$ im Nenner? (Antwort: Normierung, damit die Summe über die Hemisphäre 1 ergibt; Verbindung zu $B = \pi L$.)
- **Reziprozität ↔ Helmholtz-Reziprozität** der BRDF [VL 10]: beides Ausdruck derselben physikalischen Symmetrie.
- **Gauß-Elimination vs. Iteration** [VL 07]: Für kleine Szenen (Simulation!) ist auch die direkte Lösung machbar – interessant als Vergleich in der Simulation.
- **Konvergenzgeschwindigkeit hängt von $\rho$ ab:** Helle Räume (hohes $\rho$) brauchen mehr Iterationen – gut in der Simulation demonstrierbar.
- **Hemicube-Probleme:** Aliasing durch regelmäßige Abtastung; Annahmen über die Geometrie werden verletzt, wenn Patches sehr nah beieinander liegen [18]. Alternativen: analytische Formfaktoren, Ray Casting.
- **Jacobi vs. Gauß-Seidel vs. Shooting:** Gauß-Seidel aktualisiert „in place“ und konvergiert schneller; Shooting zeigt schneller ein plausibles Bild. Airey & Ouh-young stellten fest, dass Progressive Refinement bis zur vollen Konvergenz etwa doppelt so viele Formfaktoren berechnen muss [19] – lohnt sich also v. a. für schnelle Vorschau.
- **Interpolation & Wahrnehmung:** Mach-Band-Thema aus [VL 05] passt hier perfekt – evtl. als kleine Abbildung (Flat vs. Gouraud-interpoliertes Radiosity-Ergebnis).
- **Lightmaps:** Verbindung zu Texturen [VL 06] und zum Begriff „eingebackene Schatten“ aus [VL 10] (Photogrammetrie).

**Quellen (Abschnitt 3)**
- [6] M. F. Cohen, S. E. Chen, J. R. Wallace, D. P. Greenberg: *A Progressive Refinement Approach to Fast Radiosity Image Generation.* ACM SIGGRAPH Computer Graphics 22(4), S. 75–84, 1988.
- [8] Duke University, CPS124: *Radiosity* (Vorlesungsfolien). https://courses.cs.duke.edu/fall09/cps124/notes/16_rendering/radiosity.pdf
- [9] D. P. Greenberg, M. F. Cohen, K. E. Torrance: *Radiosity: A Method for Computing Global Illumination.* The Visual Computer 2(5), S. 291–297, 1986.
- [10] *Hardware Acceleration of Progressive Refinement Radiosity using Nvidia RTX.* arXiv:2303.14831, 2023. https://arxiv.org/abs/2303.14831 (gute, moderne Zusammenfassung von Formfaktoren, Nusselt-Analogie und Hemicube; **Autor:in vor dem Zitieren auf arXiv nachtragen**)
- [11] Wikipedia: *View factor* (Abschnitt „Nusselt analog“). https://en.wikipedia.org/wiki/View_factor
- [12] M. F. Cohen, D. P. Greenberg: *The Hemi-Cube: A Radiosity Solution for Complex Environments.* ACM SIGGRAPH Computer Graphics 19(3), S. 31–40, 1985.
- [13] TU Wien, CG1-Skript: *Radiosity.* https://www.cg.tuwien.ac.at/courses/CG1/textblaetter/englisch/11%20Radiosity%20(engl).pdf
- [14] Universität des Saarlandes, *Realistic Image Synthesis SS20 – Radiosity* (Folien). https://graphics.cg.uni-saarland.de/courses/ris-2020/slides/RIS-02-Radiosity-2020.pdf
- [15] P. Slusallek, M. F. Cohen, S. J. Gortler: *Radiosity and Relaxation Methods: Progressive Refinement is Southwell Relaxation.* Princeton TR-408-93, 1993.
- [16] D. Lischinski, F. Tampieri, D. P. Greenberg: *Combining Hierarchical Radiosity and Discontinuity Meshing.* Proc. SIGGRAPH 1993.
- [17] F. Sanglard: *Quake 2 Source Code Review 3/4.* 2011. https://fabiensanglard.net/quake2/quake2_software_renderer.php
- [18] D. R. Baum, H. E. Rushmeier, J. M. Winget: *Improving Radiosity Solutions Through the Use of Analytically Determined Form-Factors.* ACM SIGGRAPH Computer Graphics 23(3), S. 335–344, 1989.
- [19] J. Airey, M. Ouh-young: *Two Adaptive Techniques Let Progressive Refinement Outperform the Traditional Radiosity Algorithm.* UNC TR89-020, 1989.
- [VL 03] Block-Berlitz: *Grundlagen der Vektorengeometrie* (Skalarprodukt, Halbräume, Kreuzprodukt, Kosinusformel, clamp).
- [VL 05] Block-Berlitz: *Schattierungsmodelle und visuelle Wahrnehmung* (Flat/Gouraud/Phong-Shading, Mach-Bänder, laterale Hemmung).
- [VL 06] Block-Berlitz: *Oberflächendetails in Texturen verstecken.*
- [VL 07] Block-Berlitz: *Grundlegender Umgang mit Matrizen* (LGS, Gauß-Elimination, Inverse, reguläre Systeme).
- [VL 08/09] Block-Berlitz: *Transformationen* / *Koordinatensysteme der Renderpipeline.*
- [VL 12] Block-Berlitz: *Einführung in Echtzeit-Schatten* (Shadow Mapping, Kern-/Halbschatten).

---

## 4 Funktionsweise der Simulation

> **Platzhalter – mit der Gruppe abstimmen.** Hier beschreibt ihr die Processing-Simulation. Vorschlag für Inhalt und Struktur (ca. 0,75 Seiten inkl. Abbildung):

**Vorschlag für den Text:**
Die interaktive Simulation wurde in Processing umgesetzt und zeigt eine vereinfachte Cornell Box. Wände, Boden und Decke sind in ein regelmäßiges Gitter von Patches unterteilt; eine Deckenfläche dient als Lichtquelle. Die Formfaktoren werden beim Start einmalig berechnet [*Methode eintragen: Punkt-zu-Punkt-Näherung / Hemicube / Ray Casting*]. Anschließend wird die Radiosity-Gleichung [*Verfahren eintragen: Jacobi / Gauß-Seidel / Progressive Refinement*] schrittweise gelöst, sodass Nutzerinnen und Nutzer die Ausbreitung des Lichts Abpraller für Abpraller beobachten können.

**Mögliche interaktive Parameter (zum Abgleich mit der Simulation):**
- Anzahl der Iterationen bzw. „Schritt für Schritt“-Modus → zeigt, dass jede Iteration einen Lichtabpraller hinzufügt (Abschnitt 3.3)
- Reflexionsgrad $\rho$ und Farbe der Wände → Color Bleeding und Konvergenzgeschwindigkeit
- Patch-Auflösung → Qualität vs. Rechenzeit ($O(n^2)$ Formfaktoren), Meshing-Artefakte
- Umschalten Flat- vs. interpolierte Darstellung → Mach-Bänder [VL 05]
- Vergleichsmodus „nur direktes Licht + ambient“ vs. „Radiosity“ → zentrale Botschaft der Arbeit
- Visualisierung der Formfaktoren eines ausgewählten Patches (Heatmap) → macht die Geometrie hinter $F_{ij}$ sichtbar
- Anzeige der Patch-Auswahl beim Shooting (Patch mit der meisten ungeschossenen Energie hervorheben)

**Zum Vertiefen**
- Klären, ob 2D (Querschnitt, Linien als Patches – Formfaktoren in 2D sind einfacher) oder 3D umgesetzt wird.
- Für den Formfaktor in 3D ist die Punkt-zu-Punkt-Näherung $F_{ij} \approx \cos\theta_i\cos\theta_j A_j / (\pi r^2)$ ausreichend, solange Patches klein gegenüber ihrem Abstand sind; bei benachbarten Patches wird sie ungenau [18].
- Sichtbarkeit $V_{ij}$: In einer leeren Box kann man sie weglassen (wie im Original von 1984, wo deshalb keine verdeckenden Objekte in der Box standen [2]); mit Quadern in der Box wird ein Ray-Test nötig.
- Die Wahl der Werkzeuge (Processing, ggf. Bibliotheken) und die Verantwortung für die fachliche Richtigkeit kurz begründen (Vorgabe!).

**Quellen (Abschnitt 4)**
- [2], [6], [12], [18] wie oben.
- Processing-Referenz: https://processing.org/reference

---

## 5 Ergebnisse und Diskussion

> **Platzhalter für eure konkreten Ergebnisse** (Screenshots, Konvergenzkurve, Rechenzeiten). Der folgende Text liefert die fachliche Einordnung.

### 5.1 Stärken

Radiosity erzeugt Effekte, die lokale Modelle nicht oder nur mit Tricks darstellen können:
- **Color Bleeding** – farbiges Licht wird auf benachbarte Flächen übertragen [1].
- **Weiche Schatten** – da jede Lichtquelle eine ausgedehnte Fläche ist, entstehen automatisch Kern- und Halbschatten. In [VL 12] werden Soft Shadows als physikalisch plausibler, aber aufwendiger beschrieben; Radiosity liefert sie „gratis“ mit.
- **Natürliche Aufhellung von Schattenbereichen** durch indirektes Licht statt durch einen konstanten ambienten Term.
- **Blickpunktunabhängigkeit** – die Lösung wird einmal berechnet und gilt für jede Kameraposition.
- **Physikalische Fundierung** – das Verfahren basiert auf Energieerhaltung; deshalb wird es u. a. in der Architektur- und Lichtplanung eingesetzt. 3ds Max bot z. B. einen Radiosity-Modus für physikalisch basierte Lichtsimulationen inklusive Export von Beleuchtungsstärke-Daten [20].

### 5.2 Grenzen

- **Nur diffuse Flächen:** Spiegelungen, Glanzlichter und Transparenz werden nicht erfasst. Glanzlichter (spekulare Reflexion) hängen von der Blickrichtung ab [VL 04b] – das widerspricht der Blickpunktunabhängigkeit.
- **Rechen- und Speicheraufwand:** $n^2$ Formfaktoren; die Formfaktorberechnung dominiert die Laufzeit [19].
- **Meshing-Artefakte:** Fällt eine Schattengrenze quer durch ein großes Patch, wird sie verwischt oder ganz verfehlt; es entstehen Licht- und Schattenlecks [16, 21]. Diskontinuitäts-Meshing richtet die Patch-Grenzen deshalb gezielt an Schattengrenzen aus [21].
- **Statische Szenen:** Bewegt sich ein Objekt oder eine Lichtquelle, muss (zumindest teilweise) neu gerechnet werden.

### 5.3 Weiterentwicklungen und heutige Bedeutung

- **Hierarchische Radiosity** (Hanrahan, Salzman, Aupperle 1991) unterteilt Patches adaptiv nach einer Fehlerschranke und reduziert die Zahl der Wechselwirkungen von $n^2$ auf höchstens $O(n)$ Blöcke – inspiriert von Algorithmen für das N-Körper-Problem [22].
- **Zwei-Pass-Verfahren** (Wallace, Cohen, Greenberg 1987) kombinieren Radiosity für den diffusen Anteil mit einem blickpunktabhängigen Verfahren für spekulare Effekte [23].
- **Instant Radiosity** (Keller 1997) verzichtet auf explizite Patches und Formfaktoren: Von den Lichtquellen aus werden Pfade verfolgt, an deren Auftreffpunkten virtuelle Punktlichtquellen (VPLs) entstehen, die dann mit Grafikhardware als gewöhnliche Lichtquellen gerendert werden [24]. Hier schließt sich der Kreis zu den Punktlichtquellen aus [VL 04a].
- **Echtzeit-Radiosity in Spielen:** Die Middleware *Enlighten* von Geomerics berechnet indirektes Licht in Echtzeit und wurde u. a. in Battlefield 3 (2011) eingesetzt [25, 26].

**Zum Vertiefen**
- Vergleich Radiosity ↔ Raytracing ↔ Photon Mapping als kleine Tabelle (diffus/spekular, blickpunktabhängig?, Vorberechnung?) – passt gut, da Photon Mapping in [VL 04a] gezeigt wird.
- Ergebnisse quantitativ zeigen: Konvergenzkurve „mittlere Änderung pro Iteration“ für verschiedene $\rho$; Rechenzeit vs. Patchanzahl (sollte ungefähr quadratisch wachsen).
- Die Bezeichnung „Radiosity“ wird in Spielen und Engines oft locker für „indirektes diffuses Licht“ verwendet – nicht jede „Radiosity“-Funktion ist das klassische Patch-Verfahren.
- Beleuchtungsdesign [VL 01]: „Lichtquellen wirken gemeinsam – nicht isoliert“ und „Ziel ist oft Wirkung statt reine Realitätsnähe“. Radiosity ist ein Schritt zu mehr Realität, aber Künstler setzen es (z. B. über Bounce-Skalierung in Q3Map2 [27]) auch gestalterisch ein.

**Quellen (Abschnitt 5)**
- [20] Autodesk: *3ds Max 2012 Help – Radiosity Workflows.* https://download.autodesk.com/us/3DSmax/2012help/files/GUID-616259FB-EDCB-4497-8A59-13A0C79455D-2207.htm
- [21] D. Lischinski, F. Tampieri, D. P. Greenberg: *Discontinuity Meshing for Accurate Radiosity.* IEEE Computer Graphics and Applications 12(6), 1992.
- [22] P. Hanrahan, D. Salzman, L. Aupperle: *A Rapid Hierarchical Radiosity Algorithm.* ACM SIGGRAPH Computer Graphics 25(4), S. 197–206, 1991. DOI: 10.1145/127719.122740
- [23] J. R. Wallace, M. F. Cohen, D. P. Greenberg: *A Two-Pass Solution to the Rendering Equation: A Synthesis of Ray Tracing and Radiosity Methods.* ACM SIGGRAPH Computer Graphics 21(4), 1987.
- [24] A. Keller: *Instant Radiosity.* Proc. SIGGRAPH 1997, S. 49–56.
- [25] Wikipedia: *Geomerics.* https://en.wikipedia.org/wiki/Geomerics
- [26] DICE / EA: *Lighting You Up in Battlefield 3.* GDC 2011. https://media.contentapi.ea.com/content/dam/eacom/frostbite/files/gdc11-lightingyouupinbattlefield3.pdf
- [27] Wikibooks: *Q3Map2/Light* (Optionen -bounce, -bouncescale). https://en.wikibooks.org/wiki/Q3Map2/Light
- [VL 01] Block-Berlitz: *Grundlagen des Beleuchtungsdesigns.*
- [VL 12] Block-Berlitz: *Einführung in Echtzeit-Schatten* (Soft Shadows, Kern- und Halbschatten).

---

## 6 Fazit

Radiosity löst ein Problem, das lokale Beleuchtungsmodelle bewusst ausklammern: den Austausch von Lichtenergie zwischen Oberflächen. Indem die Rendergleichung auf ideal diffuse Flächen eingeschränkt und die Szene in Patches zerlegt wird, entsteht aus einer schwer lösbaren Integralgleichung ein lineares Gleichungssystem, dessen Koeffizienten – die Formfaktoren – rein geometrisch bestimmt sind. Iterative Lösungsverfahren lassen sich dabei anschaulich als aufeinanderfolgende Lichtabpraller deuten, was die interaktive Simulation sichtbar macht. Trotz seiner Beschränkung auf diffuse Reflexion und seines hohen Rechenaufwands hat das Verfahren die Computergrafik nachhaltig geprägt: Die Cornell Box ist bis heute Standard-Testszene, und die Grundidee lebt in Lightmaps, Instant Radiosity und Echtzeit-Systemen für indirektes Licht weiter.

**Zum Vertiefen**
- Fazit an die zentrale Botschaft des Science-Slams angleichen.
- Ausblick: heutige Echtzeit-Global-Illumination (Raytracing-Hardware, Probe-basierte Verfahren) – kurz erwähnen, nicht vertiefen.

---

## 7 KI-Einsatz (nicht auf die 5 Seiten angerechnet)

> **Platzhalter.** Laut Vorgaben: kurze Dokumentation des KI-Einsatzes mit ausgewählten Prompts. Vorschlag für Struktur:
> - Wofür wurde KI genutzt? (Recherche-Startpunkt, Gliederung, Simulation-Code, Formulierungshilfe)
> - Welche Prompts? (2–4 repräsentative Prompts wörtlich)
> - Wie wurde geprüft? (Formeln gegen Primärquellen [1, 5, 6, 12] und Vorlesung abgeglichen, Rechenbeispiel nachgerechnet, Code getestet)
> - Wo lag die KI falsch / was wurde verworfen?

---

## Anhang A: Ideen für die drei Klausuraufgaben (nicht angerechnet)

Die Vorgaben verlangen Aufgaben zu Grundverständnis, Anwendung, Analyse und Transfer. Ideen:

1. **Grundverständnis (ca. 4 P.):** Erklären Sie den Unterschied zwischen lokaler und globaler Beleuchtung. Welchen Effekt kann Radiosity darstellen, den das Phong-Modell nicht darstellen kann, und warum ist der ambiente Term nur eine Näherung dafür?
2. **Anwendung (ca. 6 P.):** Zwei-Patch-System wie in Abschnitt 3.3 (andere Zahlen): (a) $F_{21}$ über die Reziprozität bestimmen, (b) Gleichungssystem aufstellen, (c) zwei Jacobi-Iterationen durchführen, (d) exakt per Gauß-Elimination lösen [VL 07].
3. **Analyse/Transfer (ca. 6 P.):** Warum konvergiert die Iteration immer? (Diagonaldominanz, $\rho<1$) Was passiert physikalisch und numerisch bei $\rho = 1$ für alle Flächen in einer geschlossenen Box? Warum kann Radiosity keine Glanzlichter darstellen (Bezug zur Blickrichtungsabhängigkeit der spekularen Reflexion [VL 04b])?

Weitere Kandidaten: Herleitung $B = \pi L$ über das Raumwinkelintegral [VL 10]; Nusselt-Analogie skizzieren; Mach-Bänder bei interpolierten Radiosity-Ergebnissen erklären [VL 05].

---

## Anhang B: Abbildungsvorschläge

| Abb. | Inhalt | Quelle/Erstellung |
|---|---|---|
| 1 | Cornell Box: nur direktes Licht vs. Radiosity | eigener Screenshot aus der Simulation |
| 2 | Skizze Formfaktor (zwei Patches, Normalen, $\theta_i$, $\theta_j$, $r$) | selbst zeichnen (TikZ) |
| 3 | Nusselt-Analogie / Hemicube | selbst zeichnen, nach [5] oder [11] |
| 4 | Konvergenz: Bilder nach 1, 2, 5, 50 Iterationen | Simulation |
| 5 (optional) | Flat vs. interpoliert (Mach-Bänder) | Simulation |

---

## Anhang C: BibTeX-Grundgerüst der Kernquellen

```bibtex
@article{goral1984,
  author  = {Goral, Cindy M. and Torrance, Kenneth E. and Greenberg, Donald P. and Battaile, Bennett},
  title   = {Modeling the Interaction of Light Between Diffuse Surfaces},
  journal = {ACM SIGGRAPH Computer Graphics},
  volume  = {18}, number = {3}, pages = {213--222}, year = {1984},
  doi     = {10.1145/964965.808601}
}
@article{cohen1985hemicube,
  author  = {Cohen, Michael F. and Greenberg, Donald P.},
  title   = {The Hemi-Cube: A Radiosity Solution for Complex Environments},
  journal = {ACM SIGGRAPH Computer Graphics},
  volume  = {19}, number = {3}, pages = {31--40}, year = {1985}
}
@article{kajiya1986,
  author  = {Kajiya, James T.},
  title   = {The Rendering Equation},
  journal = {ACM SIGGRAPH Computer Graphics},
  volume  = {20}, number = {4}, pages = {143--150}, year = {1986}
}
@article{cohen1988progressive,
  author  = {Cohen, Michael F. and Chen, Shenchang Eric and Wallace, John R. and Greenberg, Donald P.},
  title   = {A Progressive Refinement Approach to Fast Radiosity Image Generation},
  journal = {ACM SIGGRAPH Computer Graphics},
  volume  = {22}, number = {4}, pages = {75--84}, year = {1988}
}
@article{hanrahan1991,
  author  = {Hanrahan, Pat and Salzman, David and Aupperle, Larry},
  title   = {A Rapid Hierarchical Radiosity Algorithm},
  journal = {ACM SIGGRAPH Computer Graphics},
  volume  = {25}, number = {4}, pages = {197--206}, year = {1991},
  doi     = {10.1145/127719.122740}
}
@book{cohen1993book,
  author    = {Cohen, Michael F. and Wallace, John R.},
  title     = {Radiosity and Realistic Image Synthesis},
  publisher = {Academic Press Professional},
  address   = {Boston}, year = {1993},
  note      = {Seit 2023 frei verfügbar unter CC BY 4.0}
}
@inproceedings{keller1997,
  author    = {Keller, Alexander},
  title     = {Instant Radiosity},
  booktitle = {Proceedings of SIGGRAPH '97},
  pages     = {49--56}, year = {1997}
}
@misc{blockberlitz2026,
  author = {Block-Berlitz, Marco},
  title  = {Computergrafik -- Vorlesungsfolien},
  note   = {Medieninformatik, Sommersemester 2026},
  year   = {2026}
}
```

> **Empfehlung:** Für das Paper vor allem die Primärquellen [1], [3], [6], [12], [22] und das frei verfügbare Lehrbuch [5] zitieren; Wikipedia und Vorlesungsfolien anderer Unis nur zur eigenen Orientierung nutzen.
