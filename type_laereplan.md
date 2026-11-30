> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[læreplan]]
> - English version: [[laereplan|eng_type_laereplan]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="laereplan"></a>
# 1. laereplan
###### Beskrivelse 
digital representasjon i Grep av en læreplan etter Kunnskapsløftet (LK06)

**Merknad:** Teknisk utgave i Grep av overbegrepet [[udir:Laereplan|udir_Laereplan]]. Se [[Overbegrep under Udir-navnerommet]] for hva overbegrepene er.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/laereplaner">json-array</a>.

Se også: [laereplan_lk20](type_laereplan_lk20)

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/laereplaner/ADI2-01
```
Svaret (forkortet, «…» markerer utelatt innhold): Alle læreplanene i LK06 er utgått, så eksempelet har `status_utgaatt`.
```json
{
  "kode": "ADI2-01",
  "uri": "http://psi.udir.no/kl06/ADI2-01",
  "url-data": "https://data.udir.no/kl06/v201906/laereplaner/ADI2-01",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Programområde for anleggsgartner- og idrettsanleggsfag - Læreplan i felles programfag Vg2"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan",
  "status": "https://data.udir.no/kl06/v201906/status/status_utgaatt",
  "programfag-kapittel": {
    "overskrift": [
      {
        "spraak": "default",
        "verdi": "Beskrivelse av programfagene"
      },
      "…"
    ],
    "programfag": [
      {
        "kode": "PF54",
        "url-data": "https://data.udir.no/kl06/v201906/programfag/PF54",
        "tittel": [
          {
            "spraak": "default",
            "verdi": "Nyanlegg"
          },
          "…"
        ]
      },
      "… 2 i alt"
    ]
  },
  "kompetansemaal-kapittel": {
    "overskrift": [
      {
        "spraak": "default",
        "verdi": "Kompetansemål"
      },
      "…"
    ],
    "innledning": [],
    "kompetansemaalsett": [
      {
        "kode": "KMS354",
        "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett/KMS354",
        "tittel": [
          {
            "spraak": "default",
            "verdi": "Nyanlegg"
          },
          "…"
        ]
      },
      "… 2 i alt"
    ]
  },
  "fastsettelsesinformasjon": {
    "fastsatt-dato": "2006-12-15T00:00:00",
    "fastsettelsestekst": [
      {
        "spraak": "default",
        "verdi": "<p class=\"grep\">Fastsatt som forskrift av Utdanningsdirektoratet 15. desember 2006 etter delegasjon i brev 26.…"
      },
      "…"
    ],
    "fastsatt-spraak": {
      "kode": "nob",
      "url-data": "https://data.udir.no/kl06/v201906/spraak/nob",
      "tittel": "Bokmål"
    },
    "fastsatt-dato-overskrift": [
      {
        "spraak": "default",
        "verdi": "Fastsatt"
      },
      "…"
    ]
  },
  "fagtype": [
    {
      "kode": "fagtype_felles_programfag",
      "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag",
      "tittel": "Felles programfag"
    }
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:laereplan` (`http://psi.udir.no/ontologi/kl06/laereplan`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:laereplan ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, laereplan

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Læreplanens tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "laereplan"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om læreplanen er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[merkelapp|type_merkelapp]]) som tilknytter læreplanen  en semantisk knagg/tag til markerings- og filtreringsformål. Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="programfag-kapittel">programfag-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på programfag-kapittelet for læreplaner som har programfag i stedet for hovedområder (eks. http://data.udir.no/kl06/v20906/laereplaner/BAT1-01, se også har-hovedomraade og har-programfag)</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="hovedomraade-kapittel">hovedomraade-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på hovedomraade-kapittelet for læreplaner som har hovedomraade, se også har-hovedomraade og har-programfag)</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="kompetansemaal-kapittel">kompetansemaal-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på kompetansemål-kapittelet for læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="fastsettelsesinformasjon">fastsettelsesinformasjon</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på avsnittet om hvem som har fastsatt læreplanen og om det finnes spesielle begrensninger for hvem som kan benytte læreplanen.</td>
    <td>1</td>
</tr>
<tr>
    <td>fagtype</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[fagtype|type_fagtype]]) som angir hvilken type fag denne læreplanen hører til.<br>Definisjon fagtype:<br>"Gruppering av fag etter <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Rundskriv Udir-1-[et gitt årstall]</a></i>".<br>
(se også <a href="https://data.udir.no/kl06/v201906/fagtyper">liste over fagtyper</a>)</td>
    <td>1..*</td>
</tr>
<tr>
    <td>tilgjengelige-spraak</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[spraak|type_spraak]]) som angir hvilke språk læreplanen er tilgjengelig på</td>
    <td>1..*</td>
</tr>
<tr>
    <td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[opplaeringsnivaa|type_opplaeringsnivaa]]) som angir nivå i opplæringen, enten "Grunnskole" eller "Videregående opplæring".</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="gyldighetsperiode">gyldighetsperiode</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på avsnittet om når læreplanen er gyldig</td>
    <td>1</td>
</tr>
<tr>
    <td>erstatter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[laereplan|type_laereplan]]) som angir hvilke(t) læreplan(er) dette erstatter</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[laereplan|type_laereplan]] eller [[laereplan_lk20|type_laereplan_lk20]]) som angir hvilke(t) læreplan(er) dette erstattes av</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="formaal-kapittel">formaal-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens formålskapittel</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="timetall-kapittel">timetall-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens timetallkapittel</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="struktur-kapittel">struktur-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens strukturkapittel</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="grunnleggende-ferdigheter-kapittel">grunnleggende-ferdigheter-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens kapittel om grunnleggende ferdigheter</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="vurdering-kapittel">vurdering-kapittel</a></td>
    <td>Objekt</td>
    <td>Objekt som holder på læreplanens kapittel om vurdering</td>
    <td>1</td>
</tr>
<tr>
    <td>siste-eksamen</td><td><a href="#tidsstempel">Tidsstempel</a></td><td>Egenskap for læreplan for å angi siste mulige dato det kan tas eksamen.</td><td>0..1</td>
</tr>
<tr>
    <td><a href="soekehjelp-navn-motsatt-maalform">soekehjelp-navn-motsatt-maalform</a></td>
    <td>String</td>
    <td>Egenskap for laereplan for å angi læreplanens tittel på motsatt målform enn den som er fastsatt for å gjøre den lettere tilgjengelig for søk</td>
    <td>0..1</td>
</tr>
<tr>
    <td><a href="tilleggsopplysninger">tilleggsopplysninger</a></td>
    <td>String</td>
    <td>Egenskap for laereplan for å angi administrativ tilleggsinformasjon</td>
    <td>0..1</td>
</tr>
</table>

<a name="programfag-kapittel"></a>
## 1.1 programfag-kapittel
###### Beskrivelse 
Objekt som holder på programfag-kapittelet for læreplaner som har programfag i stedet for hovedområder (eks. http://data.udir.no/kl06/v20906/laereplaner/BAT1-01, se også har-hovedomraade og har-programfag).

###### Attributter, programfag-kapittel
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fast overskrift til programfag-kapittelet, f.eks bokmål: "Beskrivelse av programfagene"</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="programfag-array">programfag</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av grep-typen [[programfag|type_programfag]]) for å angi hvilke(t) programfag det tilhører</td>
    <td>1..*</td>
</tr>

</table>

<a name="programfag-array"></a>
### 1.2.1 programfag
###### Beskrivelse 
Objekt som holder på hovedomraade-kapittelet for læreplaner som har hovedomraade, se også har-hovedomraade og har-programfag).

###### Attributter, programfag
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om programfaget</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Programfagets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "programfag"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når flere programfag listes opp i læreplanen</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av programfaget</td>
    <td>1..*</td>
</tr>
<tr>
    <td>underliggende-hovedomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[hovedomraade|type_hovedomraade]]) som angir hvilke(t) hovedområde(r) som ligger under dette programfaget hierarkisk</td>
    <td>0..*</td>
</tr>
</table>



<a name="hovedomraade-kapittel"></a>
## 1.2 hovedomraade-kapittel
###### Beskrivelse 
Objekt som holder på hovedomraade-kapittelet for læreplaner som har hovedomraade, se også har-hovedomraade og har-programfag).

###### Attributter, hovedomraade-kapittel
<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fast overskrift til hovedområdekapittelet, f.eks bokmål: "Hovedområder"</td>
    <td>1..*</td>
</tr>
<tr>
    <td>innledning</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Fritekstfelt for læreplan for innledningen til hovedområdekapittelet i læreplanen</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="programfag-array">programfag</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt(er) (av grep-typen [[programfag|type_programfag]]) for å angi hvilke(t) programfag det tilhører</td>
    <td>1..*</td>
</tr>
<tr>
    <td><a href="hovedomraader-array">hovedomraader</a></td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av grep-typen [[hovedomraade|type_hovedomraade]]) for å angi hvilke(t) hovedområde(r) som hører til læreplanen</td>
    <td>1..*</td>
</tr>
</table>






<a name="hovedomraader-array"></a>
### 1.2.1 hovedomraade-hovedomraader
###### Beskrivelse 
Referanse(r) til objekt(er) (av grep-typen [[hovedomraade|type_hovedomraade]]) for å angi hvilke(t) hovedområde(r) som hører til læreplanen.

###### Attributter, hovedomraade-kapittel

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>

<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om hovedområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Hovedområdets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "hovedomraade"</td>
    <td>1</td>
</tr>
<tr>
    <td>rekkefoelge</td>
    <td>Int</td>
    <td>Angir plass i rekkefølgen når flere hovedområder listes opp i læreplanen (hovedområdekapittelet</td>
    <td>1</td>
</tr>
<tr>
    <td>beskrivelse</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Beskrivelse av hovedområdet</td>
    <td>1..*</td>
</tr>
<tr>
    <td>underliggende-hovedomraader</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse til objekt (av grep-typen [[hovedomraade|type_hovedomraade]]) som angir hvilke(t) hovedområde(r) som ligger under dette programfaget hierarkisk</td>
    <td>0..*</td>
</tr>
</table>