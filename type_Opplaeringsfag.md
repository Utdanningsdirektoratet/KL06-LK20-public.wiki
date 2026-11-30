> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[opplæringsfag]]
> - English version: [[opplaeringsfag|eng_type_opplaeringsfag]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="opplaeringsfag"></a>
# 1. opplaeringsfag
###### Beskrivelse 
fag på et gitt årstrinn som kobler læreplanens kompetansemålsett til fagkoder og programområde, og som angir hva en gruppe elever, lærlinger, praksiskandidater eller deltakere skal undervises i

**Merknad:** Opplæringsfag er ikke et offisielt begrep i Kunnskapsløftet, men et konsept Grep-teamet har laget som strukturelt «lim» mellom læreplansfæren og det administrative kodeverket. Eksempel fra dataene: ADI2Z01 «Nyanlegg», vg2, fagtype felles programfag, programområde NAAID2----, kompetansemålsett KMS354 og to fagkoder. Koden har mønsteret ABCnZnn (Z-koder).

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/opplaeringsfag">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/opplaeringsfag/AKT2Z05
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "AKT2Z05",
  "uri": "http://psi.udir.no/kl06/AKT2Z05",
  "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/AKT2Z05",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Administrasjon"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "programomraader-referanse": [
    {
      "kode": "HSAKT2----",
      "url-data": "https://data.udir.no/kl06/v201906/programomraader/HSAKT2----",
      "tittel": "Aktivitør"
    }
  ],
  "laereplan-referanse": [
    {
      "kode": "AKT02-04",
      "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/AKT02-04",
      "tittel": "Læreplan i vg2 aktivitør"
    }
  ],
  "fagkode-referanser": [
    {
      "kode": "AKT2004",
      "url-data": "https://data.udir.no/kl06/v201906/fagkoder/AKT2004",
      "tittel": "Administrasjon"
    },
    "… 2 i alt"
  ],
  "fagtype": {
    "kode": "fagtype_felles_programfag",
    "url-data": "https://data.udir.no/kl06/v201906/fagtyper/fagtype_felles_programfag",
    "tittel": "Felles programfag"
  },
  …
}
```

###### I SPARQL
Grep-typen er `u:opplaeringsfag` (`http://psi.udir.no/ontologi/kl06/opplaeringsfag`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:opplaeringsfag ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, opplaeringsfag

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>id</td><td>UUID</td><td>Globalt unik identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>kode</td><td>String</td><td>Lokalt unik identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>uri</td><td>URI</td><td>Unik URL-basert identifikator for opplaeringsfaget</td><td>1</td></tr>

<tr><td>url-data</td><td>URI</td><td>Unik URL-basert lenke til detaljert informasjon om opplaeringsfaget</td><td>1</td></tr>

<tr><td>tittel</td><td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td><td>Opplaeringsfagets tittel</td><td>1..*</td></tr>

<tr><td>grep-type</td><td>URI</td><td>Angir typen til "opplaeringsfag"</td><td>1</td></tr>

<tr><td>status</td><td>URI</td><td>Angir om opplaeringsfaget er "publisert" (er gjeldende/gyldig) eller "utgått"</td><td>1</td></tr>

<tr><td>sist-endret</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td><td>Angir når det sist ble gjort endringer i datagrunnlaget til opplaeringsfaget</td><td>1</td></tr>

<tr><td>merkelapper</td><td>[[Array av referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td><td>
Referanse(r) til objekter (av typen [[merkelapp|type_merkelapp]]) som tilknytter opplæringsfaget en semantisk knagg/tag til markerings- og filtreringsformål. Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merkelapper">merkelapper</a>.</td><td>0..*</td></tr>

<!--
<tr><td>refType</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td><td>
Referanse(r) til objekter (av typen [[refType|type_refType]]). Se liste over alle <a href="https://data.udir.no/kl06/v201906/TYPER">refTyper</a>.</td><td>0..*</td></tr>
-->

<tr><td>programomraader-referanse</td><td>[[Array av referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
<td>Referanse til objekt(er) (av grep-typen [[programomraade|type_programomraade]] (se <a href="https://data.udir.no/kl06/v201906/programomraader">liste</a>)) som angir hvilke(n) programområde(r) opplæringsfaget tilhører</td><td>0..*</td></tr>

<tr><td><a href="#laereplan-referanse">laereplan-referanse</a></td>
<td>[[Array av referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
<td>Referanse til objekt(er) som kobler opplæringsfaget til læreplanens kompetansemålsett for å angi målgruppen for opplæringen.</td><td>0..*</td></tr>


<tr>
    <td>fagkode-referanser</td>
    <td>[[Array av referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Referanse(r) til fagkoder som gjelder for opplæringsfaget i det tidrommet som er angitt i gyldighetsinformasjonen i objektet</td>
    <td>0..*</td>
</tr>

<tr>
    <td>fagomraade-referanser</td>
    <td>[[Array av referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Referanse(r) til [[fagområder|type_fagomraade]] som opplæringsfaget er knyttet til</td>
    <td>0..*</td>
</tr>

<tr>
    <td>fortsetter-opplaering-i-samme-kompetansemaalsett-som</td>
    <td>[[Array av referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Referanse til andre opplæringsfag for å angi hvilket som er det forrige innenfor samme kompetansemålsett.<br>
    NB: Array fordi det kan være koblet til opplæringsfag med en annen status (publisert/utgått)</td>
    <td>0..*</td>
</tr>

<tr>
    <td>fagtype</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av grep-typen [[fagtype|type_fagtype]]) som angir hvilken type fag dette opplæringsfaget hører til.<br>Definisjon fagtype:<br>"Gruppering av fag etter <a href="https://sokeresultat.udir.no/?query=udir-1"><i>Rundskriv Udir-1-[et gitt årstall]</a></i>".<br>
(se også <a href="https://data.udir.no/kl06/v201906/fagtyper">liste over fagtyper</a>)</td>
    <td>1</td>
</tr>

<tr>
    <td>opplaeringsnivaa</td>
    <td>[[Referanseobjekt|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Referanse til objekt (av grep-typen [[opplaeringsnivaa|type_opplaeringsnivaa]]) som angir nivå i opplæringen, enten "Grunnskole" eller "Videregående opplæring".</td>
    <td>1</td>
</tr>

<tr>
    <td>tilleggsopplysninger</td>
    <td>[[Array av Referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Egenskap for å angi administrativ tilleggsinformasjon</td>
    <td>0..*</td>
</tr>

<tr>
    <td>bygger-paa-fag</td>
    <td>[[Array av Referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Egenskap for opplæringsfag for å angi hvilket annet opplæringsfag dette bygger på</td>
    <td>0..*</td>
</tr>

<tr>
    <td>for-aarstrinn</td>
    <td>[[Array av Referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Referanse(r) til objekt(er) (av grep-typen [[aarstrinn|type_aarstrinn]]) for å angi hvilke(t) trinn opplæringsfaget gjelder for</td>
    <td>0..*</td>
</tr>

<tr>
    <td>kortform</td>
    <td>[[Array av språkversjonert tekst|Spesielle-datatyper-fellesklasser-og-regler##23-språkversjonert-tekst]]</td>
    <td>Kortform av tittel</td>
    <td>0..*</td>
</tr>

<tr>
    <td>erstatter</td>
    <td>[[Array av Referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Angir hvilke(t) opplæringsfag dette erstatter</td>
    <td>0..*</td>
</tr>

<tr>
    <td>erstattes-av</td>
    <td>[[Array av Referanseobjekter|Spesielle-datatyper-fellesklasser-og-regler#25-referanse]]</td>
    <td>Angir hvilke(t) opplæringsfag dette erstattes av</td>
    <td>0..*</td>
</tr>



</table>


<a name="laereplan-referanse"></a>
## 1.1 laereplan-referanse
###### Beskrivelse 
Referanse til objekt(er) som kobler opplæringsfaget til læreplanens kompetansemålsett for å angi målgruppen for opplæringen.<br>
Det er denne egenskapen som skaper en bro mellom administrativt kodeverk (som f.eks. [[fagkoder|type_fagkode]] og [[tilbudsstruktur]]) og innholdet i opplæringen (læreplan-sfæren) for spesifikke målgrupper (som angis i kompetansemålsett) og nivå/trinn (som angis i fagkoder).

###### Attributter, laereplan-referanse

<table>
<tr><th>Attributt</th><th>Type</th><th>Beskrivelse</th><th>Multiplisitet</th></tr>

<tr><td>tilhoerende-kompetansemaalsett</td><td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</td><td>Referanse til objekt(er) (av grep-typen [[kompetansemaalsett|type_kompetansemaalsett]] eller [[kompetansemaalsett_lk20|type_kompetansemaalsett_lk20]] (se <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett">liste (LK06)</a> eller <a href="https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20">liste (LK20)</a>) som angir hvilke(t) kompetansemålsett opplæringsfaget tilhører.<br>
I dette referanseobjektet angir tilhørende gyldighetsobjektet (med hhv. gyldig-fra og evt gyldig-til) tidsrommet koblingen er gyldig/gjeldende.</td><td>1..*</td></tr>

<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for læreplan-referansen</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Unik URL-basert identifikator for referert læreplan</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om referert læreplan</td>
    <td>1</td>
</tr>

<tr>
    <td>tittel</td>
    <td>String</td>
    <td>Tittel til referert læreplan i default-språket</td>
    <td>1</td>
</tr>
<tr><td>gyldighet</td>
    <td>[[Gyldighetsobjekt|Spesielle-datatyper-fellesklasser-og-regler#26-gyldighet]]</td>
    <td>Angir gyldig fra- og til-dato for referansen til læreplanen.<br>
    NB: tidsrommene for gyldighet kan avvike fra gyldighetsinformasjonen til noen av de tilhørende kompetansemålsettene i en overgangsperiode i forbindelse med innføring eller utfasing.</td>
    <td>1</td>
</tr>
<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for referert læreplan</td>
    <td>1</td>
</tr>
<tr><td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "laereplan"</td>
    <td>1</td>
</tr>
<tr><td>status</td>
    <td>TYPE</td>
    <td>Angir om referert læreplan er "publisert" (gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
</table>