# Sparfuchs – Preisvergleichs-Methodik (Schweiz)

[![Lizenz: MIT](https://img.shields.io/badge/Lizenz-MIT-green.svg)](LICENSE)
[![Made in Switzerland](https://img.shields.io/badge/Made%20in-Switzerland%20%F0%9F%87%A8%F0%9F%87%AD-red)](https://sparfuchs24.ch)

Dieses Repository dokumentiert die Methodik und Datenstruktur hinter
**[Sparfuchs24.ch](https://sparfuchs24.ch)** – einer Schweizer Plattform zum
Vergleich von Lebensmittelpreisen bei Coop, Migros, Denner, Lidl, Aldi, Spar
und Ottos.

Ziel ist Transparenz darüber, wie Preise normalisiert (Preis pro kg / Liter /
Stück) und über Händler hinweg verglichen werden.

> **Hinweis:** Dieses Repository enthält weder Produktionscode noch vollständige
> Datensätze. Es dient ausschliesslich der Dokumentation unserer Methodik und
> Datenstruktur.

---

## Inhalt

| Datei / Ordner | Beschreibung |
|---|---|
| [methodik.md](methodik.md) | Detaillierte Beschreibung der Vergleichsmethodik |
| [beispieldaten/](beispieldaten/) | Vereinfachte Beispieldaten (CSV) |
| [schema/](schema/) | JSON Schema der Produktdatenstruktur |
| [LICENSE](LICENSE) | MIT-Lizenz |

## Überblick

Sparfuchs24 aggregiert täglich Preisdaten der grössten Schweizer
Detailhändler. Um einen fairen Vergleich zu ermöglichen, werden alle Preise
auf eine gemeinsame Referenzeinheit normalisiert – typischerweise **CHF pro
Kilogramm** oder **CHF pro Liter**.

Mehr dazu in der [Methodik-Dokumentation](methodik.md).

## Beispieldaten

Im Ordner [`beispieldaten/`](beispieldaten/) liegt eine CSV-Datei mit ca. 20
vereinfachten Einträgen. Diese zeigen die Datenstruktur und das
Normalisierungsprinzip, enthalten aber keine echten Produktionspreise.

## Datenschema

Der Ordner [`schema/`](schema/) enthält ein JSON Schema, das die Struktur
eines Produkteintrags im Preisvergleich beschreibt.

## Mitmachen

Fragen, Vorschläge oder Fehler? Gerne ein
[Issue](https://github.com/sparfuchs24/sparfuchs-price-methodology/issues)
erstellen.

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](LICENSE).

---

**[sparfuchs24.ch](https://sparfuchs24.ch)** – Dein smarter Preisradar für die Schweiz.
