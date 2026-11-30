> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[verb]]
> - English version: [[verb_lk20|eng_type_verb_lk20]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="verb_lk20"></a>
# 1. verb_lk20
###### Beskrivelse 
bestanddel av læreplan som uttrykker anvendelse av kunnskaper og ferdigheter <a href="https://data.udir.no/kl06/v201906/verb-lk20">Se liste over forekomster av verb_lk20</a>.

**Merknad:** I læreplanvisningen på udir.no vises verbene som ordforklaring til utvalgte verb i læreplanens kompetansemål. Begrepet finnes bare i LK20, og har derfor ikke noe felles overbegrep.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/verb-lk20/VERB20
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "VERB20",
  "uri": "http://psi.udir.no/kl06/VERB20",
  "url-data": "https://data.udir.no/kl06/v201906/verb-lk20/VERB20",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Analysere"
    },
    "…"
  ],
  "beskrivelse": [
    {
      "spraak": "default",
      "verdi": "<p>Å analysere er å undersøke en sak, en gjenstand eller et begrep for å få avdekket et budskap eller en menin…"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/verb_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "globalt-verb": true,
  …
}
```

###### I SPARQL
Grep-typen er `u:verb_lk20` (`http://psi.udir.no/ontologi/kl06/verb_lk20`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:verb_lk20 ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, verb_lk20

<table>
<tr>
<th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivende tekst som forklarer hva verbet betyr i kontekst av læreplanen.</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a name="globalt-verb"></a>globalt-verb</td>
    <td>Boolean</td>
    <td>Angir om beskrivelsesteksten er gyldig ("true") for alle av typen laereplan_lk20. Hvis "false", betyr det at beskrivelsen kun gjelder i kontekst av læreplanen som er angitt i attributtet "<a href="#tilhoerer-laereplan">tilhoerer-laereplan</a>"</td>
    <td>1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for verbet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for verbet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for verbet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om verbet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Verbets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "verb_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om verbet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til verbet</td>
    <td>1</td>
</tr>
<tr>
    <td><a name="tilhoerer-laereplan"></a>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt av typen [[laereplan_lk20|type_laereplan_lk20]] for å angi hvilken læreplan verb-beskrivelsen gjelder for der egenskapen "<a href="#globalt-verb">globalt-verb</a>" er satt til "false". Hvis "true", får "tilhoerer-laereplan" verdien "null".</td>
    <td>0..1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekken når dette listes sammen med andre verb. Verb som har verdien "true" på egenskapen "<a href="#globalt-verb">globalt-verb</a>" utgjør en liste med rekkefølge fra (p.t.) 1 til 18, mens verb der globalt-verb er satt til "false", får en egen læreplanspesifikk rekkefølge-serie for verbene innad i læreplanen.</td>
    <td>1</td>
</tr>
</table>