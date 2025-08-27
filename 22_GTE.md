# Hoofdstuk 22: Common Table Expressions (CTE)

## Sportclub

### Scenario 1: Spelers met meer dan of gelijk aan 3 boetes (CTE)
```sql
WITH veel_boetes AS (
	SELECT SPELERSNR, COUNT(*) AS aantal_boetes
	FROM BOETES
	GROUP BY SPELERSNR
	HAVING COUNT(*) >= 3
)
SELECT s.NAAM, vb.aantal_boetes
FROM SPELERS s
JOIN veel_boetes vb ON s.SPELERSNR = vb.SPELERSNR;
```
**Uitleg:** Met een CTE worden spelers met minstens 3 boetes geselecteerd en gekoppeld aan hun naam.

### Scenario 2: Teams met gewonnen wedstrijden >= 5 (CTE)
```sql
WITH sterke_teams AS (
	SELECT TEAMNR, SUM(GEWONNEN) AS totaal_gewonnen
	FROM WEDSTRIJDEN
	GROUP BY TEAMNR
	HAVING SUM(GEWONNEN) >= 5
)
SELECT * FROM sterke_teams;
```
**Uitleg:** Met een CTE worden teams geselecteerd die minstens 5 wedstrijden hebben gewonnen.

### Scenario 3: Recursieve CTE - hiërarchie van bestuursleden
```sql
WITH RECURSIVE bestuurs_hierarchie AS (
	SELECT SPELERSNR, FUNCTIE, BEGIN_DATUM, EIND_DATUM
	FROM BESTUURSLEDEN
	WHERE FUNCTIE = 'Voorzitter'
	UNION ALL
	SELECT b.SPELERSNR, b.FUNCTIE, b.BEGIN_DATUM, b.EIND_DATUM
	FROM BESTUURSLEDEN b
	JOIN bestuurs_hierarchie bh ON b.BEGIN_DATUM > bh.BEGIN_DATUM
)
SELECT * FROM bestuurs_hierarchie;
```
**Uitleg:** Recursieve CTE om een hiërarchie van bestuursleden op te bouwen.

---

## Ruimtereizen

### Scenario 1: Reizen met prijs groter dan of gelijk aan 1000 (CTE)
```sql
WITH dure_reizen AS (
	SELECT * FROM reizen WHERE prijs >= 1000
)
SELECT * FROM dure_reizen;
```
**Uitleg:** Met een CTE worden alle reizen met een prijs van minstens 1000 euro geselecteerd.

### Scenario 2: Hemelobjecten met diameter >= 5000 (CTE)
```sql
WITH grote_objecten AS (
	SELECT * FROM hemelobjecten WHERE diameter >= 5000
)
SELECT * FROM grote_objecten;
```
**Uitleg:** Met een CTE worden alle hemelobjecten met een diameter van minstens 5000 km geselecteerd.

### Scenario 3: Recursieve CTE - alle bezoeken in een reisroute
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
SELECT * FROM reisroute;
```
**Uitleg:** Recursieve CTE om alle bezoeken in een reisroute op te halen.
