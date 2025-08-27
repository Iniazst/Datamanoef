# Hoofdstuk 6: Basis beheer

Basis beheer omvat het aanmaken, wijzigen en verwijderen van data in een database. Dit kan via SQL of een grafische interface.

**Voorbeeld:**
```sql
INSERT INTO spelers (spelersnr, naam) VALUES (1, 'Jan');
UPDATE spelers SET naam = 'Piet' WHERE spelersnr = 1;
DELETE FROM spelers WHERE spelersnr = 1;
```
