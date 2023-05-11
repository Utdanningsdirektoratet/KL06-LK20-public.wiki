> Denne siden er en del av [[videreutvikling]]
> 

---
Vår referanse: GREPF-1945, release: 2023-05-11)

# Sortering av rekkefølge på programområde-referanse i opplæringsfag

Dette er en sak som ikke endrer måten å hente data på for de henter data via navngitte egenskaper i APIet, altså at rekkefølgen på elementene i arrayet av referanseobjekter ikke betyr noe.

Ett sted dette betyr noe, er et sammenligningsverktøy vi kjører internt i Grep. Denne gir nå "falske feil" fordi rekkefølgen på elementene avviker mellom de endepunktene som sammenlignes.

I eksempelet nedenfor er programområdene ikke sortert etter "kode" slik vi ønsker:<br>
![image](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/assets/716899/df2fa840-b5a2-406f-947d-063dbbb41f36)<br>
Etter release, vil rekkefølgen starte med BAANG2----, BAANL2---- osv.