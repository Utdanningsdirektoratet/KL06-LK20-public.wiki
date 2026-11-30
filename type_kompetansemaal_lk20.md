> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[kompetansemål]]
> - English version: [[kompetansemaal_lk20|eng_type_kompetansemaal_lk20]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="kompetansemaal_lk20"></a>
# 1. kompetansemaal_lk20
###### Beskrivelse 
digital representasjon i Grep av et kompetansemål i en læreplan etter Kunnskapsløftet (LK20)

**Merknad:** Teknisk utgave i Grep av overbegrepet [[udir:Kompetansemaal|udir_Kompetansemaal]]. Se [[Overbegrep under Udir-navnerommet]] for hva overbegrepene er.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/kompetansemaal-lk20">json-array</a>.

Se også: [kompetansemaal](type_kompetansemaal)

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "KM14176",
  "uri": "http://psi.udir.no/kl06/KM14176",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176",
  "tittel": {
    "tekst": [
      {
        "spraak": "default",
        "verdi": "lese lyrikk, noveller, fagtekster og annen skjønnlitteratur og sakprosa på bokmål og nynorsk, svensk og dansk og samtale om formål, form og innhold"
      },
      "…"
    ],
    "forskrift": true
  },
  "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaal_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "tilhoerer-kompetansemaalsett": {
    "kode": "KV1109",
    "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1109",
    "tittel": "Kompetansemål og vurdering 7. trinn"
  },
  "tilhoerer-laereplan": {
    "kode": "NOR01-08",
    "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08",
    "tittel": "Læreplan i norsk"
  },
  "tilknyttede-kjerneelementer": [
    {
      "referanse": {
        "kode": "KE1812",
        "url-data": "https://data.udir.no/kl06/v201906/kjerneelementer-lk20/KE1812",
        "tittel": "Tekst i kontekst"
      },
      "forklaring": "[…]"
    }
  ]
}
```

###### I SPARQL
Grep-typen er `u:kompetansemaal_lk20` (`http://psi.udir.no/ontologi/kl06/kompetansemaal_lk20`). Kompetansemålene i kompetansemålsettet KV1109:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?km a u:kompetansemaal_lk20 ;
      u:tilhoerer-kompetansemaalsett <http://psi.udir.no/kl06/KV1109> ;
      u:kode ?kode ;
      u:tittel ?tittel .
  FILTER(lang(?tittel) = "default")
} ORDER BY ?kode
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, kompetansemaal

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Egenskap som angir hvor i rekken av andre kompetansemål i samme kompetansemålsett dette skal listes</td>
    <td>1</td>
</tr>
<tr>
    <td>tilknyttede-tverrfaglige-temaer</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av typen [[tverrfaglig_tema_lk20|type_tverrfaglig_tema_lk20]]) for å angi hvilke(n) tverrfaglige tema(er) kompetansemålet kan ses i lys av. Referanseobjektene tar også (eventuelt) med egenskapen 'forklaring' som er en pedagogisk forklaring til koblingen. Det tverrfaglige temaet kan ha en egen forklaring til selve elementet<br>
    <strong>NB:</strong><br>Ikke en del av forskrift, men en pedagogisk lesehjelp, utviklet av læreplanforfatterne eller de som forvalter læreplanen.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-kjerneelementer</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av typen [[kjerneelement_lk20|type_kjerneelement_lk20]]) for å angi hvilke(t) kjerneelement(er) kompetansemålet kan ses i lys av.Referanseobjektene tar også (eventuelt) med egenskapen 'forklaring' som er en pedagogisk forklaring til koblingen. Det tverrfaglige temaet kan ha en egen forklaring til selve elementet<br>
    <strong>NB:</strong><br>Ikke en del av forskrift, men en pedagogisk lesehjelp, utviklet av læreplanforfatterne eller de som forvalter læreplanen.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-verb</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av typen [[verb_lk20|type_verb_lk20]]) for å angi hvilke(t) verb kompetansemålet kan ses i lys av.<br>
    <strong>NB:</strong><br>Ikke en del av forskrift, men en pedagogisk lesehjelp, utviklet av læreplanforfatterne eller de som forvalter læreplanen.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilknyttede-grunnleggende-ferdigheter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av typen [[grunnleggende_ferdighet_lk20|type_grunnleggende_ferdighet_lk20]]) for å angi en relasjon fra kompetansemålet til grunnleggende ferdigheter. Referanseobjektene tar også (eventuelt) med egenskapen 'forklaring' som er en forklaring til koblingen.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>bygger-paa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av typen [[kompetansemaal_lk20|type_kompetansemaal_lk20]]) for å vise progresjon mellom kompetansemål (i annet (tidligere) kompetansemålsett, enten i samme læreplan, eller en annen læreplan i et tidligere trinn).<br>
    <strong>NB:</strong><br>Ikke en del av forskrift, men en pedagogisk lesehjelp, utviklet av læreplanforfatterne eller de som forvalter læreplanen.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>samme-som</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Foreløpig ikke i bruk. Vi avventer løsning for bruk av denne i forbindelse med revisjon av læreplaner</td>
    <td>0..*</td>
</tr>
<tr>
    <td>tilhoerer-kompetansemaalsett</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til ett objekt (av typen [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]]) for å angi hvilket kompetansemålsett kompetansemålet tilhører</td>
    <td>1</td>
</tr>
<tr>
    <td>tilhoerer-laereplan</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til ett objekt (av typen [[laereplan_lk20|type_laereplan_lk20]]) for å angi hvilken læreplan kompetansemålet tilhører</td>
    <td>1</td>
</tr>
<tr>
    <td>gjenbruk-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til ett objekt (av typen [[kompetansemaal_lk20|type_kompetansemaal_lk20]]) for å angi hvilket kompetansemål dette er gjenbruk av etter en læreplanrevisjon (1:1 bakover mot forrige kompetansemål)</td>
    <td>0..1</td>
</tr>
<tr>
    <td>hentet-fra</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til ett objekt (av typen [[kompetansemaal_lk20|type_kompetansemaal_lk20]]) for å angi hvilket kompetansemål dette er hentet (kopiert) fra. Brukes for kompetansemål i [[modulstrukturerte læreplaner|Modulstrukturerte-læreplaner]], og vises bare når kompetansemålet er uendret etter henting (se [[GREPF-2041]]). Verdien er <code>null</code> for alle andre kompetansemål</td>
    <td>0..1</td>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om kompetansemålet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#24-forskriftstekst">Forskriftstekst</a></td>
    <td>Tittel på kompetansemålet</td><td>1</td></tr>
<tr>

    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "kompetansemaal_lk20"</td>
    <td>1</td>
</tr>
<tr>
    <td>forklaring</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Pedagogisk tekst til kompetansemålet som ikke er en del av forskriften, men skrevet av læreplanforfatterne eller de som forvalter læreplanen</td><td>0..*</td></tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om kompetansemålet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til kompetansemålet</td>
    <td>1</td>
</tr>
</table>