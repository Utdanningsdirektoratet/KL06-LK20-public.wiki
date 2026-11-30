> - Denne siden er en del av 
>    - [[Mer i dybden]]
>    - [[Liste over alle typene i Grep]]
> - Se også ordliste-oppslag på [[programområde]]
> - English version: [[programomraade|eng_type_programomraade]]

<!-- <br>&#128679; &#128679; &#128679; Denne siden er ikke ferdig...  &#128679; &#128679; &#128679;
-->

<a name="programomraade"></a>
# 1. programomraade
###### Beskrivelse 
fastsatt pakke av fag med et gitt samlet årstimetall, som tas under et utdanningsprogram

Forekomster av denne grep-typen: Se <a href="https://data.udir.no/kl06/v201906/programomraader">json-array</a>.

###### Eksempel
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/programomraader/BABAN3----
```
Svaret (forkortet, «…» markerer utelatt innhold):
```json
{
  "kode": "BABAN3----",
  "uri": "http://psi.udir.no/kl06/BABAN3----",
  "url-data": "https://data.udir.no/kl06/v201906/programomraader/BABAN3----",
  "tittel": [
    {
      "spraak": "default",
      "verdi": "Banemontørfaget"
    },
    "…"
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/programomraade",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "utdanningsprogram-referanse": [
    {
      "kode": "BA",
      "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/BA",
      "tittel": "Bygg- og anleggsteknikk"
    }
  ],
  "kortform": [
    {
      "spraak": "default",
      "verdi": "Banemontørfaget"
    },
    "…"
  ],
  "landslinje": false,
  "landsdekkende-linje": false,
  …
}
```

###### I SPARQL
Grep-typen er `u:programomraade` (`http://psi.udir.no/ontologi/kl06/programomraade`). De ti første forekomstene:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?kode ?tittel WHERE {
  ?x a u:programomraade ;
     u:kode ?kode .
  OPTIONAL { ?x u:tittel ?tittel FILTER(lang(?tittel) = "default") }
} ORDER BY ?kode LIMIT 10
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

###### Attributter, programomraade

<table>
<tr><th>Attributt</th>
    <th>Type</th>
    <th>Beskrivelse</th>
    <th>Multiplisitet</th>
</tr>
<tr>
    <td>id</td>
    <td>UUID</td>
    <td>Globalt unik identifikator for programområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>kode</td>
    <td>String</td>
    <td>Lokalt unik identifikator for programområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>uri</td>
    <td>URI</td>
    <td>Globalt unik URL-basert identifikator for programområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>url-data</td>
    <td>URI</td>
    <td>Unik URL-basert lenke til detaljert informasjon om programområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>tittel</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Programområdets tittel</td>
    <td>1..*</td>
</tr>
<tr>
    <td>grep-type</td>
    <td>URI</td>
    <td>Angir typen til "programomraade"</td>
    <td>1</td>
</tr>
<tr>
    <td>status</td>
    <td>URI</td>
    <td>Angir om programområdet er "publisert" (er gjeldende/gyldig) eller "utgått"</td>
    <td>1</td>
</tr>
<tr>
    <td>tidligere-navn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[tidligere-navn|type_tidligere_navn]]) for å angi tidligere versjon av "tittel"<br><b>Merk:</b> Feltet finnes ikke i REST eller RDF i dag. Tidligere navn for programområder finner du fra den andre siden, via typen [[tidligere_navn|type_tidligere_navn]] og egenskapen <code>tidligere-navn-for</code>.</td>
    <td>0..*</td>
</tr>
<tr>
    <td>sist-endret</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#22-tidsstempel">Tidsstempel</a></td>
    <td>Angir når det sist ble gjort endringer i datagrunnlaget til programområdet</td>
    <td>1</td>
</tr>
<tr>
    <td>merkelapper</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[merkelapp|type_merkelapp]]) for å angi spesifikke egenskaper for programområdet</td>
    <td>0..*</td>
</tr>
<tr>
    <td>utdanningsprogram-referanse</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[merkelapp|type_merkelapp]]) for å angi spesifikke egenskaper for programområdet</td>
    <td>0..*</td>
</tr>
<tr>
    <td>kortform</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Kortform av programområdets tittel</td>
    <td>0..*</td>
</tr>
<tr>
    <td>landslinje</td>
    <td>Boolean</td>
    <td>Egenskap for programområde for å angi at det er et tilbud for elever fra hele landet, og som delfinansieres av staten</td>
    <td>1</td>
</tr>
<tr>
    <td>landsdekkende-linje</td>
    <td>Boolean</td>
    <td>Egenskap for programområde for å angi om programområdet representerer en landsdekkende linje/tilbud, finansiert av fylket</td>
    <td>1</td>
</tr>
<tr>
    <td>programomraade-type</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Egenskap for programområde for å angi om opplæringen skjer i skole eller bedrift, eller om det tas som særløp.<br>
    Se <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Aprogramomraade-type%20%3Fo%0A%7D">sparql-spørring med tilgjengelige uri-verdier</a></td>
    <td>1</td>
</tr>
<tr>
    <td>aarstimer</td>
    <td>Int</td>
    <td>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstimer-samisk</td>
    <td>Int</td>
    <td>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår for elever som følger Kunnskapsløftet samisk</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstimer-doeve-og-tunghoerte</td>
    <td>Int</td>
    <td>Egenskap for programområde for å angi hvor mange timer (60 min.-enheter) det er tildelt for et undervisningsår for døve og tunghørte</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstimer-formgivningsfag</td>
    <td>Int</td>
    <td>Egenskap for programområde for å angi årstimer (60 min.-enheter) på programområder under studiespesialisering (uten formgivningsfag) for elever som har tatt Vg1, studiespesialisering med formgivningsfag</td>
    <td>0..1</td>
</tr>
<tr>
    <td>tilleggsopplysninger</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Egenskap for programområde for å angi administrativ tilleggsinformasjon</td>
    <td>0..*</td>
</tr>
<tr>
    <td><a href="foerste-semester">foerste-semester</a></td>
    <td>Objekt</a></td>
    <td>Referanse til objekt (av typen [[semester|type_semester]]) for å angi fra når programområdet er gyldig</td>
    <td>1</td>
</tr>
<tr>
    <td><a href="siste-semester">siste-semester</a></td>
    <td>Objekt</a></td>
    <td>Referanse til objekt (av typen [[semester|type_semester]]) for å angi til når programområdet er gyldig</td>
    <td>0..1</td>
</tr>
<tr>
    <td>aarstrinn</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Referanseobjekt</a></td>
    <td>Referanse til objekt av typen [[aarstrinn|type_aarstrinn]]) for å angi hvilket årstrinn programområdet kan tas</td>
    <td>1</td>
</tr>
<tr>
    <td>bygger-paa-programomraade</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[programomraade|type_programomraade]]) for å angi hvilke(t) programområde dette bygger på</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstatter</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[programomraade|type_programomraade]]) for å angi hvilke(t) programområde dette erstatter</td>
    <td>0..*</td>
</tr>
<tr>
    <td>erstattes-av</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#25-referanse">Array av referanseobjekter</a></td>
    <td>Referanse(r) til objekt(er) (av typen [[programomraade|type_programomraade]]) for å angi hvilke(t) programområde dette erstattes-av</td>
    <td>0..*</td>
</tr>
<tr>
    <td>[[yrkestittel|property_yrkestittel]]</td>
    <td>Array av <a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#23-språkversjonert-tekst">språkversjonert tekst</a></td>
    <td>Egenskap for programområde for å angi hvilken yrkestittel dette fører til</td>
    <td>0..*</td>
</tr>
<tr>
    <td>opplaeringssted</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Egenskap for programområde for å angi hvor opplæringen foregår, enten i "Skole" eller i "Bedrift".<br>
    Se <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Aopplaeringssted%20%3Fo%0A%7D">sparql-spørring med tilgjengelige uri-verdier</a></td>
    <td>0..*</td>
</tr>
<tr>
    <td>sluttkompetanse</td>
    <td><a href="../wiki/Spesielle-datatyper-fellesklasser-og-regler#251-referansevariant-uten-egentlig-type">Referanseobjekt</a></td>
    <td>Egenskap for programområde for å angi om eleven/lærlingen eller praksiskandidaten oppnår studiekompetanse, yrkeskompetanse eller et fag- eller svennebrev etter endt utdanning<br>
    Se <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Asluttkompetanse%20%3Fo%20.%0A%7D">sparql-spørring med tilgjengelige uri-verdier</a></td>
    <td>0..*</td>
</tr>
<tr>
    <td>opplaeringstid</td>
    <td>String</td>
    <td>Egenskap for programområde for å angi hvor mange år av læretiden lærlingen er under opplæring, evt. hvor mange år en opplæring i skole er for en elev.<br>
    Se <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Aopplaeringstid%20%3Fo%20.%0A%7D">sparql-spørring med tilgjengelige verdier</a></td>
    <td>0..1</td>
</tr>
<tr>
    <td>verdiskapingstid</td>
    <td>String</td>
    <td>Egenskap for programområde for å angi hvor mange år av læretiden lærlingen skaper produkter eller tjenester som bedriften kan selge eller tilby sine kunder eller brukere.<br>
    Se <a href="https://sparql-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20distinct%20%3Fo%20where%20%7B%20%0A%20%20%20%20%3Fs%20u%3Averdiskapingstid%20%3Fo%20.%0A%7D">sparql-spørring med tilgjengelige verdier</a></td>
    <td>0..1</td>
</tr>

</table>