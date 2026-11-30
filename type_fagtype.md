> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[fagtype]]
> - English version: [[fagtype|eng_type_fagtype]]

<a name="fagtype"></a>
# 1. Fagtype
###### Beskrivelse 
gruppering av fag etter rundskriv Udir-1 for et gitt år<br>
<a href="https://data.udir.no/kl06/v201906/fagtyper">Liste over fagtyper</a>:
- Felles programfag
- Fellesfag
- Grunnskolefag
- Individuell opplæringsplan
- Prosjekt til fordypning
- Uspesifisert programfag
- Valgfag
- Valgfritt programfag
- Yrkesfaglig fordypning

**Merknad:** Kilde: Rundskriv Udir-1.


###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "fagtype_felles_programfag",
  "uri": "http://psi.udir.no/kl06/fagtype_felles_programfag",
  "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Felles programfag"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagtype",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "opplaeringsnivaa": {
    "kode": "opplaeringsnivaa_videregaaende",
    "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_videregaaende",
    "tittel": "Videregående opplæring"
  },
  "kortform": [
    {
      "spraak": "default",
      "verdi": "FP"
    },
    "…"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:fagtype` (`http://psi.udir.no/ontologi/kl06/fagtype`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:fagtype ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, fagtype

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>URI</td>
    <td>Globalt unik identifikator for fagtypen</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for fagtypen</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om fagtypen</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for fagtypen</td>
    <td>1</td>
</tr>
<tr><td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fagtypens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "fagtype"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>URI</td>
    <td>Angir om fagtypen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr><td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[opplaeringsnivaa|type_opplaeringsnivaa]]) som angir i hvilket opplæringsnivå fagtypen gjelder</td>
    <td>1</td>
</tr>
<tr><td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir hvor i rekken elementet skal listes sammen med de andre fagtypene</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel</td>
    <td>0..*</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for fagtype for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for fagtype for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til fagtype</td>
    <td>1</td>
</tr>
</table>