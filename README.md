# Hausarzt Praxis Hilden Nord

Website der Hausarztpraxis Hilden Nord – Wahbeh Mohammad Hussein (Hausarzt · Internistische Diagnostik · Gutachten).
Statische Seite ohne Build-Schritt, in 7 Sprachen: Deutsch, Arabisch (RTL), Ukrainisch, Rumänisch, Englisch, Türkisch, Russisch.
In der Praxis werden alle sieben gesprochen.

Aufbau wie bei deutschen Hausarztpraxen üblich: Startseite, Praxis, Leistungen, Gutachten (Schwerpunkt),
Team, Sprechzeiten, Kontakt, Jobs, Impressum, Datenschutz.

## Seiten

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite: Heute-Status, Wegweiser „Ihr Anliegen“, Leistungen, Sprachen, Kontakt |
| `praxis.html` | Werte, Räume (Fotos), erster Besuch, FAQ, Anfahrt |
| `leistungen.html` | Alle Leistungen im Detail |
| `gutachten.html` | Gutachten-Service: für wen, Ablauf, Unterlagen, Kosten |
| `team.html` | Arzt und Praxisteam |
| `sprechzeiten.html` | Sprechzeiten, Akutsprechstunde, Notdienst, Urlaub |
| `kontakt.html` | Kontakt, Rezepte & Überweisungen bestellen, Anfahrt |
| `karriere.html` | Stellenangebote |
| `impressum.html`, `datenschutz.html` | Rechtliches (nur Deutsch) |

## Vor der Veröffentlichung anpassen

Fast alles steht in **`js/config.js`**:

- Adresse, Telefon, Fax, WhatsApp, E-Mail (bereits eingetragen laut Visitenkarte)
- `bookingUrl`: Link zur Online-Buchung (z. B. Doctolib). Leer = „Termin buchen“ ruft die Praxis an.
- `hours` und `acuteHours`: Sprechzeiten und Akutsprechstunde. Daraus berechnet die Seite automatisch
  „Jetzt geöffnet · bis 12:00 Uhr“ bzw. „Wieder geöffnet: Montag ab 08:00 Uhr“.
- `notices`: Praxis-Hinweise (Urlaub, Grippeimpfung …) mit Start- und Enddatum – erscheinen nur in diesem Zeitraum.
- `directions`: Bus & Bahn, Parken, Barrierefreiheit (leer = ausgeblendet).
- `team`: Namen und Rollen des Teams.
- `jobs`: aktive Stellenangebote (`"mfa"`, `"trainee"`), leeres Array = Initiativbewerbung.

Außerdem: `impressum.html` und `datenschutz.html` – gelb markierte Platzhalter ersetzen und rechtlich prüfen lassen.

## Fotos

Fotos als `.jpg` in `assets/photos/` ablegen – sie erscheinen automatisch, bis dahin zeigt die Seite einen
dezenten Platzhalter. Alle Fotos sind echte Aufnahmen aus der Praxis (November 2026, ohne Kamera-/Ortsdaten gespeichert). Empfohlen: Querformat 1600 × 1000 px, Porträts 800 × 1000 px, je unter 300 KB.

| Dateiname | Wo | Format |
|---|---|---|
| `hero-arzt.jpg` | Startseite ganz oben, Hintergrund (Unschärfe zur Textseite hin) | quer, Ärzte in der Bildmitte |
| `praxis-team.jpg` | Startseite „Willkommen“ | quer |
| `gutachten.jpg` | Gutachten-Seite oben | quer |
| `kontakt-telefon.jpg` | Kontakt-Seite oben (Hauseingang Nr. 1) | quer |
| `praxis-empfang.jpg` | Praxis → Räume | quer |
| `praxis-wartebereich.jpg` | Praxis → Räume | quer |
| `praxis-behandlungsraum.jpg` | Praxis → Räume | quer |
| `praxis-ultraschall.jpg` | Praxis → Räume | quer |
| `team-mohammad-hussein.jpg` | Team → Arzt | hoch |
| `team-2.jpg`, `team-3.jpg`, `team-4.jpg` | Team → Praxisteam (Namen in `config.js`) | hoch |

## Logo

- **Praxislogo:** `assets/logo-praxis.svg` – Herz aus Händen mit Familie, Kreuz, Stethoskop und EKG-Linie, in Blaugrün
  (#1A5A5C, #3A9A8C, #7FD3B4) passend zur Praxiswand. Die ursprüngliche blaue Fassung liegt als `assets/logo-praxis-blau.svg` bei.
  Vektorisiert aus der Visitenkarte (die Vorlage war nur als kleines Bild im PDF enthalten). Liegt die Original-Vektordatei
  der Grafikerin/des Grafikers vor (AI, EPS, SVG oder PDF), bitte damit ersetzen.
  Abgeleitet: `favicon-32.png`, `apple-touch-icon.png`, `logo-praxis-512.png`, `logo-mono.png` (einfarbig, Wasserzeichen in Foto-Platzhaltern).
- **3D-Logo (Startseite, drehend):** in Blender aus dem Vektor-Logo gebaut – weiße Medaille, Logo-Teile je Farbe erhaben, beidseitig.
  Dateien in `assets/logo-3d/`: `praxis-logo-3d.blend` (Quelle), `praxis-logo-3d.glb` (3D-Modell), `emblem-spin.webp`
  (Drehung, 120 Bilder, 6 s) und `emblem-spin-poster.webp` (Standbild). Erzeugen mit `praxis3d.py` und `assemble.py`.
  Die Seite zeigt zuerst das Standbild und lädt die Drehung nach; bei „Bewegung reduzieren“ bleibt das Standbild.

## Texte und Sprachen

Alle Texte liegen in `js/lang/de.js`, `en.js`, `ar.js`, `uk.js`, `ro.js` – gleiche Schlüssel in jeder Datei.
Deutsch steht zusätzlich direkt im HTML (für Suchmaschinen und ohne JavaScript).
Eine andere Sprache direkt aufrufen: `?lang=ar`, `?lang=uk`, `?lang=ro`, `?lang=en`.

Farben: gewählt ist Palette 7 „Praxis-Grün“ (Salbeigrün der Empfangswand, #2F5F48 für Text und Knöpfe, #6E9A7C/#8CC3A0 als Schmuck) – alle Werte im `:root`-Block am Anfang von `css/styles.css`. Die frühere blaue Palette 6 „Logo-Farben“ bleibt als `?palette=6` erhalten. Helle Grüntöne nur als Schmuck, als Text die dunkleren Stufen `--sky-text` und `--teal-text` (Kontrast ≥ 4,5:1).
Die anderen Paletten bleiben zum Vergleichen erhalten: `?palette=1` … `?palette=5` an eine Adresse anhängen (5 = frühere Wahl „Ozeanblau & Sand“)
(z. B. `index.html?palette=1`) – unten links erscheint dann eine Leiste zum Umschalten.

## Design-Regeln

Im Repository liegt der Skill `ui-ux-pro-max` (`.claude/skills/ui-ux-pro-max`) mit Regeln zu Barrierefreiheit,
Bedienung und Bewegung. Empfehlungen für Arztpraxen abrufen:

```
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "medical clinic" --design-system
```

Umgesetzt sind u. a.: sichtbarer Fokusrahmen in Praxisblau, Fokus nie unter dem festen Kopf, Tipp-Feedback,
sanftes Einblenden beim Scrollen (aus bei „Bewegung reduzieren“), Kontrast mind. 4,5 : 1.
Farben und Schriften bleiben bewusst bei Palette 6 und den selbst gehosteten Schriften (keine Google Fonts, DSGVO).

## Werkzeuge

Seiten erzeugen, Texte prüfen, Screenshots und Tests: siehe [`tools/README.md`](tools/README.md).
HTML-Seiten werden aus `tools/pages_content.py` erzeugt – Änderungen dort machen, dann `python3 tools/build_pages.py`.

## Lokal ansehen

```
python3 -m http.server 8000
```

Dann <http://localhost:8000> öffnen.

## Datenschutz

Die Seite lädt keine externen Ressourcen (keine Google Fonts, keine eingebettete Karte, kein Tracking, keine Cookies).
Google Maps öffnet sich nur über den Link „Route planen“. Kein Kontaktformular – Anfragen laufen per Telefon oder E-Mail.

## QR-Code

`assets/qr/` – QR-Code zur Website (https://www.hausarztpraxishildennord.de), Praxisblau mit Logo in der Mitte
(Fehlerkorrektur H, mit jsQR geprüft):

- `qr-website.svg` / `.png` (2000 × 2000 px) – nur der Code
- `qr-website-mit-text.svg` / `.png` – mit Adresse darunter
- `QR-Code-Hausarztpraxis-Hilden-Nord.pdf` – A4 zum Drucken (Seite 1: mit Praxisname und Adresse, Seite 2: nur der Code), Vektor

Für Druck die SVG-Datei verwenden (beliebig skalierbar). Mindestgröße im Druck: ca. 2 × 2 cm.

## Suchmaschinen (Google)

`python3 tools/build_pages.py` erzeugt außer den Seiten auch `sitemap.xml` und `robots.txt`. Jede Seite hat eine
kanonische Adresse (`<link rel="canonical">`) und Open-Graph-Angaben mit `assets/og-image.jpg` (Vorschaubild beim
Teilen, 1200 × 630). Die Startseite enthält strukturierte Daten (Schema.org `MedicalClinic`) aus `js/config.js`;
Öffnungszeiten dort erst ergänzen, wenn sie bestätigt sind.
In der Google Search Console die Domain bestätigen und `sitemap.xml` einreichen.
