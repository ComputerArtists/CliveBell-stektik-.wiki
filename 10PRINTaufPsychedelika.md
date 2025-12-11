# 10PRINT auf Psychedelika  
Einführung & Bedienungsanleitung (2025)

### Was du siehst
Der legendäre Commodore-64-One-Liner  
`10 PRINT CHR$(205.5+RND(1)); : GOTO 10`  
wird hier auf absolute Höchstform gebracht.

Statt statischer Schrägstriche bekommst du ein endloses, pulsierendes Labyrinth aus / und \ in **voll driftenden HSV-Farben**, mit leichter Rotation pro Zelle, pulsierender Strichstärke und einem weichen Depth-of-Field-Glow.  
Das Ergebnis: eine hypnotische Retro-Tapete, die sich permanent verändert – mal wie ein 70er-Vorhang, mal wie ein psychedelischer Tunnel.

### Dateiname in deiner Sammlung
`10PRINT_auf_Psychedelika_Final.pde`

### Steuerung & Features
- **Maus X** → Tempo (ganz links = fast statisch, ganz rechts = wildes Stroboskop)  
- **Taste r** → komplett neue Welt (neuer Noise-Seed, andere Farbverläufe und Muster)  
- **Taste s** → speichert ein hochaufgelöstes PNG mit Timestamp  
- **Zellengröße** ist auf 24 px optimiert – du kannst sie aber im Code auf 12–40 ändern für mehr/feineres Detail

### Ästhetische Highlights
- Jede Zelle entscheidet per Perlin-Noise (statt random), ob / oder \ gezeichnet wird → fließende, organische Übergänge  
- Farbe driftet langsam durch den kompletten HSV-Raum (keine harten Sprünge)  
- Leichte Rotation pro Zelle → das ganze Feld „atmet“  
- Pulsierende Strichstärke + doppelter ADD-Glow → wirkt fast dreidimensional  
- Kein einziger fester Farbwert – alles lebt mit der Zeit

### Empfohlene Nutzung
1. Sketch starten  
2. Maus ganz nach links schieben → super langsam  
3. Ein paar Mal r drücken, bis dir ein besonders schöner Seed gefällt  
4. 5–10 Minuten einfach nur zuschauen  
5. Wenn das Muster perfekt ist → s drücken (macht wunderschöne 4K-Wallpapers)

### Varianten, die du noch ausprobieren kannst (einfach im Code ändern)
- `cell = 12;` → extrem dichtes, fast textilähnliches Gewebe  
- `cell = 36;` → großflächiger, minimalistischer Look  
- `strokeWeight(6 + …)` erhöhen → fettere, grafischere Linien  
- `blendMode(ADD)` durch `blendMode(SCREEN)` ersetzen → noch weicherer Glow

Dieses Stück ist der perfekte Beweis, dass aus einem einzigen BASIC-Befehl von 1982 immer noch absolute Magie werden kann – 43 Jahre später.

Nächstes Kapitel?  
Sag einfach „weiter“ für **Field of Flowering Particles** oder nenne mir den nächsten Titel.

QBasic:

[QBASIC „Quick and Dirty“ Befehlsübersicht - Tech-Ecke](https://www.tech-ecke.de/dos/qbasic/downloads/qbasic.pdf)

[Quick BASIC 4.5 - Dr. Walter Kirchgessner](http://www.walterkirchgessner.de/Quick%20BASIC.pdf)

[QBASIC - googlemeier](http://www.googlemeier.de/BASIC_Kurs_VOLKO.pdf)

Basic Dialekte:

[Basic Dialekte (Humboldt) : Hans-Joachim Sacht - Internet Archive](https://archive.org/details/basic-dialekte-humboldt)

[DAS BASIC BUCH - KBasic](https://www.kbasic.org/kbasic-book-de.pdf)

[FreeBASIC-Einsteigerhandbuch](https://users.freebasic-portal.de/nemored/buchBeginner/basicbuchBeginner.pdf)

Print in Basic:

[PRINT - C64-Wiki](https://www.c64-wiki.de/wiki/PRINT)

[BASIC Programming/Beginning BASIC/PRINT, CLS, and END](https://en.wikibooks.org/wiki/BASIC_Programming/Beginning_BASIC/PRINT,_CLS,_and_END)

[PRINT, PRINT - andreas-hoever.de](https://andreas-hoever.de/c64/c64-befehlsreferenz/befehle/p/print-print/)

Commodore-64:

[Commodore: Home](https://www.commodore.net/)

[Das neue Commodore 64 Intern Buch - pagetable.com](https://www.pagetable.com/docs/Das%20neue%20Commodore%2064%20Intern%20Buch.pdf)

[Commodore 64 MicroComputer Handbuch als PDF - C64Games.de](https://www.c64games.de/artikel/Commodore_64_Microcomputer_Handbuch_(de).pdf)

Der 386er:

[Z-386 - High Speed 80386 Personal Computer - Bitsavers.org](http://www.bitsavers.org/pdf/zenith/brochures/ZenithHighSpeedZ-386.pdf)

[PC386sx/MC Personal Computer - User's Manual](https://ardent-tool.com/NCR/Docs/NCR_PC386sx_MC_Users_Manual_May90.pdf)

[INTEL 80386 PROGRAMMER'S REFERENCE MANUAL 1986](https://pdos.csail.mit.edu/6.828/2018/readings/i386.pdf)