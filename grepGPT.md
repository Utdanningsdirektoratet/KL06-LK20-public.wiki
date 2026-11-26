> Denne siden er en del av [[videreutvikling]]<br>

---
# Vi tester en egen GPT for Grep

## Bakgrunn

OpenAI lar betalende brukere opprette egne GPT-er som kan tilpasses med spesifikke instruksjoner og innhold. Her ser vi nærmere på hva vår Grep-GPT inneholder og hvordan du kan teste den.

## Treningsdata

<img align="right" width="150" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grepGPT.png">Vår versjon av GPT er fylt med dokumenter om læreplanverket, inkludert grunnlagsdokumenter, forskrifter og fag- og timefordeling. I tillegg inneholder den mye informasjon om hvordan man bruker Grep-data.

Begge Grep-wikiene – denne og den som dekker SPARQL – er konvertert til PDF-er og lagt til i kunnskapsgrunnlaget. Vi har også en egen fil med instruksjoner for å rette opp feil, som for eksempel misforståelser av synonymer eller oppdiktede konsepter.

I tillegg har vi integrert "Actions" som gir direkte tilgang til de tekniske endepunktene for både REST og SPARQL.

## Viktig å vite

Dette er et eksperiment, og feil kan forekomme. Selv om vi gir instruksjoner, kan GPT fortsatt gjøre feil – noe vi også ser i vanlig ChatGPT.

## Prøv grepGPT

Du kan teste GPT-en her:
[https://chatgpt.com/g/g-67daac1e5e2c819180376f7494db524f-grepgpt](https://chatgpt.com/g/g-67daac1e5e2c819180376f7494db524f-grepgpt)

Har du forslag til forbedringer eller oppdager grove feil? Ta kontakt med @amj på [Slack](https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-6i746mfa-9UZ66SuquKrFYEvWvK~0Eg).