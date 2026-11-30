> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[merknad]]
> - English version: [[merknad|eng_type_merknad]]
<!-- 
-->
<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="merknad"></a>
# 1. merknad
###### Beskrivelse 
merknad gitt av Utdanningsdirektoratet som føres på vitnemål eller kompetansebevis, enten som fagmerknad om et fag eller som vitnemålsmerknad om opplæringen eller hele dokumentet
Se liste over mulige <a href="https://data.udir.no/kl06/v201906/merknader">merknader</a>.

**Merknad:** Kilde: Udirs føring av vitnemål og kompetansebevis for videregående opplæring 2026, kap. 3. Fagmerknad: gir opplysninger om faget som ikke går fram av karakterer eller eksamensform, utdyper karakterer eller eksamensform, eller henviser til vedlegg. Vitnemålsmerknad: gir opplysninger om opplæringen generelt eller hele vitnemålet/kompetansebeviset, henviser til vedlegg, eller utdyper en fagmerknad. Det er plass til én fagmerknad per fag.

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/merknader">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/merknader/FAM42
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "FAM42",
  "uri": "http://psi.udir.no/kl06/FAM42",
  "url-data": "https://data.udir.no/kl06/v201906/merknader/FAM42",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Gjelder <programområdekode>"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/merknad",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "opplaeringsnivaa": [
    {
      "kode": "opplaeringsnivaa_videregaaende",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsnivaa/opplaeringsnivaa_videregaaende",
      "tittel": "Videregående opplæring"
    }
  ],
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Gjelder <programområdekode>"
    },
    "…"
  ],
  "merknads-type": {
    "url-data": "https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad"
  },
  "dokumenttype": [
    {
      "url-data": "https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_kompetansebevis"
    },
    "… 2 i alt"
  ],
  …
}
```

###### I SPARQL
Grep-typen er `u:merknad` (`http://psi.udir.no/ontologi/kl06/merknad`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:merknad ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, merknad

<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr><td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr><td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Merknadens tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "merknad"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om merknaden er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[tidligere-navn|type_tidligere_navn]]) for å angi tidligere versjon av "tittel"<br><b>Merk:</b> Feltet finnes ikke i REST eller RDF i dag. Tidligere navn for merknader finner du fra den andre siden, via typen [[tidligere_navn|type_tidligere_navn]] og egenskapen <code>tidligere-navn-for</code>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til merknaden</td>
    <td>1</td>
</tr>
<tr>
<td>relaterte-aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[aarstrinn|type_aarstrinn]]) som angir hvilke årstrinn den er aktuell for</td>
    <td>0..*</td>
</tr>
<tr>
<td>opplaeringsnivaa</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[opplaeringsnivaa|type_opplaeringsnivaa]]) som angir hvilke opplæringsnivå den er aktuell for</td>
    <td>1..*</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av tittel</td>
    <td>0..*</td>
</tr>
<tr>
    <td>merknads-type</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt (av typen [[merknadstype|type_merknadstype]]) for å angi om den enten er en "Fagmerknad" eller "Vitnemålsmerknad"<br> Merk: navnet har bindestrek (merknads-type), noe det strengt tatt ikke burde ha. Det er en glipp som vi ikke endrer nå.</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#dokumenttype">dokumenttype</a></td>
    <td>Array av objekter</td>
    <td>Referanse(r) til objekt(er) (av typen [[dokumenttype|type_dokumenttype]]) for å angi om merknaden gjelder dokumenttypen "Kompetansebevis", "Vitnemål" eller begge</td>
    <td>0..*</td>
</tr>
<tr>
<td>relaterte-fag</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekter (av typen [[fagkode|type_fagkode]]) som angir hvilke fagkoder denne merknaden gjelder for</td>
    <td>0..*</td>
</tr>
<tr>
    <td>krav-om-vedlegg</td>
    <td>Boolean</td>
    <td>Egenskap for merknad (fag- og vitnemålsmerknader) for å angi om det er krav til vedlegg til vitnemålet knyttet til informasjonen i merknaden</td>
    <td>1</td>
</tr>
<tr>
    <td>merknad-bruksomraade</td>
    <td>String</td>
    <td>Egenskap for fagmerknad for å beskrive når den skal benyttes. Verdien er <code>null</code> for merknader uten beskrivelse av bruksområde</td>
    <td>0..1</td>
</tr>
<tr><td><a href="#gyldighetsperiode">gyldighetsperiode</a></td>
    <td>Objekt</td>
    <td>Egenskap for merknad for å angi når den er gyldig</td>
    <td>1</td>
</tr>
</table>

<a name="dokumenttype"></a>
## 1.1 dokumenttype
###### Beskrivelse 
Egenskap for merknad for å angi om merknaden enten gjelder "Kompetansebevis" eller "Vitnemål".

###### Attributter, dokumenttype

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
    <td>Dokumenttypens navn, f.eks. "Kompetansebevis" eller "Vitnemål"</td>
    <td>1..*</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for dokumenttypen</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om dokumenttypen</td>
    <td>1</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "dokumenttype"</td>
    <td>1</td>
</tr>
</table>

<a name="gyldighetsperiode"></a>
## 1.2. gyldighetsperiode
###### Beskrivelse 
Egenskap for merknad for å angi når den er gyldig.

###### Attributter, gyldighetsperiode
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td><a href="#gyldig-fra">gyldig-fra</a></td>
    <td>Objekt</td>
    <td>Fra når merknaden er gyldig</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="#gyldig-til">gyldig-til</a></td>
    <td>Objekt</td>
    <td>Til når merknaden er gyldig</td>
    <td>1</td>
</tr>
</table>

<a name="gyldig-fra"></a>
### 1.2.1. gyldig-fra
###### Beskrivelse 
Fra når merknaden er gyldig.

###### Attributter, gyldig-fra
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Overskriften "Gjelder fra <>" på flere språk</td>
    <td>1..*</td>
</tr>
<tr>
    <td>dato</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#tidsstempel">tidsstempel</a></td>
    <td>Datoen merknaden gjelder fra. Verdien er <code>null</code> når det ikke er angitt noen fra-dato</td>
    <td>0..1</td>
</tr>
</table>


<a name="gyldig-til"></a>
### 1.2.2. gyldig-til
###### Beskrivelse 
Til når merknaden er gyldig.

###### Attributter, gyldig-til
<table>
<tr>
    <th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>overskrift</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Overskriften "Gjelder til <>" på flere språk</td>
    <td>1..*</td>
</tr>
<tr>
    <td>dato</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#tidsstempel">tidsstempel</a></td>
    <td>Datoen merknaden gjelder til. Verdien er <code>null</code> når det ikke er angitt noen til-dato</td>
    <td>0..1</td>
</tr>
</table>