> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[merknadstype]]
> - English version: [[merknadstype|eng_type_merknadstype]]

<a name="merknadstype"></a>
# 1. merknadstype
###### Beskrivelse | Description
- @no kategori av merknad: fagmerknad eller vitnemålsmerknad
- @en category of note: subject note (fagmerknad) or diploma note (vitnemålsmerknad)

**Merknad:** Kilde: Udirs føring av vitnemål og kompetansebevis for videregående opplæring 2026, kap. 3 (fagmerknad gjelder et fag; vitnemålsmerknad gjelder opplæringen generelt eller hele dokumentet).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/merknadstype">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "merknadstype_fagmerknad",
  "uri": "http://psi.udir.no/kl06/merknadstype_fagmerknad",
  "url-data": "https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Fagmerknad"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/merknadstype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:merknadstype` (`http://psi.udir.no/ontologi/kl06/merknadstype`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:merknadstype ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, merknadstype

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for merknadstypen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for merknadstypen</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for merknadstypen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om merknadstypen</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>merknadstypens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>merknadstypen kortform av tittel (foreløpig ikke i bruk)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "merknadstype"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til merknadstypen</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for merknadstype for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for merknadstype for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om merknadstype er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>