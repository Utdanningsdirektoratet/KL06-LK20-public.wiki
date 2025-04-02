> Denne artikkelen er under arbeid

# Typer og Egenskaper i Grep: REST vs SPARQL

I Grep er dataene tilgjengelige både gjennom et REST-API og via SPARQL-spørringer. De samme dataene er tilgjengelige i begge formater, men strukturen på dataene er ganske forskjellig, noe som kan påvirke hvordan man henter og bruker informasjonen.

### **REST-API: Hierarkisk JSON-struktur**

Når du henter data fra Grep via REST, får du dataene som JSON-objekter. Denne strukturen er ofte hierarkisk, med objekter som kan inneholde andre objekter, noe som betyr at du må navigere gjennom flere nivåer for å hente ut den informasjonen du trenger.

#### **Eksempel: Læreplan i JSON (REST)**
```json
{
  "laereplan": {
    "kode": "NOR01-07",
    "gyldighet": {
      "gyldig-fra": "2025-01-01T00:00:00",
      "gyldig-til": null
    },
    "tittel": {
      "spraak": "nob",
      "verdi": "Læreplan i norsk"
    }
  }
}
```
I dette eksempelet er gyldighet et objekt som inneholder gyldig-fra og gyldig-til, og tittel er et objekt som inneholder språket og verdien av tittelen.

### SPARQL: Forflatet JSON-LD-struktur
I motsetning til REST, er dataene som kommer ut av SPARQL i en flatt struktur. Når dataene konverteres til JSON-LD, blir de forflatede, og dataene blir presentert på rotnivå, uten at du trenger å navigere gjennom flere objektnivåer.
 ```json
{
  "grepType": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
  "uriId": "http://psi.udir.no/kl06/NOR01-07",
  "gyldig-fra": "2025-01-01T00:00:00",
  "gyldig-til": null,
  "tittel": "Læreplan i norsk"
}
```

Her ser vi at gyldig-fra og gyldig-til er direkte på rotnivå, uten å være innkapslet i et gyldighet-objekt, og tittel er et enkelt felt.

\[INNLEDNINGEN ER IKKE FERDIGSKREVET\]


<a name="typer"></a>
## Referansetabell, typer og deres egenskaper, JSON vs JSONLD
\[TODO: legge inn vurderingsordning og annet med elev/priviatist som er ulikt løst i RDF\]


<a name="bNode"></a>
> Noen steder i tabellene nedenfor står det "bNode": Se egen artikkel: [Blanke noder for gyldighetsinformasjon i referanseobjekter](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Blanke-noder-for-gyldighetsinformasjon-i-referanseobjekter) (lenke til SPARQL-wikien)

| [aarstrinn](#aarstrinn) | [dokumenttype](#dokumenttype) | [eksamensform](#eksamensform) | [eksamensordning](#eksamensordning) | [fagkategori](#fagkategori) | [fagkode](#fagkode) | [fagomraade](#fagomraade) | [fagtype](#fagtype) | [grunnleggende_ferdighet_lk20](#grunnleggende_ferdighet_lk20) | [hovedomraade](#hovedomraade) | [karakter](#karakter) | [kjerneelement_lk20](#kjerneelement_lk20) | [kompetansemaal](#kompetansemaal) | [kompetansemaal_lk20](#kompetansemaal_lk20) | [kompetansemaalsett](#kompetansemaalsett) | [kompetansemaalsett_lk20](#kompetansemaalsett_lk20) | [laereplan](#laereplan) | [laereplan_lk20](#laereplan_lk20) | [laereplanstruktur](#laereplanstruktur) | [loepstype](#loepstype) | [merkelapp](#merkelapp) | [merknad](#merknad) | [merknadstype](#merknadstype) | [oppgave](#oppgave) | [opplaeringsfag](#opplaeringsfag) | [opplaeringsnivaa](#opplaeringsnivaa) | [opplaeringssted](#opplaeringssted) | [ordforklaring_lk20](#ordforklaring_lk20) | [programfag](#programfag) | [programomraade](#programomraade) | [programomraadetype](#programomraadetype) | [semester](#semester) | [sensur](#sensur) | [sluttkompetanse](#sluttkompetanse) | [spraak](#spraak) | [spraaknivaa](#spraaknivaa) | [status](#status) | [tidligere_navn](#tidligere_navn) | [trekkordning](#trekkordning) | [tverrfaglig_tema_lk20](#tverrfaglig_tema_lk20) | [utdanningsprogram](#utdanningsprogram) | [utdanningsprogramtype](#utdanningsprogramtype) | [verb_lk20](#verb_lk20) | [vurderingsuttrykk](#vurderingsuttrykk) | 

### aarstrinn
<a name="aarstrinn"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| numerisk-verdi | numerisk-verdi |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### dokumenttype
<a name="dokumenttype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### eksamensform
<a name="eksamensform"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### eksamensordning
<a name="eksamensordning"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### fagkategori
<a name="fagkategori"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### fagkode
<a name="fagkode"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| benyttes-sammen-med | benyttes-sammen-med |
| benyttes-sammen-med.grep-type | - |
| benyttes-sammen-med.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| benyttes-sammen-med.gyldighet.gyldig-til (IKKE BRUKT) | - |
| benyttes-sammen-med.id | - |
| benyttes-sammen-med.kode | - |
| benyttes-sammen-med.status | - |
| benyttes-sammen-med.tittel | - |
| benyttes-sammen-med.uri | - |
| benyttes-sammen-med.url-data | - |
| bygger-paa-fag | bygger-paa-fag |
| bygger-paa-fag.grep-type | - |
| bygger-paa-fag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| bygger-paa-fag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| bygger-paa-fag.id | - |
| bygger-paa-fag.kode | - |
| bygger-paa-fag.status | - |
| bygger-paa-fag.tittel | - |
| bygger-paa-fag.uri | - |
| bygger-paa-fag.url-data | - |
| erstatter | erstatter |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | - |
| erstatter.url-data | - |
| erstattes-av | erstattes-av |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | - |
| erstattes-av.url-data | - |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | - |
| fagtype.url-data | - |
| grep-type | grep-type |
| gyldig-fra | gyldig-fra |
| gyldig-til | gyldig-til |
| id | id |
| iso-639-2-kode | iso-639-2-kode |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| merkelapper | merkelapper |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | - |
| merkelapper.url-data | - |
| naar-gis-det-undervisning.foerste-semester | - |
| naar-gis-det-undervisning.foerste-semester.beskrivelse | - |
| naar-gis-det-undervisning.foerste-semester.beskrivelse.spraak | - |
| naar-gis-det-undervisning.foerste-semester.beskrivelse.verdi | - |
| naar-gis-det-undervisning.foerste-semester.grep-type | - |
| naar-gis-det-undervisning.foerste-semester.uri | - |
| naar-gis-det-undervisning.foerste-semester.url-data | - |
| naar-gis-det-undervisning.siste-semester | - |
| naar-gis-det-undervisning.siste-semester.beskrivelse | - |
| naar-gis-det-undervisning.siste-semester.beskrivelse.spraak | - |
| naar-gis-det-undervisning.siste-semester.beskrivelse.verdi | - |
| naar-gis-det-undervisning.siste-semester.grep-type | - |
| naar-gis-det-undervisning.siste-semester.uri | - |
| naar-gis-det-undervisning.siste-semester.url-data | - |
| naar-kan-man-ta-eksamen.foerste-semester | - |
| naar-kan-man-ta-eksamen.foerste-semester.beskrivelse | - |
| naar-kan-man-ta-eksamen.foerste-semester.beskrivelse.spraak | - |
| naar-kan-man-ta-eksamen.foerste-semester.beskrivelse.verdi | - |
| naar-kan-man-ta-eksamen.foerste-semester.grep-type | - |
| naar-kan-man-ta-eksamen.foerste-semester.uri | - |
| naar-kan-man-ta-eksamen.foerste-semester.url-data | - |
| naar-kan-man-ta-eksamen.siste-semester | - |
| naar-kan-man-ta-eksamen.siste-semester.beskrivelse | - |
| naar-kan-man-ta-eksamen.siste-semester.beskrivelse.spraak | - |
| naar-kan-man-ta-eksamen.siste-semester.beskrivelse.verdi | - |
| naar-kan-man-ta-eksamen.siste-semester.grep-type | - |
| naar-kan-man-ta-eksamen.siste-semester.uri | - |
| naar-kan-man-ta-eksamen.siste-semester.url-data | - |
| omfang-til-naa | omfang-til-naa |
| omfang-totalt | omfang-totalt |
| omfang-vitnemaal | omfang-vitnemaal |
| oppgave | oppgave |
| oppgave.beskrivelse | - |
| oppgave.beskrivelse.spraak | - |
| oppgave.beskrivelse.verdi | - |
| oppgave.grep-type | - |
| oppgave.uri | - |
| oppgave.url-data | - |
| opplaeringsfag | opplaeringsfag |
| opplaeringsfag.grep-type | - |
| opplaeringsfag.gyldighet.gyldig-fra | [bNode](#bNode) |
| opplaeringsfag.gyldighet.gyldig-til | [bNode](#bNode) |
| opplaeringsfag.id | - |
| opplaeringsfag.kode | - |
| opplaeringsfag.status | - |
| opplaeringsfag.tittel | - |
| opplaeringsfag.uri | - |
| opplaeringsfag.url-data | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | - |
| opplaeringsnivaa.url-data | - |
| sensur | sensur |
| sensur.beskrivelse | - |
| sensur.beskrivelse.spraak | - |
| sensur.beskrivelse.verdi | - |
| sensur.grep-type | - |
| sensur.uri | - |
| sensur.url-data | - |
| sist-endret | sist-endret |
| spraaknivaa | spraaknivaa |
| spraaknivaa.cefr | - |
| spraaknivaa.grep-type | - |
| spraaknivaa.id | - |
| spraaknivaa.kode | - |
| spraaknivaa.kortform | - |
| spraaknivaa.kortform.spraak | - |
| spraaknivaa.kortform.verdi | - |
| spraaknivaa.rekkefoelge | - |
| spraaknivaa.sist-endret | - |
| spraaknivaa.status | - |
| spraaknivaa.tittel | - |
| spraaknivaa.tittel.spraak | - |
| spraaknivaa.tittel.verdi | - |
| spraaknivaa.uri | - |
| spraaknivaa.url-data | - |
| status | status |
| tilleggseksamen-ikke-normalt-loep | tilleggseksamen-ikke-normalt-loep |
| tilleggseksamen-ikke-normalt-loep.grep-type | - |
| tilleggseksamen-ikke-normalt-loep.gyldighet.gyldig-fra | [bNode](#bNode) |
| tilleggseksamen-ikke-normalt-loep.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilleggseksamen-ikke-normalt-loep.id | - |
| tilleggseksamen-ikke-normalt-loep.kode | - |
| tilleggseksamen-ikke-normalt-loep.status | - |
| tilleggseksamen-ikke-normalt-loep.tittel | - |
| tilleggseksamen-ikke-normalt-loep.uri | - |
| tilleggseksamen-ikke-normalt-loep.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | - |
| tilleggsopplysninger.verdi | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |
| vurderingsordning | - |
| vurderingsordning.eksamensform-paa-vitnemaalet | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.grep-type | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.gyldighet.gyldig-til (IKKE BRUKT) | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.id | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.kode | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.status | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.tittel | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.uri | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.url-data | - |
| vurderingsordning.elevtype | - |
| vurderingsordning.halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO | - |
| vurderingsordning.hoeyeste-nivaa | - |
| vurderingsordning.modulvurdering | - |
| vurderingsordning.standpunktvurdering | - |
| vurderingsordning.trekkordning | - |
| vurderingsordning.trekkordning.grep-type | - |
| vurderingsordning.trekkordning.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| vurderingsordning.trekkordning.gyldighet.gyldig-til (IKKE BRUKT) | - |
| vurderingsordning.trekkordning.id | - |
| vurderingsordning.trekkordning.kode | - |
| vurderingsordning.trekkordning.status | - |
| vurderingsordning.trekkordning.tittel | - |
| vurderingsordning.trekkordning.uri | - |
| vurderingsordning.trekkordning.url-data | - |
| vurderingsordning.type-eksamensordning | - |
| vurderingsordning.type-eksamensordning.grep-type | - |
| vurderingsordning.type-eksamensordning.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| vurderingsordning.type-eksamensordning.gyldighet.gyldig-til (IKKE BRUKT) | - |
| vurderingsordning.type-eksamensordning.id | - |
| vurderingsordning.type-eksamensordning.kode | - |
| vurderingsordning.type-eksamensordning.status | - |
| vurderingsordning.type-eksamensordning.tittel | - |
| vurderingsordning.type-eksamensordning.uri | - |
| vurderingsordning.type-eksamensordning.url-data | - |
| vurderingsordning.vurderingsuttrykk | - |
| vurderingsordning.vurderingsuttrykk.grep-type | - |
| vurderingsordning.vurderingsuttrykk.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| vurderingsordning.vurderingsuttrykk.gyldighet.gyldig-til (IKKE BRUKT) | - |
| vurderingsordning.vurderingsuttrykk.id | - |
| vurderingsordning.vurderingsuttrykk.kode | - |
| vurderingsordning.vurderingsuttrykk.status | - |
| vurderingsordning.vurderingsuttrykk.tittel | - |
| vurderingsordning.vurderingsuttrykk.uri | - |
| vurderingsordning.vurderingsuttrykk.url-data | - |

[Til listen over typer](#typer)

### fagomraade
<a name="fagomraade"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| fagkategori | fagkategori |
| fagkategori.grep-type | - |
| fagkategori.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagkategori.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagkategori.id | - |
| fagkategori.kode | - |
| fagkategori.status | - |
| fagkategori.tittel | - |
| fagkategori.uri | - |
| fagkategori.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### fagtype
<a name="fagtype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | - |
| opplaeringsnivaa.url-data | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### grunnleggende_ferdighet_lk20
<a name="grunnleggende_ferdighet_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| lenke-til-beskrivelse (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### hovedomraade
<a name="hovedomraade"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| underliggende-hovedomraader | underliggende-hovedomraader |
| underliggende-hovedomraader.grep-type | - |
| underliggende-hovedomraader.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| underliggende-hovedomraader.gyldighet.gyldig-til (IKKE BRUKT) | - |
| underliggende-hovedomraader.id | - |
| underliggende-hovedomraader.kode | - |
| underliggende-hovedomraader.rekkefoelge | - |
| underliggende-hovedomraader.status | - |
| underliggende-hovedomraader.tittel | - |
| underliggende-hovedomraader.uri | - |
| underliggende-hovedomraader.url-data | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### karakter
<a name="karakter"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kjerneelement_lk20
<a name="kjerneelement_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse.forskrift | - |
| beskrivelse.tekst | - |
| beskrivelse.tekst.spraak | - |
| beskrivelse.tekst.verdi | - |
| forklaring | forklaring |
| forklaring.spraak | - |
| forklaring.verdi | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | - |
| tilhoerer-laereplan.url-data | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | - |
| tittel.tekst.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaal
<a name="kompetansemaal"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| laereplan-referanser | - |
| laereplan-referanser.grep-type | - |
| laereplan-referanser.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| laereplan-referanser.gyldighet.gyldig-til (IKKE BRUKT) | - |
| laereplan-referanser.id | - |
| laereplan-referanser.kode | - |
| laereplan-referanser.status | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.grep-type | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.gyldighet.gyldig-til (IKKE BRUKT) | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.id | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.kode | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.status | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.tittel | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.uri | - |
| laereplan-referanser.tilhoerende-kompetansemaalsett.url-data | - |
| laereplan-referanser.tittel | - |
| laereplan-referanser.uri | - |
| laereplan-referanser.url-data | - |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaal_lk20
<a name="kompetansemaal_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| bygger-paa | bygger-paa |
| bygger-paa.forklaring | - |
| bygger-paa.forklaring.spraak | - |
| bygger-paa.forklaring.verdi | - |
| bygger-paa.referanse.grep-type | - |
| bygger-paa.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| bygger-paa.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| bygger-paa.referanse.id | - |
| bygger-paa.referanse.kode | - |
| bygger-paa.referanse.status | - |
| bygger-paa.referanse.tittel | - |
| bygger-paa.referanse.uri | - |
| bygger-paa.referanse.url-data | - |
| forklaring | forklaring |
| forklaring.spraak | - |
| forklaring.verdi | - |
| gjenbruk-av | gjenbruk-av |
| gjenbruk-av.grep-type | - |
| gjenbruk-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| gjenbruk-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| gjenbruk-av.id | - |
| gjenbruk-av.kode | - |
| gjenbruk-av.status | - |
| gjenbruk-av.tittel | - |
| gjenbruk-av.uri | - |
| gjenbruk-av.url-data | - |
| grep-type | grep-type |
| hentet-fra (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| samme-som (IKKE BRUKT) | - |
| sist-endret | sist-endret |
| status | status |
| tilhoerer-kompetansemaalsett.grep-type | - |
| tilhoerer-kompetansemaalsett.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-kompetansemaalsett.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-kompetansemaalsett.id | - |
| tilhoerer-kompetansemaalsett.kode | - |
| tilhoerer-kompetansemaalsett.status | - |
| tilhoerer-kompetansemaalsett.tittel | - |
| tilhoerer-kompetansemaalsett.uri | - |
| tilhoerer-kompetansemaalsett.url-data | - |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | - |
| tilhoerer-laereplan.url-data | - |
| tilknyttede-grunnleggende-ferdigheter | tilknyttede-grunnleggende-ferdigheter |
| tilknyttede-grunnleggende-ferdigheter.forklaring | - |
| tilknyttede-grunnleggende-ferdigheter.forklaring.spraak | - |
| tilknyttede-grunnleggende-ferdigheter.forklaring.verdi | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.grep-type | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.id | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.kode | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.status | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.tittel | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.uri | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.url-data | - |
| tilknyttede-kjerneelementer | tilknyttede-kjerneelementer |
| tilknyttede-kjerneelementer.forklaring | - |
| tilknyttede-kjerneelementer.forklaring.spraak | - |
| tilknyttede-kjerneelementer.forklaring.verdi | - |
| tilknyttede-kjerneelementer.referanse.grep-type | - |
| tilknyttede-kjerneelementer.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-kjerneelementer.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-kjerneelementer.referanse.id | - |
| tilknyttede-kjerneelementer.referanse.kode | - |
| tilknyttede-kjerneelementer.referanse.status | - |
| tilknyttede-kjerneelementer.referanse.tittel | - |
| tilknyttede-kjerneelementer.referanse.uri | - |
| tilknyttede-kjerneelementer.referanse.url-data | - |
| tilknyttede-tverrfaglige-temaer | tilknyttede-tverrfaglige-temaer |
| tilknyttede-tverrfaglige-temaer.forklaring | - |
| tilknyttede-tverrfaglige-temaer.forklaring.spraak | - |
| tilknyttede-tverrfaglige-temaer.forklaring.verdi | - |
| tilknyttede-tverrfaglige-temaer.referanse.grep-type | - |
| tilknyttede-tverrfaglige-temaer.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-tverrfaglige-temaer.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-tverrfaglige-temaer.referanse.id | - |
| tilknyttede-tverrfaglige-temaer.referanse.kode | - |
| tilknyttede-tverrfaglige-temaer.referanse.status | - |
| tilknyttede-tverrfaglige-temaer.referanse.tittel | - |
| tilknyttede-tverrfaglige-temaer.referanse.uri | - |
| tilknyttede-tverrfaglige-temaer.referanse.url-data | - |
| tilknyttede-verb | tilknyttede-verb |
| tilknyttede-verb.kode | - |
| tilknyttede-verb.tittel | - |
| tilknyttede-verb.uri | - |
| tilknyttede-verb.url-data | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | - |
| tittel.tekst.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaalsett
<a name="kompetansemaalsett"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| benyttes-paa-aarstrinn | benyttes-paa-aarstrinn |
| benyttes-paa-aarstrinn.grep-type | - |
| benyttes-paa-aarstrinn.gyldighet.gyldig-fra | [bNode](#bNode) |
| benyttes-paa-aarstrinn.gyldighet.gyldig-til | [bNode](#bNode) |
| benyttes-paa-aarstrinn.id | - |
| benyttes-paa-aarstrinn.kode | - |
| benyttes-paa-aarstrinn.status | - |
| benyttes-paa-aarstrinn.tittel | - |
| benyttes-paa-aarstrinn.uri | - |
| benyttes-paa-aarstrinn.url-data | - |
| etter-aarstrinn | etter-aarstrinn |
| etter-aarstrinn.grep-type | - |
| etter-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| etter-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| etter-aarstrinn.id | - |
| etter-aarstrinn.kode | - |
| etter-aarstrinn.status | - |
| etter-aarstrinn.tittel | - |
| etter-aarstrinn.uri | - |
| etter-aarstrinn.url-data | - |
| etter-fag | etter-fag |
| etter-fag.grep-type | - |
| etter-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| etter-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| etter-fag.id | - |
| etter-fag.kode | - |
| etter-fag.status | - |
| etter-fag.tittel | - |
| etter-fag.uri | - |
| etter-fag.url-data | - |
| grep-type | grep-type |
| hovedomraader-i-kontekst-av-kompetansemaalsett | hovedomraader-i-kontekst-av-kompetansemaalsett |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.spraak | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.verdi | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.spraak | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.verdi | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.kode | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.rekkefoelge | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.uri | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.url-data | - |
| id | id |
| kode | kode |
| kompetansemaal | kompetansemaal |
| kompetansemaal.grep-type | - |
| kompetansemaal.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal.id | - |
| kompetansemaal.kode | - |
| kompetansemaal.rekkefoelge | - |
| kompetansemaal.status | - |
| kompetansemaal.tilhoerer-hovedomraade | - |
| kompetansemaal.tilhoerer-hovedomraade.grep-type | - |
| kompetansemaal.tilhoerer-hovedomraade.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal.tilhoerer-hovedomraade.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal.tilhoerer-hovedomraade.id | - |
| kompetansemaal.tilhoerer-hovedomraade.kode | - |
| kompetansemaal.tilhoerer-hovedomraade.status | - |
| kompetansemaal.tilhoerer-hovedomraade.tittel | - |
| kompetansemaal.tilhoerer-hovedomraade.uri | - |
| kompetansemaal.tilhoerer-hovedomraade.url-data | - |
| kompetansemaal.tittel | - |
| kompetansemaal.uri | - |
| kompetansemaal.url-data | - |
| maal-for-kompetansemaalene-overskrift | - |
| maal-for-kompetansemaalene-overskrift.spraak | - |
| maal-for-kompetansemaalene-overskrift.verdi | - |
| programfag | programfag |
| programfag.grep-type | - |
| programfag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| programfag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| programfag.id | - |
| programfag.kode | - |
| programfag.status | - |
| programfag.tittel | - |
| programfag.uri | - |
| programfag.url-data | - |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | - |
| tilhoerer-laereplan.url-data | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaalsett_lk20
<a name="kompetansemaalsett_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| benyttes-paa-aarstrinn | benyttes-paa-aarstrinn |
| benyttes-paa-aarstrinn.grep-type | - |
| benyttes-paa-aarstrinn.gyldighet.gyldig-fra | [bNode](#bNode) |
| benyttes-paa-aarstrinn.gyldighet.gyldig-til | [bNode](#bNode) |
| benyttes-paa-aarstrinn.id | - |
| benyttes-paa-aarstrinn.kode | - |
| benyttes-paa-aarstrinn.status | - |
| benyttes-paa-aarstrinn.tittel | - |
| benyttes-paa-aarstrinn.uri | - |
| benyttes-paa-aarstrinn.url-data | - |
| etter-aarstrinn | etter-aarstrinn |
| etter-aarstrinn.grep-type | - |
| etter-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| etter-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| etter-aarstrinn.id | - |
| etter-aarstrinn.kode | - |
| etter-aarstrinn.status | - |
| etter-aarstrinn.tittel | - |
| etter-aarstrinn.uri | - |
| etter-aarstrinn.url-data | - |
| etter-fag | etter-fag |
| etter-fag.grep-type | - |
| etter-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| etter-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| etter-fag.id | - |
| etter-fag.kode | - |
| etter-fag.status | - |
| etter-fag.tittel | - |
| etter-fag.uri | - |
| etter-fag.url-data | - |
| forklaring (IKKE BRUKT) | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kompetansemaal | kompetansemaal |
| kompetansemaal-ingress.forskrift | - |
| kompetansemaal-ingress.tekst | - |
| kompetansemaal-ingress.tekst.spraak | - |
| kompetansemaal-ingress.tekst.verdi | - |
| kompetansemaal-overskrift.forskrift | - |
| kompetansemaal-overskrift.tekst | - |
| kompetansemaal-overskrift.tekst.spraak | - |
| kompetansemaal-overskrift.tekst.verdi | - |
| kompetansemaal.grep-type | - |
| kompetansemaal.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal.id | - |
| kompetansemaal.kode | - |
| kompetansemaal.status | - |
| kompetansemaal.tittel | - |
| kompetansemaal.uri | - |
| kompetansemaal.url-data | - |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| standpunktvurdering.beskrivelse | - |
| standpunktvurdering.beskrivelse.forskrift | - |
| standpunktvurdering.beskrivelse.tekst | - |
| standpunktvurdering.beskrivelse.tekst.spraak | - |
| standpunktvurdering.beskrivelse.tekst.verdi | - |
| standpunktvurdering.forklaring (IKKE BRUKT) | - |
| standpunktvurdering.overskrift | - |
| standpunktvurdering.overskrift.forskrift | - |
| standpunktvurdering.overskrift.tekst | - |
| standpunktvurdering.overskrift.tekst.spraak | - |
| standpunktvurdering.overskrift.tekst.verdi | - |
| status | status |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | - |
| tilhoerer-laereplan.url-data | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | - |
| tittel.tekst.verdi | - |
| underveisvurdering.beskrivelse.forskrift | - |
| underveisvurdering.beskrivelse.tekst | - |
| underveisvurdering.beskrivelse.tekst.spraak | - |
| underveisvurdering.beskrivelse.tekst.verdi | - |
| underveisvurdering.forklaring | - |
| underveisvurdering.forklaring.spraak | - |
| underveisvurdering.forklaring.verdi | - |
| underveisvurdering.overskrift.forskrift | - |
| underveisvurdering.overskrift.tekst | - |
| underveisvurdering.overskrift.tekst.spraak | - |
| underveisvurdering.overskrift.tekst.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### laereplan
<a name="laereplan"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| erstatter | erstatter |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | - |
| erstatter.url-data | - |
| erstattes-av | erstattes-av |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | - |
| erstattes-av.url-data | - |
| fagtype | fagtype |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | - |
| fagtype.url-data | - |
| fastsettelsesinformasjon.fastsatt-dato | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.spraak | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.verdi | - |
| fastsettelsesinformasjon.fastsatt-spraak.grep-type | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.id | - |
| fastsettelsesinformasjon.fastsatt-spraak.kode | - |
| fastsettelsesinformasjon.fastsatt-spraak.status | - |
| fastsettelsesinformasjon.fastsatt-spraak.tittel | - |
| fastsettelsesinformasjon.fastsatt-spraak.uri | - |
| fastsettelsesinformasjon.fastsatt-spraak.url-data | - |
| fastsettelsesinformasjon.fastsettelsestekst | - |
| fastsettelsesinformasjon.fastsettelsestekst.spraak | - |
| fastsettelsesinformasjon.fastsettelsestekst.verdi | - |
| formaal-kapittel.overskrift | - |
| formaal-kapittel.overskrift.spraak | - |
| formaal-kapittel.overskrift.verdi | - |
| formaal-kapittel.tekst | - |
| formaal-kapittel.tekst.spraak | - |
| formaal-kapittel.tekst.verdi | - |
| grep-type | grep-type |
| grunnleggende-ferdigheter-kapittel.digitale.overskrift | - |
| grunnleggende-ferdigheter-kapittel.digitale.overskrift.spraak | - |
| grunnleggende-ferdigheter-kapittel.digitale.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.digitale.tekst | - |
| grunnleggende-ferdigheter-kapittel.digitale.tekst.spraak | - |
| grunnleggende-ferdigheter-kapittel.digitale.tekst.verdi | - |
| grunnleggende-ferdigheter-kapittel.fritekst | - |
| grunnleggende-ferdigheter-kapittel.fritekst.spraak | - |
| grunnleggende-ferdigheter-kapittel.fritekst.verdi | - |
| grunnleggende-ferdigheter-kapittel.innledning | - |
| grunnleggende-ferdigheter-kapittel.innledning.spraak | - |
| grunnleggende-ferdigheter-kapittel.innledning.verdi | - |
| grunnleggende-ferdigheter-kapittel.lese.overskrift | - |
| grunnleggende-ferdigheter-kapittel.lese.overskrift.spraak | - |
| grunnleggende-ferdigheter-kapittel.lese.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.lese.tekst | - |
| grunnleggende-ferdigheter-kapittel.lese.tekst.spraak | - |
| grunnleggende-ferdigheter-kapittel.lese.tekst.verdi | - |
| grunnleggende-ferdigheter-kapittel.muntlig.overskrift | - |
| grunnleggende-ferdigheter-kapittel.muntlig.overskrift.spraak | - |
| grunnleggende-ferdigheter-kapittel.muntlig.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.muntlig.tekst | - |
| grunnleggende-ferdigheter-kapittel.muntlig.tekst.spraak | - |
| grunnleggende-ferdigheter-kapittel.muntlig.tekst.verdi | - |
| grunnleggende-ferdigheter-kapittel.overskrift | - |
| grunnleggende-ferdigheter-kapittel.overskrift.spraak | - |
| grunnleggende-ferdigheter-kapittel.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.regne.overskrift | - |
| grunnleggende-ferdigheter-kapittel.regne.overskrift.spraak | - |
| grunnleggende-ferdigheter-kapittel.regne.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.regne.tekst | - |
| grunnleggende-ferdigheter-kapittel.regne.tekst.spraak | - |
| grunnleggende-ferdigheter-kapittel.regne.tekst.verdi | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.overskrift | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.overskrift.spraak | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.tekst | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.tekst.spraak | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.tekst.verdi | - |
| gyldighetsperiode.gyldig-fra.dato | - |
| gyldighetsperiode.gyldig-fra.overskrift | - |
| gyldighetsperiode.gyldig-fra.overskrift.spraak | - |
| gyldighetsperiode.gyldig-fra.overskrift.verdi | - |
| gyldighetsperiode.gyldig-til.dato | - |
| gyldighetsperiode.gyldig-til.overskrift | - |
| gyldighetsperiode.gyldig-til.overskrift.spraak | - |
| gyldighetsperiode.gyldig-til.overskrift.verdi | - |
| hovedomraade-kapittel | - |
| hovedomraade-kapittel.fritekst | - |
| hovedomraade-kapittel.fritekst.spraak | - |
| hovedomraade-kapittel.fritekst.verdi | - |
| hovedomraade-kapittel.hovedomraader | - |
| hovedomraade-kapittel.hovedomraader.beskrivelse | - |
| hovedomraade-kapittel.hovedomraader.beskrivelse.spraak | - |
| hovedomraade-kapittel.hovedomraader.beskrivelse.verdi | - |
| hovedomraade-kapittel.hovedomraader.grep-type | - |
| hovedomraade-kapittel.hovedomraader.id | - |
| hovedomraade-kapittel.hovedomraader.kode | - |
| hovedomraade-kapittel.hovedomraader.rekkefoelge | - |
| hovedomraade-kapittel.hovedomraader.tittel | - |
| hovedomraade-kapittel.hovedomraader.tittel.spraak | - |
| hovedomraade-kapittel.hovedomraader.tittel.verdi | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.beskrivelse | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.beskrivelse.spraak | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.beskrivelse.verdi | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.grep-type | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.id | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.kode | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.rekkefoelge | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.tittel | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.tittel.spraak | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.tittel.verdi | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.underliggende-hovedomraader (IKKE BRUKT) | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.uri | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.url-data | - |
| hovedomraade-kapittel.hovedomraader.uri | - |
| hovedomraade-kapittel.hovedomraader.url-data | - |
| hovedomraade-kapittel.innledning | - |
| hovedomraade-kapittel.innledning.spraak | - |
| hovedomraade-kapittel.innledning.verdi | - |
| hovedomraade-kapittel.overskrift | - |
| hovedomraade-kapittel.overskrift.spraak | - |
| hovedomraade-kapittel.overskrift.verdi | - |
| id | id |
| kode | kode |
| kompetansemaal-kapittel.innledning | - |
| kompetansemaal-kapittel.innledning.spraak | - |
| kompetansemaal-kapittel.innledning.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.gyldighet.gyldig-fra | [bNode](#bNode) |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.gyldighet.gyldig-til | [bNode](#bNode) |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.benyttes-paa-aarstrinn.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-aarstrinn.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.etter-fag.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.spraak | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.spraak | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.rekkefoelge | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.rekkefoelge | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tilhoerer-hovedomraade.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.kompetansemaal.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.maal-for-kompetansemaalene-overskrift | - |
| kompetansemaal-kapittel.kompetansemaalsett.maal-for-kompetansemaalene-overskrift.spraak | - |
| kompetansemaal-kapittel.kompetansemaalsett.maal-for-kompetansemaalene-overskrift.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.programfag.url-data | - |
| kompetansemaal-kapittel.kompetansemaalsett.rekkefoelge | - |
| kompetansemaal-kapittel.kompetansemaalsett.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.tittel.spraak | - |
| kompetansemaal-kapittel.kompetansemaalsett.tittel.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.url-data | - |
| kompetansemaal-kapittel.overskrift | - |
| kompetansemaal-kapittel.overskrift.spraak | - |
| kompetansemaal-kapittel.overskrift.verdi | - |
| merkelapper | merkelapper |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | - |
| merkelapper.url-data | - |
| opplaeringsnivaa | opplaeringsnivaa |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | - |
| opplaeringsnivaa.url-data | - |
| programfag-kapittel | - |
| programfag-kapittel.overskrift | - |
| programfag-kapittel.overskrift.spraak | - |
| programfag-kapittel.overskrift.verdi | - |
| programfag-kapittel.programfag | - |
| programfag-kapittel.programfag.beskrivelse | - |
| programfag-kapittel.programfag.beskrivelse.spraak | - |
| programfag-kapittel.programfag.beskrivelse.verdi | - |
| programfag-kapittel.programfag.grep-type | - |
| programfag-kapittel.programfag.id | - |
| programfag-kapittel.programfag.kode | - |
| programfag-kapittel.programfag.rekkefoelge | - |
| programfag-kapittel.programfag.tittel | - |
| programfag-kapittel.programfag.tittel.spraak | - |
| programfag-kapittel.programfag.tittel.verdi | - |
| programfag-kapittel.programfag.underliggende-hovedomraader | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.beskrivelse | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.beskrivelse.spraak | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.beskrivelse.verdi | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.grep-type | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.id | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.kode | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.rekkefoelge | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.tittel | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.tittel.spraak | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.tittel.verdi | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.underliggende-hovedomraader (IKKE BRUKT) | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.uri | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.url-data | - |
| programfag-kapittel.programfag.uri | - |
| programfag-kapittel.programfag.url-data | - |
| sist-endret | sist-endret |
| siste-eksamen | siste-eksamen |
| soekehjelp-navn-motsatt-maalform | soekehjelp-navn-motsatt-maalform |
| status | status |
| struktur-kapittel | - |
| struktur-kapittel.overskrift | - |
| struktur-kapittel.overskrift.spraak | - |
| struktur-kapittel.overskrift.verdi | - |
| struktur-kapittel.tekst | - |
| struktur-kapittel.tekst.spraak | - |
| struktur-kapittel.tekst.verdi | - |
| tilgjengelige-spraak | tilgjengelige-spraak |
| tilgjengelige-spraak.grep-type | - |
| tilgjengelige-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilgjengelige-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilgjengelige-spraak.id | - |
| tilgjengelige-spraak.kode | - |
| tilgjengelige-spraak.status | - |
| tilgjengelige-spraak.tittel | - |
| tilgjengelige-spraak.uri | - |
| tilgjengelige-spraak.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| timetall-kapittel | - |
| timetall-kapittel.overskrift | - |
| timetall-kapittel.overskrift.spraak | - |
| timetall-kapittel.overskrift.verdi | - |
| timetall-kapittel.tekst | - |
| timetall-kapittel.tekst.spraak | - |
| timetall-kapittel.tekst.verdi | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |
| vurdering-kapittel.overskrift | - |
| vurdering-kapittel.overskrift.spraak | - |
| vurdering-kapittel.overskrift.verdi | - |
| vurdering-kapittel.tekst | - |
| vurdering-kapittel.tekst.spraak | - |
| vurdering-kapittel.tekst.verdi | - |

[Til listen over typer](#typer)

### laereplan_lk20
<a name="laereplan_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| erstatter | erstatter |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | - |
| erstatter.url-data | - |
| erstattes-av | erstattes-av |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | - |
| erstattes-av.url-data | - |
| fagtype | fagtype |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | - |
| fagtype.url-data | - |
| fastsettelsesinformasjon.fastsatt-dato | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.spraak | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.verdi | - |
| fastsettelsesinformasjon.fastsatt-spraak.grep-type | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.id | - |
| fastsettelsesinformasjon.fastsatt-spraak.kode | - |
| fastsettelsesinformasjon.fastsatt-spraak.status | - |
| fastsettelsesinformasjon.fastsatt-spraak.tittel | - |
| fastsettelsesinformasjon.fastsatt-spraak.uri | - |
| fastsettelsesinformasjon.fastsatt-spraak.url-data | - |
| fastsettelsesinformasjon.fastsettelsestekst | - |
| fastsettelsesinformasjon.fastsettelsestekst.spraak | - |
| fastsettelsesinformasjon.fastsettelsestekst.verdi | - |
| grep-type | grep-type |
| gyldighetsperiode.gyldig-fra.dato | - |
| gyldighetsperiode.gyldig-fra.overskrift | - |
| gyldighetsperiode.gyldig-fra.overskrift.spraak | - |
| gyldighetsperiode.gyldig-fra.overskrift.verdi | - |
| gyldighetsperiode.gyldig-til.dato | - |
| gyldighetsperiode.gyldig-til.overskrift | - |
| gyldighetsperiode.gyldig-til.overskrift.spraak | - |
| gyldighetsperiode.gyldig-til.overskrift.verdi | - |
| id | id |
| kode | kode |
| kompetansemaal-kapittel.kompetansemaalsett | - |
| kompetansemaal-kapittel.kompetansemaalsett.grep-type | - |
| kompetansemaal-kapittel.kompetansemaalsett.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal-kapittel.kompetansemaalsett.id | - |
| kompetansemaal-kapittel.kompetansemaalsett.kode | - |
| kompetansemaal-kapittel.kompetansemaalsett.status | - |
| kompetansemaal-kapittel.kompetansemaalsett.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.uri | - |
| kompetansemaal-kapittel.kompetansemaalsett.url-data | - |
| kompetansemaal-kapittel.overskrift.forskrift | - |
| kompetansemaal-kapittel.overskrift.tekst | - |
| kompetansemaal-kapittel.overskrift.tekst.spraak | - |
| kompetansemaal-kapittel.overskrift.tekst.verdi | - |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| laereplanstruktur.grep-type | - |
| laereplanstruktur.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| laereplanstruktur.gyldighet.gyldig-til (IKKE BRUKT) | - |
| laereplanstruktur.id | - |
| laereplanstruktur.kode | - |
| laereplanstruktur.status | - |
| laereplanstruktur.tittel | - |
| laereplanstruktur.uri | - |
| laereplanstruktur.url-data | - |
| merkelapper | merkelapper |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til (IKKE BRUKT) | - |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | - |
| merkelapper.url-data | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.forskrift | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.tekst | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.tekst.spraak | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.tekst.verdi | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.forklaring | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.forklaring.spraak | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.forklaring.verdi | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.forskrift | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.tekst | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.tekst.spraak | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.tekst.verdi | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.forskrift | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.tekst | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.tekst.spraak | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.tekst.verdi | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.forklaring | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.forklaring.spraak | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.forklaring.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.forskrift | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.tekst | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.tekst.spraak | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.tekst.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.forklaring | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.forklaring.spraak | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.forklaring.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.forskrift | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.tekst | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.tekst.spraak | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.tekst.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.grep-type | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.id | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.kode | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.status | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.tittel | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.uri | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.url-data | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.forskrift | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.tekst | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.tekst.spraak | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.tekst.verdi | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.grep-type | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.gyldighet.gyldig-til (IKKE BRUKT) | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.id | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.kode | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.status | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.tittel | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.uri | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.url-data | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.forskrift | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.tekst | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.tekst.spraak | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.tekst.verdi | - |
| om-faget-kapittel.overskrift.forskrift | - |
| om-faget-kapittel.overskrift.tekst | - |
| om-faget-kapittel.overskrift.tekst.spraak | - |
| om-faget-kapittel.overskrift.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.forskrift | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.tekst | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.tekst.spraak | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.forskrift | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.tekst | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.tekst.spraak | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.forklaring | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.forklaring.spraak | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.forklaring.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.forskrift | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.tekst | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.tekst.spraak | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.grep-type | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.id | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.kode | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.status | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.tittel | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.uri | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.url-data | - |
| opplaeringsnivaa | opplaeringsnivaa |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | - |
| opplaeringsnivaa.url-data | - |
| opprinnelige-planer | opprinnelige-planer |
| opprinnelige-planer.grep-type | - |
| opprinnelige-planer.id | - |
| opprinnelige-planer.kode | - |
| opprinnelige-planer.status | - |
| opprinnelige-planer.tittel | - |
| opprinnelige-planer.uri | - |
| opprinnelige-planer.url-data | - |
| ordforklaringer | ordforklaringer |
| ordforklaringer.grep-type | - |
| ordforklaringer.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| ordforklaringer.gyldighet.gyldig-til (IKKE BRUKT) | - |
| ordforklaringer.id | - |
| ordforklaringer.kode | - |
| ordforklaringer.status | - |
| ordforklaringer.tittel | - |
| ordforklaringer.uri | - |
| ordforklaringer.url-data | - |
| sist-endret | sist-endret |
| siste-eksamen | siste-eksamen |
| status | status |
| tilgjengelige-spraak | tilgjengelige-spraak |
| tilgjengelige-spraak.grep-type | - |
| tilgjengelige-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilgjengelige-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilgjengelige-spraak.id | - |
| tilgjengelige-spraak.kode | - |
| tilgjengelige-spraak.status | - |
| tilgjengelige-spraak.tittel | - |
| tilgjengelige-spraak.uri | - |
| tilgjengelige-spraak.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | - |
| tilleggsopplysninger.verdi | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | - |
| tittel.tekst.verdi | - |
| uri | uri |
| url-data | url-data |
| vurderingsordning-kapittel.beskrivelse.forskrift | - |
| vurderingsordning-kapittel.beskrivelse.tekst | - |
| vurderingsordning-kapittel.beskrivelse.tekst.spraak | - |
| vurderingsordning-kapittel.beskrivelse.tekst.verdi | - |
| vurderingsordning-kapittel.forklaring (IKKE BRUKT) | - |
| vurderingsordning-kapittel.overskrift.forskrift | - |
| vurderingsordning-kapittel.overskrift.tekst | - |
| vurderingsordning-kapittel.overskrift.tekst.spraak | - |
| vurderingsordning-kapittel.overskrift.tekst.verdi | - |
| vurderingsordninger-kapittel.overskrift.forskrift | - |
| vurderingsordninger-kapittel.overskrift.tekst | - |
| vurderingsordninger-kapittel.overskrift.tekst.spraak | - |
| vurderingsordninger-kapittel.overskrift.tekst.verdi | - |
| vurderingsordninger-kapittel.vurderingsordninger | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.forskrift | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.tekst | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.tekst.spraak | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.tekst.verdi | - |
| vurderingsordninger-kapittel.vurderingsordninger.forklaring (IKKE BRUKT) | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.forskrift | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.tekst | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.tekst.spraak | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.tekst.verdi | - |

[Til listen over typer](#typer)

### laereplanstruktur
<a name="laereplanstruktur"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### loepstype
<a name="loepstype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### merkelapp
<a name="merkelapp"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kan-knyttes-til-fag | kan-knyttes-til-fag |
| kan-knyttes-til-laereplan | kan-knyttes-til-laereplan |
| kan-knyttes-til-programomraade | kan-knyttes-til-programomraade |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tilknyttede-fag | tilknyttede-fag |
| tilknyttede-fag.grep-type | - |
| tilknyttede-fag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-fag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-fag.id | - |
| tilknyttede-fag.kode | - |
| tilknyttede-fag.status | - |
| tilknyttede-fag.tittel | - |
| tilknyttede-fag.uri | - |
| tilknyttede-fag.url-data | - |
| tilknyttede-laereplaner | tilknyttede-laereplaner |
| tilknyttede-laereplaner.grep-type | - |
| tilknyttede-laereplaner.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-laereplaner.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-laereplaner.id | - |
| tilknyttede-laereplaner.kode | - |
| tilknyttede-laereplaner.status | - |
| tilknyttede-laereplaner.tittel | - |
| tilknyttede-laereplaner.uri | - |
| tilknyttede-laereplaner.url-data | - |
| tilknyttede-programomraader | tilknyttede-programomraader |
| tilknyttede-programomraader.grep-type | - |
| tilknyttede-programomraader.gyldighet.gyldig-fra | [bNode](#bNode) |
| tilknyttede-programomraader.gyldighet.gyldig-til | [bNode](#bNode) |
| tilknyttede-programomraader.id | - |
| tilknyttede-programomraader.kode | - |
| tilknyttede-programomraader.status | - |
| tilknyttede-programomraader.tittel | - |
| tilknyttede-programomraader.uri | - |
| tilknyttede-programomraader.url-data | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### merknad
<a name="merknad"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| dokumenttype | dokumenttype |
| dokumenttype.beskrivelse | - |
| dokumenttype.beskrivelse.spraak | - |
| dokumenttype.beskrivelse.verdi | - |
| dokumenttype.grep-type | - |
| dokumenttype.uri | - |
| dokumenttype.url-data | - |
| grep-type | grep-type |
| gyldighetsperiode.gyldig-fra.dato | - |
| gyldighetsperiode.gyldig-fra.overskrift | - |
| gyldighetsperiode.gyldig-fra.overskrift.spraak | - |
| gyldighetsperiode.gyldig-fra.overskrift.verdi | - |
| gyldighetsperiode.gyldig-til.dato | - |
| gyldighetsperiode.gyldig-til.overskrift | - |
| gyldighetsperiode.gyldig-til.overskrift.spraak | - |
| gyldighetsperiode.gyldig-til.overskrift.verdi | - |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| krav-om-vedlegg | krav-om-vedlegg |
| merknad-bruksomraade | merknad-bruksomraade |
| merknads-type.beskrivelse | - |
| merknads-type.beskrivelse.spraak | - |
| merknads-type.beskrivelse.verdi | - |
| merknads-type.grep-type | - |
| merknads-type.uri | - |
| merknads-type.url-data | - |
| opplaeringsnivaa | opplaeringsnivaa |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | - |
| opplaeringsnivaa.url-data | - |
| relaterte-aarstrinn | relaterte-aarstrinn |
| relaterte-aarstrinn.grep-type | - |
| relaterte-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| relaterte-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| relaterte-aarstrinn.id | - |
| relaterte-aarstrinn.kode | - |
| relaterte-aarstrinn.status | - |
| relaterte-aarstrinn.tittel | - |
| relaterte-aarstrinn.uri | - |
| relaterte-aarstrinn.url-data | - |
| relaterte-fag | relaterte-fag |
| relaterte-fag.grep-type | - |
| relaterte-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| relaterte-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| relaterte-fag.id | - |
| relaterte-fag.kode | - |
| relaterte-fag.status | - |
| relaterte-fag.tittel | - |
| relaterte-fag.uri | - |
| relaterte-fag.url-data | - |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### merknadstype
<a name="merknadstype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### oppgave
<a name="oppgave"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### opplaeringsfag
<a name="opplaeringsfag"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| bygger-paa-fag | bygger-paa-fag |
| bygger-paa-fag.grep-type | - |
| bygger-paa-fag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| bygger-paa-fag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| bygger-paa-fag.id | - |
| bygger-paa-fag.kode | - |
| bygger-paa-fag.status | - |
| bygger-paa-fag.tittel | - |
| bygger-paa-fag.uri | - |
| bygger-paa-fag.url-data | - |
| erstatter | erstatter |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | - |
| erstatter.url-data | - |
| erstattes-av | erstattes-av |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | - |
| erstattes-av.url-data | - |
| fagkode-referanser | fagkode-referanser |
| fagkode-referanser.grep-type | - |
| fagkode-referanser.gyldighet.gyldig-fra | [bNode](#bNode) |
| fagkode-referanser.gyldighet.gyldig-til | [bNode](#bNode) |
| fagkode-referanser.id | - |
| fagkode-referanser.kode | - |
| fagkode-referanser.status | - |
| fagkode-referanser.tittel | - |
| fagkode-referanser.uri | - |
| fagkode-referanser.url-data | - |
| fagomraade-referanser | fagomraade-referanser |
| fagomraade-referanser.grep-type | - |
| fagomraade-referanser.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagomraade-referanser.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagomraade-referanser.id | - |
| fagomraade-referanser.kode | - |
| fagomraade-referanser.status | - |
| fagomraade-referanser.tittel | - |
| fagomraade-referanser.uri | - |
| fagomraade-referanser.url-data | - |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | - |
| fagtype.url-data | - |
| for-aarstrinn | for-aarstrinn |
| for-aarstrinn.grep-type | - |
| for-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| for-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| for-aarstrinn.id | - |
| for-aarstrinn.kode | - |
| for-aarstrinn.status | - |
| for-aarstrinn.tittel | - |
| for-aarstrinn.uri | - |
| for-aarstrinn.url-data | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som | fortsetter-opplaering-i-samme-kompetansemaalsett-som |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.grep-type | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.id | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.kode | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.status | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.tittel | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.uri | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| laereplan-referanse | laereplan-referanse |
| laereplan-referanse.grep-type | - |
| laereplan-referanse.gyldighet.gyldig-fra | [bNode](#bNode) |
| laereplan-referanse.gyldighet.gyldig-til | [bNode](#bNode) |
| laereplan-referanse.id | - |
| laereplan-referanse.kode | - |
| laereplan-referanse.status | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.grep-type | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.gyldighet.gyldig-fra | [bNode](#bNode) |
| laereplan-referanse.tilhoerende-kompetansemaalsett.gyldighet.gyldig-til | [bNode](#bNode) |
| laereplan-referanse.tilhoerende-kompetansemaalsett.id | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.kode | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.status | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.tittel | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.uri | - |
| laereplan-referanse.tilhoerende-kompetansemaalsett.url-data | - |
| laereplan-referanse.tittel | - |
| laereplan-referanse.uri | - |
| laereplan-referanse.url-data | - |
| merkelapper | merkelapper |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | - |
| merkelapper.url-data | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | - |
| opplaeringsnivaa.url-data | - |
| programomraader-referanse | programomraader-referanse |
| programomraader-referanse.grep-type | - |
| programomraader-referanse.gyldighet.gyldig-fra | [bNode](#bNode) |
| programomraader-referanse.gyldighet.gyldig-til | [bNode](#bNode) |
| programomraader-referanse.id | - |
| programomraader-referanse.kode | - |
| programomraader-referanse.status | - |
| programomraader-referanse.tittel | - |
| programomraader-referanse.uri | - |
| programomraader-referanse.url-data | - |
| sist-endret | sist-endret |
| status | status |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | - |
| tilleggsopplysninger.verdi | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### opplaeringsnivaa
<a name="opplaeringsnivaa"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### opplaeringssted
<a name="opplaeringssted"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### ordforklaring_lk20
<a name="ordforklaring_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | - |
| tilhoerer-laereplan.url-data | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### programfag
<a name="programfag"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| underliggende-hovedomraader | underliggende-hovedomraader |
| underliggende-hovedomraader.grep-type | - |
| underliggende-hovedomraader.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| underliggende-hovedomraader.gyldighet.gyldig-til (IKKE BRUKT) | - |
| underliggende-hovedomraader.id | - |
| underliggende-hovedomraader.kode | - |
| underliggende-hovedomraader.rekkefoelge | - |
| underliggende-hovedomraader.status | - |
| underliggende-hovedomraader.tittel | - |
| underliggende-hovedomraader.uri | - |
| underliggende-hovedomraader.url-data | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### programomraade
<a name="programomraade"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| aarstimer | aarstimer |
| aarstimer-doeve-og-tunghoerte | aarstimer-doeve-og-tunghoerte |
| aarstimer-formgivningsfag | aarstimer-formgivningsfag |
| aarstimer-samisk | aarstimer-samisk |
| aarstrinn.grep-type | - |
| aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| aarstrinn.id | - |
| aarstrinn.kode | - |
| aarstrinn.status | - |
| aarstrinn.tittel | - |
| aarstrinn.uri | - |
| aarstrinn.url-data | - |
| bygger-paa-programomraade | bygger-paa-programomraade |
| bygger-paa-programomraade.grep-type | - |
| bygger-paa-programomraade.gyldighet.gyldig-fra | [bNode](#bNode) |
| bygger-paa-programomraade.gyldighet.gyldig-til | [bNode](#bNode) |
| bygger-paa-programomraade.id | - |
| bygger-paa-programomraade.kode | - |
| bygger-paa-programomraade.loepstype | - |
| bygger-paa-programomraade.loepstype.beskrivelse | - |
| bygger-paa-programomraade.loepstype.beskrivelse.spraak | - |
| bygger-paa-programomraade.loepstype.beskrivelse.verdi | - |
| bygger-paa-programomraade.loepstype.grep-type | - |
| bygger-paa-programomraade.loepstype.uri | - |
| bygger-paa-programomraade.loepstype.url-data | - |
| bygger-paa-programomraade.status | - |
| bygger-paa-programomraade.tittel | - |
| bygger-paa-programomraade.uri | - |
| bygger-paa-programomraade.url-data | - |
| erstatter | erstatter |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | - |
| erstatter.url-data | - |
| erstattes-av | erstattes-av |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | - |
| erstattes-av.url-data | - |
| foerste-semester.beskrivelse | - |
| foerste-semester.beskrivelse.spraak | - |
| foerste-semester.beskrivelse.verdi | - |
| foerste-semester.grep-type | - |
| foerste-semester.uri | - |
| foerste-semester.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| landsdekkende-linje | landsdekkende-linje |
| landslinje | landslinje |
| merkelapper | merkelapper |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | - |
| merkelapper.url-data | - |
| opplaeringssted | opplaeringssted |
| opplaeringssted.beskrivelse | - |
| opplaeringssted.beskrivelse.spraak | - |
| opplaeringssted.beskrivelse.verdi | - |
| opplaeringssted.grep-type | - |
| opplaeringssted.uri | - |
| opplaeringssted.url-data | - |
| opplaeringstid | opplaeringstid |
| programomraade-type.beskrivelse | - |
| programomraade-type.beskrivelse.spraak | - |
| programomraade-type.beskrivelse.verdi | - |
| programomraade-type.grep-type | - |
| programomraade-type.uri | - |
| programomraade-type.url-data | - |
| sist-endret | sist-endret |
| siste-semester | siste-semester |
| siste-semester.beskrivelse | - |
| siste-semester.beskrivelse.spraak | - |
| siste-semester.beskrivelse.verdi | - |
| siste-semester.grep-type | - |
| siste-semester.uri | - |
| siste-semester.url-data | - |
| sluttkompetanse | sluttkompetanse |
| sluttkompetanse.beskrivelse | - |
| sluttkompetanse.beskrivelse.spraak | - |
| sluttkompetanse.beskrivelse.verdi | - |
| sluttkompetanse.grep-type | - |
| sluttkompetanse.uri | - |
| sluttkompetanse.url-data | - |
| status | status |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | - |
| tilleggsopplysninger.verdi | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |
| utdanningsprogram-referanse | utdanningsprogram-referanse |
| utdanningsprogram-referanse.grep-type | - |
| utdanningsprogram-referanse.gyldighet.gyldig-fra | [bNode](#bNode) |
| utdanningsprogram-referanse.gyldighet.gyldig-til | [bNode](#bNode) |
| utdanningsprogram-referanse.id | - |
| utdanningsprogram-referanse.kode | - |
| utdanningsprogram-referanse.status | - |
| utdanningsprogram-referanse.tittel | - |
| utdanningsprogram-referanse.uri | - |
| utdanningsprogram-referanse.url-data | - |
| verdiskapingstid | verdiskapingstid |
| yrkestittel | yrkestittel |
| yrkestittel.spraak | - |
| yrkestittel.verdi | - |

[Til listen over typer](#typer)

### programomraadetype
<a name="programomraadetype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### semester
<a name="semester"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### sensur
<a name="sensur"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### sluttkompetanse
<a name="sluttkompetanse"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### spraak
<a name="spraak"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### spraaknivaa
<a name="spraaknivaa"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| cefr | cefr |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### status
<a name="status"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### tidligere_navn
<a name="tidligere_navn"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tidligere-navn-for.grep-type | - |
| tidligere-navn-for.gyldighet.gyldig-fra | [bNode](#bNode) |
| tidligere-navn-for.gyldighet.gyldig-til | [bNode](#bNode) |
| tidligere-navn-for.id | - |
| tidligere-navn-for.kode | - |
| tidligere-navn-for.status | - |
| tidligere-navn-for.tittel | - |
| tidligere-navn-for.uri | - |
| tidligere-navn-for.url-data | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### trekkordning
<a name="trekkordning"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### tverrfaglig_tema_lk20
<a name="tverrfaglig_tema_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| id | id |
| kode | kode |
| lenke-til-beskrivelse (IKKE BRUKT) | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### utdanningsprogram
<a name="utdanningsprogram"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| erstatter | erstatter |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | - |
| erstatter.url-data | - |
| erstattes-av | erstattes-av |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | - |
| erstattes-av.url-data | - |
| foerste-semester.beskrivelse | - |
| foerste-semester.beskrivelse.spraak | - |
| foerste-semester.beskrivelse.verdi | - |
| foerste-semester.grep-type | - |
| foerste-semester.uri | - |
| foerste-semester.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| sist-endret | sist-endret |
| siste-semester | siste-semester |
| siste-semester.beskrivelse | - |
| siste-semester.beskrivelse.spraak | - |
| siste-semester.beskrivelse.verdi | - |
| siste-semester.grep-type | - |
| siste-semester.uri | - |
| siste-semester.url-data | - |
| status | status |
| tidligere-navn | tidligere-navn |
| tidligere-navn.gyldighet.gyldig-fra | [bNode](#bNode) |
| tidligere-navn.gyldighet.gyldig-til | [bNode](#bNode) |
| tidligere-navn.kode | - |
| tidligere-navn.uri | - |
| tidligere-navn.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | - |
| tilleggsopplysninger.verdi | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| type-utdanningsprogram.beskrivelse | - |
| type-utdanningsprogram.beskrivelse.spraak | - |
| type-utdanningsprogram.beskrivelse.verdi | - |
| type-utdanningsprogram.grep-type | - |
| type-utdanningsprogram.uri | - |
| type-utdanningsprogram.url-data | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### utdanningsprogramtype
<a name="utdanningsprogramtype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | kortform |
| kortform.spraak | - |
| kortform.verdi | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### verb_lk20
<a name="verb_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | beskrivelse |
| beskrivelse.spraak | - |
| beskrivelse.verdi | - |
| globalt-verb | globalt-verb |
| grep-type | grep-type |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tilhoerer-laereplan | tilhoerer-laereplan |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | - |
| tilhoerer-laereplan.url-data | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### vurderingsuttrykk
<a name="vurderingsuttrykk"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra | gyldig-fra |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tillatte-uttrykk | tillatte-uttrykk |
| tillatte-uttrykk.grep-type | - |
| tillatte-uttrykk.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tillatte-uttrykk.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tillatte-uttrykk.id | - |
| tillatte-uttrykk.kode | - |
| tillatte-uttrykk.status | - |
| tillatte-uttrykk.tittel | - |
| tillatte-uttrykk.uri | - |
| tillatte-uttrykk.url-data | - |
| tittel | tittel |
| tittel.spraak | - |
| tittel.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

<a name='toppen'></a>

