


```SPARQL
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
PREFIX d: <http://psi.udir.no/kl06/>
select * where { 
	?s a u:laereplan_lk20 ;
       u:tittel ?tittel ;
       u:merkelapper d:for_voksenopplaering ;
       u:opplaeringsnivaa ?opplaeringsnivaa
    FILTER(LANG(?tittel)="default")
}
ORDER BY ?opplaeringsnivaa
```
Resultat (i skrivende stund):<br>
![image](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/assets/716899/5521b491-b78c-48e5-8d2d-69237fc38747)<br>
