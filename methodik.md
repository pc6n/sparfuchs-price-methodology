# Methodik

Dieses Dokument beschreibt, wie [Sparfuchs24.ch](https://sparfuchs24.ch)
Preise verschiedener Schweizer Detailhändler vergleichbar macht.

---

## 1. Preisnormalisierung

Produkte werden in unterschiedlichen Packungsgrössen verkauft. Ein direkter
Preisvergleich ist daher nur sinnvoll, wenn alle Preise auf eine gemeinsame
**Referenzeinheit** umgerechnet werden.

| Produktkategorie | Referenzeinheit |
|---|---|
| Fleisch, Käse, Gemüse | CHF pro kg |
| Getränke, Milch | CHF pro Liter |
| Eier, Windeln, Batterien | CHF pro Stück |

### Berechnungsbeispiel

Ein Pouletbrust-Produkt kostet CHF 8.50 für 370 g:

```
Preis pro kg = 8.50 / 0.370 = CHF 22.97/kg
```

Dieses normalisierte Ergebnis wird mit gleichartigen Produkten anderer Händler
verglichen.

## 2. Umgang mit Aktionen

Produkte können einen regulären Preis und einen Aktionspreis haben. Im
Vergleich verwenden wir immer den **aktuell gültigen Preis** – ist ein Produkt
in Aktion, wird der Aktionspreis angezeigt.

Zusätzlich wird erfasst:

- **ist_aktion** – ob der aktuelle Preis ein Aktionspreis ist
- **rabatt_prozent** – prozentualer Rabatt gegenüber dem Normalpreis
- **originalpreis** – der reguläre Preis ohne Aktion

So können Nutzer erkennen, ob ein scheinbar günstiger Preis ein dauerhafter
Tiefpreis oder ein temporäres Angebot ist.

## 3. Packungsgrössen

Verschiedene Händler verkaufen das gleiche Produkt in unterschiedlichen
Packungsgrössen. Um dies fair abzubilden:

1. **Mengenangabe erfassen** – z. B. 500 g, 1 kg, 370 g
2. **Einheit normalisieren** – Gramm werden in Kilogramm umgerechnet,
   Milliliter in Liter
3. **Einheitspreis berechnen** – Preis geteilt durch Menge in Referenzeinheit

### Beispiel

| Produkt | Preis | Menge | Preis/kg |
|---|---|---|---|
| Pouletbrust Coop | CHF 8.30 | 370 g | CHF 22.43/kg |
| Pouletbrust Lidl | CHF 5.99 | 300 g | CHF 19.97/kg |
| Pouletbrust Migros | CHF 8.60 | 400 g | CHF 21.50/kg |

## 4. Suisse Garantie

Für bestimmte Produktkategorien (Fleisch, Milch) ist die Herkunft relevant.
Produkte mit dem Label **Suisse Garantie** werden separat gekennzeichnet.

Nutzer können im Preisvergleich filtern, ob sie nur Produkte mit Schweizer
Herkunft sehen möchten – oder alle verfügbaren Angebote.

## 5. Gültigkeitszeiträume

Jeder Preiseintrag kann einen Gültigkeitszeitraum haben:

- **valid_from** – ab wann der Preis gilt
- **valid_to** – bis wann der Preis gilt

Einträge ohne Enddatum gelten als dauerhaft gültig. Abgelaufene Einträge
werden im Vergleich nicht mehr angezeigt.

## 6. Aktualisierungsfrequenz

Preisdaten werden **täglich** aktualisiert. Sobald Händler neue Prospekte
oder Preisänderungen publizieren, werden die Daten innerhalb weniger Stunden
übernommen.

---

Weitere Informationen: [sparfuchs24.ch](https://sparfuchs24.ch)
