> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[kjerneelement]]
> - English version: [[kjerneelement_lk20|eng_type_kjerneelement_lk20]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="kjerneelement_lk20"></a>
# 1. kjerneelement_lk20
###### Beskrivelse 
del av en læreplan som sammen med de andre i samme læreplan uttrykker hva som er det viktigste i faget og hva elevene, lærlingene og praksiskandidatene må lære for å mestre og bruke faget

**Merknad:** Kjerneelementer kan være kunnskapsområder, metoder, begreper, tenkemåter og uttrykksformer. Begrepet finnes bare i LK20, og har derfor ikke noe felles overbegrep.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/kjerneelementer-lk20">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE259
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "KE259",
  "uri": "http://psi.udir.no/kl06/KE259",
  "url-data": "https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE259",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "Grunntrening"
      },
      "…"
    ],
    "forskrift": true
  },
  "beskrivelse": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "<p>Kjerneelementet grunntrening handler om å utforske egne bevegelsesmuligheter i ulike treningsformer. Grunnt…"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/kjerneelement_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tilhoerer-laereplan": {
    "kode": "MDD02-02",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/MDD02-02",
    "tittel": "Læreplan i bevegelse"
  },
  …
}
```

###### I SPARQL
Grep-typen er `u:kjerneelement_lk20` (`http://psi.udir.no/ontologi/kl06/kjerneelement_lk20`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:kjerneelement_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, kjerneelement_lk20

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Egenskap som angir hvor i rekken av andre kjerneelementer i samme læreplan dette skal listes</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for kjerneelementet</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for kjerneelementet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for kjerneelementet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om kjerneelementet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td>
    <td>Tittel på kjerneelementet</td><td>1</td></tr>
<tr>

    <td>beskrivelse</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td>
    <td>Beskrivelsen til kjerneelementet</td><td>1</td></tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "kjerneelement_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Pedagogisk tekst til kjerneelementet som ikke er en del av forskriften, men skrevet av læreplanforfatterne eller de som forvalter læreplanen</td>
    <td>0..*</td></tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om kjerneelementet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til kjerneelementet</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til ett objekt (av typen [[laereplan_lk20|type_laereplan_lk20]]) for å angi hvilken læreplan kjerneelementet tilhører</td>
    <td>1</td>
</tr>
</table>