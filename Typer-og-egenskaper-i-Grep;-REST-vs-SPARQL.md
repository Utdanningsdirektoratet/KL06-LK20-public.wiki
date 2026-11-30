> For English, see [[Types and properties in Grep; REST vs SPARQL|engTyper-og-egenskaper-i-Grep;-REST-vs-SPARQL]]

## To valg når du skal hente data fra Grep
I Grep er dataene tilgjengelige både gjennom et REST-API og via SPARQL-spørringer. Begge metodene gir tilgang til de samme dataene, men strukturen og tilgangsmåten varierer betydelig. Valget mellom REST og SPARQL bør derfor baseres på hva som passer best til formålet ditt og hvilken type databehandling du trenger.

> Greps ontologi (klasser og egenskaper, med definisjoner) finnes som Turtle-fil: [grep.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/grep.ttl). Den beskriver typene og egenskapene slik de brukes i dataene, og er nyttig når du skal forstå hvordan REST-feltene og SPARQL-egenskapene henger sammen.

### **REST-API: Hierarkisk JSON-struktur**
Når du henter data fra Grep via REST, får du dataene som JSON-objekter. Denne strukturen er hierarkisk, med objekter som kan inneholde andre objekter. Dette gjør det lettere å navigere gjennom dataene på ett nivå av gangen.

#### **Eksempel: Et kompetansemålsett i JSON (REST)**
Utsnittet av fila nedenfor er hentet fra [KV917.json](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV917).
```json
{
  "kode": "KV917",
  "uri": "http://psi.udir.no/kl06/KV917",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV917",
  "tittel": {
    "tekst": [
      {
        "spraak": "nob",
        "verdi": "Kompetansemål og vurdering 2. trinn"
      },
      {
        "flere objekter i det språkversjonerte arrayet"
      }
    ],
    "forskrift": true
  },
"etter-fag": [
    {
      "kode": "NOR1Z47",
      "uri": "http://psi.udir.no/kl06/NOR1Z47",
      "url-data": "https://data.udir.no/kl06/v201906/opplaeringsfag/NOR1Z47",
      "tittel": "Norsk 1. årstrinn",
      "gyldighet": {
        "gyldig-fra": "2025-01-01T00:00:00",
        "gyldig-til": null
      },
      "id": "uuid:715a7c5c-7264-4d93-b489-7b108b9262b6",
      "grep-type": "http://psi.udir.no/ontologi/kl06/opplaeringsfag",
      "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    },
    {
      "flere objekter i arrayet..."
    }
  ],
```
I dette eksempelet er "etter-fag" et array med objekter, og for å hente mer informasjon om disse, må du navigere videre til hvert objekt i arrayet og hente ut "url-data" verdien. Dette viser hvordan du kan hente dypt strukturerte data.

Som du vil se i eksempelet nedenfor, går vi i JSON-LD (og dermed også SPARQL) direkte til referansen, rett på "etter-fag", og vi må "gå til" eller slå opp det vi refererer til for å finne resten av dataene til det vi refererer til.


### SPARQL: Forflatet JSON-LD-struktur
I motsetning til REST, er dataene som kommer ut av SPARQL i en flat struktur. Når dataene konverteres til JSON-LD, blir de forflatede, og dataene blir presentert på rotnivå, uten at du trenger å navigere gjennom flere objektnivåer.

> _Det er viktig å merke seg at JSON-LD i eksempelet nedenfor bare representerer strukturen til datagrunnlaget som brukes av SPARQL-motoren til å hente og presentere dataene. SPARQL spørringer kan brukes til å hente data basert på disse JSON-LD-filene, men du henter ikke dataene direkte i JSON-LD-formatet._
_Derfor er det egentlig litt kunstig å vise JSON-LD-filer som ligger til grunn for graf-databasen/"triplestore" i SPARQL-endepunktet, men det viser likevel klart den strukturelle forskjellen mellom de to måtene å hente data fra Grep på.<br>
> Alle JSON-LD-filer fra Grep finner du i "API/Dump" i menyen til høyre. Det betyr at du kan laste disse inn i din egen SPARQL-løsning om du ønsker det._

Utsnittet av fila nedenfor er JSON-LD-varianten av det som vises i det forrige eksempelet. Dette kan du hente fra vår [nattlige dump](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/Dump) <sub>(last ned JSON-LD-zip-fila, pakk ut, og finn KV917.jsonld)</sub>.<br>

Fila starter med @context – se hele @context-objektet og forklaring i [[Faktasnutt om context i JSON‐LD]]
 ```json
{
  "@context ... se egen faktasnutt om @context i JSON-LD"
},
{
  "kode": "KV917",
  "uri": "http://psi.udir.no/kl06/KV917",
  "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV917",
  "tittel": [
    {
      "spraak": "nob",
      "verdi": "Kompetansemål og vurdering 2. trinn"
    },
    {
      "flere objekter i det språkversjonerte arrayet"
    }
  ],
  "etter-fag": [
    {
      "uriId": "http://psi.udir.no/kl06/NOR1Z47"
    },
    {
      "uriId": "http://psi.udir.no/kl06/NOR1Z48"
    }
  ],
```
Når SPARQL-motoren importerer JSON-LD-filene, sørger den for at vi i SPARQL-spørringer går rett på etter-fag-referansen direkte. Dermed kan denne egenskapen + verdi leses slik: "etter-fag": "http\:\/\/psi.udir.no/kl06/NOR1Z47". Vi får URIen til det objektet vi refererer til, rett på, og det er den vi går til for å traversere videre (ikke "url-data" som i JSON).


Da blir en SPARQL-spørring seende slik ut for å hente akkurat den informasjonen som vises i eksempelet:
```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	d:KV917 u:tittel ?tittel ;
         u:etter-fag ?etterFag .
    FILTER (LANG(?tittel)="nob")
}
```
Denne spørringen kan du kjøre på https://sparql-beta-data.udir.no/#/dataset/repositories/query eller https://sparql-data.udir.no/#/dataset/repositories/query. Se også [Hvordan bruke Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste).

<a name="implicit"></a>
Resultat:<br>
![{82338C53-70A4-4967-8137-AA35210C2808}](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/Typer-og-egenskaper-i-Grep-REST-vs-SPARQ_1.png)
<br>
Her ser du også at språk er annerledes løst i SPARQL. Vi kaller på egenskapen med literaler, og filtrerer eventuelt på språk (i dette tilfellet "nob" i filteret). Dette vises som <sup>@nob</sup> i resultatet. Se også [[om språk i Grep]].

I ditt produksjonssystem vil spørringen over bli seende slik ut hvis du f.eks bruker Curl:
```Curl
curl -H "Accept:application/json" https://sparql-beta-data.udir.no/repositories/201906?query=PREFIX%20u%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fontologi%2Fkl06%2F%3E%0APREFIX%20d%3A%20%3Chttp%3A%2F%2Fpsi.udir.no%2Fkl06%2F%3E%0Aselect%20*%20where%20%7B%20%0A%09d%3AKV917%20u%3Atittel%20%3Ftittel%20%3B%0A%20%20%20%20%20%20%20%20%20u%3Aetter-fag%20%3FetterFag%20.%0A%20%20%20%20FILTER%20(LANG(%3Ftittel)%3D%22nob%22)%0A%7D
```
Spørringen (etter "?query=") er URL-enkodet, og curl-kommandoen sier at Curl skal returnere resultatet som json. Test gjerne selv og kjør denne koden i kommandovinduet eller Terminal, så ser du hvordan resultatet ser ut.

Resten av siden er ganske lang, men den er ment som en referansetabell for de 44 typene (Classes) i Grep, og viser konkret det som kommer fram i eksemplene ovenfor. Når det f.eks. står "tittel.spraak" eller "tittel.verdi", så reflekterer det den hierarkiske dokumentstrukturen i json. I slike tilfeller ser vi at JSON-LD i den høyre kolonnen ikke har noe data her ("-"), den har bare data på "tittel". Det gjør at vi i SPARQL bare skriver "u:tittel". Alle egenskaper er URIer, ref prefiksen øverst i spørringen. "u:tittel" forstås av SPARQL-motoren som "http\:\/\/psi.udir.no/ontologi/kl06/tittel".

Det motsatte skjer også: Noen egenskaper finnes bare i JSON-LD, fordi en nøstet struktur i JSON blir flatet ut til egne egenskaper. Da står det "-" i den venstre kolonnen (REST). Et eksempel er kapittelet om vurderingsordninger i LK20-læreplaner: i JSON er det ett objekt, `vurderingsordninger-kapittel`, med en liste av deler, mens det i JSON-LD blir egne egenskaper direkte på læreplanen, som `u:vurderingsordning-standpunkt` og `u:vurderingsordning-eksamen-elev`. En tom celle betyr altså ikke at noe mangler, men at strukturen er ulik i de to formatene.
<br><br><br><br>




<a name="typer"></a>
## Referansetabell, typer og deres egenskaper, JSON vs JSON-LD


<a name="bNode"></a>
> Noen steder i tabellene nedenfor står det "bNode": Se egen artikkel: [Blanke noder for gyldighetsinformasjon i referanseobjekter](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Blanke-noder-for-gyldighetsinformasjon-i-referanseobjekter) (lenke til SPARQL-wikien)

| [aarstrinn](#aarstrinn) | [dokumenttype](#dokumenttype) | [eksamensform](#eksamensform) | [eksamensordning](#eksamensordning) | [fagkategori](#fagkategori) | [fagkode](#fagkode) | [fagomraade](#fagomraade) | [fagtype](#fagtype) | [grunnleggende_ferdighet_lk20](#grunnleggende_ferdighet_lk20) | [hovedomraade](#hovedomraade) | [karakter](#karakter) | [kjerneelement_lk20](#kjerneelement_lk20) | [kompetansemaal](#kompetansemaal) | [kompetansemaal_lk20](#kompetansemaal_lk20) | [kompetansemaalsett](#kompetansemaalsett) | [kompetansemaalsett_lk20](#kompetansemaalsett_lk20) | [laereplan](#laereplan) | [laereplan_lk20](#laereplan_lk20) | [laereplanstruktur](#laereplanstruktur) | [loepstype](#loepstype) | [merkelapp](#merkelapp) | [merknad](#merknad) | [merknadstype](#merknadstype) | [oppgave](#oppgave) | [opplaeringsfag](#opplaeringsfag) | [opplaeringsnivaa](#opplaeringsnivaa) | [opplaeringssted](#opplaeringssted) | [ordforklaring_lk20](#ordforklaring_lk20) | [programfag](#programfag) | [programomraade](#programomraade) | [programomraadetype](#programomraadetype) | [semester](#semester) | [sensur](#sensur) | [sluttkompetanse](#sluttkompetanse) | [spraak](#spraak) | [spraaknivaa](#spraaknivaa) | [status](#status) | [tidligere_navn](#tidligere_navn) | [trekkordning](#trekkordning) | [tverrfaglig_tema_lk20](#tverrfaglig_tema_lk20) | [utdanningsprogram](#utdanningsprogram) | [utdanningsprogramtype](#utdanningsprogramtype) | [verb_lk20](#verb_lk20) | [vurderingsuttrykk](#vurderingsuttrykk) | 

### aarstrinn
<a name="aarstrinn"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra | gyldig-fra |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| numerisk-verdi | numerisk-verdi |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### dokumenttype
<a name="dokumenttype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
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
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### eksamensordning
<a name="eksamensordning"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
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
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### fagkode
<a name="fagkode"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| benyttes-sammen-med | - |
| benyttes-sammen-med.grep-type | - |
| benyttes-sammen-med.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| benyttes-sammen-med.gyldighet.gyldig-til (IKKE BRUKT) | - |
| benyttes-sammen-med.id | - |
| benyttes-sammen-med.kode | - |
| benyttes-sammen-med.status | - |
| benyttes-sammen-med.tittel | - |
| benyttes-sammen-med.uri | benyttes-sammen-med |
| benyttes-sammen-med.url-data | - |
| bygger-paa-fag | - |
| bygger-paa-fag.grep-type | - |
| bygger-paa-fag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| bygger-paa-fag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| bygger-paa-fag.id | - |
| bygger-paa-fag.kode | - |
| bygger-paa-fag.status | - |
| bygger-paa-fag.tittel | - |
| bygger-paa-fag.uri | bygger-paa-fag |
| bygger-paa-fag.url-data | - |
| erstatter | - |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | erstatter |
| erstatter.url-data | - |
| erstattes-av | - |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | erstattes-av |
| erstattes-av.url-data | - |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | fagtype |
| fagtype.url-data | - |
| grep-type | grep-type |
| gyldig-fra | gyldig-fra |
| gyldig-til | gyldig-til |
| id | id |
| iso-639-2-kode | iso-639-2-kode |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| merkelapper | - |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | merkelapper |
| merkelapper.url-data | - |
| naar-gis-det-undervisning.foerste-semester | - |
| naar-gis-det-undervisning.foerste-semester.beskrivelse | - |
| naar-gis-det-undervisning.foerste-semester.beskrivelse.spraak | [- *](#implicit) |
| naar-gis-det-undervisning.foerste-semester.beskrivelse.verdi | - |
| naar-gis-det-undervisning.foerste-semester.grep-type | - |
| naar-gis-det-undervisning.foerste-semester.uri | naar-gis-det-undervisning-foerste-semester |
| naar-gis-det-undervisning.foerste-semester.url-data | - |
| naar-gis-det-undervisning.siste-semester | - |
| naar-gis-det-undervisning.siste-semester.beskrivelse | - |
| naar-gis-det-undervisning.siste-semester.beskrivelse.spraak | [- *](#implicit) |
| naar-gis-det-undervisning.siste-semester.beskrivelse.verdi | - |
| naar-gis-det-undervisning.siste-semester.grep-type | - |
| naar-gis-det-undervisning.siste-semester.uri | naar-gis-det-undervisning-siste-semester |
| naar-gis-det-undervisning.siste-semester.url-data | - |
| naar-kan-man-ta-eksamen.foerste-semester | - |
| naar-kan-man-ta-eksamen.foerste-semester.beskrivelse | - |
| naar-kan-man-ta-eksamen.foerste-semester.beskrivelse.spraak | [- *](#implicit) |
| naar-kan-man-ta-eksamen.foerste-semester.beskrivelse.verdi | - |
| naar-kan-man-ta-eksamen.foerste-semester.grep-type | - |
| naar-kan-man-ta-eksamen.foerste-semester.uri | naar-kan-man-ta-eksamen-foerste-semester |
| naar-kan-man-ta-eksamen.foerste-semester.url-data | - |
| naar-kan-man-ta-eksamen.siste-semester | - |
| naar-kan-man-ta-eksamen.siste-semester.beskrivelse | - |
| naar-kan-man-ta-eksamen.siste-semester.beskrivelse.spraak | [- *](#implicit) |
| naar-kan-man-ta-eksamen.siste-semester.beskrivelse.verdi | - |
| naar-kan-man-ta-eksamen.siste-semester.grep-type | - |
| naar-kan-man-ta-eksamen.siste-semester.uri | naar-kan-man-ta-eksamen-siste-semester |
| naar-kan-man-ta-eksamen.siste-semester.url-data | - |
| omfang-til-naa | omfang-til-naa |
| omfang-totalt | omfang-totalt |
| omfang-vitnemaal | omfang-vitnemaal |
| oppgave | - |
| oppgave.beskrivelse | - |
| oppgave.beskrivelse.spraak | [- *](#implicit) |
| oppgave.beskrivelse.verdi | - |
| oppgave.grep-type | - |
| oppgave.uri | oppgave |
| oppgave.url-data | - |
| opplaeringsfag | - |
| opplaeringsfag.grep-type | - |
| opplaeringsfag.gyldighet.gyldig-fra | [bNode](#bNode) |
| opplaeringsfag.gyldighet.gyldig-til | [bNode](#bNode) |
| opplaeringsfag.id | - |
| opplaeringsfag.kode | - |
| opplaeringsfag.status | - |
| opplaeringsfag.tittel | - |
| opplaeringsfag.uri | opplaeringsfag |
| opplaeringsfag.url-data | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | opplaeringsnivaa |
| opplaeringsnivaa.url-data | - |
| sensur | - |
| sensur.beskrivelse | - |
| sensur.beskrivelse.spraak | [- *](#implicit) |
| sensur.beskrivelse.verdi | - |
| sensur.grep-type | - |
| sensur.uri | sensur |
| sensur.url-data | - |
| sist-endret | sist-endret |
| spraaknivaa | - |
| spraaknivaa.cefr | - |
| spraaknivaa.grep-type | - |
| spraaknivaa.gyldig-fra (IKKE BRUKT) | - |
| spraaknivaa.gyldig-til (IKKE BRUKT) | - |
| spraaknivaa.id | - |
| spraaknivaa.kode | - |
| spraaknivaa.kortform | - |
| spraaknivaa.kortform.spraak | [- *](#implicit) |
| spraaknivaa.kortform.verdi | - |
| spraaknivaa.rekkefoelge | - |
| spraaknivaa.sist-endret | - |
| spraaknivaa.status | - |
| spraaknivaa.tittel | - |
| spraaknivaa.tittel.spraak | [- *](#implicit) |
| spraaknivaa.tittel.verdi | - |
| spraaknivaa.uri | spraaknivaa |
| spraaknivaa.url-data | - |
| status | status |
| tilleggseksamen-ikke-normalt-loep | - |
| tilleggseksamen-ikke-normalt-loep.grep-type | - |
| tilleggseksamen-ikke-normalt-loep.gyldighet.gyldig-fra | [bNode](#bNode) |
| tilleggseksamen-ikke-normalt-loep.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilleggseksamen-ikke-normalt-loep.id | - |
| tilleggseksamen-ikke-normalt-loep.kode | - |
| tilleggseksamen-ikke-normalt-loep.status | - |
| tilleggseksamen-ikke-normalt-loep.tittel | - |
| tilleggseksamen-ikke-normalt-loep.uri | tilleggseksamen-ikke-normalt-loep |
| tilleggseksamen-ikke-normalt-loep.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | [- *](#implicit) |
| tilleggsopplysninger.verdi | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |
| vurderingsordning | - |
| vurderingsordning.elevtype | - (se splitting av x-elev/x-privatist nedenfor) |
| vurderingsordning.eksamensform-paa-vitnemaalet | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.grep-type | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.gyldighet.gyldig-til (IKKE BRUKT) | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.id | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.kode | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.status | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.tittel | - |
| vurderingsordning.eksamensform-paa-vitnemaalet.uri | - |
| - | vurderingsordning-eksamensform-paa-vitnemaalet-elev |
| - | vurderingsordning-eksamensform-paa-vitnemaalet-privatist |
| vurderingsordning.eksamensform-paa-vitnemaalet.url-data | - |
| vurderingsordning.halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO | - |
| - | vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-elev |
| - | vurderingsordning-halvaarsvurdering-2-benyttes-ved-inntak-til-hoeyere-trinn-VIGO-privatist |
| vurderingsordning.hoeyeste-nivaa | - |
| - | vurderingsordning-hoeyeste-nivaa-elev |
| - | vurderingsordning-hoeyeste-nivaa-privatist |
| vurderingsordning.modulvurdering | - |
| - | vurderingsordning-modulvurdering-elev |
| - | vurderingsordning-modulvurdering-privatist |
| vurderingsordning.standpunktvurdering | - |
| - | vurderingsordning-standpunktvurdering-elev |
| - | vurderingsordning-standpunktvurdering-privatist |
| vurderingsordning.trekkordning | - |
| vurderingsordning.trekkordning.grep-type | - |
| vurderingsordning.trekkordning.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| vurderingsordning.trekkordning.gyldighet.gyldig-til (IKKE BRUKT) | - |
| vurderingsordning.trekkordning.id | - |
| vurderingsordning.trekkordning.kode | - |
| vurderingsordning.trekkordning.status | - |
| vurderingsordning.trekkordning.tittel | - |
| vurderingsordning.trekkordning.uri | - |
| - | vurderingsordning-trekkordning-elev |
| - | vurderingsordning-trekkordning-privatist |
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
| - | vurderingsordning-type-eksamensordning-elev |
| - | vurderingsordning-type-eksamensordning-privatist |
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
| - | vurderingsordning-vurderingsuttrykk-elev | 
| - | vurderingsordning-vurderingsuttrykk-privatist | 
| vurderingsordning.vurderingsuttrykk.url-data | - |

[Til listen over typer](#typer)

### fagomraade
<a name="fagomraade"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| fagkategori | - |
| fagkategori.grep-type | - |
| fagkategori.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagkategori.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagkategori.id | - |
| fagkategori.kode | - |
| fagkategori.status | - |
| fagkategori.tittel | - |
| fagkategori.uri | fagkategori |
| fagkategori.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### fagtype
<a name="fagtype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra | gyldig-fra |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | opplaeringsnivaa |
| opplaeringsnivaa.url-data | - |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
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
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### hovedomraade
<a name="hovedomraade"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| grep-type | grep-type |
| id | id |
| kode | kode |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| underliggende-hovedomraader | - |
| underliggende-hovedomraader.grep-type | - |
| underliggende-hovedomraader.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| underliggende-hovedomraader.gyldighet.gyldig-til (IKKE BRUKT) | - |
| underliggende-hovedomraader.id | - |
| underliggende-hovedomraader.kode | - |
| underliggende-hovedomraader.rekkefoelge | - |
| underliggende-hovedomraader.status | - |
| underliggende-hovedomraader.tittel | - |
| underliggende-hovedomraader.uri | underliggende-hovedomraader |
| underliggende-hovedomraader.url-data | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### karakter
<a name="karakter"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra | gyldig-fra |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kjerneelement_lk20
<a name="kjerneelement_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse.forskrift | - |
| beskrivelse.tekst | - |
| beskrivelse.tekst.spraak | [- *](#implicit) |
| beskrivelse.tekst.verdi | beskrivelse |
| forklaring | forklaring |
| forklaring.spraak | [- *](#implicit) |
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
| tilhoerer-laereplan.uri | tilhoerer-laereplan |
| tilhoerer-laereplan.url-data | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | [- *](#implicit) |
| tittel.tekst.verdi | tittel |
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
| laereplan-referanser.tilhoerende-kompetansemaalsett.uri | tilhoerer-kompetansemaalsett |
| laereplan-referanser.tilhoerende-kompetansemaalsett.url-data | - |
| laereplan-referanser.tittel | - |
| laereplan-referanser.uri | tilhoerer-laereplan |
| laereplan-referanser.url-data | - |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaal_lk20
<a name="kompetansemaal_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| bygger-paa | bygger-paa |
| bygger-paa.forklaring | - |
| bygger-paa.forklaring.spraak | [- *](#implicit) |
| bygger-paa.forklaring.verdi | - |
| bygger-paa.referanse.grep-type | - |
| bygger-paa.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| bygger-paa.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| bygger-paa.referanse.id | - |
| bygger-paa.referanse.kode | - |
| bygger-paa.referanse.status | - |
| bygger-paa.referanse.tittel | - |
| bygger-paa.referanse.uri | bygger-paa |
| bygger-paa.referanse.url-data | - |
| forklaring | forklaring |
| forklaring.spraak | [- *](#implicit) |
| forklaring.verdi | - |
| gjenbruk-av | - |
| gjenbruk-av.grep-type | - |
| gjenbruk-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| gjenbruk-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| gjenbruk-av.id | - |
| gjenbruk-av.kode | - |
| gjenbruk-av.status | - |
| gjenbruk-av.tittel | - |
| gjenbruk-av.uri | gjenbruk-av |
| gjenbruk-av.url-data | - |
| grep-type | grep-type |
| hentet-fra | - |
| hentet-fra.grep-type | - |
| hentet-fra.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| hentet-fra.gyldighet.gyldig-til (IKKE BRUKT) | - |
| hentet-fra.id | - |
| hentet-fra.kode | - |
| hentet-fra.status | - |
| hentet-fra.tittel | - |
| hentet-fra.uri | hentet-fra |
| hentet-fra.url-data | - |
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
| tilhoerer-kompetansemaalsett.uri | tilhoerer-kompetansemaalsett |
| tilhoerer-kompetansemaalsett.url-data | - |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | tilhoerer-laereplan |
| tilhoerer-laereplan.url-data | - |
| tilknyttede-grunnleggende-ferdigheter | tilknyttede-grunnleggende-ferdigheter |
| tilknyttede-grunnleggende-ferdigheter.forklaring | - |
| tilknyttede-grunnleggende-ferdigheter.forklaring.spraak | [- *](#implicit) |
| tilknyttede-grunnleggende-ferdigheter.forklaring.verdi | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.grep-type | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.id | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.kode | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.status | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.tittel | - |
| tilknyttede-grunnleggende-ferdigheter.referanse.uri | tilknyttede-grunnleggende-ferdigheter |
| tilknyttede-grunnleggende-ferdigheter.referanse.url-data | - |
| tilknyttede-kjerneelementer | tilknyttede-kjerneelementer |
| tilknyttede-kjerneelementer.forklaring | - |
| tilknyttede-kjerneelementer.forklaring.spraak | [- *](#implicit) |
| tilknyttede-kjerneelementer.forklaring.verdi | - |
| tilknyttede-kjerneelementer.referanse.grep-type | - |
| tilknyttede-kjerneelementer.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-kjerneelementer.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-kjerneelementer.referanse.id | - |
| tilknyttede-kjerneelementer.referanse.kode | - |
| tilknyttede-kjerneelementer.referanse.status | - |
| tilknyttede-kjerneelementer.referanse.tittel | - |
| tilknyttede-kjerneelementer.referanse.uri | tilknyttede-kjerneelementer |
| tilknyttede-kjerneelementer.referanse.url-data | - |
| tilknyttede-tverrfaglige-temaer | tilknyttede-tverrfaglige-temaer |
| tilknyttede-tverrfaglige-temaer.forklaring | - |
| tilknyttede-tverrfaglige-temaer.forklaring.spraak | [- *](#implicit) |
| tilknyttede-tverrfaglige-temaer.forklaring.verdi | - |
| tilknyttede-tverrfaglige-temaer.referanse.grep-type | - |
| tilknyttede-tverrfaglige-temaer.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilknyttede-tverrfaglige-temaer.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilknyttede-tverrfaglige-temaer.referanse.id | - |
| tilknyttede-tverrfaglige-temaer.referanse.kode | - |
| tilknyttede-tverrfaglige-temaer.referanse.status | - |
| tilknyttede-tverrfaglige-temaer.referanse.tittel | - |
| tilknyttede-tverrfaglige-temaer.referanse.uri | tilknyttede-tverrfaglige-temaer |
| tilknyttede-tverrfaglige-temaer.referanse.url-data | - |
| tilknyttede-verb | - |
| tilknyttede-verb.kode | - |
| tilknyttede-verb.tittel | - |
| tilknyttede-verb.uri | tilknyttede-verb |
| tilknyttede-verb.url-data | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | [- *](#implicit) |
| tittel.tekst.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaalsett
<a name="kompetansemaalsett"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| benyttes-paa-aarstrinn | - |
| benyttes-paa-aarstrinn.grep-type | - |
| benyttes-paa-aarstrinn.gyldighet.gyldig-fra | [bNode](#bNode) |
| benyttes-paa-aarstrinn.gyldighet.gyldig-til | [bNode](#bNode) |
| benyttes-paa-aarstrinn.id | - |
| benyttes-paa-aarstrinn.kode | - |
| benyttes-paa-aarstrinn.status | - |
| benyttes-paa-aarstrinn.tittel | - |
| benyttes-paa-aarstrinn.uri | benyttes-paa-aarstrinn |
| benyttes-paa-aarstrinn.url-data | - |
| etter-aarstrinn | - |
| etter-aarstrinn.grep-type | - |
| etter-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| etter-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| etter-aarstrinn.id | - |
| etter-aarstrinn.kode | - |
| etter-aarstrinn.status | - |
| etter-aarstrinn.tittel | - |
| etter-aarstrinn.uri | etter-aarstrinn |
| etter-aarstrinn.url-data | - |
| etter-fag | - |
| etter-fag.grep-type | - |
| etter-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| etter-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| etter-fag.id | - |
| etter-fag.kode | - |
| etter-fag.status | - |
| etter-fag.tittel | - |
| etter-fag.uri | etter-fag |
| etter-fag.url-data | - |
| grep-type | grep-type |
| hovedomraader-i-kontekst-av-kompetansemaalsett | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.spraak | [- *](#implicit) |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.verdi | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.spraak | [- *](#implicit) |
| hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.verdi | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.kode | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.rekkefoelge | - |
| hovedomraader-i-kontekst-av-kompetansemaalsett.uri | hovedomraader-i-kontekst-av-kompetansemaalsett |
| hovedomraader-i-kontekst-av-kompetansemaalsett.url-data | - |
| id | id |
| kode | kode |
| kompetansemaal | - |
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
| kompetansemaal.tilhoerer-hovedomraade.uri | hovedomraader-i-kontekst-av-kompetansemaalsett |
| kompetansemaal.tilhoerer-hovedomraade.url-data | - |
| kompetansemaal.tittel | - |
| kompetansemaal.uri | kompetansemaal |
| kompetansemaal.url-data | - |
| maal-for-kompetansemaalene-overskrift | - |
| maal-for-kompetansemaalene-overskrift.spraak | [- *](#implicit) |
| maal-for-kompetansemaalene-overskrift.verdi | - |
| programfag | - |
| programfag.grep-type | - |
| programfag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| programfag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| programfag.id | - |
| programfag.kode | - |
| programfag.status | - |
| programfag.tittel | - |
| programfag.uri | programfag |
| programfag.url-data | - |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | tilhoerer-laereplan |
| tilhoerer-laereplan.url-data | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### kompetansemaalsett_lk20
<a name="kompetansemaalsett_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| benyttes-paa-aarstrinn | - |
| benyttes-paa-aarstrinn.grep-type | - |
| benyttes-paa-aarstrinn.gyldighet.gyldig-fra | [bNode](#bNode) |
| benyttes-paa-aarstrinn.gyldighet.gyldig-til | [bNode](#bNode) |
| benyttes-paa-aarstrinn.id | - |
| benyttes-paa-aarstrinn.kode | - |
| benyttes-paa-aarstrinn.status | - |
| benyttes-paa-aarstrinn.tittel | - |
| benyttes-paa-aarstrinn.uri | benyttes-paa-aarstrinn |
| benyttes-paa-aarstrinn.url-data | - |
| etter-aarstrinn | - |
| etter-aarstrinn.grep-type | - |
| etter-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| etter-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| etter-aarstrinn.id | - |
| etter-aarstrinn.kode | - |
| etter-aarstrinn.status | - |
| etter-aarstrinn.tittel | - |
| etter-aarstrinn.uri | etter-aarstrinn |
| etter-aarstrinn.url-data | - |
| etter-fag | - |
| etter-fag.grep-type | - |
| etter-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| etter-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| etter-fag.id | - |
| etter-fag.kode | - |
| etter-fag.status | - |
| etter-fag.tittel | - |
| etter-fag.uri | etter-fag |
| etter-fag.url-data | - |
| forklaring (IKKE BRUKT) | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kompetansemaal | - |
| kompetansemaal-ingress.forskrift | - |
| kompetansemaal-ingress.tekst | - |
| kompetansemaal-ingress.tekst.spraak | [- *](#implicit) |
| kompetansemaal-ingress.tekst.verdi | - |
| kompetansemaal-overskrift.forskrift | - |
| kompetansemaal-overskrift.tekst | - |
| kompetansemaal-overskrift.tekst.spraak | [- *](#implicit) |
| kompetansemaal-overskrift.tekst.verdi | - |
| kompetansemaal.grep-type | - |
| kompetansemaal.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| kompetansemaal.gyldighet.gyldig-til (IKKE BRUKT) | - |
| kompetansemaal.id | - |
| kompetansemaal.kode | - |
| kompetansemaal.status | - |
| kompetansemaal.tittel | - |
| kompetansemaal.uri | kompetansemaal |
| kompetansemaal.url-data | - |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| standpunktvurdering.beskrivelse | - |
| standpunktvurdering.beskrivelse.forskrift | - |
| standpunktvurdering.beskrivelse.tekst | - |
| standpunktvurdering.beskrivelse.tekst.spraak | [- *](#implicit) |
| standpunktvurdering.beskrivelse.tekst.verdi | standpunktvurdering |
| standpunktvurdering.forklaring (IKKE BRUKT) | - |
| standpunktvurdering.overskrift | - |
| standpunktvurdering.overskrift.forskrift | - |
| standpunktvurdering.overskrift.tekst | - |
| standpunktvurdering.overskrift.tekst.spraak | [- *](#implicit) |
| standpunktvurdering.overskrift.tekst.verdi | - |
| status | status |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | tilhoerer-laereplan |
| tilhoerer-laereplan.url-data | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | [- *](#implicit) |
| tittel.tekst.verdi | tittel |
| underveisvurdering.beskrivelse.forskrift | - |
| underveisvurdering.beskrivelse.tekst | - |
| underveisvurdering.beskrivelse.tekst.spraak | [- *](#implicit) |
| underveisvurdering.beskrivelse.tekst.verdi | underveisvurdering |
| underveisvurdering.forklaring | - |
| underveisvurdering.forklaring.spraak | [- *](#implicit) |
| underveisvurdering.forklaring.verdi | - |
| underveisvurdering.overskrift.forskrift | - |
| underveisvurdering.overskrift.tekst | - |
| underveisvurdering.overskrift.tekst.spraak | [- *](#implicit) |
| underveisvurdering.overskrift.tekst.verdi | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### laereplan
<a name="laereplan"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| erstatter | - |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | erstatter |
| erstatter.url-data | - |
| erstattes-av | - |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | erstattes-av |
| erstattes-av.url-data | - |
| fagtype | - |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | fagtype |
| fagtype.url-data | - |
| fastsettelsesinformasjon.fastsatt-dato | fastsatt-dato |
| fastsettelsesinformasjon.fastsatt-dato-overskrift | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.spraak | [- *](#implicit) |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.verdi | - |
| fastsettelsesinformasjon.fastsatt-spraak.grep-type | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.id | - |
| fastsettelsesinformasjon.fastsatt-spraak.kode | - |
| fastsettelsesinformasjon.fastsatt-spraak.status | - |
| fastsettelsesinformasjon.fastsatt-spraak.tittel | - |
| fastsettelsesinformasjon.fastsatt-spraak.uri | fastsatt-spraak |
| fastsettelsesinformasjon.fastsatt-spraak.url-data | - |
| fastsettelsesinformasjon.fastsettelsestekst | - |
| fastsettelsesinformasjon.fastsettelsestekst.spraak | [- *](#implicit) |
| fastsettelsesinformasjon.fastsettelsestekst.verdi | fastsettelsestekst |
| formaal-kapittel.overskrift | - |
| formaal-kapittel.overskrift.spraak | [- *](#implicit) |
| formaal-kapittel.overskrift.verdi | - |
| formaal-kapittel.tekst | - |
| formaal-kapittel.tekst.spraak | [- *](#implicit) |
| formaal-kapittel.tekst.verdi | formaal |
| grep-type | grep-type |
| grunnleggende-ferdigheter-kapittel.digitale.overskrift | - |
| grunnleggende-ferdigheter-kapittel.digitale.overskrift.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.digitale.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.digitale.tekst | - |
| grunnleggende-ferdigheter-kapittel.digitale.tekst.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.digitale.tekst.verdi | grunnleggende-ferdigheter-digitale |
| grunnleggende-ferdigheter-kapittel.fritekst | - |
| grunnleggende-ferdigheter-kapittel.fritekst.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.fritekst.verdi | grunnleggende-ferdigheter-fritekst |
| grunnleggende-ferdigheter-kapittel.innledning | - |
| grunnleggende-ferdigheter-kapittel.innledning.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.innledning.verdi | grunnleggende-ferdigheter-innledning |
| grunnleggende-ferdigheter-kapittel.lese.overskrift | - |
| grunnleggende-ferdigheter-kapittel.lese.overskrift.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.lese.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.lese.tekst | - |
| grunnleggende-ferdigheter-kapittel.lese.tekst.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.lese.tekst.verdi | grunnleggende-ferdigheter-lese |
| grunnleggende-ferdigheter-kapittel.muntlig.overskrift | - |
| grunnleggende-ferdigheter-kapittel.muntlig.overskrift.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.muntlig.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.muntlig.tekst | - |
| grunnleggende-ferdigheter-kapittel.muntlig.tekst.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.muntlig.tekst.verdi | grunnleggende-ferdigheter-muntlig |
| grunnleggende-ferdigheter-kapittel.overskrift | - |
| grunnleggende-ferdigheter-kapittel.overskrift.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.regne.overskrift | - |
| grunnleggende-ferdigheter-kapittel.regne.overskrift.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.regne.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.regne.tekst | - |
| grunnleggende-ferdigheter-kapittel.regne.tekst.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.regne.tekst.verdi | grunnleggende-ferdigheter-regne |
| grunnleggende-ferdigheter-kapittel.skriftlig.overskrift | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.overskrift.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.skriftlig.overskrift.verdi | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.tekst | - |
| grunnleggende-ferdigheter-kapittel.skriftlig.tekst.spraak | [- *](#implicit) |
| grunnleggende-ferdigheter-kapittel.skriftlig.tekst.verdi | grunnleggende-ferdigheter-skriftlig |
| gyldighetsperiode.gyldig-fra.dato | gyldig-fra |
| gyldighetsperiode.gyldig-fra.overskrift | - |
| gyldighetsperiode.gyldig-fra.overskrift.spraak | [- *](#implicit) |
| gyldighetsperiode.gyldig-fra.overskrift.verdi | - |
| gyldighetsperiode.gyldig-til.dato | gyldig-til |
| gyldighetsperiode.gyldig-til.overskrift | - |
| gyldighetsperiode.gyldig-til.overskrift.spraak | [- *](#implicit) |
| gyldighetsperiode.gyldig-til.overskrift.verdi | - |
| hovedomraade-kapittel | - |
| hovedomraade-kapittel.fritekst | - |
| hovedomraade-kapittel.fritekst.spraak | [- *](#implicit) |
| hovedomraade-kapittel.fritekst.verdi | hovedomraade-fritekst |
| hovedomraade-kapittel.hovedomraader | - |
| hovedomraade-kapittel.hovedomraader.beskrivelse | - |
| hovedomraade-kapittel.hovedomraader.beskrivelse.spraak | [- *](#implicit) |
| hovedomraade-kapittel.hovedomraader.beskrivelse.verdi | - |
| hovedomraade-kapittel.hovedomraader.grep-type | - |
| hovedomraade-kapittel.hovedomraader.id | - |
| hovedomraade-kapittel.hovedomraader.kode | - |
| hovedomraade-kapittel.hovedomraader.rekkefoelge | - |
| hovedomraade-kapittel.hovedomraader.tittel | - |
| hovedomraade-kapittel.hovedomraader.tittel.spraak | [- *](#implicit) |
| hovedomraade-kapittel.hovedomraader.tittel.verdi | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.beskrivelse | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.beskrivelse.spraak | [- *](#implicit) |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.beskrivelse.verdi | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.grep-type | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.id | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.kode | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.rekkefoelge | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.tittel | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.tittel.spraak | [- *](#implicit) |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.tittel.verdi | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.underliggende-hovedomraader (IKKE BRUKT) | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.uri | - |
| hovedomraade-kapittel.hovedomraader.underliggende-hovedomraader.url-data | - |
| hovedomraade-kapittel.hovedomraader.uri | hovedomraader |
| hovedomraade-kapittel.hovedomraader.url-data | - |
| hovedomraade-kapittel.innledning | - |
| hovedomraade-kapittel.innledning.spraak | [- *](#implicit) |
| hovedomraade-kapittel.innledning.verdi | hovedomraade-innledning |
| hovedomraade-kapittel.overskrift | - |
| hovedomraade-kapittel.overskrift.spraak | [- *](#implicit) |
| hovedomraade-kapittel.overskrift.verdi | - |
| id | id |
| kode | kode |
| kompetansemaal-kapittel.innledning | - |
| kompetansemaal-kapittel.innledning.spraak | [- *](#implicit) |
| kompetansemaal-kapittel.innledning.verdi | kompetansemaal-innledning |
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
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.spraak | [- *](#implicit) |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.beskrivelse.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel | - |
| kompetansemaal-kapittel.kompetansemaalsett.hovedomraader-i-kontekst-av-kompetansemaalsett.hovedomraadeverdier-under-kompetansemaalsett.tittel.spraak | [- *](#implicit) |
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
| kompetansemaal-kapittel.kompetansemaalsett.maal-for-kompetansemaalene-overskrift.spraak | [- *](#implicit) |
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
| kompetansemaal-kapittel.kompetansemaalsett.tittel.spraak | [- *](#implicit) |
| kompetansemaal-kapittel.kompetansemaalsett.tittel.verdi | - |
| kompetansemaal-kapittel.kompetansemaalsett.uri | kompetansemaalsett |
| kompetansemaal-kapittel.kompetansemaalsett.url-data | - |
| kompetansemaal-kapittel.overskrift | - |
| kompetansemaal-kapittel.overskrift.spraak | [- *](#implicit) |
| kompetansemaal-kapittel.overskrift.verdi | - |
| merkelapper | - |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | merkelapper |
| merkelapper.url-data | - |
| opplaeringsnivaa | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | opplaeringsnivaa |
| opplaeringsnivaa.url-data | - |
| programfag-kapittel | - |
| programfag-kapittel.overskrift | - |
| programfag-kapittel.overskrift.spraak | [- *](#implicit) |
| programfag-kapittel.overskrift.verdi | - |
| programfag-kapittel.programfag | - |
| programfag-kapittel.programfag.beskrivelse | - |
| programfag-kapittel.programfag.beskrivelse.spraak | [- *](#implicit) |
| programfag-kapittel.programfag.beskrivelse.verdi | - |
| programfag-kapittel.programfag.grep-type | - |
| programfag-kapittel.programfag.id | - |
| programfag-kapittel.programfag.kode | - |
| programfag-kapittel.programfag.rekkefoelge | - |
| programfag-kapittel.programfag.tittel | - |
| programfag-kapittel.programfag.tittel.spraak | [- *](#implicit) |
| programfag-kapittel.programfag.tittel.verdi | - |
| programfag-kapittel.programfag.underliggende-hovedomraader | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.beskrivelse | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.beskrivelse.spraak | [- *](#implicit) |
| programfag-kapittel.programfag.underliggende-hovedomraader.beskrivelse.verdi | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.grep-type | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.id | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.kode | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.rekkefoelge | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.tittel | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.tittel.spraak | [- *](#implicit) |
| programfag-kapittel.programfag.underliggende-hovedomraader.tittel.verdi | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.underliggende-hovedomraader (IKKE BRUKT) | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.uri | - |
| programfag-kapittel.programfag.underliggende-hovedomraader.url-data | - |
| programfag-kapittel.programfag.uri | programfag |
| programfag-kapittel.programfag.url-data | - |
| sist-endret | sist-endret |
| siste-eksamen | siste-eksamen |
| soekehjelp-navn-motsatt-maalform | soekehjelp-navn-motsatt-maalform |
| status | status |
| struktur-kapittel | - |
| struktur-kapittel.overskrift | - |
| struktur-kapittel.overskrift.spraak | [- *](#implicit) |
| struktur-kapittel.overskrift.verdi | - |
| struktur-kapittel.tekst | - |
| struktur-kapittel.tekst.spraak | [- *](#implicit) |
| struktur-kapittel.tekst.verdi | struktur |
| tilgjengelige-spraak | - |
| tilgjengelige-spraak.grep-type | - |
| tilgjengelige-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilgjengelige-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilgjengelige-spraak.id | - |
| tilgjengelige-spraak.kode | - |
| tilgjengelige-spraak.status | - |
| tilgjengelige-spraak.tittel | - |
| tilgjengelige-spraak.uri | tilgjengelige-spraak |
| tilgjengelige-spraak.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| timetall-kapittel | - |
| timetall-kapittel.overskrift | - |
| timetall-kapittel.overskrift.spraak | [- *](#implicit) |
| timetall-kapittel.overskrift.verdi | - |
| timetall-kapittel.tekst | - |
| timetall-kapittel.tekst.spraak | [- *](#implicit) |
| timetall-kapittel.tekst.verdi | timetall |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |
| vurdering-kapittel.overskrift | - |
| vurdering-kapittel.overskrift.spraak | [- *](#implicit) |
| vurdering-kapittel.overskrift.verdi | - |
| vurdering-kapittel.tekst | - |
| vurdering-kapittel.tekst.spraak | [- *](#implicit) |
| vurdering-kapittel.tekst.verdi | vurdering |

[Til listen over typer](#typer)

### laereplan_lk20
<a name="laereplan_lk20"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| erstatter | - |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | erstatter |
| erstatter.url-data | - |
| erstattes-av | - |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | erstattes-av |
| erstattes-av.url-data | - |
| fagtype | - |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | fagtype |
| fagtype.url-data | - |
| fastsettelsesinformasjon.fastsatt-dato | fastsatt-dato |
| fastsettelsesinformasjon.fastsatt-dato-overskrift | - |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.spraak | [- *](#implicit) |
| fastsettelsesinformasjon.fastsatt-dato-overskrift.verdi | - |
| fastsettelsesinformasjon.fastsatt-spraak.grep-type | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fastsettelsesinformasjon.fastsatt-spraak.id | - |
| fastsettelsesinformasjon.fastsatt-spraak.kode | - |
| fastsettelsesinformasjon.fastsatt-spraak.status | - |
| fastsettelsesinformasjon.fastsatt-spraak.tittel | - |
| fastsettelsesinformasjon.fastsatt-spraak.uri | fastsatt-spraak |
| fastsettelsesinformasjon.fastsatt-spraak.url-data | - |
| fastsettelsesinformasjon.fastsettelsestekst | - |
| fastsettelsesinformasjon.fastsettelsestekst.spraak | [- *](#implicit) |
| fastsettelsesinformasjon.fastsettelsestekst.verdi | fastsettelsestekst |
| grep-type | grep-type |
| gyldighetsperiode.gyldig-fra.dato | gyldig-fra |
| gyldighetsperiode.gyldig-fra.overskrift | - |
| gyldighetsperiode.gyldig-fra.overskrift.spraak | [- *](#implicit) |
| gyldighetsperiode.gyldig-fra.overskrift.verdi | - |
| gyldighetsperiode.gyldig-til.dato | gyldig-til |
| gyldighetsperiode.gyldig-til.overskrift | - |
| gyldighetsperiode.gyldig-til.overskrift.spraak | [- *](#implicit) |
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
| kompetansemaal-kapittel.kompetansemaalsett.uri | kompetansemaalsett |
| kompetansemaal-kapittel.kompetansemaalsett.url-data | - |
| kompetansemaal-kapittel.overskrift.forskrift | - |
| kompetansemaal-kapittel.overskrift.tekst | - |
| kompetansemaal-kapittel.overskrift.tekst.spraak | [- *](#implicit) |
| kompetansemaal-kapittel.overskrift.tekst.verdi | - |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| laereplanstruktur.grep-type | - |
| laereplanstruktur.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| laereplanstruktur.gyldighet.gyldig-til (IKKE BRUKT) | - |
| laereplanstruktur.id | - |
| laereplanstruktur.kode | - |
| laereplanstruktur.status | - |
| laereplanstruktur.tittel | - |
| laereplanstruktur.uri | laereplanstruktur |
| laereplanstruktur.url-data | - |
| merkelapper | - |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | - (finnes i REST for én plan, men kommer ikke med i JSON-LD/RDF) |
| merkelapper.gyldighet.gyldig-til (IKKE BRUKT) | - |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | merkelapper |
| merkelapper.url-data | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.forskrift | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.tekst | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.beskrivelse.tekst.verdi | fagets-relevans |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.forklaring | - |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.forklaring.spraak | [- *](#implicit) |
| om-faget-kapittel.fagets-relevans-og-verdier.fagets-relevans.forklaring.verdi | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.forskrift | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.tekst | - |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.fagets-relevans-og-verdier.overskrift.tekst.verdi | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.forskrift | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.tekst | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.beskrivelse.tekst.verdi | verdier-og-prinsipper |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.forklaring | - |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.forklaring.spraak | [- *](#implicit) |
| om-faget-kapittel.fagets-relevans-og-verdier.verdier-og-prinsipper.forklaring.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.forskrift | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.tekst | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.beskrivelse.tekst.verdi | - (se de fem neste) |
| - | grunnleggende-ferdigheter-digitale |
| - | grunnleggende-ferdigheter-lese |
| - | grunnleggende-ferdigheter-muntlig |
| - | grunnleggende-ferdigheter-regne |
| - | grunnleggende-ferdigheter-skrive |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.forklaring | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.forklaring.spraak | [- *](#implicit) |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.forklaring.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.forskrift | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.tekst | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.overskrift.tekst.verdi | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.grep-type | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.id | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.kode | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.status | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.tittel | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.uri | grunnleggende-ferdigheter |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.grunnleggende-ferdigheter.referanse.url-data | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.forskrift | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.tekst | - |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.grunnleggende-ferdigheter-i-faget.overskrift.tekst.verdi | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.grep-type | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.gyldighet.gyldig-til (IKKE BRUKT) | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.id | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.kode | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.status | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.tittel | - |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.uri | kjerneelementer |
| om-faget-kapittel.kjerneelementer-i-faget.kjerneelementer.url-data | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.forskrift | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.tekst | - |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.kjerneelementer-i-faget.overskrift.tekst.verdi | - |
| om-faget-kapittel.overskrift.forskrift | - |
| om-faget-kapittel.overskrift.tekst | - |
| om-faget-kapittel.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.overskrift.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.forskrift | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.tekst | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.overskrift.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.forskrift | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.tekst | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.beskrivelse.tekst.verdi | - (se de tre neste) |
| - | tverrfaglige-temaer-baerekraftig-utvikling |
| - | tverrfaglige-temaer-demokrati-og-medborgerskap |
| - | tverrfaglige-temaer-folkehelse-og-livsmestring |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.forklaring | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.forklaring.spraak | [- *](#implicit) |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.forklaring.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.forskrift | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.tekst | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.tekst.spraak | [- *](#implicit) |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.overskrift.tekst.verdi | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.grep-type | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.gyldighet.gyldig-til (IKKE BRUKT) | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.id | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.kode | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.status | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.tittel | - |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.uri | tverrfaglige-temaer |
| om-faget-kapittel.tverrfaglige-temaer-i-faget.tverrfaglige-temaer.referanse.url-data | - |
| opplaeringsnivaa | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | opplaeringsnivaa |
| opplaeringsnivaa.url-data | - |
| opprinnelige-planer | - |
| opprinnelige-planer.grep-type | - |
| opprinnelige-planer.id | - |
| opprinnelige-planer.kode | - |
| opprinnelige-planer.status | - |
| opprinnelige-planer.tittel | - |
| opprinnelige-planer.uri | opprinnelige-planer |
| opprinnelige-planer.url-data | - |
| ordforklaringer | - |
| ordforklaringer.grep-type | - |
| ordforklaringer.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| ordforklaringer.gyldighet.gyldig-til (IKKE BRUKT) | - |
| ordforklaringer.id | - |
| ordforklaringer.kode | - |
| ordforklaringer.status | - |
| ordforklaringer.tittel | - |
| ordforklaringer.uri | ordforklaringer |
| ordforklaringer.url-data | - |
| sist-endret | sist-endret |
| siste-eksamen | siste-eksamen |
| status | status |
| tilgjengelige-spraak | - |
| tilgjengelige-spraak.grep-type | - |
| tilgjengelige-spraak.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilgjengelige-spraak.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilgjengelige-spraak.id | - |
| tilgjengelige-spraak.kode | - |
| tilgjengelige-spraak.status | - |
| tilgjengelige-spraak.tittel | - |
| tilgjengelige-spraak.uri | tilgjengelige-spraak |
| tilgjengelige-spraak.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | [- *](#implicit) |
| tilleggsopplysninger.verdi | - |
| tittel.forskrift | - |
| tittel.tekst | - |
| tittel.tekst.spraak | [- *](#implicit) |
| tittel.tekst.verdi | tittel |
| uri | uri |
| url-data | url-data |
| vurderingsordning-kapittel (IKKE BRUKT, alltid null) | - |
| vurderingsordninger-kapittel.overskrift.forskrift | - |
| vurderingsordninger-kapittel.overskrift.tekst | - |
| vurderingsordninger-kapittel.overskrift.tekst.spraak | [- *](#implicit) |
| vurderingsordninger-kapittel.overskrift.tekst.verdi | - |
| vurderingsordninger-kapittel.vurderingsordninger | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.forskrift | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.tekst | - |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.tekst.spraak | [- *](#implicit) |
| vurderingsordninger-kapittel.vurderingsordninger.beskrivelse.tekst.verdi | - (se de seks neste) |
| - | vurderingsordning-eksamen-deltaker |
| - | vurderingsordning-eksamen-elev |
| - | vurderingsordning-eksamen-privatist |
| - | vurderingsordning-modulvurdering |
| - | vurderingsordning-sluttvurdering |
| - | vurderingsordning-standpunkt |
| vurderingsordninger-kapittel.vurderingsordninger.forklaring (IKKE BRUKT) | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.forskrift | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.tekst | - |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.tekst.spraak | [- *](#implicit) |
| vurderingsordninger-kapittel.vurderingsordninger.overskrift.tekst.verdi | - |

[Til listen over typer](#typer)

### laereplanstruktur
<a name="laereplanstruktur"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### loepstype
<a name="loepstype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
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
| gyldig-fra | gyldig-fra |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kan-knyttes-til-fag | kan-knyttes-til-fag |
| kan-knyttes-til-laereplan | kan-knyttes-til-laereplan |
| kan-knyttes-til-programomraade | kan-knyttes-til-programomraade |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tilknyttede-fag | - |
| tilknyttede-fag.grep-type | - |
| tilknyttede-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| tilknyttede-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| tilknyttede-fag.id | - |
| tilknyttede-fag.kode | - |
| tilknyttede-fag.status | - |
| tilknyttede-fag.tittel | - |
| tilknyttede-fag.uri | tilknyttede-fag |
| tilknyttede-fag.url-data | - |
| tilknyttede-laereplaner | - |
| tilknyttede-laereplaner.grep-type | - |
| tilknyttede-laereplaner.gyldighet.gyldig-fra | [bNode](#bNode) |
| tilknyttede-laereplaner.gyldighet.gyldig-til | [bNode](#bNode) |
| tilknyttede-laereplaner.id | - |
| tilknyttede-laereplaner.kode | - |
| tilknyttede-laereplaner.status | - |
| tilknyttede-laereplaner.tittel | - |
| tilknyttede-laereplaner.uri | tilknyttede-laereplaner |
| tilknyttede-laereplaner.url-data | - |
| tilknyttede-programomraader | - |
| tilknyttede-programomraader.grep-type | - |
| tilknyttede-programomraader.gyldighet.gyldig-fra | [bNode](#bNode) |
| tilknyttede-programomraader.gyldighet.gyldig-til | [bNode](#bNode) |
| tilknyttede-programomraader.id | - |
| tilknyttede-programomraader.kode | - |
| tilknyttede-programomraader.status | - |
| tilknyttede-programomraader.tittel | - |
| tilknyttede-programomraader.uri | tilknyttede-programomraader |
| tilknyttede-programomraader.url-data | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### merknad
<a name="merknad"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| dokumenttype | - |
| dokumenttype.beskrivelse | - |
| dokumenttype.beskrivelse.spraak | [- *](#implicit) |
| dokumenttype.beskrivelse.verdi | - |
| dokumenttype.grep-type | - |
| dokumenttype.uri | dokumenttype |
| dokumenttype.url-data | - |
| grep-type | grep-type |
| gyldighetsperiode.gyldig-fra.dato | gyldig-fra |
| gyldighetsperiode.gyldig-fra.overskrift | - |
| gyldighetsperiode.gyldig-fra.overskrift.spraak | [- *](#implicit) |
| gyldighetsperiode.gyldig-fra.overskrift.verdi | - |
| gyldighetsperiode.gyldig-til.dato | gyldig-til |
| gyldighetsperiode.gyldig-til.overskrift | - |
| gyldighetsperiode.gyldig-til.overskrift.spraak | [- *](#implicit) |
| gyldighetsperiode.gyldig-til.overskrift.verdi | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| krav-om-vedlegg | krav-om-vedlegg |
| merknad-bruksomraade | merknad-bruksomraade |
| merknads-type.beskrivelse | - |
| merknads-type.beskrivelse.spraak | [- *](#implicit) |
| merknads-type.beskrivelse.verdi | - |
| merknads-type.grep-type | - |
| merknads-type.uri | merknads-type |
| merknads-type.url-data | - |
| opplaeringsnivaa | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | opplaeringsnivaa |
| opplaeringsnivaa.url-data | - |
| relaterte-aarstrinn | - |
| relaterte-aarstrinn.grep-type | - |
| relaterte-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| relaterte-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| relaterte-aarstrinn.id | - |
| relaterte-aarstrinn.kode | - |
| relaterte-aarstrinn.status | - |
| relaterte-aarstrinn.tittel | - |
| relaterte-aarstrinn.uri | relaterte-aarstrinn |
| relaterte-aarstrinn.url-data | - |
| relaterte-fag | - |
| relaterte-fag.grep-type | - |
| relaterte-fag.gyldighet.gyldig-fra | [bNode](#bNode) |
| relaterte-fag.gyldighet.gyldig-til | [bNode](#bNode) |
| relaterte-fag.id | - |
| relaterte-fag.kode | - |
| relaterte-fag.status | - |
| relaterte-fag.tittel | - |
| relaterte-fag.uri | relaterte-fag |
| relaterte-fag.url-data | - |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### merknadstype
<a name="merknadstype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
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
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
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
| bygger-paa-fag | - |
| bygger-paa-fag.grep-type | - |
| bygger-paa-fag.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| bygger-paa-fag.gyldighet.gyldig-til (IKKE BRUKT) | - |
| bygger-paa-fag.id | - |
| bygger-paa-fag.kode | - |
| bygger-paa-fag.status | - |
| bygger-paa-fag.tittel | - |
| bygger-paa-fag.uri | bygger-paa-fag |
| bygger-paa-fag.url-data | - |
| erstatter | - |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | erstatter |
| erstatter.url-data | - |
| erstattes-av | - |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | erstattes-av |
| erstattes-av.url-data | - |
| fagkode-referanser | - |
| fagkode-referanser.grep-type | - |
| fagkode-referanser.gyldighet.gyldig-fra | [bNode](#bNode) |
| fagkode-referanser.gyldighet.gyldig-til | [bNode](#bNode) |
| fagkode-referanser.id | - |
| fagkode-referanser.kode | - |
| fagkode-referanser.status | - |
| fagkode-referanser.tittel | - |
| fagkode-referanser.uri | fagkode-referanser |
| fagkode-referanser.url-data | - |
| fagomraade-referanser | - |
| fagomraade-referanser.grep-type | - |
| fagomraade-referanser.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagomraade-referanser.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagomraade-referanser.id | - |
| fagomraade-referanser.kode | - |
| fagomraade-referanser.status | - |
| fagomraade-referanser.tittel | - |
| fagomraade-referanser.uri | fagomraade-referanser |
| fagomraade-referanser.url-data | - |
| fagtype.grep-type | - |
| fagtype.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fagtype.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fagtype.id | - |
| fagtype.kode | - |
| fagtype.status | - |
| fagtype.tittel | - |
| fagtype.uri | fagtype |
| fagtype.url-data | - |
| for-aarstrinn | - |
| for-aarstrinn.grep-type | - |
| for-aarstrinn.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| for-aarstrinn.gyldighet.gyldig-til (IKKE BRUKT) | - |
| for-aarstrinn.id | - |
| for-aarstrinn.kode | - |
| for-aarstrinn.status | - |
| for-aarstrinn.tittel | - |
| for-aarstrinn.uri | for-aarstrinn |
| for-aarstrinn.url-data | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.grep-type | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.gyldighet.gyldig-til (IKKE BRUKT) | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.id | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.kode | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.status | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.tittel | - |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.uri | fortsetter-opplaering-i-samme-kompetansemaalsett-som |
| fortsetter-opplaering-i-samme-kompetansemaalsett-som.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| laereplan-referanse | - |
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
| laereplan-referanse.tilhoerende-kompetansemaalsett.uri | tilhoerende-kompetansemaalsett |
| laereplan-referanse.tilhoerende-kompetansemaalsett.url-data | - |
| laereplan-referanse.tittel | - |
| laereplan-referanse.uri | laereplan-referanse |
| laereplan-referanse.url-data | - |
| merkelapper | - |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | merkelapper |
| merkelapper.url-data | - |
| opplaeringsnivaa.grep-type | - |
| opplaeringsnivaa.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| opplaeringsnivaa.gyldighet.gyldig-til (IKKE BRUKT) | - |
| opplaeringsnivaa.id | - |
| opplaeringsnivaa.kode | - |
| opplaeringsnivaa.status | - |
| opplaeringsnivaa.tittel | - |
| opplaeringsnivaa.uri | opplaeringsnivaa |
| opplaeringsnivaa.url-data | - |
| programomraader-referanse | - |
| programomraader-referanse.grep-type | - |
| programomraader-referanse.gyldighet.gyldig-fra | [bNode](#bNode) |
| programomraader-referanse.gyldighet.gyldig-til | [bNode](#bNode) |
| programomraader-referanse.id | - |
| programomraader-referanse.kode | - |
| programomraader-referanse.status | - |
| programomraader-referanse.tittel | - |
| programomraader-referanse.uri | programomraader-referanse |
| programomraader-referanse.url-data | - |
| sist-endret | sist-endret |
| status | status |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | [- *](#implicit) |
| tilleggsopplysninger.verdi | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### opplaeringsnivaa
<a name="opplaeringsnivaa"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### opplaeringssted
<a name="opplaeringssted"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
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
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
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
| tilhoerer-laereplan.uri | tilhoerer-laereplan |
| tilhoerer-laereplan.url-data | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### programfag
<a name="programfag"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| grep-type | grep-type |
| id | id |
| kode | kode |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| underliggende-hovedomraader | - |
| underliggende-hovedomraader.grep-type | - |
| underliggende-hovedomraader.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| underliggende-hovedomraader.gyldighet.gyldig-til (IKKE BRUKT) | - |
| underliggende-hovedomraader.id | - |
| underliggende-hovedomraader.kode | - |
| underliggende-hovedomraader.rekkefoelge | - |
| underliggende-hovedomraader.status | - |
| underliggende-hovedomraader.tittel | - |
| underliggende-hovedomraader.uri | underliggende-hovedomraader |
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
| aarstrinn.uri | aarstrinn |
| aarstrinn.url-data | - |
| bygger-paa-programomraade | - |
| bygger-paa-programomraade.grep-type | - |
| bygger-paa-programomraade.gyldighet.gyldig-fra | [bNode](#bNode) |
| bygger-paa-programomraade.gyldighet.gyldig-til | [bNode](#bNode) |
| bygger-paa-programomraade.id | - |
| bygger-paa-programomraade.kode | - |
| bygger-paa-programomraade.loepstype | - |
| bygger-paa-programomraade.loepstype.beskrivelse | - |
| bygger-paa-programomraade.loepstype.beskrivelse.spraak | [- *](#implicit) |
| bygger-paa-programomraade.loepstype.beskrivelse.verdi | - |
| bygger-paa-programomraade.loepstype.grep-type | - |
| bygger-paa-programomraade.loepstype.uri | loepstype-kryssloep |
| bygger-paa-programomraade.loepstype.url-data | - |
| bygger-paa-programomraade.status | - |
| bygger-paa-programomraade.tittel | - |
| bygger-paa-programomraade.uri | bygger-paa-programomraade |
| bygger-paa-programomraade.url-data | - |
| erstatter | - |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | erstatter |
| erstatter.url-data | - |
| erstattes-av | - |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | erstattes-av |
| erstattes-av.url-data | - |
| foerste-semester.beskrivelse | - |
| foerste-semester.beskrivelse.spraak | [- *](#implicit) |
| foerste-semester.beskrivelse.verdi | - |
| foerste-semester.grep-type | - |
| foerste-semester.uri | foerste-semester |
| foerste-semester.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| landsdekkende-linje | landsdekkende-linje |
| landslinje | landslinje |
| merkelapper | - |
| merkelapper.grep-type | - |
| merkelapper.gyldighet.gyldig-fra | [bNode](#bNode) |
| merkelapper.gyldighet.gyldig-til | [bNode](#bNode) |
| merkelapper.id | - |
| merkelapper.kode | - |
| merkelapper.status | - |
| merkelapper.tittel | - |
| merkelapper.uri | merkelapper |
| merkelapper.url-data | - |
| opplaeringssted | - |
| opplaeringssted.beskrivelse | - |
| opplaeringssted.beskrivelse.spraak | [- *](#implicit) |
| opplaeringssted.beskrivelse.verdi | - |
| opplaeringssted.grep-type | - |
| opplaeringssted.uri | opplaeringssted |
| opplaeringssted.url-data | - |
| opplaeringstid | opplaeringstid |
| programomraade-type.beskrivelse | - |
| programomraade-type.beskrivelse.spraak | [- *](#implicit) |
| programomraade-type.beskrivelse.verdi | - |
| programomraade-type.grep-type | - |
| programomraade-type.uri | programomraade-type |
| programomraade-type.url-data | - |
| sist-endret | sist-endret |
| siste-semester | - |
| siste-semester.beskrivelse | - |
| siste-semester.beskrivelse.spraak | [- *](#implicit) |
| siste-semester.beskrivelse.verdi | - |
| siste-semester.grep-type | - |
| siste-semester.uri | siste-semester |
| siste-semester.url-data | - |
| sluttkompetanse | - |
| sluttkompetanse.beskrivelse | - |
| sluttkompetanse.beskrivelse.spraak | [- *](#implicit) |
| sluttkompetanse.beskrivelse.verdi | - |
| sluttkompetanse.grep-type | - |
| sluttkompetanse.uri | sluttkompetanse |
| sluttkompetanse.url-data | - |
| status | status |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | [- *](#implicit) |
| tilleggsopplysninger.verdi | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |
| utdanningsprogram-referanse | - |
| utdanningsprogram-referanse.grep-type | - |
| utdanningsprogram-referanse.gyldighet.gyldig-fra | [bNode](#bNode) |
| utdanningsprogram-referanse.gyldighet.gyldig-til | [bNode](#bNode) |
| utdanningsprogram-referanse.id | - |
| utdanningsprogram-referanse.kode | - |
| utdanningsprogram-referanse.status | - |
| utdanningsprogram-referanse.tittel | - |
| utdanningsprogram-referanse.uri | utdanningsprogram-referanse |
| utdanningsprogram-referanse.url-data | - |
| verdiskapingstid | verdiskapingstid |
| yrkestittel | yrkestittel |
| yrkestittel.spraak | [- *](#implicit) |
| yrkestittel.verdi | - |

[Til listen over typer](#typer)

### programomraadetype
<a name="programomraadetype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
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
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### sensur
<a name="sensur"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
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
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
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
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### spraaknivaa
<a name="spraaknivaa"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| cefr | cefr |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### status
<a name="status"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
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
| tidligere-navn-for.uri | tidligere-navn-for |
| tidligere-navn-for.url-data | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### trekkordning
<a name="trekkordning"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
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
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### utdanningsprogram
<a name="utdanningsprogram"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| erstatter | - |
| erstatter.grep-type | - |
| erstatter.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstatter.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstatter.id | - |
| erstatter.kode | - |
| erstatter.status | - |
| erstatter.tittel | - |
| erstatter.uri | erstatter |
| erstatter.url-data | - |
| erstattes-av | - |
| erstattes-av.grep-type | - |
| erstattes-av.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| erstattes-av.gyldighet.gyldig-til (IKKE BRUKT) | - |
| erstattes-av.id | - |
| erstattes-av.kode | - |
| erstattes-av.status | - |
| erstattes-av.tittel | - |
| erstattes-av.uri | erstattes-av |
| erstattes-av.url-data | - |
| foerste-semester.beskrivelse | - |
| foerste-semester.beskrivelse.spraak | [- *](#implicit) |
| foerste-semester.beskrivelse.verdi | - |
| foerste-semester.grep-type | - |
| foerste-semester.uri | foerste-semester |
| foerste-semester.url-data | - |
| grep-type | grep-type |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
| sist-endret | sist-endret |
| siste-semester | - |
| siste-semester.beskrivelse | - |
| siste-semester.beskrivelse.spraak | [- *](#implicit) |
| siste-semester.beskrivelse.verdi | - |
| siste-semester.grep-type | - |
| siste-semester.uri | siste-semester |
| siste-semester.url-data | - |
| status | status |
| tidligere-navn | - |
| tidligere-navn.gyldighet.gyldig-fra | [bNode](#bNode) |
| tidligere-navn.gyldighet.gyldig-til | [bNode](#bNode) |
| tidligere-navn.kode | - |
| tidligere-navn.uri | tidligere-navn |
| tidligere-navn.url-data | - |
| tilleggsopplysninger | tilleggsopplysninger |
| tilleggsopplysninger.spraak | [- *](#implicit) |
| tilleggsopplysninger.verdi | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| type-utdanningsprogram.beskrivelse | - |
| type-utdanningsprogram.beskrivelse.spraak | [- *](#implicit) |
| type-utdanningsprogram.beskrivelse.verdi | - |
| type-utdanningsprogram.grep-type | - |
| type-utdanningsprogram.uri | type-utdanningsprogram |
| type-utdanningsprogram.url-data | - |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

### utdanningsprogramtype
<a name="utdanningsprogramtype"></a>

| REST (JSON) | JSON-LD (SPARQL) |
| ------------ | ----------------- |
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| grep-type | grep-type |
| gyldig-fra (IKKE BRUKT) | - |
| gyldig-til (IKKE BRUKT) | - |
| id | id |
| kode | kode |
| kortform | - |
| kortform.spraak | [- *](#implicit) |
| kortform.verdi | kortform |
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
| beskrivelse | - |
| beskrivelse.spraak | [- *](#implicit) |
| beskrivelse.verdi | beskrivelse |
| globalt-verb | globalt-verb |
| grep-type | grep-type |
| id | id |
| kode | kode |
| rekkefoelge | rekkefoelge |
| sist-endret | sist-endret |
| status | status |
| tilhoerer-laereplan | - |
| tilhoerer-laereplan.grep-type | - |
| tilhoerer-laereplan.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tilhoerer-laereplan.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tilhoerer-laereplan.id | - |
| tilhoerer-laereplan.kode | - |
| tilhoerer-laereplan.status | - |
| tilhoerer-laereplan.tittel | - |
| tilhoerer-laereplan.uri | tilhoerer-laereplan |
| tilhoerer-laereplan.url-data | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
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
| tillatte-uttrykk | - |
| tillatte-uttrykk.grep-type | - |
| tillatte-uttrykk.gyldighet.gyldig-fra (IKKE BRUKT) | - |
| tillatte-uttrykk.gyldighet.gyldig-til (IKKE BRUKT) | - |
| tillatte-uttrykk.id | - |
| tillatte-uttrykk.kode | - |
| tillatte-uttrykk.status | - |
| tillatte-uttrykk.tittel | - |
| tillatte-uttrykk.uri | tillatte-uttrykk |
| tillatte-uttrykk.url-data | - |
| tittel | - |
| tittel.spraak | [- *](#implicit) |
| tittel.verdi | tittel |
| uri | uri |
| url-data | url-data |

[Til listen over typer](#typer)

<a name='toppen'></a>

