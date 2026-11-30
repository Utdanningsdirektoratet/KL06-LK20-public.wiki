> For English, see [[Troubleshooting and limitations of the REST API|engFeilsøking]]

# Feilsøking og begrensninger for REST-APIet
Her står det hva du kan forvente av REST-APIet når det gjelder API-nøkkel, begrensninger, caching og feilsvar, og hvordan du finner ut hvorfor et kall ikke gir det du ventet. Se [[API-nøkler]] for hvordan du skaffer nøkkel, [[REST (json)]] for URL-syntaks og [[Oppskrifter]] for ferdige eksempler.

**Innhold**
1. [Blir nøkkelen min brukt?](#1-blir-nøkkelen-min-brukt)
2. [Begrensning på anonyme kall](#2-begrensning-på-anonyme-kall)
3. [Caching og hvor ofte dataene endres](#3-caching-og-hvor-ofte-dataene-endres)
4. [Feilsvar: 404](#4-feilsvar-404)
5. [Store svar og paginering](#5-store-svar-og-paginering)
6. [Skal du hente mye? Bruk dumpen](#6-skal-du-hente-mye-bruk-dumpen)
7. [Fikk du ikke svar på spørsmålet?](#7-fikk-du-ikke-svar-på-spørsmålet)

---

## 1. Blir nøkkelen min brukt?
**En ugyldig eller manglende nøkkel gir ikke en feilmelding.** Kallet får svar (HTTP 200) som vanlig, men behandles som et anonymt kall og telles mot den anonyme kvoten (se punkt 2). Har du skrevet nøkkelen feil eller sendt den i feil header, ser du derfor ingen feil før kvoten er brukt opp.

Du sjekker at nøkkelen blir gjenkjent ved å se på svarheaderne (`-i` i curl viser dem):
```
curl -i -H "x-api-key: <din nøkkel>" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
```
Se etter disse headerne:

| Header | Med gyldig nøkkel | Uten nøkkel, eller med ugyldig nøkkel |
|---|---|---|
| `x-sub-name` | navnet på abonnementet ditt | `anonymous` |
| `x-sub-product` | for eksempel `Ubegrenset tilgang` | `Anonymous` |
| `x-remaining` / `x-total-calls` | finnes ikke | finnes (for eksempel `99` og `100`) |

Står det `anonymous` eller `Anonymous`, ble ikke nøkkelen din brukt. Sjekk at:
- headeren heter nøyaktig `x-api-key`
- nøkkelen er kopiert uten ekstra mellomrom eller linjeskift
- abonnementet i [portalen for API-håndtering](https://grep-apikeys.udir.no/) er aktivt og gjelder produktet «Ubegrenset tilgang»

## 2. Begrensning på anonyme kall
Fra 1. oktober 2026 er anonyme kall (uten nøkkel) begrenset til ca. 100 kall per 60 sekunder. Se [[API-nøkler]]. Anonyme svar har headerne `x-total-calls` (kvoten) og `x-remaining` (hvor mange kall du ca. har igjen).

Tallet er veiledende. `x-remaining` teller ikke helt jevnt ned, så ikke bruk det som en nøyaktig teller.

Med nøkkel (produktet «Ubegrenset tilgang») er det ingen slik begrensning. Skal du bygge noe som kjører jevnlig eller henter mange objekter, bruk derfor alltid nøkkel.

> **Dette undersøker vi:** Vi har foreløpig ikke dokumentert nøyaktig hva du får tilbake når grensen faktisk treffes (statuskode, melding og eventuell `Retry-After`-header), eller om grensen gjelder per IP-adresse eller på annen måte. I våre egne tester (115 anonyme kall på under ett minutt) fikk vi bare vellykkede svar. Skriv koden din slik at den tåler at et kall feiler: sjekk statuskoden, ikke anta at svaret er gyldig JSON, og vent litt før du prøver på nytt. Vi oppdaterer denne siden når vi vet mer.

## 3. Caching og hvor ofte dataene endres
- Vellykkede svar har `Cache-Control: public,max-age=3600`. Du kan altså gjenbruke et svar i en time uten å spørre på nytt.
- Svarene har ikke `ETag` eller `Last-Modified`. Et betinget kall (`If-None-Match`) gir derfor fortsatt hele svaret på nytt.
- Hvert objekt har egenskapen `sist-endret` med tidspunkt for siste endring. Den kan du bruke til å se om noe er endret siden sist du hentet det.
- Dumpen ([[Dump]]) genereres hver natt og er som regel ferdig rundt 00:30.

## 4. Feilsvar: 404
Finnes ikke adressen, får du HTTP 404 med et JSON-svar:
```json
{"message":"UTDANNINGSPROGRAMMER ble ikke funnet","info":null}
```
Det er nesten alltid én av to ting:
- **Feil listenavn.** Navnet på en liste er ikke alltid et enkelt flertall av typenavnet. Utdanningsprogram heter for eksempel `/utdanningsprogram`, ikke `/utdanningsprogrammer`. Slå opp riktig adresse i [Oppskrifter](Oppskrifter#finn-riktig-listeadresse) eller i [[Liste over alle typene i Grep]].
- **Kode som ikke finnes.** Du får 404 hvis koden ikke finnes. Vær spesielt obs på læreplaner: LK20-planer skrives med to tall før bindestreken (`NOR01-08`), mens LK06-planer har ett (`NOR1-05`), og de ligger på hver sin liste (`/laereplaner-lk20` og `/laereplaner`). Se [[Oppskrifter]].

404-svar caches ikke (`Cache-Control: no-cache,no-store`).

**Du får ikke 404 for utgåtte objekter.** Slår du opp en eldre revisjon av en læreplan, for eksempel `NOR01-07` (som ikke lenger gjelder), får du et vanlig svar (200) uten advarsel. Det samme gjelder utgåtte fagkoder og utdanningsprogram. APIet beholder alt, og det er du som må sjekke om objektet gjelder nå: se på `status`, og for læreplaner også `gyldig-fra` og `gyldig-til`. Se [[Oppskrifter]] for hvordan.

## 5. Store svar og paginering
Listene har ikke paginering. Hele listen kommer som ett JSON-array. Listen over alle LK20-læreplaner er for eksempel ca. 300 kB. Bruk `?lang=nob` (eller et annet språk) for å få mindre svar, se [[Oppskrifter]].

Husk også at listene bare inneholder grunnleggende informasjon (kode, tittel, status). Slå opp `url-data` for å få med hele objektet, se [[REST (json)]].

**Noen feltnavn er ulike i listen og i enkeltoppslaget.** I listene over kjerneelementer, kompetansemål, kompetansemålsett og verb (LK20) heter referansen til læreplanen `tilhoerer_laereplan` (med understrek), mens enkeltoppslaget har `tilhoerer-laereplan` (med bindestrek). I listen over programområder heter referansen til utdanningsprogrammet `tilhoerer_utdanningsprogram`, mens enkeltoppslaget har `utdanningsprogram-referanse`. Navnene beholdes slik for ikke å bryte API-kontrakten for v201906. I SPARQL heter egenskapen `u:tilhoerer-laereplan`.

## 6. Skal du hente mye? Bruk dumpen
Skal du hente alt, eller veldig mange objekter, er det raskere og snillere mot tjenesten å laste ned dumpen enn å traversere hele APIet med tusenvis av kall. Se [[Dump]].

## 7. Fikk du ikke svar på spørsmålet?
Se [[Ta kontakt med oss]]. Oppgi gjerne hvilken URL du kalte, tidspunkt, og svaret du fikk (gjerne med headerne fra `curl -i`), men **aldri selve nøkkelen**.
