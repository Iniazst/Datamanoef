# Hoofdstuk 20: VIEWs

## Sportclub

### Scenario 1: VIEW van alle actieve bestuursleden
```sql
CREATE VIEW actieve_bestuursleden AS
SELECT * FROM BESTUURSLEDEN WHERE EIND_DATUM IS NULL OR EIND_DATUM > NOW();
```
**Uitleg:** Toont alle bestuursleden die nog actief zijn.

### Scenario 2: VIEW van alle boetes per speler
```sql
CREATE VIEW boetes_per_speler AS
SELECT SPELERSNR, SUM(BEDRAG) AS totaal_boete
FROM BOETES GROUP BY SPELERSNR;
```
**Uitleg:** Toont per speler het totaalbedrag aan boetes.

---

## Ruimtereizen

### Scenario 1: VIEW van alle reizen met bezochte hemelobjecten
```sql
CREATE VIEW reizen_met_objecten AS
SELECT r.reisnr, r.vertrekdatum, b.objectnaam
FROM reizen r
JOIN bezoeken b ON r.reisnr = b.reisnr;
```
**Uitleg:** Toont per reis de bezochte hemelobjecten.

### Scenario 2: VIEW van alle deelnames per klant
```sql
CREATE VIEW deelnames_per_klant AS
SELECT klantnr, COUNT(*) AS aantal_reizen
FROM deelnames GROUP BY klantnr;
```
**Uitleg:** Toont per klant het aantal reizen waaraan is deelgenomen.

---

# Uitgebreide voorbeelden van views

## Sportclub

### VIEW met impliciete kolomnamen
```sql
CREATE VIEW spelers_postcode AS
SELECT NAAM, POSTCODE FROM SPELERS;
```
**Uitleg:** Kolomnamen worden overgenomen uit de SELECT.

### VIEW met expliciete kolomnamen
```sql
CREATE VIEW spelers_info (speler_naam, speler_postcode) AS
SELECT NAAM, POSTCODE FROM SPELERS;
```
**Uitleg:** Kolomnamen worden expliciet opgegeven.

### VIEW met CHECK OPTION
```sql
CREATE VIEW actieve_bestuursleden_check AS
SELECT * FROM BESTUURSLEDEN WHERE EIND_DATUM IS NULL OR EIND_DATUM > NOW()
WITH CHECK OPTION;
```
**Uitleg:** Je kunt via deze view alleen bestuursleden toevoegen die actief zijn.

### Materialized View
```sql
CREATE MATERIALIZED VIEW totaal_boetes_mv AS
SELECT SPELERSNR, SUM(BEDRAG) AS totaal_boete FROM BOETES GROUP BY SPELERSNR;
```
**Uitleg:** Dit is een opgeslagen (materialized) view.

#### Werken met materialized views
- Verversen van de view:
```sql
REFRESH MATERIALIZED VIEW totaal_boetes_mv;
```
- Queryen van de view:
```sql
SELECT * FROM totaal_boetes_mv;
```

---

## Ruimtereizen

### VIEW met impliciete kolomnamen
```sql
CREATE VIEW klant_reis AS
SELECT k.naam, d.reisnr FROM klanten k JOIN deelnames d ON k.klantnr = d.klantnr;
```

### VIEW met expliciete kolomnamen
```sql
CREATE VIEW klant_reis_info (klant_naam, reis_nummer) AS
SELECT k.naam, d.reisnr FROM klanten k JOIN deelnames d ON k.klantnr = d.klantnr;
```

### VIEW met CHECK OPTION
```sql
CREATE VIEW recente_reizen AS
SELECT * FROM reizen WHERE vertrekdatum > '2025-01-01'
WITH CHECK OPTION;
```
**Uitleg:** Je kunt via deze view alleen reizen toevoegen met een recente vertrekdatum.

### Materialized View
```sql
CREATE MATERIALIZED VIEW bezoeken_per_object_mv AS
SELECT objectnaam, COUNT(*) AS aantal_bezoeken FROM bezoeken GROUP BY objectnaam;
```

#### Werken met materialized views
- Verversen van de view:
```sql
REFRESH MATERIALIZED VIEW bezoeken_per_object_mv;
```
- Queryen van de view:
```sql
SELECT * FROM bezoeken_per_object_mv;
```
