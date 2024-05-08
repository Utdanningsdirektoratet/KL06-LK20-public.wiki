> Denne siden er en del av [[videreutvikling]]<br>

---
Vår referanse: GREPF-2290, release-dato: 2024.04.15

# Bug: Enkelte typer som manglet 'status' i detaljvisning
Gjelder følgende oppslag:
- dokumenttype
- eksamensformer
- eksamensordninger
- karakterer
- loepstype
- merkelapper
- merknadstype
- oppgave
- opplaeringssted
- programomraadetype
- sensur
- sluttkompetanse
- status
- trekkordninger
- utdanningsprogramtype
- vurderingsuttrykk

## Testing:
Spør mot detaljvisning av forekomster av oppslagselementene over og se at de inneholder "status":<br>
URL: .../v201906/[oppslag]/[kode]<br>
Eksempel: https://data.udir.no/kl06/v201906/merknadstype/merknadstype_fagmerknad<br>
![image](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/assets/716899/a72d53fc-ae40-4794-9d39-e2ca861e7107)



