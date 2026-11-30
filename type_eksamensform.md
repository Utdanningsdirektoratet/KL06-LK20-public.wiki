> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[eksamensform]]
> - English version: [[eksamensform|eng_type_eksamensform]]

<a name="eksamensform"></a>
# 1. eksamensform
###### Beskrivelse | Description
- @no måte en eksamen eller en fag- eller svenneprøve avlegges på
- @en way in which an examination or a trade or journeyman test is taken

**Merknad:** Instanser i Grep: ingen eksamen, skriftlig, muntlig, praktisk, muntlig-praktisk, skriftlig-muntlig, fagprøve og svenneprøve («ingen eksamen» brukes når faget ikke har eksamen). Opplæringsforskrifta § 9-28 første ledd nevner skriftlig, muntlig, praktisk og kombinasjoner; Udirs føringsskriv for vgs (kap. 6.1) tillater bare S, M, MP og P på vitnemålet, og fag-/svenneprøve angis der med fagmerknad (FAM27, FAM28).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/eksamensformer">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/eksamensformer/eksamensform_6
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "eksamensform_6",
  "uri": "http://psi.udir.no/kl06/eksamensform_6",
  "url-data": "https://data.udir.no/kl06/v201906/eksamensformer/eksamensform_6",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Fagprøve"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/eksamensform",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:eksamensform` (`http://psi.udir.no/ontologi/kl06/eksamensform`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:eksamensform ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, eksamensform

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for eksamensformen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for eksamensformen</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for eksamensformen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om eksamensformen</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>eksamensformens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>eksamensformens kortform av tittel</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "eksamensform"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til eksamensformen</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for eksamensform for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for eksamensform for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om eksamensform er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
</table>