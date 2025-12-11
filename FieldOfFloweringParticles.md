# Field of Flowering Particles  
Einführung & Bedienungsanleitung (2025)

### Was du siehst
Ein zarter, lebendiger Frühlingsgarten aus 2000 fliegenden Partikeln.  
Jedes Partikel folgt einem unsichtbaren, langsam rotierenden Noise-Flowfield (wie Wind über ein Blumenfeld). Während es fliegt, **blüht es auf** – von einem einfachen Punkt über einen Kreis bis hin zu einer richtigen 5- bis 8-blättrigen Blüte. Die Farben wandern sanft von Pastell zu Neon und zurück.

Das Ganze fühlt sich an wie ein digitaler Kirschblüten-Sturm oder ein Feld voller Glühwürmchen, die plötzlich zu Blumen werden.

### Dateiname
`Field_of_Flowering_Particles_Final.pde`

### Steuerung & Features
- **Maus X** → Geschwindigkeit des Flowfields (links = träumerisch langsam, rechts = stürmisch)  
- **Taste r** → komplett neuer Garten (alle Partikel werden neu gesät, andere Startpositionen)  
- **Taste s** → speichert ein hochaufgelöstes PNG mit Timestamp  
- **Anzahl Partikel** (Variable `numParticles`) lässt sich leicht auf 500–5000 stellen – mehr = dichterer Garten

### Der Aufblüh-Prozess (die Magie)
Jedes Partikel hat eine eigene Lebensphase (0.0–1.0), die mit der Zeit und seiner Position pulsiert:

- 0.0–0.3 → kleiner Punkt  
- 0.3–0.7 → wächst zum weichen Kreis  
- 0.7–1.0 → entfaltet sich zu einer Blüte mit 5–8 Blättern, Mittelpunkt und zarter Rotation  

Die Farbe wird aus einer Basis-Hue pro Partikel + Lebensphase berechnet → jede Blüte hat ihren eigenen Charakter.

### Ästhetische Highlights
- Sanfte Trails durch leichtes `background(0,0,10,50)`  
- Glow durch `blendMode(ADD)` und doppelten Overlay  
- Blütenblätter rotieren minimal mit der Zeit → lebendig, aber nie hektisch  
- Pastell-Neon-Wechsel ist bewusst langsam → hypnotisch statt grell

### Empfohlene Nutzung
1. Sketch starten  
2. Maus ganz nach links → fast meditative Geschwindigkeit  
3. Ein paar Mal r drücken, bis dir ein besonders schöner Startgarten gefällt  
4. 2–3 Minuten warten – die Blüten entfalten sich erst nach und nach  
5. Wenn das Feld voll blüht → s drücken (ergibt traumhafte Wallpapers)

### Schnelle Varianten (einfach im Code ändern)
- `numParticles = 4000;` → extrem dichter Blütensturm  
- `life = sin(globalT * 4 …)` → schnelleres Blühen  
- `petals = 10 + (int)(life * 6)` → mehr Blütenblätter  
- `blendMode(ADD)` durch `blendMode(SCREEN)` → noch weicherer Look

Dieses Stück ist eines der poetischsten der ganzen Sammlung – es braucht ein paar Sekunden Geduld, belohnt aber mit purem Frühling im Bildschirm.

Field of Flowering Particles:

Punkte und Kreise in der Kunst:

Punkte und Kreise bei Wassily Kandinsky:

Trails:

Trails bei Wassily Kandinsky / Bauhaus: