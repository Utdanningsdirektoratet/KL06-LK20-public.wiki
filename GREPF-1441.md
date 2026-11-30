Denne siden er en del av [[Videreutvikling]]
> For English, see [the English version below](#english)<br>
> <strong>Vår referanse:</strong> GREPF-984<br>
> <strong>Status:</strong> Satt i produksjon 2022-04-06<br>

# URI-oppslag
## Brukerhistorie
Som ekstern bruker ønsker jeg å svar på url'er av typen `https://psi.udir.no/kl06/<kode>` som er verdier som ligger i attributtet `uri:` i API'et. Før v201906, var dette tilgjengelig (se faksimile nedenfor).<br>
![psi-udir-no-faksimile](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/psi-udir-no-faksimile.png)

## Løsningsforslag
- Lage en ny webapp som skal svare på psi.udir.no og gi ut litt info om elementet.
- Ved oppslag, hentes info om elementet fra sparql og presenterer dette.
- Presisering: ikke ha lenke på "type" (etter formen `https://psi.udir.no/ontologi/kl06/<type>` før vi får laget en visning av ontologi (det er en annen oppgave).

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

> <strong>Our reference:</strong> GREPF-984<br>
> <strong>Status:</strong> Put into production 2022-04-06<br>

# URI lookup
## User story
As an external user, I want URLs of the type `https://psi.udir.no/kl06/<kode>`, which are the values in the attribute `uri:` in the API, to respond. Before v201906, this was available (see facsimile below).<br>
![psi-udir-no-faksimile](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/psi-udir-no-faksimile.png)

## Proposed solution
- Make a new web app that responds on psi.udir.no and gives out some information about the element.
- On lookup, information about the element is fetched from SPARQL and presented.
- Clarification: do not link "type" (in the form `https://psi.udir.no/ontologi/kl06/<type>`) until we have made a view of the ontology (that is a separate task).
