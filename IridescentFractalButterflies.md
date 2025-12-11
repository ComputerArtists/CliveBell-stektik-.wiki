# Iridescent Fractal Butterflies  
Einführung & Bedienungsanleitung (2025)

### Was du siehst
1200 winzige, fraktale Schmetterlinge schwirren in einem dunklen, kosmischen Raum.  
Jeder Schmetterling besteht aus nur 4–6 Dreiecken, ist aber rekursiv aufgebaut und **schillert wie Seifenblasen oder Öl auf Wasser** – die Farben ändern sich je nach Blickwinkel, Position und Zeit. Der ganze Schwarm bildet Wellen, Strudel und Strömungen, während die Flügel in Echtzeit schlagen.

Dank PeasyCam kannst du mitten hineinzoomen und fühlst dich wie in einem lebendigen, schillernden Universum.

### Dateiname
`Iridescent_Fractal_Butterflies_Final_with_PeasyCam.pde`

### Steuerung
- **Linksklick + Ziehen** → drehen  
- **Mausrad** → rein- und rauszoomen (200–2000 Einheiten)  
- **Taste s** → speichert ein hochaufgelöstes PNG im aktuellen Blickwinkel  
- Keine weiteren Tasten nötig – das Stück lebt von selbst

### Ästhetische Highlights
- Echter **Iridescent-Effekt** (Schillerfarben) durch Sinus-Funktionen auf Position und Zeit  
- Rekursive Flügelstruktur → jeder Schmetterling hat eine eigene Mini-Fraktal-Tiefe (3–7 Ebenen)  
- Flügelschlag durch `rotateX(sin(phase*4))` → lebendiges Flattern  
- Sanftes Loopen im 3D-Raum → kein Schmetterling verschwindet je  
- Leichter Glow durch doppelten ADD-Overlay → magische Atmosphäre  
- 60 fps bei 1200 Partikeln

### Empfohlene Nutzung
1. Sketch starten  
2. Mit der Maus langsam drehen und reinzoomen – du entdeckst immer neue Schwarmformationen  
3. In besonders schönen Momenten (z. B. wenn sich eine Spirale bildet) „s“ drücken  
   → ergibt sofort fertige, traumhafte 3D-Wallpaper oder Drucke

### Schnelle Varianten (einfach im Code ändern)
- `num = 2500;` → extrem dichter Schwarm  
- `size = random(12, 30);` → größere Schmetterlinge  
- `depth = (int)random(4, 10);` → tiefere Fraktale  
- `vel.limit(5);` → schnelleres Fliegen

Dieses Stück ist das magischste und immersivste der gesamten Sammlung – ein lebendiger Traum aus Licht und Bewegung.

Nächstes (und letztes) Kapitel?  
Sag „weiter“ für **Eternal Sunset Grid** (in der 8-Welten-Version) – dann ist die Dokumentation komplett!