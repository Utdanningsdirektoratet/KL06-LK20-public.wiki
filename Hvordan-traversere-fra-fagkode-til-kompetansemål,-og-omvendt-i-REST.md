> For English, see [[How do I traverse from subject code to competence aim, and vice versa, in REST?|engHvordan-traversere-fra-fagkode-til-kompetansemål,-og-omvendt-i-REST]]

# Hvordan traversere fra fagkode til kompetansemål, og omvendt, i REST?

> Denne siden er en del av [[Ofte stilte spørsmål]]

## Spørsmål:
> _Vi bruker Swagger (https://data.udir.no/kl06/swagger/v201906), men vi finner ikke fremmednøklene som gjør at vi for eksempel kan traversere fra 'oppleringsfag' til 'fagkode', eller omvendt - fra 'fagkode' til 'opplaeringsfag'. Det samme fra 'kompetansemaal-lk20' til 'opplaeringsfag' eller 'fagkode'._

## Svar:
Det stemmer at REST-API-ene våre ikke viser tydelig hva som er primær- eller fremmednøkler. Men alle elementene i Grep har fire ulike identifikatorer som kan brukes (og historisk har vært brukt) til ulike formål/settinger - og da som idetifikatorer (og kan dermed brukes som primærnøkler):

Ta for eksempel fagkoden<br>
https://data.udir.no/kl06/v201906/fagkoder/NOR1260:
- "id": "uuid:13d564c8-562a-4ed8-986b-7cc758ae7cd7" (UUID, globalt unik)
- "kode": "NOR1260" (unik i Grep-sammenheng)
- "uri": "http://psi.udir.no/kl06/NOR1260" (globalt, URL-basert identifikator, brukt i ontologi-sammenheng),
- "url-data": "https://data.udir.no/kl06/v201906/fagkoder/NOR1260" (globalt unik, URL-basert identifikator, brukt for oppslag av data som elementet har)

Se kapittelet [Litt om identifikatorer](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/REST-%28json%29#litt-om-identifikatorer) for å lese mer om våre anbefalinger om bruk av av identifikatorer.

Hvis du bruker Swagger, har du f.eks en "Request URL" som ser slik ut:
https://prod-grep4-rest.azurewebsites.net/v201906/opplaeringsfag
eller hvis du slår opp direkte i https://data.udir.no/kl06/v201906/opplaeringsfag,
får du opp et array av (i dette tilfellet) 'opplaeringsfag'. Men dette arrayet inneholder ikke alt som de enkelte [[opplæringsfagene|Opplæringsfag]] har. Du må slå opp de enkelte for å se alle dataene/egenskapene.

Hvis du slår opp en av forekomstene du fikk i "Request URL", f.eks. https://data.udir.no/kl06/v201906/opplaeringsfag/NOR1Z44, vil du se at den har egenskapen 'fagkode-referanser'.

Nedenfor har vi illustrert dette, basert på modellen du kan finne på draw.io. Den viser piler mellom egenskaper og typer/klasser hvor du kan se hvordan du kan gå fra fagkode til kompetansemål, og omvendt - fra kompetansemål til fagkode (alt via 'kompetansemaalsett-lk20' og 'opplaeringsfag'). <br>**Tips: Følg pilens retning.**<br>
![Illustrasjon: Traversere fra fagkode til kompetasemål, og omvendt](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/km_til_fagkode.png)<br>
