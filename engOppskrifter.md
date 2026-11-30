> For Norwegian, see [[Oppskrifter]]

# Recipes for the REST API
Here are some common tasks, with calls you can copy and responses you can compare against. All the examples were run against `https://data.udir.no/kl06/v201906`. The responses are shortened with "…".

You need an API key, see [[API keys|engAPI-nøkler]]. The examples use `$GREP_API_KEY` as a placeholder for your key. See [[REST (json)|engREST-(json)]] for URL syntax and identifiers, and [[List of all types in Grep|engListe-over-alle-typene-i-Grep]] for what the fields mean.

**Contents**
1. [Look up a subject code](#1-look-up-a-subject-code)
2. [Find the current curriculum](#2-find-the-current-curriculum)
3. [From curriculum to competence aims](#3-from-curriculum-to-competence-aims)
4. [See what a competence aim is connected to](#4-see-what-a-competence-aim-is-connected-to)
5. [Get just one language with `?lang=`](#5-get-just-one-language-with-lang)
6. [The same traversal in Python](#6-the-same-traversal-in-python)
7. [Follow changes in the data](#7-follow-changes-in-the-data)
8. [Find all subjects in an education programme](#8-find-all-subjects-in-an-education-programme)
9. [Find the right list address](#find-the-right-list-address)
10. [Pitfalls](#pitfalls)

---

## 1. Look up a subject code
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
```
The response (shortened):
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
Here `status` is `status_publisert` (published), but Grep also keeps expired codes, and they have `status_utgaatt`. If you only want what applies now, `status_publisert` is not enough. Also check that today's date falls within `gyldig-fra` and `gyldig-til`. If `gyldig-til` is missing (`null`), the object applies until further notice.

## 2. Find the current curriculum
The list of all LK20 curricula gives you a reference to each curriculum. Fetch it, and pick a curriculum based on the title and `gyldig-til`:
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/laereplaner-lk20?lang=nob"
```
Each element in the list looks like this:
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
**How to read the curriculum codes.** Take the Norwegian curriculum as an example. The first three letters of the code show which subject it concerns (`NOR` = Norwegian). Then come two digits that indicate the *variant* of the subject, and then, after a hyphen, two digits that indicate the *revision*:

| Code | Meaning |
|---|---|
| `NOR01-…` | The common subject Norwegian (*fellesfaget norsk*) |
| `NOR03-…` | Norwegian for pupils with Sami as their first language |
| `NOR04-…` | Norwegian sign language |
| `NOR05-…` | Norwegian for pupils with sign language |

There are more variants than these. The variant always comes *before* the hyphen, the revision *after* it. Do not confuse the two:
- `NOR01-08` is revision 8 of `NOR01` (the common subject Norwegian).
- `NOR06-02` is revision 2 of a completely different curriculum, `NOR06` (in-depth study of Norwegian, *fordypning i norsk*). It has nothing to do with `NOR01-06`, even though "06" appears in both codes.

So `NOR01-06`, `NOR01-07` and `NOR01-08` are three revisions of the same curriculum, whereas `NOR01`, `NOR03`, `NOR04` and `NOR06` are different curricula.

Curricula from LK06 are written with only one digit before the hyphen. The LK06 curriculum `NOR1-05` was replaced by `NOR01-06` in LK20. You can see the link in the properties `erstattes-av` and `erstatter` on the curriculum. You find `NOR1-05` at `/laereplaner/NOR1-05`, whereas the LK20 curricula are at `/laereplaner-lk20`.

**There are thus several versions of the same curriculum.** For "Læreplan i norsk" (the common subject), for example, there are `NOR01-06`, `NOR01-07` and `NOR01-08`. Only the last one (`NOR01-08`) applies now:

| Code | `status` | `gyldig-fra` | `gyldig-til` |
|---|---|---|---|
| `NOR01-06` | `status_utgaatt` | 2020-08-01 | 2024-12-31 |
| `NOR01-07` | `status_utgaatt` | 2025-01-01 | 2026-07-31 |
| `NOR01-08` | `status_publisert` | 2026-08-01 | `null` (valid until further notice) |

A curriculum applies now when `status` is `status_publisert` **and** today's date is on or after `gyldig-fra` and before `gyldig-til`. `gyldig-til: null` means no end date. Therefore, do not just pick the first curriculum with the right title.

The list has no search or filter parameters (a `?filter=` is ignored), so filter in your own code.

## 3. From curriculum to competence aims
Look up the curriculum via `url-data`:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-08
```
In the response, the competence aim sets are found under `kompetansemaal-kapittel`:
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
You find other parts of the curriculum in a similar way: the core elements under `om-faget-kapittel` → `kjerneelementer-i-faget` → `kjerneelementer`, and the assessment schemes under `vurderingsordninger-kapittel`.

Then follow `url-data` to a competence aim set:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV1109
```
The response (shortened) has `kompetansemaal` as a list of references, and also tells you which year levels and subjects the set applies to:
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
    … 17 in total
  ],
  "etter-aarstrinn": [ { "kode": "aarstrinn7", … } ],
  "tilhoerer-laereplan": { "kode": "NOR01-08", … }
}
```
The references to competence aims, year levels and curriculum in the response above only have basic information (code, title, status). To get the full content, look up the individual resource through `url-data` in the reference. You look up a single competence aim like this:
```
curl -H "x-api-key: $GREP_API_KEY" https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM14176
```

> See [[REST (json)|engREST-(json)]] for more on the difference between references in lists and the full content in `url-data`.

## 4. See what a competence aim is connected to
The response for `kompetansemaal-lk20/KM14176` has relations to other types. Excerpt (shortened):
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
You can thus go both ways: down from a curriculum to the aims, and up from an aim to the curriculum via `tilhoerer-laereplan`. What the relations mean is explained on the pages about [[bygger paa|property_bygger-paa]] and [[gjenbruk av|property_gjenbruk-av]] (both in Norwegian), and in [[Graphs of Grep|engGrafer-om-Grep]].

## 5. Get just one language with `?lang=`
Many fields come in several languages, and the responses become large. Add `?lang=` with a language code (`nob`, `nno`, `eng`, `sme`) to get only that language:
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/fagkoder/NOR1260?lang=nno"
```
```json
"tittel": [ { "spraak": "nno", "verdi": "Norsk, vg1 studieførebuande utdanningsprogram, skriftleg" } ]
```
It works on both lists and single lookups. For the whole list of LK20 curricula, the response goes from approx. 308 kB to approx. 253 kB with `?lang=nob`. Note that `?lang=` only filters the language variants. It is not a search.

### Language in curricula: `fastsatt-spraak` and `tilgjengelige-spraak`
For curricula, language is more than translations. The curricula are regulations (*forskrifter*), and each curriculum is *established* (*fastsatt*) in one language (Bokmål, Nynorsk or North Sami). That is the legal version. Other language versions are aids. Two properties tell you this:

| Property | Means | Where |
|---|---|---|
| `fastsatt-spraak` | The language the curriculum is established in (the legal version). One value. | `fastsettelsesinformasjon.fastsatt-spraak` |
| `tilgjengelige-spraak` | All languages the curriculum is available in. Can be several. Use it for a language selector. | At the top level of the curriculum |

Examples taken from the API:

| Curriculum | `fastsatt-spraak` | `tilgjengelige-spraak` |
|---|---|---|
| `NOR01-08` (Norwegian) | `nob` | `eng`, `nno`, `nob` |
| `MAT01-06` (mathematics years 1–10) | `nno` | `eng`, `nno`, `nob`, `sme` |
| `NOR03-06` (Norwegian for pupils with Sami as their first language) | `nob` | `nob` |

So it is not a given that the established language is Bokmål, and `tilgjengelige-spraak` can contain the established language plus others.

If you want the curriculum in the language it is established in, you do not need to look up `fastsatt-spraak` first. Ask for the language `default`:
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT01-06?lang=default"
```
You then get the title in the established language (here Nynorsk). Note that the value in the response is labelled with the actual language (`"spraak": "nno"`), not with `default`:
```json
"tittel": { "tekst": [ { "spraak": "nno", "verdi": "Læreplan i matematikk 1.–10. trinn" } ], "forskrift": true }
```
You may come across North Sami when you ask for `default`. A small handful of curricula are established in North Sami (`sme`), for example `SFS01-06` (Sami as a first language), `SHS01-03` (Sami history and society) and the Sami duodji curricula. You then get title and text in North Sami, and not in Norwegian. For all of these curricula, `nob` is always included in `tilgjengelige-spraak`, so you can fall back to Bokmål if you need to. This applies only to the North Sami curricula. Curricula established in Nynorsk do not always have `nob` in the list (some exist only in Nynorsk).

Without `?lang=` you get all the languages, and then `default` sits alongside the others (as a copy of the established language). Read more about the background at [[About languages in Grep|engOm-språk-i-Grep]] and on the page about [[fastsatt-spraak|property_fastsatt-spraak]] (in Norwegian).

## 6. The same traversal in Python
The example below does steps 2 and 3 in one go: it finds the current Norwegian curriculum, follows `url-data` to the first competence aim set and prints the first three aims. It uses only the standard library.
```python
import json, os, urllib.request
from datetime import datetime

BASE = "https://data.udir.no/kl06/v201906"

def fetch(url):
    req = urllib.request.Request(url, headers={"x-api-key": os.environ["GREP_API_KEY"]})
    with urllib.request.urlopen(req) as response:
        return json.load(response)

now = datetime.now().isoformat()

def is_current(p):
    return (p["status"].endswith("status_publisert")
            and (p["gyldig-fra"] or "") <= now
            and (p["gyldig-til"] is None or now < p["gyldig-til"]))

# 1. Find the current Norwegian curriculum in the list
curricula = fetch(f"{BASE}/laereplaner-lk20?lang=nob")
norwegian = [p for p in curricula
             if p["tittel"][0]["verdi"] == "Læreplan i norsk" and is_current(p)]

# 2. Look up the curriculum via "url-data"
plan = fetch(norwegian[0]["url-data"])

# 3. Continue to the competence aim sets and then the competence aims
for ref in plan["kompetansemaal-kapittel"]["kompetansemaalsett"][:1]:
    aim_set = fetch(ref["url-data"])
    print(aim_set["kode"], "-", ref["tittel"])
    for aim_ref in aim_set["kompetansemaal"][:3]:
        print("  ", aim_ref["kode"], "-", aim_ref["tittel"][:70])
```
Output:
```
KV1107 - Kompetansemål og vurdering 2. trinn
   KM14139 - lytte til og samtale om skjønnlitteratur og sakprosa på bokmål og nyno
   KM14151 - låne og lese bøker fra biblioteket
   KM14141 - uttrykke tekstopplevelser gjennom lek, sang, tegning, skriving og andr
```

---

## 7. Follow changes in the data
The API has a change feed that shows the latest changes in Grep. It is useful if you keep your own copy of the data up to date, or just want to see what is new, without fetching everything again.
```
curl -H "x-api-key: $GREP_API_KEY" "https://data.udir.no/kl06/v201906/endringer?type=fagkode&antall=1"
```
The response is a list (shortened):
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
`tidspunkt` is when the change was registered, and `kommentar` is a short comment on it. Follow `url-data` to fetch the object itself.

| Parameter | Means |
|---|---|
| `antall` | How many changes you want. Without `antall` you get 100. |
| `type` | Limits to one type. Use the type as it appears in `grep-type` (the one you use in SPARQL): either the last part (`fagkode`, `laereplan_lk20`) or the whole URI (`http://psi.udir.no/ontologi/kl06/fagkode`). |

Make sure `type` is not the same as the list name in the URL. `type=fagkode` gives results, whereas `type=fagkoder` (plural) and `type=FAGKODE` (upper case) give an empty list, without an error message. An empty list can thus mean a wrong type name, and not just that nothing has changed.

You can also see the changes in the browser, with the same parameters:
[https://data.udir.no/kl06/v201906/endringer.html?type=fagkode&antall=50](https://data.udir.no/kl06/v201906/endringer.html?type=fagkode&antall=50)

If you need a full copy of the data, the [[Dump|engDump]] is a better choice. Notices about larger changes in the API are also sent in the Slack channel `#varslinger`, see [[Contact us|eng_Ta-kontakt-med-oss]]. An overview of new features can be found in [[What's new in Grep?|engHva-er-nytt-i-Grep]].

## 8. Find all subjects in an education programme
An education programme has no link down to its subjects. The links go the other way, so you have to go backwards:

education programme ← programme area (`utdanningsprogram-referanse`) ← training subject (`programomraader-referanse`) → subject code (`fagkode-referanser`)

**With SPARQL** (recommended) you get everything in one query. Here for Building and construction (`BA`), only what is published:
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
The response (excerpt; for BA 38 programme areas and 271 subject codes in total):
```
programomraade,opplaeringsfag,fagkode,fagtittel
BAAMF3----,AMF3Z02,AMF3004,Anleggsmaskinførerfaget
BAAMF3----,AMF3Z02,AMF3103,"Anleggsmaskinførerfaget, skriftlig"
BAANG2----,ANG2Z01,ANG2001,Rammebetingelser for anleggsgartnerarbeid
BAANG2----,ANG2Z02,ANG2002,Anleggsgartnerarbeid
…
```
See [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste) (in Norwegian) for how to run the query.

**With REST** the first step is easy: the list of programme areas has a reference to the education programme, so you can filter on it:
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
Note that the field is called `tilhoerer_utdanningsprogram` (with an underscore) in the list, but `utdanningsprogram-referanse` when you look up a single programme area (see [[Troubleshooting|engFeilsøking]]). The list also includes expired programme areas, so check `status`.

The next step is heavier: the list of training subjects only has basic fields, not `programomraader-referanse`. You therefore have to look up each training subject (more than 2,300) to see which programme areas it belongs to. If you want to do this in REST, it is easier to download the [[Dump|engDump]] and go through the training subjects there.

This is perhaps an example of why SPARQL can be an advantage in some cases. You can choose to receive the result of the SPARQL query as JSON, so that you can continue working with it from there (see [Endepunkt for maskiner](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#endepunkt-for-maskiner), in Norwegian).

---

## Find the right list address
The API has no "list of lists", and the name of the list for a type is not always easy to guess (see the pitfall about list names below). That is why there is a hand-made file in the repo: [lol.json](https://raw.githubusercontent.com/Utdanningsdirektoratet/KL06-LK20-public/master/lol.json). It is a good starting point when you explore. It is also described on [[List of all types in Grep|engListe-over-alle-typene-i-Grep]]. The patterns and the exceptions are described in [[Naming conventions in Grep|engNavnekonvensjoner]].
```
curl https://raw.githubusercontent.com/Utdanningsdirektoratet/KL06-LK20-public/master/lol.json
```
The file is a list with one element per `grep-type` (44 at the time this page was written), and you do not need a key to fetch it. The elements look like this:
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
`url-data` is the address of the list of all instances of the type. Then use `url-data` in each instance (see section 2) to go further. The file is hard-coded, so it may lag behind if new types appear. But we strive to keep it up to date.

---

## Pitfalls
- **`tittel` has different shapes.** In lists and in many references, `tittel` is a list of `{spraak, verdi}`. In a curriculum, a competence aim set or a competence aim, `tittel` is an object with `tekst` (the list) and `forskrift`. In references to other objects, `tittel` is often just a text string. Check the shape before you parse.
- **The list name in the URL is not always of the form "singular + s".** Most lists use a regular plural form (`fagkoder`, `laereplaner-lk20`). But "utdanningsprogram" is plural in Norwegian too (mandatory in Nynorsk, optional in Bokmål), and then the list is `https://data.udir.no/kl06/v201906/utdanningsprogram`, while a single lookup is `…/utdanningsprogram/IM`. `…/utdanningsprogrammer` gives 404. Some lists, on the other hand, have the same name as the type in the singular, for example `…/dokumenttype`. So do not guess the list address. Look it up in the "list of lists", see [Find the right list address](#find-the-right-list-address) above.
- **Curricula have a version in the code** (`NOR01-08`), see section 2.
- **Use `url-data`, not `uri`, for lookups.** `uri` (`http://psi.udir.no/kl06/NOR1260`) is the permanent identifier, but it redirects (HTTP 301) instead of giving data directly. See [[REST (json)|engREST-(json)]] for the difference.
- **Expired objects exist too.** Look at `status`, `gyldig-fra` and `gyldig-til`, not just `status`. For example, the education programme `MK` (Media and communication, *Medier og kommunikasjon*) is `status_utgaatt`, and `erstattes-av` points to `IM`.
