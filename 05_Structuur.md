# Hoofdstuk 5: Structuur

## Sportclub

### Scenario 1: Structuur van de tabel `SPELERS`
- **Kolommen:** SPELERSNR, NAAM, VOORLETTERS, GEB_DATUM, GESLACHT, JAARTOE, STRAAT, HUISNR, POSTCODE, PLAATS, TELEFOON, BONDSNR
- **Primaire sleutel:** SPELERSNR
- **Datatypes:** SMALLINT, CHAR, DATETIME

### Scenario 2: Structuur van de tabel `BOETES`
- **Kolommen:** BETALINGSNR, SPELERSNR, DATUM, BEDRAG
- **Primaire sleutel:** BETALINGSNR
- **Foreign key:** SPELERSNR verwijst naar SPELERS

---

## Ruimtereizen

### Scenario 1: Structuur van de tabel `klanten`
- **Kolommen:** klantnr, naam, vnaam, geboortedatum
- **Primaire sleutel:** klantnr

### Scenario 2: Structuur van de tabel `bezoeken`
- **Kolommen:** reisnr, volgnr, objectnaam, verblijfsduur
- **Primaire sleutel:** (reisnr, volgnr)
- **Foreign key:** objectnaam verwijst naar hemelobjecten
