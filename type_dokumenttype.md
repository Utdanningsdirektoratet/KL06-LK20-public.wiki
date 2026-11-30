> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[dokumenttype]]
> - English version: [[dokumenttype|eng_type_dokumenttype]]

<a name="dokumenttype"></a>
# 1. dokumenttype
###### Beskrivelse | Description
- @no dokument som dokumenterer fullført opplæring: vitnemål eller kompetansebevis
- @en document that documents completed education: diploma or certificate of competence

**Merknad:** Kilde: Udirs føringsskriv (vgs 2026), kap. 1. Vitnemål: «dokumentasjon på et fullført og bestått videregående opplæringsløp som gir studie- og/eller yrkeskompetanse». Kompetansebevis: «dokumentasjon på gjennomført videregående opplæring som ikke kvalifiserer for vitnemål eller fag-/svennebrev».

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/dokumenttype">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_kompetansebevis
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "dokumenttype_kompetansebevis",
  "uri": "http://psi.udir.no/kl06/dokumenttype_kompetansebevis",
  "url-data": "https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_kompetansebevis",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Kompetansebevis"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/dokumenttype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:dokumenttype` (`http://psi.udir.no/ontologi/kl06/dokumenttype`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:dokumenttype ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, dokumenttype

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for dokumenttypen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for dokumenttypen</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for dokumenttypen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om dokumenttypen</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>dokumenttypens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>dokumenttypens kortform (for tiden ikke i bruk)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "dokumenttype"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om dokumenttypen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til dokumenttypen</td>
    <td>1</td>
</tr>
<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for dokumenttype for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for dokumenttype for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
</table>