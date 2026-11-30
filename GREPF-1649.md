> Denne siden er del av siden [[Videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
> **Sak:** Gjenbruksreferanse i kompetansemaal-lk20<br>
> **Vår ref.:** GREPF-1649<br>
> **Status:** Ferdigutviklet 04.10.2022<br>

# Gjenbruksreferanse i kompetansemaal-lk20 mellom ny og gammel læreplan ved revisjon
## Bakgrunn
I de forrige versjonene av Grep (LK06), uttrykte vi læreplanrevisjoner blant annet ved å gjenbruke de kompetansemålkodene som var like i de ulike revisjonene, og i tillegg legge til attributtene erstatter/erstattes av på involverte lærepaner og kompetansemålsett.

Fra og med LK20, har vi ikke gjenbruk av kompetansemålkoder. Ved revisjon av læreplan der kompetansemål er uendret videreført fra forrige revisjon vil det gjenbrukte kompetansemålet få en ny kode, mens altså teksten er uendret. Dette uttrykker vi ved å merke kompetanse som skal videreføres i revidert læreplan ved å innføre en ny kobling på kompetansemålnivå som går fra revidert læreplan til utgått læreplan, kalt "gjenbruk-av". På læreplannivå viderefører vi erstatter/erstattes av for å binde sammen læreplanrevisjonene.

Når den reviderte læreplanen publiseres i KL06, så skal denne referansen ligge på kompetansemålet, slik at mottakerne vet at dette kompetansemålet er videreført uendret fra forrige revisjon. Det muliggjør "dette er endret"-sammendrag, og automatisk oppdatering av læremiddel-merking, m.v.

## Løsningsbeskrivelse
kompetansemaal-lk20 utvides med ny referanse, "gjenbruk-av". Det vil være 1:1 eller null (Ikke array/flere referanser).<br>
Enkel referanse (normale felter - tittel, uri, url-data, greptype, gyldighet, etc).

"gjenbruk-av"-relasjonen er enveis, bakover og er en en-til-en-kobling der kompetansemålet er videreført uendret i ny revisjon. Slik ser dette ut i REST for et tilfeldig valgt kompetansemål (https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM10382):
```json
  "gjenbruk-av": {
    "kode": "KM1829",
    "uri": "http://psi.udir.no/kl06/KM1829",
    "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1829",
    "tittel": "lytte til og forstå enkel og tydelig tale om personlige og dagligdagse emner",
    "gyldighet": {
      "gyldig-fra": null,
      "gyldig-til": null
    },
```
### JSON-LD og SPARQL (RDF):
I RDF vil denne referansen kun bestå av en enkel referanse
```json
  "gjenbruk-av": {
    "uri": "http://psi.udir.no/kl06/KM1829"
    },
```
Der "gjenbruk-av" har verdien null, vil denne propertien ikke vises. Derfor vil du kun få treff på kompetansemål som har en referanse ved SPARQL-søk.


Dette konkrete eksempelet er ikke publisert i Prod. ennå, så du vil foreløpig ikke finne det ved oppslag (kodene vil også avvike). Vi kan også nevne at gyldighetsinformasjonen trolig  trolig alltid vil ha null-verdier for gyldig-fra/til.

### Presisering
Legg merke til at i LK06, gjenbrukte vi kodene til kompetansemålene som er gjenbrukt i ny versjon, mens i LK20 gjenbruker vi kun teksten i den nye revisjonen. Kompetansemålet får da en ny kode, men har et "gjenbruk-av"-attributt som peker bakover til det gjenbrukte kompetansemålet.

Legg også merke til at vi i LK06 "gjenbrukte" kompetansemål som uttrykte den samme kompetansen i andre læreplaner – altså ikke bare mellom revisjoner. Dette gjør vi ikke i LK20. Det finnes riktig nok et attributt for kompetansemaal_lk20 som heter "samme-som", men den er foreløpig ikke tatt i bruk. Det er også mulig den vil falle bort ved neste versjon av Grep, siden vi har problemer med å løse det redaksjonelt. I og med vi ikke har harde koblinger i slike tilfeller, vil løsningen da være å gjøre komparative tekst-søk for å finne likelydende (eller nesten likelydende) kompetansemål. Vurdering av pedagogisk relevans ved treff må da uansett gjøres "for hånd".

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> **Case:** Reuse reference in kompetansemaal-lk20<br>
> **Our ref.:** GREPF-1649<br>
> **Status:** Development completed 04.10.2022<br>

# Reuse reference in kompetansemaal-lk20 between the new and old curriculum on revision
## Background
In the previous versions of Grep (LK06), we expressed curriculum revisions among other things by reusing the competence aim codes that were the same in the different revisions, and in addition adding the attributes erstatter/erstattes-av (replaces/replaced by) on the curricula and competence aim sets involved.

From LK20 onwards, we do not reuse competence aim codes. When a curriculum is revised and a competence aim is carried over unchanged from the previous revision, the reused competence aim gets a new code, while the text is unchanged. We express this by marking competence that is carried over into the revised curriculum, introducing a new link at competence aim level that goes from the revised curriculum to the expired curriculum, called "gjenbruk-av" (reuse of). At curriculum level we keep erstatter/erstattes-av to tie the curriculum revisions together.

When the revised curriculum is published in KL06, this reference will be on the competence aim, so that recipients know that the competence aim has been carried over unchanged from the previous revision. This makes "this has changed" summaries possible, as well as automatic updating of the tagging of learning resources, etc.

## Solution description
kompetansemaal-lk20 is extended with a new reference, "gjenbruk-av". It will be 1:1 or null (not an array/several references).<br>
A simple reference (normal fields: tittel, uri, url-data, grep-type, gyldighet, etc.).

The "gjenbruk-av" relation is one-way, backwards, and is a one-to-one link where the competence aim has been carried over unchanged into the new revision. This is what it looks like in REST for a randomly chosen competence aim (https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM10382):
```json
  "gjenbruk-av": {
    "kode": "KM1829",
    "uri": "http://psi.udir.no/kl06/KM1829",
    "url-data": "https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM1829",
    "tittel": "lytte til og forstå enkel og tydelig tale om personlige og dagligdagse emner",
    "gyldighet": {
      "gyldig-fra": null,
      "gyldig-til": null
    },
```
### JSON-LD and SPARQL (RDF):
In RDF this reference will consist of a simple reference only
```json
  "gjenbruk-av": {
    "uri": "http://psi.udir.no/kl06/KM1829"
    },
```
Where "gjenbruk-av" has the value null, the property will not be shown. In SPARQL searches you will therefore only get hits on competence aims that have a reference.


This specific example has not yet been published in Prod, so for now you will not find it by lookup (the codes will also differ). We can also mention that the validity information will probably always have null values for gyldig-fra/til.

### Clarification
Note that in LK06 we reused the codes of the competence aims that were reused in a new version, while in LK20 we only reuse the text in the new revision. The competence aim then gets a new code, but has a "gjenbruk-av" attribute pointing back to the reused competence aim.

Note also that in LK06 we "reused" competence aims that expressed the same competence in other curricula, that is, not only between revisions. We do not do this in LK20. There is admittedly an attribute for kompetansemaal_lk20 called "samme-som" (same as), but it has not been taken into use so far. It may also be dropped in the next version of Grep, since we have problems solving it editorially. Since we do not have hard links in such cases, the solution will be to do comparative text searches to find identical (or nearly identical) competence aims. Assessing the pedagogical relevance of hits must in any case be done "by hand".
