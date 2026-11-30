> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[karakter]]
> - English version: [[karakter|eng_type_karakter]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="karakter"></a>
# 1. karakter
###### Beskrivelse 
enkeltuttrykk innenfor et vurderingsuttrykk som kan føres i dokumentasjon av opplæringen <a href="https://data.udir.no/kl06/v201906/karakterer">Se liste over forekomster av karakterer</a>.

**Merknad:** Kilde: opplæringsforskrifta § 9-3 («Det skal brukast heile talkarakterar på ein skala frå 1 til 6», der 6 er «framifrå kompetanse» og 1 «svært låg kompetanse»; læreplanen kan i stedet fastsette «bestått»/«ikkje bestått» eller «deltatt»/«ikkje deltatt»). Eksempler på instanser: tallkarakterene 1–6, bestått, bestått meget godt, godkjent, fritatt, ikke vurderingsgrunnlag. Typen brukes av andre systemer, som autoritetsregisteret, og ikke av Grep selv. Vurderingsuttrykk angir hvilken type uttrykk som brukes i et fag (egenskapen «tillatte-uttrykk» peker på karakterene).

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/karakterer/karakter_vo
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "karakter_vo",
  "uri": "http://psi.udir.no/kl06/karakter_vo",
  "url-data": "https://data.udir.no/kl06/v201906/karakterer/karakter_vo",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Vurdert etter individuell opplæringsplan"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/karakter",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "kortform": [
    {
      "spraak": "default",
      "verdi": "VO"
    },
    "…"
  ],
  "gyldig-fra": "2024-04-09T00:00:00",
  …
}
```

###### I SPARQL
Grep-typen er `u:karakter` (`http://psi.udir.no/ontologi/kl06/karakter`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:karakter ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, karakter

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for karakteruttrykket</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for karakteruttrykket</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for karakteruttrykket</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om karakteruttrykket</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Karakteruttrykkets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "karakter"</td>
    <td>1</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Karakteruttrykkets kortform av tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>gyldig-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for karakter for å angi fra hvilken dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>gyldig-til</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Egenskap for karakter for å angi siste dato den er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til karakter</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om karakter er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når elementet listes sammen med andre av samme type</td>
    <td>1</td>
</tr>
</table>
