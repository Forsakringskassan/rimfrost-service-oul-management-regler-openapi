# Krav — rimfrost-service-oul-management-regler-openapi

## FKPOC-1601 — `typId` i Idtyp (0.2.0)

### Bakgrund

Identitet (typ + värde) beskrivs med komponenten `Idtyp { typId, varde }` i Rimfrosts kontrakt. I det här kontraktet hade `Idtyp` i stället snake_case-fältet `typ_id`. Normen och övriga avvikare beskrivs i berättelsen FKPOC-1596.

### Krav

- **IDN-FR-01.1** En identitet (typ + värde) i ett request- eller response-body ska beskrivas med komponenten `Idtyp`, som har de obligatoriska strängfälten `typId` och `varde`.
- **IDN-FR-03.1** `Idtyp` ska ha `typId` i stället för `typ_id`. Det gäller `utforare` i `UppgiftUtforareResponse` (`GET /uppgifter/{uppgiftId}/utforare`).
- **IDN-FR-03.2** Kontraktet släpps som en ny brytande version (0.2.0) med en CHANGELOG-post som beskriver den brytande ändringen.
