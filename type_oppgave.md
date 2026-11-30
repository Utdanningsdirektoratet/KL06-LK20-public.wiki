> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[oppgave]]
> - English version: [[oppgave|eng_type_oppgave]]

<a name="oppgave"></a>
# 1. oppgave
###### Beskrivelse | Description
- @no angivelse av om en eksamensoppgave utarbeides sentralt av Utdanningsdirektoratet eller lokalt av kommunen eller fylkeskommunen
- @en indication of whether an examination task is prepared centrally by the Norwegian Directorate for Education and Training or locally by the municipality or county authority

**Merknad:** Kilde: opplæringsforskrifta § 9-26 (ved sentralt gitt eksamen utarbeider Utdanningsdirektoratet eksamensoppgavene; ved lokalt gitt eksamen gjør kommunen eller fylkeskommunen det). Adressen (URIen) til typen brukes også som egenskap.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/oppgave">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/oppgave/oppgave_lokal
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "oppgave_lokal",
  "uri": "http://psi.udir.no/kl06/oppgave_lokal",
  "url-data": "https://data.udir.no/kl06/v201906/oppgave/oppgave_lokal",
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "Lokal"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/oppgave",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  …
}
```

###### I SPARQL
Grep-typen er `u:oppgave` (`http://psi.udir.no/ontologi/kl06/oppgave`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?beskrivelse WHERE {
  ?x a u:oppgave ;
     u:kode ?kode .
  OPTIONAL { ?x u:beskrivelse ?beskrivelse FILTER(lang(?beskrivelse) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, oppgave

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for oppgave</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for oppgave</td>
    <td>1</td>
</tr>
<tr><td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for oppgave</td>
    <td>1</td>
</tr>
<tr><td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om oppgave</td>
    <td>1</td>
</tr>
<tr><td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>oppgavens tittel</td>
    <td>1..*</td>
</tr>
<tr><td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>oppgavens kortform av tittel (foreløpig ikke i bruk)</td>
    <td>0..*</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "oppgave"</td>
    <td>1</td>
</tr>
<tr><td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til oppgaven</td>
    <td>1</td>
</tr>

<tr><td>gyldig-fra</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for oppgave for å angi fra hvilken dato den er gyldig</td><td>0..1</td></tr>

<tr><td>gyldig-til</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Egenskap for oppgave for å angi siste dato den er gyldig</td><td>0..1</td></tr>

<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om oppgave er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>