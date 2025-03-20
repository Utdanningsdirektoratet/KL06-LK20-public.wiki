> Denne siden er en del av [[videreutvikling]]<br>

---
# Vi tester ut en egen GPT for Grep


## Bakgrunn
OpenAi tilbyr betalte brukere å kunne opprette egne GPTer som kan trenes opp med egne instruksjoner og spesifikt innhold. Hvordan dette fungerer tar vi ikke opp her, men nøyer oss med å si litt om hva GPTen er trent opp med, og hvor du kan finne den.

## Treningsdata
<img align="right" width="150" src="https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/grepGPT.png">Vårt lille hjørne av GPT er foret med mange dokumenter som handler om læreplanverket generelt (grunnlagsdokumenter for læreplanverket, forskriften fag- og timefordeling osv), men også en mende dokumenter som handler om hvordan brukere av Grep-data nettopp kan gjøre det; bruke data fra Grep. Begge wikiene – den du leser nå, og den som handler om Gpres SPARQL-univers er konvertert til to store PDF-er, som er lagt sammen med de tidligere nevnte grunnlagsdokumentene. Vi har også en egen fil som er "instruksjoner" som vi vedlikeholder når vi oppdager at GPTen bommer grovt. Det kan være synonymer som den ikke har fanget opp, eller det kan være at GPTen dikter opp konsepter som ikke finnes. Her er det mulig å stramme opp, og gi egne instruksjoner som gjør at GPTen forhåpentligvis fanger dette opp og svarer mer presist.

I tillegg har vi lagt inn såkalte "Actions", som er en faktisk kobling mot de tekniske endepunktene, både for REST og SPARQL.

## "Disclaimer"
Vi understreker at dette bare er et forsøk, og at feil kan forekomme. Selv om vi kan instruere en del, så er det ikke til å komme bort fra at chatGPT kan gjøre feil. Det er vi allerede vandt til i vanlig chatGPT.

## Peker til grepGPT
Her er URLen for deg som har lyst til å teste:<br>
https://chatgpt.com/g/g-67daac1e5e2c819180376f7494db524f-grepgpt

Hvis du kommer over noen grove feil, eller har forslag til instruksjoner eller dokumenter vi kan legge inn i kunnskapsgrunnlaget, er det bare å si ifra til @amj på [Slack](https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-6i746mfa-9UZ66SuquKrFYEvWvK~0Eg)