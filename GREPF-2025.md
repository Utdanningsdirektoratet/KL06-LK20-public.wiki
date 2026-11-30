> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>
> 

---
Vår referanse: GREPF-2025, release: 2023-05-11)

# Sortering av rekkefølge på programområde-referanse i opplæringsfag

Dette er en sak som ikke endrer måten å hente data på for de henter data via navngitte egenskaper i APIet, altså at rekkefølgen på elementene i arrayet av referanseobjekter ikke betyr noe.

Ett sted dette betyr noe, er et sammenligningsverktøy vi kjører internt i Grep. Denne gir nå "falske feil" fordi rekkefølgen på elementene avviker mellom de endepunktene som sammenlignes.

I eksempelet nedenfor er programområdene ikke sortert etter "kode" slik vi ønsker:<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-2025_1.png)<br>
Etter release, vil rekkefølgen starte med BAANG2----, BAANL2---- osv.

Denne endringen vil ikke påvirke SPARQL-søket, men som et tips kan vi ta med en spørring som lister opplærignsfag med programområde-koblinger, sortert etter hvor mange programområder det er i arrayet. Max p.t. er 107:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select distinct ?opplaeringsfag 
                (GROUP_CONCAT(?poKode; separator=", ") AS ?po2) 
                (COUNT (distinct ?po ) as ?antallPo) 
where { 
    ?opplaeringsfag a u:opplaeringsfag ;
        u:programomraader-referanse ?po .
    ?po u:kode ?poKode .  
} 
GROUP BY ?opplaeringsfag
ORDER BY  DESC(?antallPo)
```
Se [SPARQL-wikien vår](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker) for hjelp til å kjøre slike spørringer

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

Our reference: GREPF-2025, release: 2023-05-11

# Sorting the order of programme area references in training subjects

This change does not affect how you fetch data, for those who fetch data via named properties in the API; that is, the order of the elements in the array of reference objects does not matter.

One place where it does matter is a comparison tool we run internally in Grep. It now gives "false errors" because the order of the elements differs between the endpoints being compared.

In the example below the programme areas are not sorted by "kode" as we want:<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/GREPF-2025_1.png)<br>
After the release, the order will start with BAANG2----, BAANL2---- etc.

This change will not affect SPARQL search, but as a tip we include a query that lists training subjects with programme area links, sorted by how many programme areas there are in the array. The maximum at present is 107:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select distinct ?opplaeringsfag 
                (GROUP_CONCAT(?poKode; separator=", ") AS ?po2) 
                (COUNT (distinct ?po ) as ?antallPo) 
where { 
    ?opplaeringsfag a u:opplaeringsfag ;
        u:programomraader-referanse ?po .
    ?po u:kode ?poKode .  
} 
GROUP BY ?opplaeringsfag
ORDER BY  DESC(?antallPo)
```
See [our SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#graphdb-workbench-for-mennesker) (in Norwegian) for help running queries like this
