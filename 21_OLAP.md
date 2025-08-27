# Hoofdstuk 21: OLAP

## Sportclub

### Scenario 1: Aantal boetes per team per maand
```sql
SELECT t.TEAMNR, MONTH(b.DATUM) AS maand, COUNT(*) AS aantal_boetes
FROM TEAMS t
JOIN SPELERS s ON t.SPELERSNR = s.SPELERSNR
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY t.TEAMNR, maand;
```
**Uitleg:** Toont per team en per maand het aantal boetes.

### Scenario 2: Aantal gewonnen wedstrijden per team per jaar
```sql
SELECT TEAMNR, YEAR(DATUM) AS jaar, SUM(GEWONNEN) AS totaal_gewonnen
FROM WEDSTRIJDEN
GROUP BY TEAMNR, jaar;
```
**Uitleg:** Toont per team en per jaar het aantal gewonnen wedstrijden.

---

## Ruimtereizen

### Scenario 1: Aantal bezoeken per hemelobject per jaar
```sql
SELECT objectnaam, YEAR(r.vertrekdatum) AS jaar, COUNT(*) AS aantal_bezoeken
FROM bezoeken b
JOIN reizen r ON b.reisnr = r.reisnr
GROUP BY objectnaam, jaar;
```
**Uitleg:** Toont per hemelobject en per jaar het aantal bezoeken.

### Scenario 2: Aantal deelnames per klant per jaar
```sql
SELECT d.klantnr, YEAR(r.vertrekdatum) AS jaar, COUNT(*) AS aantal_deelnames
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
GROUP BY d.klantnr, jaar;
```
**Uitleg:** Toont per klant en per jaar het aantal deelnames.

---

# Uitgebreide OLAP-voorbeelden

## Sportclub

### ROLLUP
Aantal boetes per team, maand en totaal:
```sql
SELECT t.TEAMNR, MONTH(b.DATUM) AS maand, COUNT(*) AS aantal_boetes
FROM TEAMS t
JOIN SPELERS s ON t.SPELERSNR = s.SPELERSNR
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY ROLLUP (t.TEAMNR, maand);
```

### CUBE
Aantal boetes per team, maand en alle combinaties:
```sql
SELECT t.TEAMNR, MONTH(b.DATUM) AS maand, COUNT(*) AS aantal_boetes
FROM TEAMS t
JOIN SPELERS s ON t.SPELERSNR = s.SPELERSNR
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY CUBE (t.TEAMNR, maand);
```

### GROUPING SETS
Aantal boetes per team en per maand:
```sql
SELECT t.TEAMNR, MONTH(b.DATUM) AS maand, COUNT(*) AS aantal_boetes
FROM TEAMS t
JOIN SPELERS s ON t.SPELERSNR = s.SPELERSNR
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY GROUPING SETS ((t.TEAMNR), (maand));
```

### GROUP BY DISTINCT
Aantal unieke boetes per speler:
```sql
SELECT SPELERSNR, COUNT(DISTINCT BEDRAG) AS unieke_boetes
FROM BOETES
GROUP BY SPELERSNR;
```

### FILTER
Aantal boetes per team, alleen boven 50 euro:
```sql
SELECT t.TEAMNR, COUNT(*) FILTER (WHERE b.BEDRAG > 50) AS dure_boetes
FROM TEAMS t
JOIN SPELERS s ON t.SPELERSNR = s.SPELERSNR
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY t.TEAMNR;
```

### LIKE en SIMILAR TO
Spelers met naam beginnend met 'J':
```sql
SELECT * FROM SPELERS WHERE NAAM LIKE 'J%';
```
Spelers met naam die lijkt op 'J%' of 'K%':
```sql
SELECT * FROM SPELERS WHERE NAAM SIMILAR TO '(J|K)%';
```

### OVERLAPS
Boetes in overlappende periodes:
```sql
SELECT * FROM BOETES WHERE (DATUM, DATUM) OVERLAPS ('2025-01-01', '2025-12-31');
```

### Window functies
Rangschikking van spelers op totaal boetebedrag:
```sql
SELECT NAAM, SUM(BEDRAG) AS totaal_boete,
	ROW_NUMBER() OVER (ORDER BY SUM(BEDRAG) DESC) AS rn,
	RANK() OVER (ORDER BY SUM(BEDRAG) DESC) AS rnk,
	DENSE_RANK() OVER (ORDER BY SUM(BEDRAG) DESC) AS drnk
FROM SPELERS s
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY s.NAAM;
```
Rangschikking per team (partition by):
```sql
SELECT t.TEAMNR, s.NAAM, SUM(BEDRAG) AS totaal_boete,
	ROW_NUMBER() OVER (PARTITION BY t.TEAMNR ORDER BY SUM(BEDRAG) DESC) AS rn
FROM TEAMS t
JOIN SPELERS s ON t.SPELERSNR = s.SPELERSNR
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR
GROUP BY t.TEAMNR, s.NAAM;
```

---

## Ruimtereizen

### ROLLUP
Aantal bezoeken per object, jaar en totaal:
```sql
SELECT b.objectnaam, YEAR(r.vertrekdatum) AS jaar, COUNT(*) AS aantal_bezoeken
FROM bezoeken b
JOIN reizen r ON b.reisnr = r.reisnr
GROUP BY ROLLUP (b.objectnaam, jaar);
```

### CUBE
Aantal bezoeken per object, jaar en alle combinaties:
```sql
SELECT b.objectnaam, YEAR(r.vertrekdatum) AS jaar, COUNT(*) AS aantal_bezoeken
FROM bezoeken b
JOIN reizen r ON b.reisnr = r.reisnr
GROUP BY CUBE (b.objectnaam, jaar);
```

### GROUPING SETS
Aantal bezoeken per object en per jaar:
```sql
SELECT b.objectnaam, YEAR(r.vertrekdatum) AS jaar, COUNT(*) AS aantal_bezoeken
FROM bezoeken b
JOIN reizen r ON b.reisnr = r.reisnr
GROUP BY GROUPING SETS ((b.objectnaam), (jaar));
```

### GROUP BY DISTINCT
Aantal unieke bezoeken per reis:
```sql
SELECT reisnr, COUNT(DISTINCT objectnaam) AS unieke_bezoeken
FROM bezoeken
GROUP BY reisnr;
```

### FILTER
Aantal bezoeken per object, alleen langer dan 5 dagen:
```sql
SELECT objectnaam, COUNT(*) FILTER (WHERE verblijfsduur > 5) AS lange_bezoeken
FROM bezoeken
GROUP BY objectnaam;
```

### LIKE en SIMILAR TO
Hemelobjecten met naam beginnend met 'M':
```sql
SELECT * FROM hemelobjecten WHERE objectnaam LIKE 'M%';
```
Hemelobjecten met naam die lijkt op 'M%' of 'V%':
```sql
SELECT * FROM hemelobjecten WHERE objectnaam SIMILAR TO '(M|V)%';
```

### OVERLAPS
Reizen in overlappende periodes:
```sql
SELECT * FROM reizen WHERE (vertrekdatum, vertrekdatum + reisduur * INTERVAL '1 day') OVERLAPS ('2025-01-01', '2025-12-31');
```

### Window functies
Rangschikking van klanten op aantal deelnames:
```sql
SELECT k.naam, COUNT(*) AS aantal_deelnames,
	ROW_NUMBER() OVER (ORDER BY COUNT(*) DESC) AS rn,
	RANK() OVER (ORDER BY COUNT(*) DESC) AS rnk,
	DENSE_RANK() OVER (ORDER BY COUNT(*) DESC) AS drnk
FROM klanten k
JOIN deelnames d ON k.klantnr = d.klantnr
GROUP BY k.naam;
```
Rangschikking per jaar (partition by):
```sql
SELECT k.naam, YEAR(r.vertrekdatum) AS jaar, COUNT(*) AS aantal_deelnames,
	ROW_NUMBER() OVER (PARTITION BY YEAR(r.vertrekdatum) ORDER BY COUNT(*) DESC) AS rn
FROM klanten k
JOIN deelnames d ON k.klantnr = d.klantnr
JOIN reizen r ON d.reisnr = r.reisnr
GROUP BY k.naam, jaar;
```
