# Changelog

Änderungen an der Website von Andreas Göttl IT Service. Ton, Sie-Anrede und
Farbwelt (#f5f1e8, Light/Dark) wurden dabei nicht angetastet.

## 2026-11-30 – Datenschutz für die Kundenseite, Direktlinks

- Datenschutzerklärung: neue Abschnitte „Rechnungen und Angebote online (invoice.andreas-goettl.de)“ (eigener Server, Cloudflare-Tunnel, keine Cookies) und „Versand per E-Mail“ (SMTP2GO, EU-Server). „Ihre Rechte“ ist jetzt Abschnitt 10.
- `andreas-goettl.de/#impressum` und `/#datenschutz` öffnen das jeweilige Fenster direkt (Links von der Kundenseite). Cache-Busting `script.js?v=2`.

## 2026-11-29 – Impressum aktualisiert

- „Angaben gemäß § 5 TMG“ → „§ 5 DDG“ (TMG seit 14.05.2024 außer Kraft).
- Hinweis und Link zur EU-OS-Plattform entfernt (Plattform seit 20.07.2025 eingestellt). Hinweis zur Verbraucherschlichtung bleibt.

## 2026-11-29 – Kurze Preisbox

- Preisbox im Kontaktbereich auf das Wesentliche gekürzt (50 €/Std., erste Einschätzung kostenlos) mit Link, der die FAQ „Was kostet die Hilfe?“ öffnet. Takt, Mindestzeiten, Anfahrt und § 19 UStG stehen vollständig in der FAQ.

## 2026-11-29 – Preismodell konkretisiert

- Preisbox und FAQ „Was kostet die Hilfe?“ (sichtbar und JSON-LD) an das neue Preismodell angepasst: 50 €/Std. für Privat- und Geschäftskunden, erste telefonische Einschätzung kostenlos (bis ca. 15 Min.), 15-Minuten-Takt zu 12,50 €, mindestens 15 Min. Fernwartung bzw. 30 Min. vor Ort, Anfahrt 0,50 €/gefahrenem km (Hin- und Rückfahrt ab Roßbach), mindestens 10 €, keine Fahrzeit. Kleinunternehmer-Hinweis (§ 19 UStG, Endpreise) ergänzt. Gleiche Werte wie in BelegFlow.

## 2026-11-29 – Einheitliche Preisangabe

- Preis im Kontaktbereich und in der FAQ (sichtbar und JSON-LD) vereinheitlicht: erste Einschätzung kostenlos, danach 50 €/Std. im 15-Minuten-Takt (12,50 € je angefangene 15 Minuten), vor Ort und per Fernwartung gleich; bei Vor-Ort-Terminen zzgl. 0,50 €/km für Hin- und Rückfahrt ab Roßbach, vorab genannt. „In der Regel“ entfällt.

## 2026-11-09 – Kürzere Seite mit sichtbarem Profil

- Gesamtseite auf vier Bereiche gestrafft: Einstieg, Leistungen, persönliche Vorstellung mit Profilverweisen, Kontakt mit FAQ.
- Große Leistungskarten durch kompakte Bild-/Textzeilen ersetzt; alle fünf Leistungen bleiben enthalten. Das große Einstiegsbild entfällt auf schmalen Displays, die doppelte Kontaktbox und wiederholte Leistungs-Pills entfallen.
- „Warum ich“ und die zuvor ergänzte große Profilsektion zusammengeführt: echtes Porträt, kurze Arbeitsweise, auffälliger Profilbutton und direkte Links zu Projekten/Blog.
- Einzugsgebiet in den Kontaktbereich integriert. Kontakt und FAQ stehen am Desktop nebeneinander, mobil Kontakt zuerst. Alle fünf FAQ-Antworten, Preisangabe und Kontaktkanäle erhalten. Fragen durchgehend in Sie-Anrede.
- Hauptnavigation und früher Profilhinweis führen zum kompakten persönlichen Bereich; Profilverweis auch im Footer. Alte Anker #warum-ich und #einzugsgebiet bleiben erreichbar. Doppelte Abstände bei Sprungnavigation korrigiert.
- Vorher/Nachher am gleichen lokalen Server-Setup mit geladenen Originalbildern und geschlossenen FAQ: bei 390px ca. 7.965 → 3.535px Seitenhöhe (−56%), bei 1440px ca. 5.241 → 2.252px (−57%). Das sind Layoutmessungen, keine gemessenen Conversion-Steigerungen.
- Geprüft: 320/390/760/768/1024/1440px in beiden Themes ohne horizontalen Überlauf oder defekte geladene Bilder. Fünf Leistungen, fünf FAQ und drei Profilziele vorhanden. Mobile Navigation, FAQ per Klick/Tastatur, Impressum/Escape, eindeutige IDs und interne Anker geprüft; JavaScript-Syntax gültig. Kein Produktionsdeployment.

## 2026-07-06

### SEO & Auffindbarkeit

- JSON-LD: `priceRange` von generisch "€€" auf konkret "50 €/Std." geändert
  und `openingHoursSpecification` mit den echten Erreichbarkeitszeiten
  ergänzt (Mo–Do 18–20:30, Fr 13–20:30, Sa/So 9–13 Uhr).
- LocalBusiness- und FAQPage-Structured-Data, sitemap.xml, robots.txt sowie
  Meta-/OG-/Twitter-Tags waren bereits vorhanden und korrekt – nur das
  `lastmod`-Datum der sitemap.xml aktualisiert.
- Alt-Texte aller Bilder geprüft: waren bereits durchgängig beschreibend,
  keine Änderung nötig außer beim neuen Bild.

### Inhalt

- Neue Leistungskarte "Smartphone und Tablet" im Leistungen-Bereich
  ergänzt (Einrichtung, Fotos sichern, Apps) inkl. Eintrag in der
  JSON-LD-Leistungsliste.
- Neuer Abschnitt "Einzugsgebiet" mit kurzem, unaufdringlichem Absatz zu
  Arnstorf, Eggenfelden, Pfarrkirchen und Simbach am Inn.
- Abschnitt "Kundenstimmen" vorbereitet, aber als HTML-Kommentar
  deaktiviert (inkl. passendem CSS) – Aktivierung erst, wenn echte
  Bewertungen vorliegen.
- Footer-Zeile mit Links zu Malt-, Fiverr- und Upwork-Profil vorbereitet,
  aber ebenfalls auskommentiert. Aktivierung erst nach
  Nebentätigkeits-Zustimmung und wenn die Profile live sind.

### Technik & Qualität

- Kontrastwerte (Text/Hintergrund, hell und dunkel) rechnerisch geprüft:
  alle Kombinationen liegen über dem WCAG-AA-Grenzwert von 4.5:1.
- Fokus-Zustände für Tastaturbedienung, Lazy-Loading bei Bildern unterhalb
  des ersten Bildschirms und aria-Labels bei den Icon-Links
  (WhatsApp/Instagram/LinkedIn) waren bereits vorhanden und wurden nicht
  verändert.
- 404-Seite existierte bereits im Stil der Website.
- `assets/smartphone.webp`: die von dir hochgeladene Datei war tatsächlich
  ein 3,8 MB JPEG mit falscher `.webp`-Endung (6108×4072 px). Auf 900×600
  echtes WebP verkleinert (jetzt 22 KB), konsistent mit den anderen
  Leistungsbildern.

## Offene Punkte (manuell zu erledigen)

- **Google Business Profile** anlegen und mit den echten Öffnungszeiten
  und der Adresse befüllen.
- **Google Search Console** einrichten und die Domain verifizieren,
  sitemap.xml dort einreichen.
- **Kundenstimmen aktivieren**: sobald erste echte Bewertungen vorliegen,
  den auskommentierten Abschnitt in `index.html` (Suche nach
  "Kundenstimmen") einkommentieren und mit echten Zitaten befüllen.
- **Malt-/Fiverr-/Upwork-Zeile aktivieren**: erst nach Zustimmung zur
  Nebentätigkeit und wenn die Profile live sind – auskommentierten
  Abschnitt im Footer von `index.html` einkommentieren.
- **Aufräumen**: im `assets/`-Ordner liegt eine Datei
  `rmartinr-phone-8594571.jpg:Zone.Identifier` (Windows/WSL-Metadaten-Rest
  ohne Inhalt, vermutlich vom Download des Smartphone-Fotos). Kann
  gefahrlos gelöscht werden, wurde hier bewusst nicht automatisch entfernt.
- Optional prüfen: reales Lighthouse-Audit im Browser fahren (Performance,
  insbesondere auf einem echten Mobilgerät/Verbindung), da hier nur
  statisch geprüft wurde (Kontrast, Fokus, Lazy-Loading, HTML-Struktur).
