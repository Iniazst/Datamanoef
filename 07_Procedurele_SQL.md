# Hoofdstuk 7: Procedurele SQL

## Sportclub

### Scenario 1: Procedure om alle boetes van een speler op te sommen
```sql
DELIMITER //
CREATE PROCEDURE som_boetes(IN speler_id SMALLINT)
BEGIN
  SELECT SUM(BEDRAG) FROM BOETES WHERE SPELERSNR = speler_id;
END //
DELIMITER ;
```
**Uitleg:** Deze procedure geeft het totaalbedrag van alle boetes voor een bepaalde speler.

### Scenario 2: Procedure om alle wedstrijden van een team te tonen
```sql
DELIMITER //
CREATE PROCEDURE wedstrijden_team(IN team_id SMALLINT)
BEGIN
  SELECT * FROM WEDSTRIJDEN WHERE TEAMNR = team_id;
END //
DELIMITER ;
```
**Uitleg:** Deze procedure toont alle wedstrijden van een bepaald team.

---

## Extra: Functies en Triggers in PL/pgSQL

### Sportclub

#### Functie: Totaal boetebedrag voor een speler
```sql
CREATE OR REPLACE FUNCTION totaal_boetes(speler_id SMALLINT)
RETURNS NUMERIC AS $$
DECLARE
  totaal NUMERIC := 0;
BEGIN
  SELECT SUM(bedrag) INTO totaal FROM boetes WHERE spelersnr = speler_id;
  RETURN totaal;
END;
$$ LANGUAGE plpgsql;
```
**Uitleg:** Deze functie geeft het totaalbedrag van alle boetes voor een speler.

#### Trigger: Automatisch boete loggen bij nieuwe boete
```sql
CREATE TABLE boete_log (
  log_id SERIAL PRIMARY KEY,
  betalingsnr INT,
  spelersnr SMALLINT,
  datum TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION log_boete()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO boete_log (betalingsnr, spelersnr)
  VALUES (NEW.betalingsnr, NEW.spelersnr);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log_boete
AFTER INSERT ON boetes
FOR EACH ROW EXECUTE FUNCTION log_boete();
```
**Uitleg:** Bij elke nieuwe boete wordt automatisch een logregel toegevoegd.

---

### Ruimtereizen

#### Functie: Aantal bezoeken aan een hemelobject
```sql
CREATE OR REPLACE FUNCTION aantal_bezoeken(objectnaam VARCHAR)
RETURNS INT AS $$
DECLARE
  aantal INT := 0;
BEGIN
  SELECT COUNT(*) INTO aantal FROM bezoeken WHERE bezoeken.objectnaam = objectnaam;
  RETURN aantal;
END;
$$ LANGUAGE plpgsql;
```
**Uitleg:** Geeft het aantal bezoeken aan een bepaald hemelobject.

#### Trigger: Automatisch loggen van nieuwe deelname
```sql
CREATE TABLE deelname_log (
  log_id SERIAL PRIMARY KEY,
  reisnr INT,
  klantnr INT,
  datum TIMESTAMP DEFAULT NOW()
);

CREATE OR REPLACE FUNCTION log_deelname()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO deelname_log (reisnr, klantnr)
  VALUES (NEW.reisnr, NEW.klantnr);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_log_deelname
AFTER INSERT ON deelnames
FOR EACH ROW EXECUTE FUNCTION log_deelname();
```
**Uitleg:** Bij elke nieuwe deelname wordt automatisch een logregel toegevoegd.
---

## Ruimtereizen

### Scenario 1: Procedure om alle bezoeken van een reis te tonen
```sql
DELIMITER //
CREATE PROCEDURE bezoeken_reis(IN reis_id INT)
BEGIN
  SELECT * FROM bezoeken WHERE reisnr = reis_id;
END //
DELIMITER ;
```
**Uitleg:** Deze procedure toont alle bezoeken van een bepaalde reis.

### Scenario 2: Procedure om alle deelnames van een klant te tonen
```sql
DELIMITER //
CREATE PROCEDURE deelnames_klant(IN klant_id INT)
BEGIN
  SELECT * FROM deelnames WHERE klantnr = klant_id;
END //
DELIMITER ;
```
**Uitleg:** Deze procedure toont alle deelnames van een bepaalde klant.
