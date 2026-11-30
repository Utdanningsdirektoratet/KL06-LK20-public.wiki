> For Norwegian, see [[URI-oppslag]]

# URI lookup
All elements in Grep have a `uri`, for example `http://psi.udir.no/kl06/MAT01-05`. You can look up this address.

## HTML
If you look up the URI in a browser, for example https://psi.udir.no/kl06/MAT01-05, you get a page with the code, URI and type of the element, and links to the element in various formats (JSON, XML, PDF, HTML, DOC, DOCX and ODT, depending on the type) and in the SPARQL endpoint.

Lookups with `http://` are redirected to `https://`.

## JSON
Add `.json` after the URI: https://psi.udir.no/kl06/MAT01-05.json

The response is a JSON object with `id`, `kode`, `uri`, `url-data`, `tittel`, `status`, `grep-type`, `sist-endret`, `gyldig-fra`, `gyldig-til` and `tilgjengelige-formater`. The values come from the RDF data and have their data type or language attached, for example `"verdi": "Læreplan i matematikk 1.–10. trinn@nob"`. If you need the full content, follow `url-data` to the REST API.

## Codes that do not exist
For a code that does not exist, the HTML lookup gives a page with the text "Ikke funnet" (not found), and the JSON lookup gives an empty response (status code 204).

---
*Background: URI lookup was introduced in 2022, see [GREPF-1441](GREPF-1441#english) (URI lookup) and [GREPF-1443](GREPF-1443#english) (JSON). These cases are dated history.*
