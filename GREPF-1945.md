> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
> 
> [Se den samme saken, men tilpasset SPARQL-miljøet (RDF)](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/GraphDB-1.9.0)
>
> NB: Det kan forekomme endringer i detaljer fram til vi får en release-dato. Dette er ment som en skisse for det vi har planlagt for releasen.

---
Releasen GREPF-1945 (nummer ikke tildelt ennå) (dato ikke satt), inneholder følgende saker:<br>
* ["Typing" av en rekke objekter som ikke er typer i dag](#typing-av-en-rekke-objekter-som-ikke-er-typer-i-dag)
* ["URI-oppslag" på forekomster av de nye typene](#uri-oppslag-p%C3%A5-forekomster-av-de-nye-typene)


# "Typing" av en rekke objekter som ikke er typer i dag

Internt i Grep – eller under panseret om du vil – har vi en del objekter som ikke er definert som typer i databasen, men som inneholder det vi kaller "hjelpedata" som kan brukes av typer rundt omkring i Grep. Forekomster av disse kan ikke listes opp for seg selv, men forekommer bare i f.eks. json-objekter for ulike typer. Ta for eksempel programområdet [NAAGR3----](https://data.udir.no/kl06/v201906/programomraader/NAAGR3----) og dens egenskap "sluttkompetanse". Det ser slik ut i dag:
```json
"sluttkompetanse": [
    {
      "beskrivelse": [
        {
          "spraak": "default",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nob",
          "verdi": "Fagbrev"
        }
      ],
      "uri": "http://psi.udir.no/kl06/sluttkompetanse_fagbrev",
      "grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse"
    }
  ],
```
Her ser vi at det "proklameres" at sluttkompetanse er av ```"grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse"```, men vi finner ingen egenskap ```"url-data"``` som gjør at vi kan slå opp ```"https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_fagbrev"``` som vi kunne forventet av grep-typer. Og her i SPARQL kan vi heller ikke slå opp ```"uri": "http://psi.udir.no/kl06/sluttkompetanse_fagbrev"``` for å få fram 
```"tittel"``` eller de andre egenskapene vi ser i json-objektet ovenfor.

Derfor har vi nå gjort disse elementene til typer som vi kan slå opp på samme måten som andre grep-typer vi finner i Grep. Skissen nedenfor illustrerer hvordan dette vil kunne se ut - og i dette tilfellet for "sluttkompetanse":
```json
{
    "id": "[en id, gitt av systemet]",
    "kode" : "sluttkompetanse_fagbrev",
    "uri": "http://psi.udir.no/kl06/sluttkompetanse_fagbrev",
    "url-data": "https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_fagbrev",
    "grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse",
    "beskrivelse": [
        {
          "spraak": "default",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nob",
          "verdi": "Fagbrev"
        }
    ],
    "kortform": [
        {
          "spraak": "default",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nno",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nob",
          "verdi": "Fagbrev"
        }
    ],
    "gyldig-fra": "",
    "gyldig-til": "",
    "sist-endret": "",
    "rekkefoelge": 3
} 
```

Dette gjelder (og lista fungerer som innholdsfortegnelse):
* [dokumenttype](#dokumenttype)
* [loepstype](#loepstype)
* [merknadstype](#merknadstype)
* [oppgave](#oppgave)
* [opplaeringssted](#opplaeringssted)
* [programomraadetype](#programomraadetype)
* [sensur](#sensur)
* [sluttkompetanse](#sluttkompetanse)
* [utdanningsprogramtype](#utdanningsprogramtype)


## Testkriterier (etter release)
### dokumenttype
<!-- GREPF-1960 -->
### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/dokumenttype<br>
Så skal jeg kunne se et array av (de to) dokumenttypene, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_vitnemaal<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.


### loepstype
<!-- GREPF-1961 -->
### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/loepstype<br>
Så skal jeg kunne se et array av den ene forekomsten der egenskaper og verdier er i tråd med skissen i beskrivelsen over.
### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data",  https://data.udir.no/kl06/v201906/loepstype/loepstype_kryssloep<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### merknadstype
<!-- GREPF-1962 -->
### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/merknadstype<br>
Så skal jeg kunne se et array av (de to) merknadstypene, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
#### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### oppgave
<!-- GREPF-1963 -->
### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/oppgave<br>
Så skal jeg kunne se et array av (de to) oppgavene), der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/oppgave/oppgave_sental<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### opplaeringssted
<!-- GREPF-1964 -->
#### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/opplaeringssted<br>
Så skal jeg kunne se et array av (de to) forekomsteme, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/opplaeringssted/opplaeringssted_skole<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### programomraadetype
<!-- GREPF-1965 -->
#### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/programomraadetype<br>
Så skal jeg kunne se et array av (de to) forekomstene, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
#### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks. https://data.udir.no/kl06/v201906/programomraadetype/programomraadetype_skole<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### sensur
<!-- GREPF-1966 -->
#### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/sensur<br>
Så skal jeg kunne se et array av (de to) forekomstene, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
#### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/sensur/sensur_lokal<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### sluttkompetanse
<!-- GREPF-1967 -->
#### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/sluttkompetanse<br>
Så skal jeg kunne se et array av (de to) forekomsteme, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
#### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_fagbrev<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.

### utdanningsprogramtype
<!-- GREPF-1968 -->
#### AK.1 - listevisning json
Gitt at jeg slår opp https://data.udir.no/kl06/v201906/utdanningsprogramtype<br>
Så skal jeg kunne se et array av (de to) forekomstene, der hver forekomst har egenskaper og verdier i tråd med skissen i beskrivelsen over.
#### AK.2 - detaljvisning json
Gitt AK.1,<br>
Når jeg klikker på verdien for "url-data", f.eks https://data.udir.no/kl06/v201906/utdanningsprogramtype/utdanningsprogramtype_yrkesfaglig<br>
Så skal jeg kunne finne egenskaper og verdier i tråd med skissen i beskrivelsen over.


# "URI-oppslag" på forekomster av de nye typene
Det er allerede slik at vi kan slå opp URL-er som er verdier for egenskapen "uri". Se for eksempel https://psi.udir.no/kl06/NOR01-06 som gir:<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-1945_1.png)<br>
Denne siden er også tilgjengelig som json: https://psi.udir.no/kl06/NOR01-06.json som gir<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-1945_2.png)<br>

Denne oppgaven sørger for at vi kan gjøre det samme med de nye typene som er beskrevet over. Dette kan testes ved å for eksempel slå opp 
* https://psi.udir.no/kl06/spraaknivaa_i og 
* https://psi.udir.no/kl06/spraaknivaa_i.json

etter release.

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> [See the same case, adapted to the SPARQL environment (RDF)](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/GraphDB-1.9.0) (in Norwegian)
>
> NB: Details may change until we have a release date. This is meant as a sketch of what we have planned for the release.

The release GREPF-1945 (number not yet assigned) (date not set) contains the following cases:<br>
* ["Typing" of a number of objects that are not types today](#typing-of-a-number-of-objects-that-are-not-types-today)
* ["URI lookup" on instances of the new types](#uri-lookup-on-instances-of-the-new-types)


# "Typing" of a number of objects that are not types today

Internally in Grep – or under the bonnet, if you like – we have a number of objects that are not defined as types in the database, but contain what we call "helper data" that can be used by types around Grep. Instances of these cannot be listed on their own, but only occur in, for example, json objects for various types. Take for example the programme area [NAAGR3----](https://data.udir.no/kl06/v201906/programomraader/NAAGR3----) and its property "sluttkompetanse". This is what it looks like today:
```json
"sluttkompetanse": [
    {
      "beskrivelse": [
        {
          "spraak": "default",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nob",
          "verdi": "Fagbrev"
        }
      ],
      "uri": "http://psi.udir.no/kl06/sluttkompetanse_fagbrev",
      "grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse"
    }
  ],
```
Here we see that sluttkompetanse is "proclaimed" to be of ```"grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse"```, but we find no property ```"url-data"``` that lets us look up ```"https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_fagbrev"```, as we would expect of grep-types. And in SPARQL we cannot look up ```"uri": "http://psi.udir.no/kl06/sluttkompetanse_fagbrev"``` either, to get ```"tittel"``` or the other properties we see in the json object above.

We have therefore now made these elements into types that we can look up in the same way as other grep-types in Grep. The sketch below illustrates what this could look like, in this case for "sluttkompetanse":
```json
{
    "id": "[an id, given by the system]",
    "kode" : "sluttkompetanse_fagbrev",
    "uri": "http://psi.udir.no/kl06/sluttkompetanse_fagbrev",
    "url-data": "https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_fagbrev",
    "grep-type": "http://psi.udir.no/ontologi/kl06/sluttkompetanse",
    "beskrivelse": [
        {
          "spraak": "default",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nob",
          "verdi": "Fagbrev"
        }
    ],
    "kortform": [
        {
          "spraak": "default",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nno",
          "verdi": "Fagbrev"
        },
        {
          "spraak": "nob",
          "verdi": "Fagbrev"
        }
    ],
    "gyldig-fra": "",
    "gyldig-til": "",
    "sist-endret": "",
    "rekkefoelge": 3
} 
```

This applies to (and the list works as a table of contents):
* [dokumenttype](#dokumenttype-1)
* [loepstype](#loepstype-1)
* [merknadstype](#merknadstype-1)
* [oppgave](#oppgave-1)
* [opplaeringssted](#opplaeringssted-1)
* [programomraadetype](#programomraadetype-1)
* [sensur](#sensur-1)
* [sluttkompetanse](#sluttkompetanse-1)
* [utdanningsprogramtype](#utdanningsprogramtype-1)


## Test criteria (after release)
### dokumenttype
### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/dokumenttype<br>
Then I should be able to see an array of the (two) document types, where each instance has properties and values in line with the sketch in the description above.
### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/dokumenttype/dokumenttype_vitnemaal<br>
Then I should be able to find properties and values in line with the sketch in the description above.


### loepstype
### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/loepstype<br>
Then I should be able to see an array of the one instance, where the properties and values are in line with the sketch in the description above.
### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", https://data.udir.no/kl06/v201906/loepstype/loepstype_kryssloep<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### merknadstype
### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/merknadstype<br>
Then I should be able to see an array of the (two) note types, where each instance has properties and values in line with the sketch in the description above.
#### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### oppgave
### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/oppgave<br>
Then I should be able to see an array of the (two) examination tasks, where each instance has properties and values in line with the sketch in the description above.
### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/oppgave/oppgave_sental<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### opplaeringssted
#### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/opplaeringssted<br>
Then I should be able to see an array of the (two) instances, where each instance has properties and values in line with the sketch in the description above.
### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/opplaeringssted/opplaeringssted_skole<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### programomraadetype
#### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/programomraadetype<br>
Then I should be able to see an array of the (two) instances, where each instance has properties and values in line with the sketch in the description above.
#### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/programomraadetype/programomraadetype_skole<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### sensur
#### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/sensur<br>
Then I should be able to see an array of the (two) instances, where each instance has properties and values in line with the sketch in the description above.
#### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/sensur/sensur_lokal<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### sluttkompetanse
#### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/sluttkompetanse<br>
Then I should be able to see an array of the (two) instances, where each instance has properties and values in line with the sketch in the description above.
#### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/sluttkompetanse/sluttkompetanse_fagbrev<br>
Then I should be able to find properties and values in line with the sketch in the description above.

### utdanningsprogramtype
#### AC 1 - list view json
Given that I look up https://data.udir.no/kl06/v201906/utdanningsprogramtype<br>
Then I should be able to see an array of the (two) instances, where each instance has properties and values in line with the sketch in the description above.
#### AC 2 - detailed view json
Given AC 1,<br>
When I click on the value of "url-data", e.g. https://data.udir.no/kl06/v201906/utdanningsprogramtype/utdanningsprogramtype_yrkesfaglig<br>
Then I should be able to find properties and values in line with the sketch in the description above.


# "URI lookup" on instances of the new types
It is already possible to look up URLs that are values of the property "uri". See for example https://psi.udir.no/kl06/NOR01-06, which gives:<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-1945_1.png)<br>
This page is also available as json: https://psi.udir.no/kl06/NOR01-06.json, which gives<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-1945_2.png)<br>

This task makes sure that we can do the same with the new types described above. This can be tested by looking up, for example,
* https://psi.udir.no/kl06/spraaknivaa_i and
* https://psi.udir.no/kl06/spraaknivaa_i.json

after the release.
