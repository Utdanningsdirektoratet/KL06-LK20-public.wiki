# Om hvordan vurderingsordning er løst forkjellig i REST og RDF

> Denne artikkelen bør ses i lys av artikkelen i SPARQL-wikien, _<a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Forflatning-av-objekter-og-oppløfting-av-attributter,-JSON-VS-JSON-LD">Forflatning av objekter og oppløfting av attributter, JSON VS JSON-LD</a>_, som forklarer **hvorfor** det er forskjellig løst. Artikkelen nedenfor viser et eksempel på **hvordan**.

## Beskrivelse av løsningen i REST
Vi tar fagkoden <a href="https://data.udir.no/kl06/v201906/fagkoder/ADI2001">ADI2001</a> som eksempel. Dette er en fagkode som har vurderingsordning for både elever og privater, uttrykt gjennom attributtet ```elevtype``` (se rød ring i bildet under) for hver vurderingsordning i arrayet ```vurderingsordning```. 

```vurderingsordning``` har en rekke attributter som er objekter i objektene for hver vurderingsordning i arrayet, og ```elevtype``` definerer hvem vurderingsorningen er for. På den måten kan fagkoden brukes av både elever og privatister.
![REST-objekt 'vurderingsordning'](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/blob/master/wiki-img/rest-eksempel_vurderingsordning.png)<br>

> artikkelen er ikke ferdig...