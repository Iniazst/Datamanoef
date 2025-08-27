# Hoofdstuk 19: Operatoren

## Sportclub

### Scenario 1: Selecteer spelers met postcode '3000'
```sql
SELECT * FROM SPELERS WHERE POSTCODE = '3000';
```
**Uitleg:** Selecteert alle spelers uit postcodegebied 3000.

### Scenario 2: Selecteer boetes met bedrag groter dan 50
```sql
SELECT * FROM BOETES WHERE BEDRAG > 50;
```
**Uitleg:** Selecteert alle boetes met een bedrag boven de 50 euro.

---

## Ruimtereizen

### Scenario 1: Selecteer reizen met prijs tussen 1000 en 2000
```sql
SELECT * FROM reizen WHERE prijs BETWEEN 1000 AND 2000;
```
**Uitleg:** Selecteert alle reizen met een prijs tussen 1000 en 2000 euro.

### Scenario 2: Selecteer hemelobjecten met diameter kleiner dan 5000
```sql
SELECT * FROM hemelobjecten WHERE diameter < 5000;
```
**Uitleg:** Selecteert alle hemelobjecten met een diameter kleiner dan 5000 km.

---

# Uitgebreide voorbeelden van set-operatoren en GROUP BY

## Sportclub

### UNION
Alle spelers en bestuursleden (spelersnr):
```sql
SELECT SPELERSNR FROM SPELERS
UNION
SELECT SPELERSNR FROM BESTUURSLEDEN;
```

### UNION ALL
Alle spelers en bestuursleden (spelersnr), inclusief dubbels:
```sql
SELECT SPELERSNR FROM SPELERS
UNION ALL
SELECT SPELERSNR FROM BESTUURSLEDEN;
```

### INTERSECT
Spelers die ook bestuurslid zijn:
```sql
SELECT SPELERSNR FROM SPELERS
INTERSECT
SELECT SPELERSNR FROM BESTUURSLEDEN;
```

### INTERSECT ALL
Spelers die ook bestuurslid zijn, inclusief dubbels:
```sql
SELECT SPELERSNR FROM SPELERS
INTERSECT ALL
SELECT SPELERSNR FROM BESTUURSLEDEN;
```

### EXCEPT
Spelers die geen bestuurslid zijn:
```sql
SELECT SPELERSNR FROM SPELERS
EXCEPT
SELECT SPELERSNR FROM BESTUURSLEDEN;
```

### EXCEPT ALL
Spelers die geen bestuurslid zijn, inclusief dubbels:
```sql
SELECT SPELERSNR FROM SPELERS
EXCEPT ALL
SELECT SPELERSNR FROM BESTUURSLEDEN;
```

### GROUP BY
Aantal boetes per speler:
```sql
SELECT SPELERSNR, COUNT(*) AS aantal_boetes
FROM BOETES
GROUP BY SPELERSNR;
```

---

## Ruimtereizen

### UNION
Alle klantnummers en reisnummers:
```sql
SELECT klantnr FROM klanten
UNION
SELECT reisnr FROM reizen;
```

### UNION ALL
Alle klantnummers en reisnummers, inclusief dubbels:
```sql
SELECT klantnr FROM klanten
UNION ALL
SELECT reisnr FROM reizen;
```

### INTERSECT
Klantnummers die ook als reisnummer voorkomen:
```sql
SELECT klantnr FROM klanten
INTERSECT
SELECT reisnr FROM reizen;
```

### INTERSECT ALL
Klantnummers die ook als reisnummer voorkomen, inclusief dubbels:
```sql
SELECT klantnr FROM klanten
INTERSECT ALL
SELECT reisnr FROM reizen;
```

### EXCEPT
Klantnummers die niet als reisnummer voorkomen:
```sql
SELECT klantnr FROM klanten
EXCEPT
SELECT reisnr FROM reizen;
```

### EXCEPT ALL
Klantnummers die niet als reisnummer voorkomen, inclusief dubbels:
```sql
SELECT klantnr FROM klanten
EXCEPT ALL
SELECT reisnr FROM reizen;
```

### GROUP BY
Aantal deelnames per klant:
```sql
SELECT klantnr, COUNT(*) AS aantal_deelnames
FROM deelnames
GROUP BY klantnr;
```
