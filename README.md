# PoC: Agentische Qualitätssicherung

**Kann ein KI-Agent Testergebnisse auswerten, ohne dass die Kontrolle über die Freigabe verloren geht?**

Dieser Proof of Concept verarbeitet einen echten Testlauf gegen den [Toolshop](https://github.com/testsmith-io/practice-software-testing), eine Übungsanwendung für Softwaretests. Ein KI-Agent schlägt vor, warum Tests fehlgeschlagen sind. Risiken und Freigabe berechnen feste Regeln. Jeder Schritt steht in einem Protokoll.

## Ergebnis

Testlauf vom 30.12.2026, lokal gegen die Variante `sprint5`:

| Kennzahl | Wert |
| --- | --- |
| Playwright-Tests | 26 |
| Grün / rot / blockiert | 18 / 5 / 3 |
| Offene Risiken mit Schwere „Hoch“ | 2 |
| Funktionen ohne Test in dieser Suite | 10 von 17 |
| **Empfehlung** | **Keine Freigabe** |

Die wichtigsten Befunde:

| Befund | Schwere | Nachweis |
| --- | --- | --- |
| R1: Kunden können fremde Rechnungen über GraphQL lesen | Hoch | bestätigt |
| R2: Derselbe Warenkorb ergibt zwei Rechnungen | Hoch | bestätigt |
| R3: Die Kasse leert ausgefüllte Adressfelder, wenn das Kundenprofil spät lädt | Mittel | Verdacht |

Nur zwei der fünf roten Tests belegen einen Fehler im Shop. Einer enthält selbst einen Fehler, bei zweien leert die Kasse die Adressfelder (R3). Die drei blockierten Tests brauchen eine andere Shop-Variante.

## So funktioniert es

```mermaid
flowchart LR
    A[Testergebnisse] --> B[Execution<br/>liest ein]
    B --> C[Defect-Agent<br/>KI schlägt Ursachen vor]
    B --> D[Risk<br/>Eintritt × Schaden]
    D --> E[Freigaberegel]
    C --> F[Reporting]
    E --> F
    F --> G{Mensch entscheidet}
```

| Baustein | Aufgabe | KI |
| --- | --- | --- |
| Execution | Testergebnisse einlesen | nein |
| Defect | Belege lesen, Ursache je Test vorschlagen | **ja** |
| Risk | Schwere aus Eintritt × Schaden berechnen | nein |
| Freigaberegel | Empfehlung nach festen Regeln ableiten | nein |
| Reporting | Bericht und Protokoll schreiben | nein |

Der Defect-Agent arbeitet in einer Schleife: Er wählt ein Werkzeug, liest das Ergebnis und entscheidet über den nächsten Schritt.

## Leitplanken

| Risiko beim KI-Einsatz | Maßnahme |
| --- | --- |
| KI erfindet Tests oder Ursachen | Nur bekannte Tests und eine feste Liste von Ursachen sind erlaubt |
| KI rät ohne Beleg | Der Auftrag verlangt dann „Ungeklärt“ |
| KI beeinflusst die Freigabe | Die Freigaberegel bekommt die KI-Vorschläge nicht |
| Kosten laufen davon | Höchstens 8 Schritte, Abbruch nach dem Schritt, der 30.000 Tokens erreicht |
| Niemand kann es nachvollziehen | Jeder Werkzeugaufruf steht in `protokoll.jsonl` |
| Vorschläge gelten ungeprüft als wahr | Der Bericht zeigt „noch nicht“ geprüft, bis ein Mensch entscheidet |

## Ausprobieren

Voraussetzung ist Python ab 3.10. Weitere Pakete sind nicht nötig.

```bash
python poc.py --modus replay                 # KI-Antworten aus der Aufzeichnung, kostenlos
python poc.py --modus regeln                 # dieselbe Arbeit ohne KI
python -m unittest discover -s tests -v      # Tests des PoC
```

Mit eigenem API-Schlüssel, dieser Modus kostet Geld:

```bash
export ANTHROPIC_API_KEY="..."
python poc.py --modus live
```

Bericht und Protokoll liegen danach im Ordner `ausgabe/`. Mit `--gate` endet das Programm mit Exit-Code 1, wenn keine Freigabe empfohlen wird oder Testergebnisse fehlen.

**Vorschläge prüfen:** Entscheidungen kommen in `daten/entscheidungen.csv`, zum Beispiel:

```csv
test,entscheidung,von
02 Suche liefert nur passende Produkte,bestätigt,Testteam
```

## Vergleich: mit und ohne KI

| | Nur Regeln | Mit KI (Aufzeichnung) |
| --- | --- | --- |
| Tests mit Ursachenvorschlag | 0 von 8 | 8 von 8 |
| Freigabeempfehlung | Keine Freigabe | Keine Freigabe |

Der Vergleich zeigt, was die KI beiträgt, aber nicht, wie oft sie richtig liegt. Dafür müssten Menschen dieselben Tests unabhängig beurteilen.

## Grenzen

- Der PoC wertet Ergebnisse aus. Er führt die Playwright-Tests nicht selbst aus, sie liegen nicht in diesem Repository.
- Die Aufzeichnung enthält die Zuordnungen, die Claude bei der Auswertung des Testlaufs getroffen hat. Sie ist kein Mitschnitt des Live-Modus.
- Der Live-Modus ist umgesetzt, aber noch nicht gegen die echte API erprobt. Die Daten enthalten bisher keine Fehlermeldungen, deshalb sollte er oft „Ungeklärt“ melden.
- Eintritt und Schaden der Risiken sind Vorschläge und nicht von einem Team bestätigt.
- Nicht gemessen: Last, Codeabdeckung, Firefox, Safari und Mobilgeräte.

## Nächste Schritte

1. Fehlermeldungen aus dem Playwright-Report übernehmen, damit der Agent echte Belege hat
2. Live-Modus erproben und die Trefferquote gegen menschliche Urteile messen
3. Playwright-Tests bei jeder Änderung automatisch auf GitHub ausführen
4. Weitere Agenten ergänzen: Requirements, Test Design, Test Data, Automation

## Aufbau

```text
poc.py                      Agenten, Regeln und Kommandozeile
daten/tests.csv             26 Testergebnisse
daten/risiken.csv           3 Risiken
daten/funktionen.csv        17 Funktionen des Toolshops
daten/aufzeichnung.json     Gespeicherte KI-Zuordnungen
daten/entscheidungen.csv    Entscheidungen von Menschen
tests/test_poc.py           9 Tests für Ergebnisse und Leitplanken
.github/workflows/poc.yml   Tests und Bericht bei jedem Push
```

## Transparenz

Dieses Projekt ist mit Unterstützung von Claude (Anthropic) entstanden, auch Code und Text. Der Toolshop ist ein Projekt von Testsmith und gehört nicht zu diesem Repository.

## Beispielreport
![ReportExample](reportExample.png)

![ReportExample](reportExample2.png)
