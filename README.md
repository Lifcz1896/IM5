# IM5 – Portfolio Livio Fretz

> **Entwurf** – Stellen in [ECKIGEN KLAMMERN] ergänze ich noch.

Leistungsnachweis IM5 · Bachelor Multimedia Production · FH Graubünden
Abgabe: 09.01.2027 · Livio Fretz

---

## Links

| | |
|---|---|
| **Live-Website** | https://www.liviofretz.ch |
| **Staging (Webflow)** | https://livios-portfolio-1d9146.webflow.io |
| **Webflow Designer (nur lesen)** | [Sandbox-Link öffnen](https://preview.webflow.com/preview/livios-portfolio-1d9146?preview=ce899baf671c6a36bbbf04881add7d6e&workflow=preview) |

### Zugriff auf das Backend

Die Website ist mit Webflow gebaut. Darum liegt in diesem Repository kein Quellcode, sondern die Dokumentation (so mit [NAME DOZENT] abgesprochen).

Über den **Sandbox-Link** oben öffnet sich das Projekt direkt im Webflow Designer. Dort sieht man alles, was sonst im Code stehen würde:

- **Navigator** (links): Seitenstruktur und HTML-Elemente
- **Style-Panel** (rechts): Klassen und CSS
- **Variablen**: Farben, Typografie, Abstände, Radien
- **Komponenten**: Navbar, Footer, Buttons, Projekt-Karte, Kontaktformular usw.
- **CMS**: Collections und Felder
- **Embeds**: eigener HTML-, CSS- und JavaScript-Code

Änderungen im Read-only-Modus werden nicht gespeichert. Man kann also nichts kaputt machen. Ein Webflow-Konto braucht man dafür nicht.

---

## Kurzbeschreibung

Mein persönliches Portfolio als Grafikdesigner. Ich zeige darauf meine Arbeiten in Branding, Webdesign & Webentwicklung, Creative Direction und Grafik. Das Ziel der Website ist, dass Unternehmerinnen und Unternehmer, denen gutes Design wichtig ist, über das Kontaktformular ein Projekt bei mir anfragen.

Die alte Version meiner Website lief auf Framer. Für dieses Modul habe ich sie in Webflow komplett neu aufgebaut, mit eigenem Design System, CMS und eigenen Interaktionen. Gebaut habe ich sie im Stil von «Vibecoding»: Ich habe mit Claude (KI) gearbeitet, das über die Webflow-MCP-Schnittstelle direkt in meinem Webflow-Projekt bauen konnte. Ich habe die gestalterischen Entscheidungen getroffen, Referenzen geliefert, jede Etappe geprüft und Feedback gegeben.

### Seiten

- **Start**: Hero mit Statement, ausgewählte Arbeiten, Angebot, Kunden
- **Arbeiten**: Übersicht aller Projekte (aus dem CMS)
- **Projekt-Vorlage**: Detailseite pro Projekt mit Hero-Video und Galerie
- **Angebot**: Disziplinen und Ablauf einer Zusammenarbeit
- **Über mich**: Porträt, Bio und Kunden als Scroll-Sequenz
- **Kontakt**: Anfrageformular
- **Playground**: freie Arbeiten auf einer Drag-Fläche ([STATUS: noch Entwurf?])
- **404, Impressum, Datenschutz**

---

## Aufbau und Technik

| Bereich | Umsetzung |
|---|---|
| Plattform | Webflow (Designer, CMS, Hosting) |
| Klassen-System | Client-First (`section_`, `padding-global`, `container-large` …) |
| Design System | Webflow-Variablen für Farben, Typografie, Abstände, Layout und Radien, Werte pro Breakpoint |
| Schriften | Karla (Titel) und Inconsolata (Text), selbst gehostet, damit kein Google Fonts geladen wird |
| CMS | Collections Projekte, Medien, Disziplinen, Ablauf, Playground |
| Komponenten | Navbar, Footer, Buttons, Section Header, Projekt-Karte, CTA Band, Kontaktformular |
| Interaktionen | GSAP und eigenes JavaScript in Embeds, alles mit `prefers-reduced-motion` |
| Seitenwechsel | View Transitions API (mit Fallback) |
| Domain und DNS | Infomaniak, SSL über Webflow |
| SEO | Titel und Meta-Beschreibung pro Seite, OG-Bilder, JSON-LD, Sitemap, Google Search Console |
| Analyse | Google Analytics 4 |

### Besondere Interaktionen

- **Navigation**: ein Lineal mit Nadel, darunter ein Band mit den Seiten. Die aktuelle Seite steht unter der Nadel, beim Klick gleitet das Band zur neuen Seite.
- **Hero**: Lichtkegel mit Staub-Partikeln (Canvas). Mit der Maus kann man in Akzentfarbe «sprühen».
- **Footer**: Besucherinnen und Besucher können mir eine Zeichnung hinterlassen, die als SVG über das Formular verschickt wird.
- **Projekt-Karten**: Bild neigt sich in 3D zum Mauszeiger.
- **Über mich**: Porträt bleibt stehen, die Bio baut sich Wort für Wort auf.
- **404-Seite**: zwei Augen folgen dem Mauszeiger und blinzeln.

### Vorgehen in Phasen

1. Analyse der alten Website und Planung (Sitemap, Inhalte, CMS, Design System)
2. Design System mit Variablen und Styleguide-Seite
3. Klassen-System und Seitengerüst
4. Komponenten
5. CMS-Collections und Projekt-Vorlage
6. Seiten, jeweils Desktop → Tablet → Mobile
7. Animationen und Interaktionen
8. SEO-, Performance- und Barrierefreiheits-Check
9. Veröffentlichung auf liviofretz.ch

### Ergebnis-Check

- PageSpeed (Desktop, Staging): Leistung, Barrierefreiheit und Best Practices je 100
- Keine kaputten Links, eine H1 pro Seite, Skip-Link, Alt-Texte für alle Bilder
- Farbkontraste nach WCAG 2.2 AA

[SCREENSHOTS: z. B. docs/startseite.png, docs/variablen.png, docs/cms.png]

---

## Learnings

- **Webflow und Claude sind zusammen ein starkes Team.** Mit dem nötigen Know-how lassen sich über den MCP Dinge bauen, die ich vorher alleine nicht geschafft hätte, zum Beispiel die Navigation, die Partikel im Hero oder die Zeichenfunktion im Footer.
- **Webflow-Wissen bleibt wichtig.** Weil ich mich in Webflow auskenne, konnte ich kleinere Anpassungen direkt selbst machen, statt sie umständlich zu beschreiben. Das hat viel Zeit gespart.
- **Fleissarbeit fällt weg.** Klassen anlegen, Variablen eintragen, CMS-Felder erstellen oder Texte einfügen übernimmt der MCP. So bleibt mehr Zeit für Gestaltung und Details.
- **Webflow überzeugt mich nach wie vor.** Für mich gehört es zu den besten Tools auf dem Markt, und ich arbeite sehr gerne mit seiner einfachen, visuellen Oberfläche.
- **Zuerst das System, dann die Seiten.** Weil Farben, Schriften und Abstände von Anfang an als Variablen angelegt waren, konnte ich später zum Beispiel die Schriften komplett wechseln, ohne jede Seite anzufassen.
- **Eine klare Klassen-Logik spart Zeit.** Mit Client-First wusste ich bei jedem Element, wie es heissen muss und wo ich es finde.
- **Mit KI bauen heisst vor allem gut beschreiben und genau prüfen.** Die Ergebnisse wurden besser, je präziser ich Referenzen und Wünsche formuliert habe. Ich musste trotzdem jede Etappe selbst im Browser und auf allen Breakpoints kontrollieren.
- **Ein CMS denkt man vom Inhalt her.** Für Bilder und Videos habe ich eine eigene Collection «Medien» angelegt, statt eine Galerie pro Projekt. So kann ich die Reihenfolge und das Layout jedes Bildes frei steuern.
- **Animation braucht Zurückhaltung.** Einige Ideen (Ladebildschirm, Farbwechsel beim Footer) habe ich gebaut und wieder entfernt, weil sie die Seite langsamer oder unruhiger gemacht haben.
- **Barrierefreiheit und Datenschutz gehören von Anfang an dazu**: Kontraste, Tastaturbedienung, reduzierte Bewegung, selbst gehostete Schriften.

---

## Schwierigkeiten

- **Grenzen des MCP**: Der MCP kann nicht alles, was im Webflow Designer möglich ist. Einige Anpassungen habe ich darum von Hand gemacht. Nicht setzen liessen sich zum Beispiel, CMS-Filter («aktuelles Projekt»), Optionen in Dropdowns oder `clamp()`-Werte in Variablen. Für Filter und Verknüpfungen musste ich selbst im Designer klicken, die Dropdowns sind jetzt eigener Code, und die Schriftgrössen wechseln pro Breakpoint statt fliessend.
- **Bilder und Videos hochladen**: Der Upload aus der KI-Umgebung zu Webflow war blockiert. Ich habe die Medien darum selbst hochgeladen.
- **Mehrere Anläufe bis zum Ziel**: Einige Funktionen brauchten mehrere Versuche, bis sie so aussahen und sich so anfühlten, wie ich sie mir vorgestellt hatte. Die Navigation habe ich zum Beispiel mehrmals neu gebaut (zuerst zum Ziehen, dann zum Klicken), und Ideen wie ein Ladebildschirm flogen nach dem Testen wieder raus.
- **Kleine Fehler mit grosser Wirkung**: Ein Tippfehler im Navigationslink (`/arebiten`) führte auf die 404-Seite. Die Website war anfangs auf Englisch eingestellt (`lang="en"`), was für Screenreader und SEO falsch war.
- **Performance gegen Wirkung**: Videos, Partikel und Animationen sehen gut aus, kosten aber Ladezeit. Ich musste Bilder komprimieren, Videos ohne Ton und klein exportieren und Effekte pausieren, wenn sie nicht sichtbar sind.

---

## Ressourcen

**Werkzeuge**
- [Webflow](https://webflow.com) und [Webflow University](https://university.webflow.com)
- [Webflow MCP Server](https://developers.webflow.com)
- [Claude](https://claude.ai) (Anthropic) als KI-Partner
- [GSAP](https://gsap.com) für Animationen
- [Client-First](https://finsweet.com/client-first) von Finsweet als Klassen-System
- [PageSpeed Insights](https://pagespeed.web.dev) und [Google Search Console](https://search.google.com/search-console)
- [Infomaniak](https://www.infomaniak.com) für Domain und DNS

**Schriften und Icons**
- [Karla](https://fonts.google.com/specimen/Karla) und [Inconsolata](https://fonts.google.com/specimen/Inconsolata) (SIL Open Font License)
- [Phosphor Icons](https://phosphoricons.com)

**Gestalterische Referenzen**
- https://dejiajetomobi.com/design (Navigation)
- https://www.extrafazant.nl
- https://www.elespacio.net
- https://www.krystofjezek.com
- https://k-wu.com/playground (Playground)
- https://chitt.co (Angebot-Liste)
- https://eduardbodak.com (Disziplinen-Karten)
- https://danielsun.space (Partikel im Hero)
- [WEITERE RESSOURCEN, z. B. Tutorials, Unterrichtsmaterial]

---

© 2026 Livio Fretz
