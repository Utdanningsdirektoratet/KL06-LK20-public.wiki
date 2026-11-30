> For English, see [[Recipes for the REST API|engOppskrifter]]

# Oppskrifter for REST-APIet
Her er noen vanlige oppgaver, med kall du kan kopiere og svar du kan sammenligne med. Alle eksemplene er kjørt mot `https://data.udir.no/kl06/v201906`. Svarene er forkortet med «…».

Du trenger en API-nøkkel, se [[API-nøkler]]. Eksemplene bruker `$GREP_API_KEY` som plassholder for nøkkelen din. Se [[REST (json)]] for URL-syntaks og identifikatorer, og [[Liste over alle typene i Grep]] for hva feltene betyr.

**Innhold**
1. [Slå opp en fagkode](#1-slå-opp-en-fagkode)
2. [Finn gjeldende læreplan](#2-finn-gjeldende-læreplan)
3. [Fra læreplan til kompetansemål](#3-fra-læreplan-til-kompetansemål)
4. [Se hva et kompetansemål henger sammen med](#4-se-hva-et-kompetansemål-henger-sammen-med)
5. [Hent bare ett språk med `?lang=`](#5-hent-bare-ett-språk-med-lang)
6. [Samme traversering i Python](#6-samme-traversering-i-python)
7. [Følg med på endringer i dataene](#7-følg-med-på-endringer-i-dataene)
8. [Finn alle fag i et utdanningsprogram](#8-finn-alle-fag-i-et-utdanningsprogram)
9. [Finn riktig listeadresse](#finn-riktig-listeadresse)
10. [Fallgruver](#fallgruver)

---

## 1. Slå opp en fagkode
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
```
Svaret (forkortet):
```json
{
  "id": "uuid:13d564c8-562a-4ed8-986b-7cc758ae7cd7",
  "kode": "NOR1260",
  "uri": "http://psi.udir.no/kl06/NOR1260",
  "url-data": "https://data.udir.no/kl06/v201906/fagkoder/NOR1260",
  "tittel": [
    { "spraak": "default", "verdi": "Norsk, vg1 studieforberedende utdanningsprogram, skriftlig" },
    { "spraak": "eng", "verdi": "Norwegian, written" },
    { "spraak": "nno", "verdi": "Norsk, vg1 studieførebuande utdanningsprogram, skriftleg" },
    { "spraak": "nob", "verdi": "Norsk, vg1 studieforberedende utdanningsprogram, skriftlig" },
    { "spraak": "sme", "verdi": "Dárogiella, čálalaš" }
  ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "sist-endret": "2020-10-01T10:45:54.417338",
  "gyldig-fra": "2020-08-01T00:00:00",
  "gyldig-til": null,
  "vurderingsordning": [ … ],
  …
}
```
Her er `status` `status_publisert`, men Grep beholder også utgåtte koder, og de har `status_utgaatt`. Hvis du bare vil ha det som gjelder nå, er ikke `status_publisert` nok. Sjekk også at dagens dato ligger innenfor `gyldig-fra` og `gyldig-til`. Mangler `gyldig-til` (`null`), gjelder objektet inntil videre.

## 2. Finn gjeldende læreplan
Listen over alle LK20-læreplaner gir deg en referanse til hver plan. Hent den, og velg plan ut fra tittel og `gyldig-til`:
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/laereplaner-lk20?lang=nob"
```
Hvert element i listen ser slik ut:
```json
{
  "id": "dcc60b9d-4c9b-4898-b8f7-79bbe64f5848",
  "kode": "MDD02-02",
  "uri": "http://psi.udir.no/kl06/MDD02-02",
  "url-data": "https://data.udir.no/kl06/v201906/laereplaner-lk20/MDD02-02",
  "tittel": [ { "spraak": "nob", "verdi": "Læreplan i bevegelse" } ],
  "grep-type": "http://psi.udir.no/ontologi/kl06/laereplan_lk20",
  "status": "https://data.udir.no/kl06/v201906/status/status_publisert",
  "sist-endret": "2021-02-09T13:30:41.9479714",
  "gyldig-fra": "2020-08-01T00:00:00",
  "gyldig-til": null
}
```
**Slik leser du læreplankodene.** Ta Norsk-planen som eksempel. Tre bokstaver først i koden viser hvilket fag det gjelder (`NOR` = norsk). Deretter kommer to tall som angir *varianten* av faget, og så, etter en bindestrek, to tall som angir *revisjonen*:

| Kode | Betydning |
|---|---|
| `NOR01-…` | Fellesfaget norsk |
| `NOR03-…` | Norsk for elever med samisk som førstespråk |
| `NOR04-…` | Norsk tegnspråk |
| `NOR05-…` | Norsk for elever med tegnspråk |

Det finnes flere varianter enn dette. Varianten står alltid *før* bindestreken, revisjonen *etter* den. Ikke forveksle de to:
- `NOR01-08` er revisjon 8 av `NOR01` (fellesfaget norsk).
- `NOR06-02` er revisjon 2 av en helt annen plan, `NOR06` (fordypning i norsk). Den har ingenting med `NOR01-06` å gjøre, selv om «06» står i begge kodene.

Så `NOR01-06`, `NOR01-07` og `NOR01-08` er tre revisjoner av samme plan, mens `NOR01`, `NOR03`, `NOR04` og `NOR06` er ulike planer.

Læreplaner fra LK06 skrives med bare ett tall før bindestreken. LK06-planen `NOR1-05` ble erstattet av `NOR01-06` i LK20. Du ser koblingen i egenskapene `erstattes-av` og `erstatter` på planen. `NOR1-05` finner du på `/laereplaner/NOR1-05`, mens LK20-planene ligger på `/laereplaner-lk20`.

**Det finnes dermed flere versjoner av samme plan.** For «Læreplan i norsk» (fellesfaget) finnes for eksempel `NOR01-06`, `NOR01-07` og `NOR01-08`. Bare den siste (`NOR01-08`) gjelder nå:

| Kode | `status` | `gyldig-fra` | `gyldig-til` |
|---|---|---|---|
| `NOR01-06` | `status_utgaatt` | 2020-08-01 | 2024-12-31 |
| `NOR01-07` | `status_utgaatt` | 2025-01-01 | 2026-07-31 |
| `NOR01-08` | `status_publisert` | 2026-08-01 | `null` (gyldig inntil videre) |

En plan gjelder nå når `status` er `status_publisert` **og** dagens dato ligger fra og med `gyldig-fra` og før `gyldig-til`. `gyldig-til: null` betyr ingen sluttdato. Velg derfor ikke bare den første planen som har riktig tittel.

Listen har ingen søke- eller filterparametre (et `?filter=` blir ignorert), så filtrer i din egen kode.

## 3. Fra læreplan til kompetansemål
Slå opp planen via `url-data`:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08
```
I svaret ligger kompetansemålsettene under `kompetansemaal-kapittel`:
```json
"kompetansemaal-kapittel": {
  "overskrift": { "tekst": [ … ], "forskrift": true },
  "kompetansemaalsett": [
    {
      "kode": "KV1107",
      "uri": "http://psi.udir.no/kl06/KV1107",
      "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1107",
      "tittel": "Kompetansemål og vurdering 2. trinn",
      "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaalsett_lk20",
      "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
    },
    …
  ]
}
```
Andre deler av planen finner du på tilsvarende måte: kjerneelementene under `om-faget-kapittel` → `kjerneelementer-i-faget` → `kjerneelementer`, og vurderingsordningene under `vurderingsordninger-kapittel`.

Følg så `url-data` til et kompetansemålsett:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1109
```
Svaret (forkortet) har `kompetansemaal` som en liste av referanser, og gir deg dessuten hvilke årstrinn og fag settet gjelder for:
```json
{
  "kode": "KV1109",
  "tittel": { "tekst": [ { "spraak": "nob", "verdi": "Kompetansemål og vurdering 7. trinn" }, … ] },
  "kompetansemaal": [
    {
      "kode": "KM14176",
      "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176",
      "tittel": "lese lyrikk, noveller, fagtekster og annen skjønnlitteratur og sakprosa …"
    },
    … 17 stk. i alt
  ],
  "etter-aarstrinn": [ { "kode": "aarstrinn7", … } ],
  "tilhoerer-laereplan": { "kode": "NOR01-08", … }
}
```
Referansene til kompetansemål, årstrinn og læreplan i svaret over har bare grunnleggende informasjon (kode, tittel, status). For å få hele innholdet slår du opp enkeltressursen via `url-data` i referansen. Et enkelt kompetansemål slår du opp slik:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176
```

> Se [[REST (json)]] for mer om forskjellen på referanser i lister og fullt innhold i `url-data`.

## 4. Se hva et kompetansemål henger sammen med
Svaret for `kompetansemaal-lk20/KM14176` har relasjoner til andre typer. Utdrag (forkortet):
```json
{
  "kode": "KM14176",
  "tilknyttede-kjerneelementer": [
    { "referanse": { "kode": "KE1812", "tittel": "Tekst i kontekst", … } }
  ],
  "tilknyttede-grunnleggende-ferdigheter": [
    { "referanse": { "kode": "GF1", "tittel": "Muntlige ferdigheter", … } },
    …
  ],
  "tilknyttede-tverrfaglige-temaer": [],
  "bygger-paa": [
    { "referanse": { "kode": "KM14153", … } },
    …
  ],
  "tilhoerer-kompetansemaalsett": { "kode": "KV1109", … },
  "tilhoerer-laereplan": { "kode": "NOR01-08", … },
  "gjenbruk-av": { "kode": "KM12038", … }
}
```
Du kan dermed gå begge veier: ned fra en læreplan til målene, og opp fra et mål til planen via `tilhoerer-laereplan`. Hva relasjonene betyr, står på sidene om [[bygger paa|property_bygger-paa]] og [[gjenbruk av|property_gjenbruk-av]], og i [[Grafer om Grep]].

## 5. Hent bare ett språk med `?lang=`
Mange felt kommer på flere språk, og svarene blir store. Legg til `?lang=` med en språkkode (`nob`, `nno`, `eng`, `sme`) for å få bare det språket:
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/fagkoder/NOR1260?lang=nno"
```
```json
"tittel": [ { "spraak": "nno", "verdi": "Norsk, vg1 studieførebuande utdanningsprogram, skriftleg" } ]
```
Det virker både på lister og enkeltoppslag. For hele listen over LK20-læreplaner går svaret fra ca. 308 kB til ca. 253 kB med `?lang=nob`. Merk at `?lang=` bare filtrerer språkvariantene. Det er ikke et søk.

### Språk i læreplaner: `fastsatt-spraak` og `tilgjengelige-spraak`
For læreplaner er språk mer enn oversettelser. Læreplanene er forskrifter, og hver plan er *fastsatt* på ett språk (bokmål, nynorsk eller nordsamisk). Det er den juridiske versjonen. Andre språkversjoner er hjelpemidler. To egenskaper forteller deg dette:

| Egenskap | Betyr | Hvor |
|---|---|---|
| `fastsatt-spraak` | Språket planen er fastsatt på (den juridiske versjonen). Én verdi. | `fastsettelsesinformasjon.fastsatt-spraak` |
| `tilgjengelige-spraak` | Alle språk planen finnes på. Kan være flere. Bruk den til en språkvelger. | På toppnivå i planen |

Eksempler hentet fra APIet:

| Plan | `fastsatt-spraak` | `tilgjengelige-spraak` |
|---|---|---|
| `NOR01-08` (norsk) | `nob` | `eng`, `nno`, `nob` |
| `MAT01-06` (matematikk 1.–10. trinn) | `nno` | `eng`, `nno`, `nob`, `sme` |
| `NOR03-06` (norsk for elever med samisk som førstespråk) | `nob` | `nob` |

Det er altså ikke gitt at fastsatt språk er bokmål, og `tilgjengelige-spraak` kan inneholde det fastsatte språket pluss andre.

Vil du ha planen på språket den er fastsatt på, trenger du ikke slå opp `fastsatt-spraak` først. Be om språket `default`:
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT01-06?lang=default"
```
Du får da tittelen på det fastsatte språket (her nynorsk). Merk at verdien i svaret er merket med det faktiske språket (`"spraak": "nno"`), ikke med `default`:
```json
"tittel": { "tekst": [ { "spraak": "nno", "verdi": "Læreplan i matematikk 1.–10. trinn" } ], "forskrift": true }
```
Du kan støte på nordsamisk når du ber om `default`. Et lite knippe læreplaner er fastsatt på nordsamisk (`sme`), for eksempel `SFS01-06` (samisk som førstespråk), `SHS01-03` (samisk historie og samfunn) og de samiske duodji-planene. Da får du tittel og tekst på nordsamisk, og ikke på norsk. For alle disse planene står `nob` alltid med i `tilgjengelige-spraak`, så du kan falle tilbake på bokmål hvis du trenger det. Det gjelder bare de nordsamiske planene. Planer som er fastsatt på nynorsk, har ikke alltid `nob` i listen (enkelte finnes bare på nynorsk).

Uten `?lang=` får du alle språkene, og da ligger `default` ved siden av de andre (som en kopi av det fastsatte språket). Les mer om bakgrunnen på [[Om språk i Grep]] og på siden om [[fastsatt-spraak|property_fastsatt-spraak]].

## 6. Samme traversering i Python
Eksempelet under gjør trinn 2 og 3 i ett: finner gjeldende norskplan, følger `url-data` til første kompetansemålsett og skriver ut de tre første målene. Det bruker bare standardbiblioteket.
```python
import json, os, urllib.request
from datetime import datetime

BASE = "https://data.udir.no/kl06/v201906"

def hent(url):
    req = urllib.request.Request(url, headers={"x-api-key": os.environ["GREP_API_KEY"]})
    with urllib.request.urlopen(req) as svar:
        return json.load(svar)

naa = datetime.now().isoformat()

def gjelder_naa(p):
    return (p["status"].endswith("status_publisert")
            and (p["gyldig-fra"] or "") <= naa
            and (p["gyldig-til"] is None or naa < p["gyldig-til"]))

# 1. Finn gjeldende læreplan i norsk i lista
liste = hent(f"{BASE}/laereplaner-lk20?lang=nob")
norsk = [p for p in liste
         if p["tittel"][0]["verdi"] == "Læreplan i norsk" and gjelder_naa(p)]

# 2. Slå opp planen via "url-data"
plan = hent(norsk[0]["url-data"])

# 3. Gå videre til kompetansemålsettene og deretter kompetansemålene
for ref in plan["kompetansemaal-kapittel"]["kompetansemaalsett"][:1]:
    sett = hent(ref["url-data"])
    print(sett["kode"], "-", ref["tittel"])
    for mref in sett["kompetansemaal"][:3]:
        print("  ", mref["kode"], "-", mref["tittel"][:70])
```
Utskrift:
```
KV1107 - Kompetansemål og vurdering 2. trinn
   KM14139 - lytte til og samtale om skjønnlitteratur og sakprosa på bokmål og nyno
   KM14151 - låne og lese bøker fra biblioteket
   KM14141 - uttrykke tekstopplevelser gjennom lek, sang, tegning, skriving og andr
```

---

## 7. Følg med på endringer i dataene
APIet har en endringsfeed som viser de siste endringene i Grep. Den er nyttig hvis du holder en egen kopi av dataene oppdatert, eller bare vil se hva som er nytt, uten å hente alt på nytt.
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/endringer?type=fagkode&antall=1"
```
Svaret er en liste (forkortet):
```json
[
  {
    "endrings-id": "e4d0af5e-e1ca-4b2d-ae6b-0b9ab81cff72",
    "kode": "FLF3001",
    "kommentar": "Fagkode til forsøksfag.",
    "uri": "http://psi.udir.no/kl06/FLF3001",
    "tidspunkt": "2026-11-26T14:13:11.8441676",
    "url-data": "https://data.udir.no/kl06/v201906/fagkoder/FLF3001",
    "tittel": [ { "spraak": "default", "verdi": "FLF3001 - Forskningslære med fordypningsoppgave  : Fagkode til forsøksfag." } ],
    "visningstittel": "Forskningslære med fordypningsoppgave ",
    "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode",
    "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
  }
]
```
`tidspunkt` er når endringen ble registrert, og `kommentar` er en kort kommentar til den. Følg `url-data` for å hente selve objektet.

| Parameter | Betyr |
|---|---|
| `antall` | Hvor mange endringer du vil ha. Uten `antall` får du 100. |
| `type` | Begrenser til én type. Bruk typen slik den står i `grep-type` (den du bruker i SPARQL): enten siste del (`fagkode`, `laereplan_lk20`) eller hele URIen (`http://psi.udir.no/ontologi/kl06/fagkode`). |

Pass på at `type` ikke er den samme som listenavnet i URL-en. `type=fagkode` gir treff, mens `type=fagkoder` (flertall) og `type=FAGKODE` (store bokstaver) gir en tom liste, uten feilmelding. En tom liste kan altså bety feil typenavn, og ikke bare at ingenting er endret.

Du kan også se endringene i nettleseren, med de samme parameterne:
[https://data.udir.no/kl06/v201906/endringer.html?type=fagkode&antall=50](https://data.udir.no/kl06/v201906/endringer.html?type=fagkode&antall=50)

Skal du ha en full kopi av dataene, er [[Dump]] et bedre valg. Varsler om større endringer i APIet sendes også i Slack-kanalen `#varslinger`, se [[Ta kontakt med oss]]. En oversikt over nye funksjoner finner du i [[Hva er nytt i Grep]].

## 8. Finn alle fag i et utdanningsprogram
Et utdanningsprogram har ingen lenke ned til fagene sine. Koblingene går den andre veien, så du må gå baklengs:

utdanningsprogram ← programområde (`utdanningsprogram-referanse`) ← opplæringsfag (`programomraader-referanse`) → fagkode (`fagkode-referanser`)

**Med SPARQL** (anbefalt) får du alt i én spørring. Her for Bygg- og anleggsteknikk (`BA`), bare det som er publisert:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX st: <https://data.udir.no/kl06/v201906/status/status_>
SELECT DISTINCT ?programomraade ?opplaeringsfag ?fagkode ?fagtittel WHERE {
  ?po u:utdanningsprogram-referanse <http://psi.udir.no/kl06/BA> ;
      u:kode ?programomraade ;
      u:status st:publisert .
  ?of u:programomraader-referanse ?po ;
      u:kode ?opplaeringsfag ;
      u:status st:publisert ;
      u:fagkode-referanser ?fk .
  ?fk u:kode ?fagkode ;
      u:tittel ?fagtittel ;
      u:status st:publisert .
  FILTER(lang(?fagtittel) = "default")
} ORDER BY ?programomraade ?fagkode
```
Svaret (utdrag; for BA i alt 38 programområder og 271 fagkoder):
```
programomraade,opplaeringsfag,fagkode,fagtittel
BAAMF3----,AMF3Z02,AMF3004,Anleggsmaskinførerfaget
BAAMF3----,AMF3Z02,AMF3103,"Anleggsmaskinførerfaget, skriftlig"
BAANG2----,ANG2Z01,ANG2001,Rammebetingelser for anleggsgartnerarbeid
BAANG2----,ANG2Z02,ANG2002,Anleggsgartnerarbeid
…
```
Se [Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) for hvordan du kjører spørringen.

**Med REST** går første steg greit: listen over programområder har en referanse til utdanningsprogrammet, så du kan filtrere på den:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/programomraader
```
```json
{
  "kode": "BABAN3----",
  "url-data": "https://data.udir.no/kl06/v201906/programomraader/BABAN3----",
  "tilhoerer_utdanningsprogram": [
    { "kode": "BA", "url-data": "https://data.udir.no/kl06/v201906/utdanningsprogram/BA", … }
  ],
  …
}
```
Merk at feltet heter `tilhoerer_utdanningsprogram` (med understrek) i listen, men `utdanningsprogram-referanse` når du slår opp ett programområde (se [[Feilsøking]]). Listen tar også med utgåtte programområder, så sjekk `status`.

Neste steg er tyngre: listen over opplæringsfag har bare grunnleggende felt, ikke `programomraader-referanse`. Du må derfor slå opp hvert opplæringsfag (over 2 300) for å se hvilke programområder det hører til. Skal du gjøre dette i REST, er det enklere å laste ned [[Dump]] og gå gjennom opplæringsfagene der.

Dette er kanskje et eksempel på hvorfor SPARQL i noen tilfeller kan ha en fordel. Resultatet av SPARQL-spørringen kan du velge å motta som JSON, slik at du kan jobbe videre med det derfra (se [Endepunkt for maskiner](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#endepunkt-for-maskiner)).

---

## Finn riktig listeadresse
APIet har ingen «list of lists», og navnet på listen for en type er ikke alltid enkelt å gjette (se fallgruven om listenavn under). Derfor ligger det en håndlaget fil i repoet: [lol.json](https://raw.githubusercontent.com/Utdanningsdirektoratet/KL06-LK20-public/master/lol.json). Den er et godt utgangspunkt når du utforsker. Den er også omtalt på [[Liste over alle typene i Grep]]. Mønstrene og unntakene er beskrevet på [[Navnekonvensjoner]].
```
curl https://raw.githubusercontent.com/Utdanningsdirektoratet/KL06-LK20-public/master/lol.json
```
Filen er en liste med ett element per `grep-type` (44 på det tidspunktet siden ble skrevet), uten at du trenger nøkkel for å hente den. Elementene ser slik ut:
```json
{
  "grep-type": "http://psi.udir.no/ontologi/kl06/eksamensform",
  "label": [
    { "language": "nob", "value": "eksamensform" },
    { "language": "eng", "value": "Examination-form to certificate" }
  ],
  "url-data": "https://data.udir.no/kl06/v201906/eksamensformer"
}
```
`url-data` er adressen til listen over alle forekomster av typen. Bruk så `url-data` i hver forekomst (se punkt 2) for å gå videre. Filen er hardkodet, så den kan ligge etter hvis det kommer nye typer. Men – vi etterstreber å holde den oppdatert.

---

## Fallgruver
- **`tittel` har ulik form.** I lister og i mange referanser er `tittel` en liste av `{spraak, verdi}`. I en læreplan, et kompetansemålsett eller et kompetansemål er `tittel` et objekt med `tekst` (listen) og `forskrift`. I referanser til andre objekter er `tittel` ofte bare en tekststreng. Sjekk formen før du parser.
- **Listenavnet i URL-en er ikke alltid på formen «entall + er».** De fleste listene bruker en regelmessig flertallsform (`fagkoder`, `laereplaner-lk20`). Men «utdanningsprogram» er flertall også på norsk (obligatorisk på nynorsk, valgfritt på bokmål), og da er listen `https://data.udir.no/kl06/v201906/utdanningsprogram`, mens enkeltoppslag er `…/utdanningsprogram/IM`. `…/utdanningsprogrammer` gir 404. Noen lister har derimot samme navn som typen i entall, for eksempel `…/dokumenttype`. Gjett derfor ikke listeadressen. Slå den opp i «list of lists», se [Finn riktig listeadresse](#finn-riktig-listeadresse) under.
- **Læreplaner har versjon i koden** (`NOR01-08`), se punkt 2.
- **Bruk `url-data`, ikke `uri`, for oppslag.** `uri` (`http://psi.udir.no/kl06/NOR1260`) er den permanente identifikatoren, men den omdirigerer (HTTP 301) i stedet for å gi data direkte. Se [[REST (json)]] for forskjellen.
- **Utgåtte objekter finnes også.** Se på `status`, `gyldig-fra` og `gyldig-til`, ikke bare `status`. For eksempel er utdanningsprogrammet `MK` (Medier og kommunikasjon) `status_utgaatt`, og `erstattes-av` peker på `IM`.
