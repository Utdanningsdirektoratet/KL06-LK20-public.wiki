> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[opplæringsnivå]]
> - English version: [[opplaeringsnivaa|eng_type_opplaeringsnivaa]]

<a name="opplaeringsnivaa"></a>
# 1. opplaeringsnivaa
###### Beskrivelse 
nivå i opplæringen: grunnskole, videregående opplæring eller forberedende opplæring for voksne

**Merknad:** Brukes på læreplaner, fagtyper og merknader.

<a href="https://data.udir.no/kl06/v201906/opplaeringsnivaa">Liste over opplæringsnivå</a>:
- Grunnskole
- Videregående opplæring

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_grunnskole
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "opplaeringsnivaa_grunnskole",
  "uri": "http://psi.udir.no/kl06/opplaeringsnivaa_grunnskole",
  "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_grunnskole",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Grunnskole"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsnivaa",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:opplaeringsnivaa` (`http://psi.udir.no/ontologi/kl06/opplaeringsnivaa`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:opplaeringsnivaa ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, opplaeringsnivaa

<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om opplaeringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Opplæringsnivåets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "opplaeringsnivaa"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til opplæringsnivået</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir rekkefølgen til objektet når det forekommer i liste</td>
    <td>1</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for opplaeringsnivaa for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for opplaeringsnivaa for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om opplaeringsnivaa er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel (for tiden ikke i bruk, så arrayet er tomt)</td>
    <td>0..*</td>
</tr>
</table>