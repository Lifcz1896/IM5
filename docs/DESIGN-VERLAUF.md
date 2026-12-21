# Design-Verlauf

Wie sich die wichtigsten Teile der Website entwickelt haben, von der ersten Idee bis zum heutigen Stand.

Die Screenshots zeigen den **aktuellen Stand** der Live-Website (www.liviofretz.ch, aufgenommen am 21.12.2026). Frühere Versionen sind in Stichworten beschrieben.

[← Zurück zum README](../README.md)

---

## Übersicht

| Datum | Meilenstein |
|---|---|
| 19.10.2026 | Planung, Design System, Klassen-System, erste Komponenten |
| 20.10.2026 | Alle Seiten gebaut, Navigation dreimal überarbeitet, erste Veröffentlichung auf Staging |
| 21.10.2026 | «Über mich» als Scroll-Sequenz |
| 27.10.2026 | Playground (Entwurf), Navigation wieder auf fünf Einträge |
| 28.10.2026 | Neue Typografie, neuer Hero, Angebot mit Hover-Bildern, 3D-Projekt-Karten |
| 04.11.2026 | Go-live auf liviofretz.ch, SEO und Performance |

---

## 1. Navigation

![Navigation mit Lineal und Seitenband](screenshots/01-navigation.jpg)

**Heute**
- Lineal mit Nadel am oberen Rand, darunter ein Band mit allen fünf Seiten
- Aktuelle Seite steht immer unter der Nadel (graue Pille)
- Klick: Band gleitet auf dem kürzesten Weg zur neuen Seite, dann Seitenwechsel
- Unter 992 px: Menü-Button mit Vollbild-Menü

**Verlauf**
- **v1 (20.10.)**: klassische Navigation, Logo links, drei Links, Button rechts
- **v2 (20.10.)**: Lineal und Band nach Vorbild dejiajetomobi.com, das Band liess sich mit der Maus ziehen
- **v3 (20.10.)**: Ziehen entfernt. Neu: Klick, das Band läuft als Schleife
- **v4 (27.10.)**: Playground kurz als sechster Eintrag, dann wieder entfernt (nur noch im Footer)

---

## 2. Startseite: Hero

![Startseite mit Lichtkegel, Partikeln und Spray-Schriftzug](screenshots/02-home-hero.jpg)

**Heute**
- Hero füllt den ganzen Bildschirm, Text unten
- Lichtkegel in Akzentfarbe, Papier-Raster und feine Körnung im Hintergrund
- Staub-Partikel strömen aus dem Licht nach unten (Canvas)
- Mit der Maus sprüht man Farbe, die nach einigen Sekunden verblasst

**Verlauf**
- **v1 (20.10.)**: grosser Logo-Schriftzug, Statement und ein Projektvideo im Format 21:9
- **v2 (20.10.)**: Schriftzug entfernt, Hero ruhiger
- **v3 (28.10.)**: Video entfernt. Neu: Lichtkegel, Raster, Partikel
- **v4 (28.10.)**: Partikel mehrmals angepasst (Menge, Grösse, Richtung), danach die Spray-Funktion dazu

---

## 3. Projekt-Karten

![Projekt-Karten auf der Startseite, rechte Karte im Hover](screenshots/03-projekt-karten.jpg)

**Heute**
- Zweispaltiges Raster, Titel, Jahr und Disziplinen unter dem Bild
- Hover: Bild zoomt leicht und neigt sich in 3D zum Mauszeiger (max. 6°)

**Verlauf**
- **v1 (19.10.)**: Karten mit leichtem Zoom beim Hover
- **v2 (28.10.)**: 3D-Neigung mit 9°, wie im Playground. Dann auf 6° reduziert und nur noch auf der Karte unter der Maus

---

## 4. Disziplinen-Karten

![Kartenstapel mit den Disziplinen](screenshots/04-disziplinen-karten.jpg)

**Heute**
- Vier Karten als Stapel, eine liegt offen, die anderen verdeckt dahinter
- Blättern mit Pfeilen, Wischen oder Pfeiltasten
- Das passende Wort in der Überschrift wird hervorgehoben
- Rückseite der Karten mit meinem Logo

**Verlauf**
- **v1 (19.10.)**: Idee nach eduardbodak.com, angepasst mit sichtbaren Pfeil-Buttons statt eigenem «Drag»-Cursor
- Ohne JavaScript oder mit reduzierter Bewegung: einfache Kartenliste

---

## 5. Typografie

Gut sichtbar in den Screenshots oben: Titel in **Karla**, Text in **Inconsolata**.

**Verlauf**
- **v1 (19.10.)**: eine Schrift für alles (Geist), Hierarchie nur über Grösse und Gewicht
- **v2 (28.10.)**: Wechsel auf zwei Schriften. Karla für Titel, Inconsolata (Monospace) für Text, Navigation und Buttons. Beide selbst gehostet, damit keine Daten an Google gehen
- Dank Variablen war der Wechsel an einer Stelle erledigt

---

## 6. Footer

![Dunkler Footer mit Stift-Icon und grossem Logo](screenshots/05-footer.jpg)

![Zeichenfeld im Footer](screenshots/06-footer-zeichnen.jpg)

**Heute**
- Seite hat unten runde Ecken, der dunkle Footer liegt darunter
- Stift-Icon mit Hinweis «Pssst. Klicke um zu zeichnen!»
- Zeichenfeld mit vier Farben, drei Strichstärken, Radieren und Zurück
- Die Zeichnung wird als SVG über ein Webflow-Formular verschickt

**Verlauf**
- **v1 (19.10.)**: klassischer Footer mit Einleitungstext, E-Mail und Links
- **v2 (19.10.)**: Aufbau nach yuhsinlin.com: Status «Offen für neue Projekte», Einladung zum Zeichnen, grosses Logo
- **v3 (20.10.)**: Titel entfernt, Stift-Icon wackelt, Hinweis erscheint beim Hover
- **Verworfen (28.10.)**: Die ganze Seite wurde beim Erreichen des Footers dunkel. Nach dem Testen wieder entfernt

---

## 7. Angebot

![Angebot mit Hover-Bild in der Zeile](screenshots/07-angebot-hover.jpg)

**Heute**
- Disziplinen als grosse Zeilen mit Nummer, Titel und Beschreibung
- Hover: Zeile bekommt eine Fläche, ein Bild öffnet sich aus der Mitte
- Auf Touch-Geräten sind die Bilder immer sichtbar
- Darunter der Ablauf einer Zusammenarbeit in vier Schritten

**Verlauf**
- **v1 (20.10.)**: einfache Liste, Inhalte aus dem CMS
- **v2 (28.10.)**: Hover-Zeilen nach chitt.co, neue CMS-Felder für Bilder, neue Collection «Ablauf»

---

## 8. Über mich

![Über mich mit Porträt und schwebenden Emojis](screenshots/08-ueber-mich.jpg)

**Heute**
- Schmale, zentrierte Spalte mit kleinem Porträt
- Schwebende Emojis zu meinen Hobbys. Beim Hover oder Tippen erscheint ein Foto
- Beim Scrollen bleibt der Kopf stehen, die Bio baut sich Wort für Wort auf, danach die Kundenliste

**Verlauf**
- **v1 (20.10.)**: grosses Porträt neben dem Titel, Bio, Werdegang und Kunden
- **v2 (20.10.)**: kleiner und luftiger, Werdegang entfernt, Emojis dazu
- **v3 (21.10.)**: Scroll-Sequenz mit Wort-für-Wort-Aufbau
- **v4 (28.10.)**: Hover auf den Kundenlinks: Name rollt nach oben, wie bei den Buttons

---

## 9. Projektseite

![Projektseite mit Galerie in ganzer und halber Breite](screenshots/10-projektseite-medien.jpg)

**Heute**
- Titel, Kurzbeschreibung, Kunde, Jahr und Disziplinen
- Hero-Video ohne Ton, das nur im sichtbaren Bereich läuft
- Galerie aus der CMS-Collection «Medien»: jedes Bild in ganzer, halber oder Drittel-Breite

**Verlauf**
- **v1 (19.10.)**: Vorlage mit Platzhaltern
- **v2 (20.10.)**: alle fünf Projekte mit Videos, Bildern und Alt-Texten erfasst

---

## 10. 404-Seite

![404-Seite mit zwei Augen](screenshots/09-404.jpg)

**Heute**
- Zwei Augen folgen dem Mauszeiger, schauen sich nach einer Pause um und blinzeln
- Links zur Startseite und zu allen Arbeiten

**Verlauf**
- **v1 (20.10.)**: Idee nach hejlfoundation.org, umgesetzt im eigenen Stil

---

## 11. Mobile

![Startseite und Menü auf dem Smartphone](screenshots/11-mobile.jpg)

**Heute**
- Jede Seite für Desktop, Tablet (991 px), Mobile quer (767 px) und Mobile hoch (478 px) angepasst
- Vollbild-Menü in Dunkel mit grossen Links und dem Button «Projekt anfragen»
- Effekte, die eine Maus brauchen (Spray, 3D-Neigung), sind auf Touch-Geräten aus

---

## 12. Playground (Entwurf)

Noch nicht veröffentlicht, darum ohne Screenshot. Die Links zeigen vorerst auf eine «Bald verfügbar»-Seite.

**Verlauf**
- **v1 (27.10.)**: endlose Fläche mit Bildern zum Ziehen, nach k-wu.com/playground
- **v2 (27.10.)**: Raster mit 4 × 5 Kacheln folgt dem Mauszeiger, Kacheln neigen sich in 3D. Mobile: Kartenstapel beim Scrollen
- **v3 (27.10.)**: Raster mehrmals verkleinert, bis Tempo und Neigung gepasst haben
