# Uitgebreide SQL Oefeningen (CTE, procedures, langere queries)

Hieronder vind je 10 grotere SQL-oefeningen die meerdere gevorderde concepten combineren, zoals CTE's, procedures, recursie, window functies, en complexe joins. Elke oefening bevat een uitgewerkte oplossing en uitleg.

---

## 1. Geef per team het totaal aantal boetes van alle spelers, maar alleen voor teams met meer dan 2 verschillende spelers (CTE)
```sql
WITH teams_met_meer_spelers AS (
  SELECT teamnr
  FROM teams
  GROUP BY teamnr
  HAVING COUNT(DISTINCT spelersnr) > 2
)
SELECT t.teamnr, COUNT(b.betalingsnr) AS aantal_boetes
FROM teams t
JOIN spelers s ON t.spelersnr = s.spelersnr
JOIN boetes b ON s.spelersnr = b.spelersnr
JOIN teams_met_meer_spelers tm ON t.teamnr = tm.teamnr
GROUP BY t.teamnr;
```
**Uitleg:** Gebruik een CTE om teams met meer dan 2 spelers te selecteren en combineer met JOINs en GROUP BY.

---

## 2. Geef per klant het totaal aantal dagen op reis, maar alleen voor klanten die aan alle reizen hebben deelgenomen (CTE + NOT EXISTS)
```sql
WITH klanten_alle_reizen AS (
  SELECT k.klantnr
  FROM klanten k
  WHERE NOT EXISTS (
    SELECT 1 FROM reizen r WHERE NOT EXISTS (
      SELECT 1 FROM deelnames d WHERE d.klantnr = k.klantnr AND d.reisnr = r.reisnr
    )
  )
)
SELECT d.klantnr, SUM(r.reisduur) AS totaal_dagen
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
JOIN klanten_alle_reizen kar ON d.klantnr = kar.klantnr
GROUP BY d.klantnr;
```
**Uitleg:** Gebruik een CTE en geneste NOT EXISTS om klanten te selecteren die aan alle reizen deelnamen.

---

## 3. Recursieve CTE: Geef alle bestuursleden in een hiërarchie op basis van begin-datum
```sql
WITH RECURSIVE bestuurs_hierarchie AS (
  SELECT spelersnr, functie, begin_datum, eind_datum
  FROM bestuursleden
  WHERE functie = 'Voorzitter'
  UNION ALL
  SELECT b.spelersnr, b.functie, b.begin_datum, b.eind_datum
  FROM bestuursleden b
  JOIN bestuurs_hierarchie bh ON b.begin_datum > bh.begin_datum
)
SELECT * FROM bestuurs_hierarchie;
```
**Uitleg:** Bouw een hiërarchie van bestuursleden op basis van begin-datum met een recursieve CTE.

---

## 4. Procedure: Voeg een boete toe en log deze automatisch in een logtabel (PL/pgSQL)
```sql
CREATE OR REPLACE FUNCTION voeg_boete_toe(speler_id SMALLINT, bedrag DECIMAL)
RETURNS VOID AS $$
BEGIN
  INSERT INTO boetes (spelersnr, datum, bedrag) VALUES (speler_id, NOW(), bedrag);
  INSERT INTO boete_log (spelersnr, datum, bedrag) VALUES (speler_id, NOW(), bedrag);
END;
$$ LANGUAGE plpgsql;
```
**Uitleg:** Procedure die een boete toevoegt en direct logt in een logtabel.

---

## 5. Geef per reis het eerste en laatste bezochte hemelobject (window functies)
```sql
SELECT reisnr,
  FIRST_VALUE(objectnaam) OVER (PARTITION BY reisnr ORDER BY volgnr ASC) AS eerste_object,
  LAST_VALUE(objectnaam) OVER (PARTITION BY reisnr ORDER BY volgnr ASC ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS laatste_object
FROM bezoeken;
```
**Uitleg:** Gebruik window functies om per reis het eerste en laatste object te bepalen.

---

## 6. Geef per team de speler met de hoogste boete (CTE + window functie)
```sql
WITH boete_per_speler AS (
  SELECT t.teamnr, s.spelersnr, s.naam, MAX(b.bedrag) AS hoogste_boete
  FROM teams t
  JOIN spelers s ON t.spelersnr = s.spelersnr
  JOIN boetes b ON s.spelersnr = b.spelersnr
  GROUP BY t.teamnr, s.spelersnr, s.naam
)
SELECT * FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY teamnr ORDER BY hoogste_boete DESC) AS rn
  FROM boete_per_speler
) x
WHERE rn = 1;
```
**Uitleg:** Gebruik een CTE en ROW_NUMBER om per team de speler met de hoogste boete te selecteren.

---

## 7. Geef per klant het aantal deelnames per jaar (GROUP BY + window functie)
```sql
SELECT d.klantnr, EXTRACT(YEAR FROM r.vertrekdatum) AS jaar, COUNT(*) AS aantal_deelnames,
  RANK() OVER (PARTITION BY d.klantnr ORDER BY COUNT(*) DESC) AS rnk
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
GROUP BY d.klantnr, jaar;
```
**Uitleg:** Gebruik GROUP BY en RANK om per klant per jaar te rangschikken.

---

## 8. Geef alle reizen met meer dan 3 bezoeken, en per reis het hemelobject met de langste verblijfsduur (CTE + window functie)
```sql
WITH reizen_met_veel_bezoeken AS (
  SELECT reisnr FROM bezoeken GROUP BY reisnr HAVING COUNT(*) > 3
)
SELECT b.reisnr, b.objectnaam, b.verblijfsduur
FROM bezoeken b
JOIN reizen_met_veel_bezoeken rmb ON b.reisnr = rmb.reisnr
WHERE b.verblijfsduur = (
  SELECT MAX(b2.verblijfsduur) FROM bezoeken b2 WHERE b2.reisnr = b.reisnr
);
```
**Uitleg:** Gebruik een CTE en een subquery om per reis het object met de langste verblijfsduur te selecteren.

---

## 9. Procedure: Geef per speler het totaalbedrag aan boetes en het aantal boetes (PL/pgSQL)
```sql
CREATE OR REPLACE FUNCTION speler_boete_stats(speler_id SMALLINT)
RETURNS TABLE(totaal NUMERIC, aantal INT) AS $$
BEGIN
  RETURN QUERY
  SELECT SUM(bedrag), COUNT(*) FROM boetes WHERE spelersnr = speler_id;
END;
$$ LANGUAGE plpgsql;
```
**Uitleg:** Procedure die per speler het totaalbedrag en aantal boetes retourneert.

---

## 10. Recursieve CTE: Geef alle bezoeken in een reisroute, gesorteerd op volgorde
```sql
WITH RECURSIVE reisroute AS (
  SELECT reisnr, volgnr, objectnaam, verblijfsduur
  FROM bezoeken
  WHERE volgnr = 1
  UNION ALL
  SELECT b.reisnr, b.volgnr, b.objectnaam, b.verblijfsduur
  FROM bezoeken b
  JOIN reisroute r ON b.reisnr = r.reisnr AND b.volgnr = r.volgnr + 1
)
SELECT * FROM reisroute ORDER BY reisnr, volgnr;
```
**Uitleg:** Recursieve CTE om alle bezoeken in een reisroute op te halen en te sorteren.
