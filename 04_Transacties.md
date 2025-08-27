# Hoofdstuk 4: Transacties

## Sportclub

### Scenario 1: Nieuwe wedstrijd toevoegen en team updaten
```sql
START TRANSACTION;
INSERT INTO WEDSTRIJDEN (WEDSTRIJDNR, TEAMNR, SPELERSNR, GEWONNEN, VERLOREN)
VALUES (101, 5, 12, 1, 0);
UPDATE TEAMS SET GEWONNEN = GEWONNEN + 1 WHERE TEAMNR = 5;
COMMIT;
```
**Uitleg:** Hiermee voeg je een wedstrijd toe en verhoog je het aantal gewonnen wedstrijden van het team. Door de transactie wordt alles in één keer uitgevoerd of teruggedraaid bij een fout.

### Scenario 2: Boete toevoegen en terugdraaien bij mislukte betaling
```sql
START TRANSACTION;
INSERT INTO BOETES (BETALINGSNR, SPELERSNR, DATUM, BEDRAG)
VALUES (201, 12, NOW(), 50.00);
-- Stel betaling mislukt
ROLLBACK;
```
**Uitleg:** Je voegt een boete toe, maar als de betaling niet lukt, wordt alles teruggedraaid.

### Scenario 3: Gebruik van SAVEPOINTS bij meerdere acties
```sql
START TRANSACTION;
INSERT INTO WEDSTRIJDEN (WEDSTRIJDNR, TEAMNR, SPELERSNR, GEWONNEN, VERLOREN)
VALUES (102, 6, 13, 0, 1);
SAVEPOINT na_wedstrijd;
INSERT INTO BOETES (BETALINGSNR, SPELERSNR, DATUM, BEDRAG)
VALUES (202, 13, NOW(), 25.00);
-- Stel boete moet ongedaan gemaakt worden
ROLLBACK TO na_wedstrijd;
COMMIT;
```
**Uitleg:** Je voert eerst een wedstrijd in, zet een savepoint, voegt een boete toe, en rolt alleen de boete terug als er een probleem is. De wedstrijd blijft behouden.
---

## Ruimtereizen

### Scenario 1: Klant boeken en bezoek registreren
```sql
START TRANSACTION;
INSERT INTO deelnames (reisnr, klantnr) VALUES (3, 7);
INSERT INTO bezoeken (reisnr, volgnr, objectnaam, verblijfsduur)
VALUES (3, 1, 'Mars', 5);
COMMIT;
```
**Uitleg:** Een klant wordt geboekt voor een reis en een bezoek aan een hemelobject wordt geregistreerd. Alles gebeurt in één transactie.

### Scenario 2: Reis toevoegen en annuleren bij fout
```sql
START TRANSACTION;
INSERT INTO reizen (reisnr, vertrekdatum, reisduur, prijs)
VALUES (10, '2025-09-01', 7, 1200.00);
-- Stel klant bestaat niet
ROLLBACK;
```
**Uitleg:** Je voegt een reis toe, maar als er een fout optreedt (bv. klant bestaat niet), wordt de transactie teruggedraaid.

### Scenario 3: Gebruik van SAVEPOINTS bij meerdere acties
```sql
START TRANSACTION;
INSERT INTO reizen (reisnr, vertrekdatum, reisduur, prijs)
VALUES (11, '2025-10-01', 5, 900.00);
SAVEPOINT na_reis;
INSERT INTO deelnames (reisnr, klantnr) VALUES (11, 8);
INSERT INTO bezoeken (reisnr, volgnr, objectnaam, verblijfsduur)
VALUES (11, 1, 'Venus', 3);
-- Stel bezoek moet ongedaan gemaakt worden
ROLLBACK TO na_reis;
COMMIT;
```
**Uitleg:** Je voert eerst een reis in, zet een savepoint, voegt deelnames en bezoeken toe, en rolt alleen het bezoek terug als er een probleem is. De reis en deelname blijven behouden.
