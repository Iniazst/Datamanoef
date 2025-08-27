# Advanced SQL Oefeningen (combinatie van concepten, meerdere oplossingen)

Hieronder vind je 10 uitdagende SQL-oefeningen die concepten uit de hele cursus combineren. Sommige vragen hebben meerdere oplossingen (met verschillende technieken zoals subqueries, CTE's, window functies, views, procedures).

---

## 1. Geef per team het totaal aantal boetes van alle spelers, maar alleen voor teams met meer dan 2 verschillende spelers
### Oplossing 1: Met CTE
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
### Oplossing 2: Met subquery in FROM
```sql
SELECT t.teamnr, COUNT(b.betalingsnr) AS aantal_boetes
FROM teams t
JOIN spelers s ON t.spelersnr = s.spelersnr
JOIN boetes b ON s.spelersnr = b.spelersnr
JOIN (
  SELECT teamnr FROM teams GROUP BY teamnr HAVING COUNT(DISTINCT spelersnr) > 2
) x ON t.teamnr = x.teamnr
GROUP BY t.teamnr;
```
### Oplossing 3: Met HAVING
```sql
SELECT t.teamnr, COUNT(b.betalingsnr) AS aantal_boetes
FROM teams t
JOIN spelers s ON t.spelersnr = s.spelersnr
JOIN boetes b ON s.spelersnr = b.spelersnr
GROUP BY t.teamnr
HAVING COUNT(DISTINCT s.spelersnr) > 2;
```

---

## 2. Geef per klant het totaal aantal dagen op reis, maar alleen voor klanten die aan alle reizen hebben deelgenomen
### Oplossing 1: Met CTE en NOT EXISTS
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
### Oplossing 2: Met HAVING en COUNT
```sql
SELECT d.klantnr, SUM(r.reisduur) AS totaal_dagen
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
GROUP BY d.klantnr
HAVING COUNT(DISTINCT d.reisnr) = (SELECT COUNT(*) FROM reizen);
```
### Oplossing 3: Met subquery in WHERE
```sql
SELECT d.klantnr, SUM(r.reisduur) AS totaal_dagen
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
WHERE d.klantnr IN (
  SELECT d2.klantnr FROM deelnames d2 GROUP BY d2.klantnr HAVING COUNT(DISTINCT d2.reisnr) = (SELECT COUNT(*) FROM reizen)
)
GROUP BY d.klantnr;
```

---

## 3. Geef per bestuurslid het totaal aantal boetes van alle spelers op dezelfde dag als hun begin-datum
### Oplossing 1: Met JOIN en GROUP BY
```sql
SELECT bl.spelersnr, bl.functie, COUNT(b.betalingsnr) AS aantal_boetes
FROM bestuursleden bl
JOIN boetes b ON bl.begin_datum = b.datum
GROUP BY bl.spelersnr, bl.functie;
```
### Oplossing 2: Met CTE
```sql
WITH boetes_op_begindatum AS (
  SELECT spelersnr, datum FROM boetes
)
SELECT bl.spelersnr, bl.functie, COUNT(bob.datum) AS aantal_boetes
FROM bestuursleden bl
LEFT JOIN boetes_op_begindatum bob ON bl.begin_datum = bob.datum AND bl.spelersnr = bob.spelersnr
GROUP BY bl.spelersnr, bl.functie;
```

---

## 4. Geef alle reizen met meer dan 3 bezoeken, en per reis het hemelobject met de langste verblijfsduur
### Oplossing 1: Met CTE en subquery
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
### Oplossing 2: Met window functie
```sql
SELECT reisnr, objectnaam, verblijfsduur
FROM (
  SELECT reisnr, objectnaam, verblijfsduur,
    ROW_NUMBER() OVER (PARTITION BY reisnr ORDER BY verblijfsduur DESC) AS rn
  FROM bezoeken
) x
WHERE rn = 1 AND reisnr IN (
  SELECT reisnr FROM bezoeken GROUP BY reisnr HAVING COUNT(*) > 3
);
```

---

## 5. Geef per team de speler met de hoogste boete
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

## 6. Geef per klant het aantal deelnames per jaar en rangschik per klant per jaar
```sql
SELECT d.klantnr, EXTRACT(YEAR FROM r.vertrekdatum) AS jaar, COUNT(*) AS aantal_deelnames,
  RANK() OVER (PARTITION BY d.klantnr ORDER BY COUNT(*) DESC) AS rnk
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
GROUP BY d.klantnr, jaar;
```
**Uitleg:** Gebruik GROUP BY en RANK om per klant per jaar te rangschikken.

---

## 7. Geef alle bestuursleden die momenteel actief zijn, als view en als stored procedure
### Oplossing 1: Als view
```sql
CREATE VIEW actieve_bestuursleden AS
SELECT * FROM bestuursleden WHERE eind_datum IS NULL OR eind_datum > NOW();
```
### Oplossing 2: Als stored procedure (PL/pgSQL)
```sql
CREATE OR REPLACE FUNCTION actieve_bestuursleden()
RETURNS TABLE(spelersnr SMALLINT, begin_datum DATE, eind_datum DATE, functie CHAR(20)) AS $$
BEGIN
  RETURN QUERY SELECT * FROM bestuursleden WHERE eind_datum IS NULL OR eind_datum > NOW();
END;
$$ LANGUAGE plpgsql;
```

---

## 8. Geef alle spelers die in meerdere teams zitten en minstens één boete hebben
```sql
SELECT s.spelersnr, s.naam
FROM spelers s
JOIN teams t ON s.spelersnr = t.spelersnr
JOIN boetes b ON s.spelersnr = b.spelersnr
GROUP BY s.spelersnr, s.naam
HAVING COUNT(DISTINCT t.teamnr) > 1;
```
**Uitleg:** Gebruik JOINs en HAVING om te filteren.

---

## 9. Geef per reis het eerste en laatste bezochte hemelobject
```sql
SELECT reisnr,
  FIRST_VALUE(objectnaam) OVER (PARTITION BY reisnr ORDER BY volgnr ASC) AS eerste_object,
  LAST_VALUE(objectnaam) OVER (PARTITION BY reisnr ORDER BY volgnr ASC ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS laatste_object
FROM bezoeken;
```
**Uitleg:** Gebruik window functies om per reis het eerste en laatste object te bepalen.

---

## 10. Geef alle boetes van spelers die bestuurslid zijn en een boete kregen op hun begin-datum
```sql
SELECT b.*
FROM boetes b
JOIN bestuursleden bl ON b.spelersnr = bl.spelersnr AND b.datum = bl.begin_datum;
```
**Uitleg:** Gebruik JOIN en datumvergelijking om boetes van bestuursleden op hun begin-datum te selecteren.
