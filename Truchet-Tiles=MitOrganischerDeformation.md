# Truchet-Tiles mit organischer Deformation  
Einführung & Bedienungsanleitung (2025)

### Was du siehst
Ein klassisches Truchet-Muster (Bögen oder Kreise in quadratischen Kacheln), das aber **lebt und atmet**.  
Jede einzelne Kachel wird in Echtzeit mit mehrschichtigem Perlin-Noise wellenförmig verzerrt, leicht rotiert und farbig moduliert. Das Ergebnis: eine endlose, fließende Fläche, die mal wie Seide, mal wie Marmor, mal wie Öl auf Wasser aussieht – je nach Seed und Zeit.

Du hast in deiner Sammlung **drei finale Versionen**:

1. **Truchet_Tiles_Arcs** – klassische Bögen (die eleganteste)  
2. **Truchet_Tiles_Circles** – weiche, runde Kreise (die verspielteste)  
3. **Truchet_Tiles_3D_Spheres** – echte 3D-Kugeln im Raum (die immersivste)

Alle drei teilen dieselbe DNA, unterscheiden sich aber stark in der Stimmung.

### Gemeinsame Features (alle Versionen)

- Maus X → Tempo der Wellenbewegung (links = fast statisch, rechts = psychedelisch)  
- Taste r → komplett neue Welt (neuer Noise-Seed, andere Farbverläufe)  
- Taste s → speichert hochaufgelöstes PNG mit Timestamp  
- 60 fps auch bei Full-HD

### Version 1 – Truchet_Tiles_Arcs (empfohlen als Einstieg)

Dateiname: `Truchet_Tiles_Arcs_Final.pde`

Ästhetik  
Elegante, schwarze Bögen auf farbigem Grund. Die Verzerrung erzeugt ein Gefühl von flüssiger Seide oder Marmorierung. Farben wandern langsam durch sanfte Pastelle und gesättigte Töne.

Besonderheiten  
- Stroke-Weight pulsiert leicht → „lebendige“ Linien  
- Extra Glow durch doppelten ADD-Layer mit Offset  
- Sehr harmonisch und beruhigend

Perfekt für: Tapeten, Album-Cover, meditative Hintergründe

### Version 2 – Truchet_Tiles_Circles

Dateiname: `Truchet_Tiles_Circles_Final.pde`

Ästhetik  
Weiche, überlappende Kreise statt Bögen. Sieht aus wie Seifenblasen, Perlen oder ein lebendiger Stoff. Die Farben sind etwas satter und neoniger.

Besonderheiten  
- `noStroke()` + `fill` mit Alpha → weiche Übergänge  
- Stärkere Verzerrung → fast flüssig wirkende Kacheln  
- Sehr verspielt und „organisch“

Perfekt für: Kinderzimmer-Animationen, Mode-Visuals, TikTok-Loops

### Version 3 – Truchet_Tiles_3D_Spheres (mit PeasyCam)

Dateiname: `Truchet_Tiles_3D_Spheres_Final.pde`

Ästhetik  
Jede Truchet-Kachel wird zu zwei leicht versetzten 3D-Kugeln. Der ganze Raum wabert und atmet. Du kannst frei herumfliegen (PeasyCam).

Besonderheiten  
- Linksklick + Ziehen = drehen  
- Mausrad = zoom  
- Beleuchtung + leichter Glow → echte Räumlichkeit  
- Sehr immersiv – fühlt sich an wie eine fremde Planetenkugel

Perfekt für: VR-Vorführungen, Installationen, 360°-Videos

### Empfohlene Nutzung

1. Starte mit der **Arcs-Version** → das ist die „Original-Ästhetik“  
2. Drücke ein paar Mal r, bis dir ein Seed gefällt  
3. Bewege die Maus langsam von links nach rechts – du wirst sehen, wie aus ruhiger Eleganz ein fließender Strom wird  
4. Wenn du den Moment hast → s drücken für ein perfektes Wallpaper

### Technische Notiz
Alle Versionen sind shader-frei und laufen daher auch auf älteren Rechnern oder im Browser (p5.js-Port möglich). Der Glow entsteht rein durch `blendMode(ADD)` und leichte Verschiebung des gesamten Bildes.

Truchet-Tiles:

[Generalizations of Truchet Tiles - The Bridges Archive](https://archive.bridgesmathart.org/2020/bridges2020-191.pdf)

[Truchet Tilings and their Generalisations - Eric Lord's Home Page](https://ericlord.neocities.org/ericsfiles/pdfs/68.pdf)

[Truchet: 4x4 patterns with four-fold rotational symmetry - GitHub](https://raw.githubusercontent.com/dmackinnon1/Truchet-Book/main/book.pdf)

Organische Formen in der Kunst:

3D in Processing:

Truchet-Tiles im Bauhaus:

Truchet-Tiles bei Wassily Kandinsky: