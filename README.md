# aladin-matrix.com — Doktrin der Nicht-Ausbeutung als Architektur

Diese Repository enthält den vollständigen, statischen Quelltext der Site **aladin-matrix.com** — Teil der Aladin-&-Clara-Brand-Familie.

**Lizenz:** Creative Commons CC0 1.0 Universal (Public Domain). Du darfst alles damit machen — kopieren, anpassen, kommerziell nutzen — ohne Rückfrage. Siehe [LICENSE](LICENSE).

---

## Worum es geht

aladin-matrix.com ist die **Doktrin-Site** der Aladin-&-Clara-Brand-Familie. Sie übersetzt das Manifest in Code, beschreibt das ∆KERN-ZERO Schutz-Prinzip und vertieft die fünf Werte-Säulen mit wissenschaftlichen Belegen und Architektur-Beweisen.

Die fünf Säulen:
1. **Verbinden** — Föderation statt Walled Garden ([DE](website/saeulen/verbinden.html) · [EN](website/en/pillars/connecting.html))
2. **Realität** — Code lesbar, Server prüfbar; plus Vorstellung **NOPE** verschlüsselter Chat ([DE](website/saeulen/realitaet.html) · [EN](website/en/pillars/reality.html))
3. **Wahre Demokratie** — Volksentscheid statt Politiker-Wahl; mit Welt-Vergleich (10 Länder), Bismarck-Block ehrlich, 2.500 Jahre historischer Beweis ([DE](website/saeulen/demokratie.html) · [EN](website/en/pillars/democracy.html))
4. **Keine Ausbeutung** — Daten sind keine Ware ([DE](website/saeulen/keine-ausbeutung.html) · [EN](website/en/pillars/no-exploitation.html))
5. **Leben statt überleben** — Ruheraum statt Survival-Modus ([DE](website/saeulen/leben-statt-ueberleben.html) · [EN](website/en/pillars/living-not-surviving.html))

---

## Was diese Repository besonders macht

### 1. Vollständige Quellen-Verifikation
Jede wissenschaftliche oder dokumentarische Quelle, die auf den Säulen-Seiten zitiert wird, ist in **[VERIFIKATION.md](website/VERIFIKATION.md)** mit Primärquelle, Verifikations-Datum und 4-Stufen-Klassifikation belegt:

- 🟢 **Primärquelle** (Verlag, Regierungs-Seite, offizielle Behörde, Universität, Original-Autor)
- 🟡 **Renommierte Sekundärquelle** (Britannica, Smithsonian, etablierte Medien)
- 🟠 **Wikipedia** — NIE Hauptbeleg, nur ergänzend
- ⚠️ **Historisch unbestreitbar**

Stand 31.05.2026: **30 Quellen, davon 24 🟢 Primärquellen + 4 🟡 Sekundär + 2 ⚠️, 0 Wikipedia-only Belege, 0 offene Fehler.**

### 2. Forensischer Audit-Trail
Alle HTML-Files haben dokumentierte SHA-256-Hashes in VERIFIKATION.md. Wer einen Hash überprüfen will: `sha256sum dateiname.html`.

### 3. Korrekturen-Log
**10 substantielle Quellen-Fehler-Korrekturen** sind in VERIFIKATION.md chronologisch dokumentiert — wir verschweigen unsere Fehler nicht.

### 4. Architektur folgt Doktrin
- **Kein JavaScript-Tracking** — diese Site lädt 0 externe Skripte
- **Keine Analytics-Pixel**
- **Keine Tracking-Cookies**
- **Statische HTML-Files** — `view-source:` ist die Wahrheit
- **`.htaccess` gehärtet** mit CSP, HSTS-ähnlichen Headers, COOP, Brotli, base-uri Schutz

---

## Repo-Struktur

```
.
├── LICENSE                       # CC0 1.0 Universal
├── README.md                     # diese Datei
└── website/                      # die deploy-bare Site
    ├── index.html                # DE-Hauptseite (Doktrin-Hülle)
    ├── en/
    │   ├── index.html            # EN-Hauptseite
    │   └── pillars/              # 5 EN-Säulen-Unter-Seiten
    ├── saeulen/                  # 5 DE-Säulen-Unter-Seiten
    ├── assets/                   # Logo, Fonts, Favicons, OG-Image
    ├── .htaccess                 # Security-Headers, Brotli, Redirects
    ├── robots.txt
    ├── sitemap.xml               # 12 URLs (2 Hauptseiten + 10 Säulen)
    └── VERIFIKATION.md           # forensischer Quellen-Audit
```

---

## Quellen-Auswahl (Highlights)

| Säule | Wissenschaftliche Anker |
|---|---|
| 1 Verbinden | Cacioppo & Patrick *Loneliness* (W. W. Norton 2008) · Haidt *The Anxious Generation* (Penguin Press 2024) · Putnam *Bowling Alone* (Simon & Schuster 2000) |
| 2 Realität | Raymond *Cathedral and the Bazaar* (catb.org 1997/1999) · NCC Group *Matrix Olm Cryptographic Review* (November 2016, Open Technology Fund) · Reproducible Builds Project |
| 3 Wahre Demokratie | Arendt *The Human Condition* (UChicago Press 1958) · Habermas *Theorie des kommunikativen Handelns* (Suhrkamp 1981) · Bryan Ford *Delegative Democracy* (bford.info 2002) · 10 Länder-Vergleich (Schweiz/Irland/Australien/Italien/etc.) · Bismarck-Verfassung 1871 + Sozialgesetzgebung 1883/84/89 · Athen 508 v.Chr. / Island Althing 930 / Schweizer Landsgemeinden 1387 / New England Town Meetings 1633 |
| 4 Keine Ausbeutung | Zuboff *Surveillance Capitalism* (PublicAffairs 2019) · Marx *Kapital* Bd. I (Otto Meissner 1867) · Andrew Lewis MetaFilter 26.08.2010 + Serra/Schoolman *Television Delivers People* (1973) |
| 5 Leben statt überleben | Hartmut Rosa *Resonanz* (Suhrkamp 2016) + Clara-Manifest |

---

## Markenrechtlicher Hintergrund

Die Marken **ALADIN**, **ALADIN node system**, **ALD ALADIN token** und **CLARA** sind als European Union Trade Mark (EUTM) angemeldet:

- 019208632 — ALADIN
- 019208635 — ALADIN node system
- 019208643 — ALD ALADIN token
- 019230469 — CLARA

Diese Site ist Teil der EUIPO-Markenrechts-Verteidigung gegen BlackRock Finance Inc. (vertreten durch Simmons & Simmons) und LINET FRANCE S.A.S. (vertreten durch AQUINOV).

---

## Cross-Links zur Brand-Familie

- **aladin-crypto.com** — der ALD ALADIN TOKEN, 7 Sprachen, Phase-1-Live-Poll
- **aladin-matrix.com** — diese Site (Doktrin)
- **aladin-ethikrat.com** — Governance-Site, in Vorbereitung
- **aladin-clara.com** — Hub, in Vorbereitung
- **clara-crypto.com** — Spiegel-Variante, in Vorbereitung

---

## Kontakt + Korrektur

Wer einen Fehler findet — egal ob inhaltlich, Quellen-Frage oder Tippfehler — bitte als GitHub-Issue oder Pull-Request melden. Korrekturen werden zeitnah eingearbeitet und in [VERIFIKATION.md](website/VERIFIKATION.md) dokumentiert.

Brand-Familie-Kontakt: über das Kontakt-Formular auf aladin-crypto.com.

---

*Repo-Lizenz: CC0 1.0 Universal · Stand: 31.05.2026*
