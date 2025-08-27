# Hoofdstuk 18: Samen voegen (JOIN)

## Sportclub

### Scenario 1: JOIN tussen spelers en boetes
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s
JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR;
```
**Uitleg:** Toont de naam van de speler en het bedrag van de boete.

### Scenario 2: JOIN tussen teams en wedstrijden
```sql
SELECT t.TEAMNR, w.WEDSTRIJDNR, w.GEWONNEN
FROM TEAMS t
JOIN WEDSTRIJDEN w ON t.TEAMNR = w.TEAMNR;
```
**Uitleg:** Toont per team de wedstrijden en het aantal gewonnen wedstrijden.

---

## Ruimtereizen

### Scenario 1: JOIN tussen reizen en bezoeken
```sql
SELECT r.reisnr, r.vertrekdatum, b.objectnaam, b.verblijfsduur
FROM reizen r
JOIN bezoeken b ON r.reisnr = b.reisnr;
```
**Uitleg:** Toont per reis de bezochte hemelobjecten en verblijfsduur.

### Scenario 2: JOIN tussen klanten en deelnames
```sql
SELECT k.naam, d.reisnr
FROM klanten k
JOIN deelnames d ON k.klantnr = d.klantnr;
```
**Uitleg:** Toont per klant de reizen waaraan hij/zij heeft deelgenomen.

---

# Uitgebreide JOIN-voorbeelden

## Sportclub

### Impliciete JOIN (old style)
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s, BOETES b
WHERE s.SPELERSNR = b.SPELERSNR;
```
**Uitleg:** Impliciete join via WHERE-clause.

### Expliciete INNER JOIN
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s INNER JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR;
```
**Uitleg:** Expliciete inner join.

### Expliciete FULL OUTER JOIN
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s FULL OUTER JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR;
```
**Uitleg:** Toont alle spelers en boetes, ook als er geen match is.

### Expliciete LEFT OUTER JOIN
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s LEFT OUTER JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR;
```
**Uitleg:** Toont alle spelers, ook als ze geen boete hebben.

### Expliciete RIGHT OUTER JOIN
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s RIGHT OUTER JOIN BOETES b ON s.SPELERSNR = b.SPELERSNR;
```
**Uitleg:** Toont alle boetes, ook als er geen speler is.

### CROSS JOIN
```sql
SELECT s.NAAM, b.BEDRAG
FROM SPELERS s CROSS JOIN BOETES b;
```
**Uitleg:** Maakt een cartesiaans product van alle spelers en boetes.

### LATERAL JOIN
Geef per speler de hoogste boete:
```sql
SELECT s.NAAM, x.max_bedrag
FROM SPELERS s
LEFT JOIN LATERAL (
	SELECT MAX(BEDRAG) AS max_bedrag FROM BOETES b WHERE b.SPELERSNR = s.SPELERSNR
	) x ON TRUE;
```
**Uitleg:** Lateral join voor subquery per rij.

---

## Ruimtereizen

### Impliciete JOIN (old style)
```sql
SELECT k.naam, d.reisnr
FROM klanten k, deelnames d
WHERE k.klantnr = d.klantnr;
```
**Uitleg:** Impliciete join via WHERE-clause.

### Expliciete INNER JOIN
```sql
SELECT k.naam, d.reisnr
FROM klanten k INNER JOIN deelnames d ON k.klantnr = d.klantnr;
```
**Uitleg:** Expliciete inner join.

### Expliciete FULL OUTER JOIN
```sql
SELECT k.naam, d.reisnr
FROM klanten k FULL OUTER JOIN deelnames d ON k.klantnr = d.klantnr;
```
**Uitleg:** Toont alle klanten en deelnames, ook als er geen match is.

### Expliciete LEFT OUTER JOIN
```sql
SELECT k.naam, d.reisnr
FROM klanten k LEFT OUTER JOIN deelnames d ON k.klantnr = d.klantnr;
```
**Uitleg:** Toont alle klanten, ook als ze geen deelname hebben.

### Expliciete RIGHT OUTER JOIN
```sql
SELECT k.naam, d.reisnr
FROM klanten k RIGHT OUTER JOIN deelnames d ON k.klantnr = d.klantnr;
```
**Uitleg:** Toont alle deelnames, ook als er geen klant is.

### CROSS JOIN
```sql
SELECT k.naam, d.reisnr
FROM klanten k CROSS JOIN deelnames d;
```
**Uitleg:** Maakt een cartesiaans product van alle klanten en deelnames.

### LATERAL JOIN
Geef per klant de laatste deelname:
```sql
SELECT k.naam, x.reisnr
FROM klanten k
LEFT JOIN LATERAL (
	SELECT reisnr FROM deelnames d WHERE d.klantnr = k.klantnr ORDER BY reisnr DESC LIMIT 1
	) x ON TRUE;
```
**Uitleg:** Lateral join voor subquery per rij.
