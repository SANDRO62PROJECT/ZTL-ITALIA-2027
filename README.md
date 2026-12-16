# ZTL-ITALIA-2027
Archivio nazionale aggiornabile delle Zone a Traffico Limitato per ZTL alarm 2027
## Standard nazionale dei dati ZTL

Il database utilizza il formato GeoJSON.

### Zone ZTL
Ogni zona deve contenere:
- `tipo_elemento`: `zona_ztl`
- `comune`: nome del Comune
- `nome`: nome della zona
- `verificato`: true
- `fonte`: ente o documento ufficiale
- `url_fonte`: collegamento alla fonte
- `data_verifica`: data dell'ultima verifica

La geometria deve essere Polygon oppure MultiPolygon.

### Varchi ZTL
Ogni varco deve contenere:
- `tipo_elemento`: `varco_ztl`
- `comune`: nome del Comune
- `nome`: nome del varco
- `verificato`: true
- `fonte`: ente o documento ufficiale
- `url_fonte`: collegamento alla fonte
- `data_verifica`: data dell'ultima verifica
- `direzione`: informazione facoltativa
- `orari`: informazione facoltativa

La geometria deve essere Point.

### Regole di sicurezza
- Nessuna coordinata inventata.
- Nessun varco non verificato utilizzato per gli avvisi.
- Le coordinate GeoJSON sono espresse nell'ordine longitudine, latitudine.
- Ogni dato deve avere una fonte verificabile.
