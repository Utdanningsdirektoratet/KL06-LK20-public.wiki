# API-nøkler i Grep

> For English, see [[API keys|engAPI-nøkler]]

Fra og med høsten 2026 har Utdanningsdirektoratet innført API-nøkler for tilgang til Grep-data (REST, ikke SPARQL). Dette gjøres for å sikre stabil drift, gi bedre innsikt i bruksmønstre og forenkle teknisk støtte til våre brukere.

> Håndhevingen av API-nøkler er startet. [Se tidsplan lenger nede på denne siden](#tidsplan-for-innf%C3%B8ring)

## Slik skaffer du API-nøkkel
Alle brukere, av REST-APIet, må registrere seg og generere en nøkkel via vår portal:

👉 **[Portal for API-håndtering (Azure API Management)](https://grep-apikeys.udir.no/)**

### Fremgangsmåte:
1. [Logg inn eller registrer en ny bruker i portalen](https://grep-apikeys.udir.no/).
2. Velg produktet "Ubegrenset tilgang" (Vi kommer bare til å ha ett "produkt").
3. Opprett et abonnement ("Subscription"), og skriv gjerne firmanavn/navn på produktet ditt e.l.<br>
Tips til navn: "Grep" er et dårlig navn, "Lånekassen prod" er et bra navn. Husk at meningen er at vi lett kan gjenkjenne dere for å finne ut hvem vi skal ta kontakt med om vi trenger det.
4. Du vil få tildelt en **Primary Key** og en **Secondary Key** (begge kan brukes) etter en manuell godkjenning hos oss. Abonnementet godkjennes manuelt av Grep-teamet, så du må regne med at det kan ta litt tid, særlig utenfor kontortid. Du kan bruke APIet uten nøkkel i mellomtiden, men da er kallene strupet (se [tidsplanen](#tidsplan-for-innf%C3%B8ring)).

## Implementering
Nøkkelen skal inkluderes som en HTTP-header i alle forespørsler.

* **Header-navn:** `x-api-key`
* **Verdi:** `din_api_nøkkel_her`

### Eksempel (REST):
`GET https://data.udir.no/kl06/v201906/aarstrinn/aarstrinn1`  
`Header: x-api-key: 123456789abcdef...`


---

## Tidsplan for innføring
Vi fulgte en trinnvis plan med overgangsperiode i sommer for å sikre at alle brukere rekker å legge om sine systemer:

| Dato | Fase | Effekt |
| :--- | :--- | :--- |
| **1. juni 2026** | **Lansering** | API-nøkler ble tilgjengelige. Bruk var valgfritt, men anbefalt. |
| **3. august 2026** | **Varsling** | Direkte oppfølging for å fange opp identifiserte storkonsumenter som fortsatt kjørte anonymt. |
| **1. oktober 2026** | **Håndheving** | Anonyme kall (uten nøkkel) er begrenset via **Rate Limiting** (ca. 100 kall per 60 sekunder, eller ca. 1,6 per sekund). |

## Hvorfor innfører vi dette?
* **Bedre støtte:** Vi kan identifisere hvem som sender forespørselen og gi målrettet hjelp ved feil.
* **Stabilitet:** Vi kan begrense (throttle) trafikk fra enkeltaktører som utilsiktet overbelaster tjenesten.
* **Sikkerhet:** Beskyttelse mot misbruk og sikring av tjenestekvalitet for alle.

Har du fått nøkkel? Prøv kallene i [[Oppskrifter]]. Virker det ikke som forventet? Se [[Feilsøking]].

---
*Vår ref: GREPF-2653 og GREPF-2838*