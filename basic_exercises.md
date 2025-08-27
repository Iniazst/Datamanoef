# Basic SQL Oefeningen (met oplossingen en uitleg)

Hieronder vind je een reeks basis SQL-oefeningen, telkens met een uitgewerkte oplossing en uitleg. De oefeningen combineren vaak meerdere concepten.

---

## 1. Geef de op één na grootste planeet (hemelobject) qua diameter
```sql
SELECT objectnaam, diameter
FROM hemelobjecten
ORDER BY diameter DESC
OFFSET 1 LIMIT 1;
```
**Uitleg:** Sorteer alle hemelobjecten op diameter, sla de grootste over (OFFSET 1) en neem dan de volgende (LIMIT 1).

---

## 2. Geef alle spelers die geen boete hebben gekregen
```sql
SELECT * FROM spelers s
WHERE NOT EXISTS (
  SELECT 1 FROM boetes b WHERE b.spelersnr = s.spelersnr
);
```
**Uitleg:** Gebruik een gecorreleerde subquery om spelers zonder boetes te selecteren.

---

## 3. Geef per team het totaal aantal gewonnen wedstrijden en het gemiddelde
```sql
SELECT teamnr, SUM(gewonnen) AS totaal_gewonnen, AVG(gewonnen) AS gemiddeld_gewonnen
FROM wedstrijden
GROUP BY teamnr;
```
**Uitleg:** Gebruik aggregatiefuncties en GROUP BY om per team te groeperen.

---

## 4. Geef alle reizen waarbij minstens één bezoek langer dan 5 dagen duurde
```sql
SELECT DISTINCT r.reisnr, r.vertrekdatum
FROM reizen r
JOIN bezoeken b ON r.reisnr = b.reisnr
WHERE b.verblijfsduur > 5;
```
**Uitleg:** JOIN en WHERE om reizen te selecteren met lange bezoeken.

---

## 5. Geef de naam van de klant met de meeste deelnames
```sql
SELECT k.naam
FROM klanten k
JOIN deelnames d ON k.klantnr = d.klantnr
GROUP BY k.naam
ORDER BY COUNT(*) DESC
LIMIT 1;
```
**Uitleg:** Groepeer op naam, tel deelnames, sorteer aflopend en neem de eerste.

---

## 6. Geef alle bestuursleden die momenteel actief zijn
```sql
SELECT * FROM bestuursleden
WHERE eind_datum IS NULL OR eind_datum > NOW();
```
**Uitleg:** Selecteer bestuursleden zonder einddatum of met een einddatum in de toekomst.

---

## 7. Geef per hemelobject het aantal unieke reizen waar het bezocht werd
```sql
SELECT objectnaam, COUNT(DISTINCT reisnr) AS aantal_reizen
FROM bezoeken
GROUP BY objectnaam;
```
**Uitleg:** Gebruik COUNT(DISTINCT ...) om unieke reizen per object te tellen.

---

## 8. Geef alle boetes met een bedrag boven het gemiddelde
```sql
SELECT * FROM boetes
WHERE bedrag > (SELECT AVG(bedrag) FROM boetes);
```
**Uitleg:** Gebruik een scalaire subquery om het gemiddelde te berekenen.

---

## 9. Geef per team de speler met de hoogste boete
```sql
SELECT t.teamnr, s.naam, b.bedrag
FROM teams t
JOIN spelers s ON t.spelersnr = s.spelersnr
JOIN boetes b ON s.spelersnr = b.spelersnr
WHERE b.bedrag = (
  SELECT MAX(b2.bedrag) FROM boetes b2 WHERE b2.spelersnr = s.spelersnr
);
```
**Uitleg:** Gebruik een subquery om per speler de hoogste boete te vinden en combineer met JOINs.

---

## 10. Geef alle reizen die overlappen met een bepaalde periode
```sql
SELECT * FROM reizen
WHERE (vertrekdatum, vertrekdatum + reisduur * INTERVAL '1 day') OVERLAPS ('2025-01-01', '2025-12-31');
```
**Uitleg:** Gebruik de OVERLAPS-operator om overlappende periodes te vinden.

---

## 11. Geef alle teams zonder gewonnen wedstrijden
```sql
SELECT * FROM teams t
WHERE NOT EXISTS (
  SELECT 1 FROM wedstrijden w WHERE w.teamnr = t.teamnr AND w.gewonnen > 0
);
```
**Uitleg:** Gebruik NOT EXISTS om teams zonder gewonnen wedstrijden te selecteren.

---

## 12. Geef het totaal aantal boetes per maand
```sql
SELECT EXTRACT(MONTH FROM datum) AS maand, COUNT(*) AS aantal_boetes
FROM boetes
GROUP BY maand;
```
**Uitleg:** Gebruik EXTRACT en GROUP BY om per maand te groeperen.

---

## 13. Geef alle klanten die aan alle reizen hebben deelgenomen
```sql
SELECT k.klantnr, k.naam
FROM klanten k
WHERE NOT EXISTS (
  SELECT 1 FROM reizen r WHERE NOT EXISTS (
    SELECT 1 FROM deelnames d WHERE d.klantnr = k.klantnr AND d.reisnr = r.reisnr
  )
);
```
**Uitleg:** Gebruik geneste NOT EXISTS om klanten te vinden die aan elke reis deelnamen.

---

## 14. Geef de duurste boete per speler
```sql
SELECT spelersnr, MAX(bedrag) AS duurste_boete
FROM boetes
GROUP BY spelersnr;
```
**Uitleg:** Gebruik MAX en GROUP BY om per speler de hoogste boete te vinden.

---

## 15. Geef alle bestuursleden met een functie die begint met 'P'
```sql
SELECT * FROM bestuursleden WHERE functie LIKE 'P%';
```
**Uitleg:** Gebruik LIKE om te filteren op functie.

---

## 16. Geef per reis het aantal bezoeken langer dan 3 dagen
```sql
SELECT reisnr, COUNT(*) AS lange_bezoeken
FROM bezoeken
WHERE verblijfsduur > 3
GROUP BY reisnr;
```
**Uitleg:** Gebruik WHERE en GROUP BY om te tellen.

---

## 17. Geef alle spelers die in meerdere teams zitten
```sql
SELECT spelersnr
FROM teams
GROUP BY spelersnr
HAVING COUNT(*) > 1;
```
**Uitleg:** Gebruik GROUP BY en HAVING om spelers in meerdere teams te vinden.

---

## 18. Geef alle reizen zonder deelnames
```sql
SELECT * FROM reizen r
WHERE NOT EXISTS (
  SELECT 1 FROM deelnames d WHERE d.reisnr = r.reisnr
);
```
**Uitleg:** Gebruik NOT EXISTS om reizen zonder deelnames te selecteren.

---

## 19. Geef per team het aantal unieke spelers
```sql
SELECT teamnr, COUNT(DISTINCT spelersnr) AS aantal_spelers
FROM teams
GROUP BY teamnr;
```
**Uitleg:** Gebruik COUNT(DISTINCT ...) om unieke spelers per team te tellen.

---

## 20. Geef alle boetes die lager zijn dan het gemiddelde per speler
```sql
SELECT * FROM boetes b
WHERE bedrag < (
  SELECT AVG(b2.bedrag) FROM boetes b2 WHERE b2.spelersnr = b.spelersnr
);
```
**Uitleg:** Gebruik een gecorreleerde subquery voor het gemiddelde per speler.

---

## 21. Geef alle hemelobjecten die niet bezocht zijn
```sql
SELECT * FROM hemelobjecten h
WHERE NOT EXISTS (
  SELECT 1 FROM bezoeken b WHERE b.objectnaam = h.objectnaam
);
```
**Uitleg:** Gebruik NOT EXISTS om objecten zonder bezoeken te vinden.

---

## 22. Geef per klant het totaal aantal dagen op reis
```sql
SELECT d.klantnr, SUM(r.reisduur) AS totaal_dagen
FROM deelnames d
JOIN reizen r ON d.reisnr = r.reisnr
GROUP BY d.klantnr;
```
**Uitleg:** Gebruik JOIN en SUM om per klant te groeperen.

---

## 23. Geef alle spelers met een boete tussen 10 en 50 euro
```sql
SELECT DISTINCT s.naam
FROM spelers s
JOIN boetes b ON s.spelersnr = b.spelersnr
WHERE b.bedrag BETWEEN 10 AND 50;
```
**Uitleg:** Gebruik BETWEEN om te filteren.

---

## 24. Geef per reis het eerste bezochte hemelobject
```sql
SELECT reisnr, objectnaam
FROM bezoeken
WHERE volgnr = 1;
```
**Uitleg:** Gebruik WHERE om het eerste bezoek te selecteren.

---

## 25. Geef alle teams met meer dan 2 verschillende spelers
```sql
SELECT teamnr
FROM teams
GROUP BY teamnr
HAVING COUNT(DISTINCT spelersnr) > 2;
```
**Uitleg:** Gebruik HAVING en COUNT(DISTINCT ...) om te filteren.

---

## 26. Geef alle boetes van spelers die bestuurslid zijn
```sql
SELECT b.*
FROM boetes b
JOIN bestuursleden bl ON b.spelersnr = bl.spelersnr;
```
**Uitleg:** Gebruik JOIN om boetes van bestuursleden te selecteren.

---

## 27. Geef per klant het aantal verschillende hemelobjecten dat hij/zij bezocht heeft
```sql
SELECT d.klantnr, COUNT(DISTINCT b.objectnaam) AS aantal_objecten
FROM deelnames d
JOIN bezoeken b ON d.reisnr = b.reisnr
GROUP BY d.klantnr;
```
**Uitleg:** Gebruik JOIN en COUNT(DISTINCT ...) om te groeperen.

---

## 28. Geef alle spelers met een boete op dezelfde dag als een bestuurslid
```sql
SELECT DISTINCT s.naam
FROM spelers s
JOIN boetes b ON s.spelersnr = b.spelersnr
JOIN bestuursleden bl ON b.datum = bl.begin_datum;
```
**Uitleg:** Gebruik JOIN en datumvergelijking.

---

## 29. Geef alle reizen met meer dan 3 bezoeken
```sql
SELECT reisnr
FROM bezoeken
GROUP BY reisnr
HAVING COUNT(*) > 3;
```
**Uitleg:** Gebruik GROUP BY en HAVING om te filteren.

---

## 30. Geef per team het aantal boetes van alle spelers
```sql
SELECT t.teamnr, COUNT(b.betalingsnr) AS aantal_boetes
FROM teams t
JOIN spelers s ON t.spelersnr = s.spelersnr
JOIN boetes b ON s.spelersnr = b.spelersnr
GROUP BY t.teamnr;
```
**Uitleg:** Gebruik JOINs en GROUP BY om te groeperen.
