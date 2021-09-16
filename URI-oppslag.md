Denne siden er en del av [[Videreutvikling]]
> <strong>Vår referanse:</strong> GREPF-984<br>
> <strong>Status:</strong> Under arbeid (ikke satt i produksjon)<br>
> <strong>NB:</strong> Beskrivelsene nedenfor kan avvike fra den endelige løsningen

## Brukerhistorie
Som ekstern bruker ønsker jeg å svar på url'er av typen `https://psi.udir.no/kl06/<kode>` som er verdier som ligger i attributtet `uri:` i API'et. Før v201906, var dette tilgjengelig (se faksimile nedenfor).<br>
![psi-udir-no-faksimile](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/psi-udir-no-faksimile.png)

## Løsningsforslag
- Lage en ny webapp som skal svare på psi.udir.no og gi ut litt info om elementet.
- Ved oppslag, hentes info om elementet fra sparql og presenterer dette.
- Presisering: ikke ha lenke på "type" (etter formen `https://psi.udir.no/ontologi/kl06/<type>` før vi får laget en visning av ontologi (det er en annen oppgave).