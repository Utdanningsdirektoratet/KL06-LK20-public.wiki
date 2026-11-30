> For English, see [[URI lookup|engURI-oppslag]]

Alle elementer i Grep har en `uri`, for eksempel `http://psi.udir.no/kl06/MAT01-05`. Denne adressen kan du slå opp.

## HTML
Slår du opp URI-en i en nettleser, for eksempel https://psi.udir.no/kl06/MAT01-05, får du en side med kode, URI og type for elementet, og lenker til elementet i ulike formater (JSON, XML, PDF, HTML, DOC, DOCX og ODT, avhengig av typen) og i SPARQL-endepunktet.

Oppslag med `http://` sendes videre til `https://`.

## JSON
Legg til `.json` bak URI-en: https://psi.udir.no/kl06/MAT01-05.json

Svaret er et JSON-objekt med `id`, `kode`, `uri`, `url-data`, `tittel`, `status`, `grep-type`, `sist-endret`, `gyldig-fra`, `gyldig-til` og `tilgjengelige-formater`. Verdiene hentes fra RDF-dataene og har datatype eller språk hengt på, for eksempel `"verdi": "Læreplan i matematikk 1.–10. trinn@nob"`. Trenger du hele innholdet, følger du `url-data` til REST-APIet.

## Koder som ikke finnes
For en kode som ikke finnes, gir HTML-oppslaget en side med teksten «Ikke funnet», og JSON-oppslaget gir et tomt svar (statuskode 204).

---
*Bakgrunn: URI-oppslaget kom i 2022, se [[GREPF-1441]] (URI-oppslag) og [[GREPF-1443]] (JSON). Sakene er datert historikk.*
