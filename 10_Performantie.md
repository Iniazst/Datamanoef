# Hoofdstuk 10: Performantie

## Sportclub

### Scenario 1: Index toevoegen op SPELERSNR in BOETES
```sql
CREATE INDEX idx_boetes_spelersnr ON BOETES(SPELERSNR);
```
**Uitleg:** Dit versnelt zoekopdrachten op boetes per speler.

### Scenario 2: Query optimaliseren voor wedstrijden per team
```sql
SELECT * FROM WEDSTRIJDEN WHERE TEAMNR = 5;
CREATE INDEX idx_wedstrijden_teamnr ON WEDSTRIJDEN(TEAMNR);
```
**Uitleg:** Door een index toe te voegen op TEAMNR worden zoekopdrachten sneller.

---

## Ruimtereizen

### Scenario 1: Index op klantnr in deelnames
```sql
CREATE INDEX idx_deelnames_klantnr ON deelnames(klantnr);
```
**Uitleg:** Dit versnelt zoekopdrachten op deelnames per klant.

### Scenario 2: Query optimaliseren voor bezoeken per hemelobject
```sql
SELECT * FROM bezoeken WHERE objectnaam = 'Mars';
CREATE INDEX idx_bezoeken_objectnaam ON bezoeken(objectnaam);
```
**Uitleg:** Door een index toe te voegen op objectnaam worden zoekopdrachten sneller.
