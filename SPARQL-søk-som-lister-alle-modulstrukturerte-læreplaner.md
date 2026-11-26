> *Denne artikkelen er et vedlegg til "[[Modulstrukturerte læreplaner]]"*
>
> *Se også [egen wiki om Greps SPARQL-tjeneste](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki)*
--- 
<br><br>
Gjennom Greps SPARQL-tjeneste kan du enkelt hente opp alle modulstrukturerte læreplaner.
Gå til [veiledningen i SPARQL-wikien vår](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste), under overskriften "[Workbench (for mennesker)](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#workbench-for-mennesker)" for å se hvordan du kjører spørringer i beta-miljøet vårt, https://sparql-beta-data.udir.no/#/dataset/repositories/query (bruk https://sparql-data.udir.no/#/dataset/repositories/query til produksjonsformål).

Men her er kortversjonen av "oppskriften":
1. Gå til https://sparql-beta-data.udir.no/#/dataset/repositories/query (du trenger ikke logge inn eller velge repo)
1. Kopier spørringen nedenfor og lim den inn i spørrevinduet, i stedet for teksten som står der
1. Klikk kjør-knappen (▶) eller trykk `Ctrl`+`Enter`.

```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	?lpKode a u:laereplan_lk20 ;
       u:tittel ?tittel ;
       u:merkelapper d:for_voksenopplaering ;
       u:opplaeringsnivaa ?opplaeringsnivaa
    FILTER(LANG(?tittel)="default")
}
ORDER BY ?opplaeringsnivaa ?lpKode
```
Resultat (i skrivende stund):<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/SPARQL-sk-som-lister-alle-modulstrukture_1.png)<br>
<sup>*utsnitt av resultatet av spørringen*</sup>

<br><br>
**Tips:**<br>
Du kan også hente resultatet i flere formater:<br>
![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/SPARQL-sk-som-lister-alle-modulstrukture_2.png)<br>
<sup>*Hvis du vil kjøre spørringer maskinelt, se [endepunkt for maskiner](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Hvordan-bruke-Greps-SPARQL-tjeneste#endepunkt-for-maskiner)*</sup>
