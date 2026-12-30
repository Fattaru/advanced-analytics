# Advanced Analytics: Lastprognose und Beschaffung eines Stadtwerks

Lehrmaterial für das Modul *Advanced Analytics* (Master DEB, Hochschule Albstadt-Sigmaringen).

[![In Colab öffnen](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Fattaru/advanced-analytics/blob/main/Lastprognose.ipynb)

**Leitfrage:** Wann ist eine bessere Lastprognose auch wirtschaftlich etwas wert?

Gerechnet wird durchgehend in Viertelstunden.

## Start

1. Auf die Schaltfläche *Open in Colab* klicken und mit einem Google-Konto anmelden.
2. *Datei → Kopie in Drive speichern*.
3. Die Zellen von oben nach unten ausführen (*Umschalt + Enter*).

Netzlast und Temperatur lädt das Jupyter-Notebook automatisch. Für Kapitel 6 brauchen Sie zusätzlich den Link zu den Preisdaten, den Sie in der Lehrveranstaltung erhalten.

## Inhalt

| Datei | Inhalt |
|---|---|
| `Lastprognose.ipynb` | Jupyter-Notebook mit gemeinsamem Beispiel und 16 Einzelfragen |
| `daten/netzlast_transnetbw.csv` | Netzlast der Regelzone TransnetBW, 01.01.2024 bis 27.12.2026, MWh je Viertelstunde, deutsche Ortszeit |
| `daten/temperatur_ulm.csv` | Lufttemperatur in 2 m Höhe, Station Ulm-Mähringen (15444), 31.12.2023 bis 27.12.2026, °C, stündlich, UTC (im Notebook auf Viertelstunden interpoliert) |

## Datenquellen und Lizenzen

- **Netzlast:** Bundesnetzagentur | SMARD.de, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Änderungen: Auszug (nur Spalte Netzlast), als CSV gespeichert.
- **Temperatur:** Deutscher Wetterdienst, [Climate Data Center](https://opendata.dwd.de/climate_environment/CDC/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Änderungen: Auszug, historische und aktuelle Datei verbunden, Fehlwerte als leere Felder.
- **Day-Ahead-Preise und reBAP** sind nicht enthalten.

Die Last des Stadtwerks im Notebook ist ein vereinfachtes Beispiel: die herunterskalierte Netzlast der Regelzone, keine echte Kundenlast.
