# Testplan – Weather Data

## 1. parse_time()

| Testfall | Eingabe | Erwartetes Ergebnis |
|---|---|---|
| Normalfall | "14:21" | 861 |
| Unterer Grenzwert | "00:00" | 0 |
| Oberer Grenzwert | "23:59" | 1439 |
| Ohne führende Nullen | "9:5" | 545 |
| Ungültige Stunde | "24:00" | ValueError |
| Ungültige Minute | "23:60" | ValueError |
