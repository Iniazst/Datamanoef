# Hoofdstuk 14: Subqueries

## Sportclub

### Scenario 1: Geef alle spelers die boetes hebben gekregen
```sql
SELECT * FROM SPELERS WHERE SPELERSNR IN (SELECT SPELERSNR FROM BOETES);
```
**Uitleg:** Selecteert alle spelers die minstens één boete hebben.

### Scenario 2: Geef alle teams met meer dan 3 gewonnen wedstrijden
```sql
SELECT * FROM TEAMS WHERE TEAMNR IN (
  SELECT TEAMNR FROM WEDSTRIJDEN WHERE GEWONNEN > 3
);
```
**Uitleg:** Selecteert alle teams die meer dan 3 wedstrijden hebben gewonnen.

---

## Ruimtereizen

### Scenario 1: Geef alle reizen waarbij een bepaald hemelobject is bezocht
```sql
SELECT * FROM reizen WHERE reisnr IN (
  SELECT reisnr FROM bezoeken WHERE objectnaam = 'Mars'
);
```
**Uitleg:** Selecteert alle reizen waarbij 'Mars' is bezocht.

### Scenario 2: Geef alle klanten die aan meer dan 2 reizen hebben deelgenomen
```sql
SELECT * FROM klanten WHERE klantnr IN (
  SELECT klantnr FROM deelnames GROUP BY klantnr HAVING COUNT(*) > 2
);
```
**Uitleg:** Selecteert alle klanten die aan meer dan twee reizen hebben deelgenomen.

---

# Uitgebreide voorbeelden van subqueries

## Sportclub

### Scalaire subquery
Geef de naam van de speler met de hoogste boete:
```sql
SELECT NAAM FROM SPELERS WHERE SPELERSNR = (
  SELECT SPELERSNR FROM BOETES ORDER BY BEDRAG DESC LIMIT 1
);
```

### Rijsubquery
Geef alle gegevens van de speler met de hoogste boete:
```sql
SELECT * FROM SPELERS WHERE (SPELERSNR, NAAM) = (
  SELECT SPELERSNR, NAAM FROM BOETES JOIN SPELERS USING (SPELERSNR) ORDER BY BEDRAG DESC LIMIT 1
);
```

### Kolomsubquery
Geef alle spelers die een boete hebben gekregen:
```sql
SELECT NAAM FROM SPELERS WHERE SPELERSNR IN (
  SELECT SPELERSNR FROM BOETES
);
```

### Tabelsubquery
Geef alle spelers en hun totaal boetebedrag:
```sql
SELECT s.NAAM, b.totaal_boete
FROM SPELERS s
JOIN (
  SELECT SPELERSNR, SUM(BEDRAG) AS totaal_boete FROM BOETES GROUP BY SPELERSNR
  ) b ON s.SPELERSNR = b.SPELERSNR;
```

### Subquery in FROM
Geef per team het aantal boetes:
```sql
SELECT t.TEAMNR, x.aantal_boetes
FROM TEAMS t
JOIN (
  SELECT SPELERSNR, COUNT(*) AS aantal_boetes FROM BOETES GROUP BY SPELERSNR
  ) x ON t.SPELERSNR = x.SPELERSNR;
```

### Gecorreleerde subquery
Geef alle spelers die meer boetes hebben dan het gemiddelde:
```sql
SELECT NAAM FROM SPELERS s
WHERE (SELECT COUNT(*) FROM BOETES b WHERE b.SPELERSNR = s.SPELERSNR) > (
  SELECT AVG(aantal) FROM (
    SELECT COUNT(*) AS aantal FROM BOETES GROUP BY SPELERSNR
  ) sub
);
```

### Operatoren

#### ANY / ALL
Geef alle boetes die hoger zijn dan elke andere boete van speler 12:
```sql
SELECT * FROM BOETES WHERE BEDRAG > ALL (
  SELECT BEDRAG FROM BOETES WHERE SPELERSNR = 12
);
```
Geef alle boetes die gelijk zijn aan een van de boetes van speler 12:
```sql
SELECT * FROM BOETES WHERE BEDRAG = ANY (
  SELECT BEDRAG FROM BOETES WHERE SPELERSNR = 12
);
```

#### EXISTS / NOT EXISTS
Geef alle spelers die minstens één boete hebben:
```sql
SELECT * FROM SPELERS s WHERE EXISTS (
  SELECT 1 FROM BOETES b WHERE b.SPELERSNR = s.SPELERSNR
);
```
Geef alle spelers zonder boetes:
```sql
SELECT * FROM SPELERS s WHERE NOT EXISTS (
  SELECT 1 FROM BOETES b WHERE b.SPELERSNR = s.SPELERSNR
);
```

#### UNIQUE
Geef alle spelers die een unieke boete hebben (bedrag komt maar één keer voor):
```sql
SELECT * FROM SPELERS s WHERE UNIQUE (
  SELECT BEDRAG FROM BOETES b WHERE b.SPELERSNR = s.SPELERSNR
);
```

#### OVERLAPS
Geef alle boetes die overlappen met een bepaalde periode:
```sql
SELECT * FROM BOETES WHERE (DATUM, DATUM) OVERLAPS ('2025-01-01', '2025-12-31');
```

---

## Ruimtereizen

### Scalaire subquery
Geef de naam van de klant met de duurste reis:
```sql
SELECT naam FROM klanten WHERE klantnr = (
  SELECT klantnr FROM deelnames d JOIN reizen r ON d.reisnr = r.reisnr ORDER BY r.prijs DESC LIMIT 1
);
```

### Rijsubquery
Geef alle gegevens van de reis met de langste verblijfsduur:
```sql
SELECT * FROM reizen WHERE (reisnr, prijs) = (
  SELECT reisnr, prijs FROM bezoeken JOIN reizen USING (reisnr) ORDER BY verblijfsduur DESC LIMIT 1
);
```

### Kolomsubquery
Geef alle klanten die een reis hebben geboekt:
```sql
SELECT naam FROM klanten WHERE klantnr IN (
  SELECT klantnr FROM deelnames
);
```

### Tabelsubquery
Geef alle reizen en het aantal bezoeken per reis:
```sql
SELECT r.reisnr, x.aantal_bezoeken
FROM reizen r
JOIN (
  SELECT reisnr, COUNT(*) AS aantal_bezoeken FROM bezoeken GROUP BY reisnr
  ) x ON r.reisnr = x.reisnr;
```

### Subquery in FROM
Geef per hemelobject het totaal aantal bezoeken:
```sql
SELECT h.objectnaam, x.totaal
FROM hemelobjecten h
JOIN (
  SELECT objectnaam, COUNT(*) AS totaal FROM bezoeken GROUP BY objectnaam
  ) x ON h.objectnaam = x.objectnaam;
```

### Gecorreleerde subquery
Geef alle klanten die meer deelnames hebben dan het gemiddelde:
```sql
SELECT naam FROM klanten k
WHERE (SELECT COUNT(*) FROM deelnames d WHERE d.klantnr = k.klantnr) > (
  SELECT AVG(aantal) FROM (
    SELECT COUNT(*) AS aantal FROM deelnames GROUP BY klantnr
  ) sub
);
```

### Operatoren

#### ANY / ALL
Geef alle reizen met een prijs hoger dan elke andere reis van klant 5:
```sql
SELECT * FROM reizen WHERE prijs > ALL (
  SELECT prijs FROM reizen r JOIN deelnames d ON r.reisnr = d.reisnr WHERE d.klantnr = 5
);
```
Geef alle reizen met een prijs gelijk aan een van de reizen van klant 5:
```sql
SELECT * FROM reizen WHERE prijs = ANY (
  SELECT prijs FROM reizen r JOIN deelnames d ON r.reisnr = d.reisnr WHERE d.klantnr = 5
);
```

#### EXISTS / NOT EXISTS
Geef alle klanten die minstens één deelname hebben:
```sql
SELECT * FROM klanten k WHERE EXISTS (
  SELECT 1 FROM deelnames d WHERE d.klantnr = k.klantnr
);
```
Geef alle klanten zonder deelnames:
```sql
SELECT * FROM klanten k WHERE NOT EXISTS (
  SELECT 1 FROM deelnames d WHERE d.klantnr = k.klantnr
);
```

#### UNIQUE
Geef alle reizen met een unieke prijs (prijs komt maar één keer voor):
```sql
SELECT * FROM reizen r WHERE UNIQUE (
  SELECT prijs FROM reizen x WHERE x.reisnr = r.reisnr
);
```

#### OVERLAPS
Geef alle reizen die overlappen met een bepaalde periode:
```sql
SELECT * FROM reizen WHERE (vertrekdatum, vertrekdatum + reisduur * INTERVAL '1 day') OVERLAPS ('2025-01-01', '2025-12-31');
```
