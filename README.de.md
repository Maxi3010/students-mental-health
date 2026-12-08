# 🧠 Psychische Gesundheit von Studierenden – SQL-Analyse

[English](README.md) · **Deutsch**

Dieses Projekt untersucht, wie sich die **Aufenthaltsdauer** auf die **Werte zur psychischen Gesundheit** (PHQ-9, SCS, ASISS) internationaler Studierender auswirkt.

## 📌 Worum es geht
Eine SQL-Analyse, die internationale Studierende nach Aufenthaltsdauer gruppiert und berechnet:
- Anzahl internationaler Studierender
- Durchschnittlicher PHQ-9-Wert (todep)
- Durchschnittlicher SCS-Wert (tosc)
- Durchschnittlicher ASISS-Wert (toas)

## 🛠 Tech Stack
- SQL
- SQLite / MySQL / PostgreSQL (je nach Umgebung)

## ✨ Funktionen
- Nur internationale Studierende berücksichtigen
- Nach Aufenthaltsdauer aggregieren
- Gerundete Durchschnittswerte der Diagnose-Scores
- Ergebnisse absteigend nach Aufenthaltsdauer sortiert

## 🔍 Die SQL-Abfrage

```sql
SELECT
  stay,
  COUNT(*)                     AS count_int,
  ROUND(AVG(todep), 2)         AS average_phq,
  ROUND(AVG(tosc), 2)          AS average_scs,
  ROUND(AVG(toas), 2)          AS average_as
FROM students
WHERE inter_dom = 'Inter'
GROUP BY stay
ORDER BY stay DESC;
```
