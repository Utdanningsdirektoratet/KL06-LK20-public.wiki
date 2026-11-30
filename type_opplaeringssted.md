> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[opplæringssted]]
> - English version: [[opplaeringssted|eng_type_opplaeringssted]]

<a name="opplaeringssted"></a>
# 1. opplaeringssted
###### Beskrivelse | Description
- @no sted der opplæringen i et programområde skjer: skole eller bedrift
- @en place where the training in a programme area takes place: school or company

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/opplaeringssted">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/opplaeringssted/opplaeringssted_skole
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "opplaeringssted_skole",
  "uri": "http://psi.udir.no/kl06/opplaeringssted_skole",
  "url-data": "https://data.udir.no/kl06/v201906/opplaeringssted/opplaeringssted_skole",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Skole"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringssted",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Skole"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:opplaeringssted` (`http://psi.udir.no/ontologi/kl06/opplaeringssted`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:opplaeringssted ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, opplaeringssted

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for opplaeringssted-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for opplaeringssted-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for opplaeringssted-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om opplaeringssted-forekomsten</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>opplaeringssted-forekomstens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>opplaeringssted-forekomstens kortform av tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "opplaeringssted"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til opplaeringssted-forekomsten</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for opplaeringssted for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for opplaeringssted for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om opplaeringssted er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>