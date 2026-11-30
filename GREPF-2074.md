> - Denne siden er en del av [[videreutvikling]]<br>
> - For English, see [the English version below](#english)<br>
> - Det kan ta noe tid fra egenskapen 'tillatte-uttrykk' er synlig i json, til de får verdier (redaksjonelle krefter må legge inn data).<br>


---
Vår referanse: GREPF-2074, release-dato: 2023.09.28

# Kobling, vurderingsuttrykk mot karakter, kalt "tillatte-uttrykk" i KL06

## Bakgrunn
Vi kan starte med å se på et gitt vurderingsuttrykk, f.eks. "vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt", med tittelen "Bestått meget godt/Bestått/Ikke bestått". Her ser vi i prosa at det er en kobling til tre ulike karakterer:
- bestått
- bestått meget godt
- ikke bestått

Oppgaven som er beskrevet nedenfor handler om at disse vurderingsordningene skal kunne kobles direkte opp mot de tilhørende karakterene.

## Brukerhistorie 
Som konsument av data fra KL06, skal jeg kunne se hvilke typer vurderingsuttrykk som kan benyttes til dokumentasjon av en gitt fagkode.

## Løsningsbeskrivelse
Når vi står på et 'vurderingsuttrykk', så skal vi kunne angi hvilke(n) karakter(er) (grep-typen "karakter") som er lovlige å benytte. 
Det må også være mulig å angi gyldig til/fra på hver kobling, for å støtte der bestemmelser om føring/dokumentasjon endres (sjelden).

På filer av typen 'vurderingsuttrykk' vil vi derfor legge til en ny egenskap, 'tillatte-uttrykk' (array av referanser). Standard referanse (id, tittel, grep-type, etc.) til elementer av typen 'karakter'.

## Testkriterium
- <u>Gitt</u> at det  i databasen er angitt gyldige karakterer for en gitt forekomst av et vurderingsuttrykk (fra arrayet https://data.udir.no/kl06/v201906/vurderingsuttrykk),<br>
- <u>Når</u> jeg slår opp url for forekomsten (for eksempel https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt,<br>
- <u>Så</u> skal jeg kunne se en referanse til "tillatte-uttrykk" som i kode-eksempelet nedenfor:

```json
{
   "id":"http://psi.udir.no/vurderingsform/bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "kode":"vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "uri":"http://psi.udir.no/kl06/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "url-data":"https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "tittel":[
      {
         "spraak":"nob",
         "verdi":"Bestått meget godt/Bestått/Ikke bestått"
      },
      {
         "spraak":"default",
         "verdi":"Bestått meget godt/Bestått/Ikke bestått"
      }
   ],
   "grep-type":"http://psi.udir.no/ontologi/kl06/vurderingsuttrykk",
   "tillatte-uttrykk":[
      {
         "kode":"karakter_b",
         "uri":"http://psi.udir.no/kl06/karakter_b",
         "url-data":"https://data.udir.no/kl06/v201906/karakterer/karakter_b",
         "tittel":[
            {
               "spraak":"eng",
               "verdi":"PASSED"
            },
            {
               "spraak":"nno",
               "verdi":"BESTÅTT"
            },
            {
               "spraak":"nob",
               "verdi":"BESTÅTT"
            },
            {
               "spraak":"sme",
               "verdi":"CEAVZÁN"
            },
            {
               "spraak":"default",
               "verdi":"BESTÅTT"
            }
         ],
         "gyldighet":{
            "gyldig-fra":null,
            "gyldig-til":null
         },
         "id":"http://psi.udir.no/kl06/karakter_b",
         "grep-type":"http://psi.udir.no/ontologi/kl06/karakter"
      }
   ],
   "sist-endret":"2005-08-01T00:00:00"
}
```

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> - It may take some time from when the property 'tillatte-uttrykk' is visible in json until it gets values (editorial staff must enter the data).<br>

Our reference: GREPF-2074, release date: 2023.09.28

# Link from expression of assessment to grade, called "tillatte-uttrykk" in KL06

## Background
We can start by looking at a given expression of assessment, e.g. "vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt", with the title "Bestått meget godt/Bestått/Ikke bestått" (passed with distinction/passed/failed). Here we see in prose that there is a link to three different grades:
- bestått (passed)
- bestått meget godt (passed with distinction)
- ikke bestått (failed)

The task described below is about linking these assessment schemes directly to the associated grades.

## User story
As a consumer of data from KL06, I should be able to see which types of expressions of assessment can be used to document a given subject code.

## Solution description
When we are on a 'vurderingsuttrykk', we should be able to state which grade(s) (the grep-type "karakter") are allowed to be used.
It must also be possible to state valid to/from on each link, to support cases where the rules for recording/documentation change (rare).

On files of the type 'vurderingsuttrykk' we will therefore add a new property, 'tillatte-uttrykk' (array of references). A standard reference (id, tittel, grep-type, etc.) to elements of the type 'karakter'.

## Test criterion
- <u>Given</u> that valid grades have been entered in the database for a given instance of an expression of assessment (from the array https://data.udir.no/kl06/v201906/vurderingsuttrykk),<br>
- <u>When</u> I look up the URL for the instance (for example https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt),<br>
- <u>Then</u> I should be able to see a reference to "tillatte-uttrykk" as in the code example below:

```json
{
   "id":"http://psi.udir.no/vurderingsform/bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "kode":"vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "uri":"http://psi.udir.no/kl06/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "url-data":"https://data.udir.no/kl06/v201906/vurderingsuttrykk/vurderingsuttrykk_bestaatt_meget_godt_bestaatt_ikke_bestaatt",
   "tittel":[
      {
         "spraak":"nob",
         "verdi":"Bestått meget godt/Bestått/Ikke bestått"
      },
      {
         "spraak":"default",
         "verdi":"Bestått meget godt/Bestått/Ikke bestått"
      }
   ],
   "grep-type":"http://psi.udir.no/ontologi/kl06/vurderingsuttrykk",
   "tillatte-uttrykk":[
      {
         "kode":"karakter_b",
         "uri":"http://psi.udir.no/kl06/karakter_b",
         "url-data":"https://data.udir.no/kl06/v201906/karakterer/karakter_b",
         "tittel":[
            {
               "spraak":"eng",
               "verdi":"PASSED"
            },
            {
               "spraak":"nno",
               "verdi":"BESTÅTT"
            },
            {
               "spraak":"nob",
               "verdi":"BESTÅTT"
            },
            {
               "spraak":"sme",
               "verdi":"CEAVZÁN"
            },
            {
               "spraak":"default",
               "verdi":"BESTÅTT"
            }
         ],
         "gyldighet":{
            "gyldig-fra":null,
            "gyldig-til":null
         },
         "id":"http://psi.udir.no/kl06/karakter_b",
         "grep-type":"http://psi.udir.no/ontologi/kl06/karakter"
      }
   ],
   "sist-endret":"2005-08-01T00:00:00"
}
```
