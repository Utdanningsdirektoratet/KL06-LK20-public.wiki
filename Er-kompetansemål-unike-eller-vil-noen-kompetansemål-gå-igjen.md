> For English, see [[Are competence aims unique, or will some competence aims recur?|engEr-kompetansemål-unike-eller-vil-noen-kompetansemål-gå-igjen]]

# Er kompetansemål unike, eller vil noen kompetansemål gå igjen?

> Denne siden er en del av [[Ofte stilte spørsmål]]

## Spørsmål:
> Er kompetansemål unike eller vil noen kompetansemål gå igjen? Dvs. kan et kompetansemål i norsk på 2. trinn også gå igjen i f.eks. norsk på 4. trinn, eller eksisterer bare hvert kompetansemål ett enkelt sted? Kan de opptre på tvers av fag?

## Svar:
_NB: Dette svaret gjelder LK-20-innhold. I LK06-planer er det "gjenbruk" av kompetansemål._

Ja, hvert kompetansemål er unikt, og vil ha sin egen kode. Det er altså en av endringene fra forrige versjon – nemlig at vi ikke lenger "gjenbruker" kompetansemål. Når det er sagt, vil du finne flere likelydende kompetansemål, både innenfor samme læreplan (men da fordelt på ulike kompetansemålsett) og på tvers av læreplaner, men da har de som sagt egne koder.

## Likelydende kompetansemål innenfor samme læreplan:
I f.eks. læreplanen mat09-01, "[Læreplan i matematikk fellesfag Vg1 teoretisk (matematikk T)](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv35)" ([JSON](https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT09-01)), vil du kunne finne flere likelydende kompetansemål mellom kompetansemålsettene (og igjen -  alle med hver sin kompetansemål-kode). Dette er da et eksempel på en læreplan der kompetansemålsettene ikke nødvendigvis bare handler om trinn, men ulike målgrupper innenfor samme nivå i samme plan:

- [1T](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv42) ([KV42](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV42))
- [1T-Y BA](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv43) ([KV43](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV43))
- [1T-Y EL](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv39) ([KV39](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV39))
- [1T-Y FD](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv41) ([KV41](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV41))
- [1T-Y DT](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv45) ([KV45](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV45))
- [1T-Y HS](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv40) ([KV40](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV40))
- [1T-Y IM](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv44) ([KV44](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV44))
- [1T-Y NA](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv38) ([KV38](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV38))
- [1T-Y RM](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv37) ([KV37](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV37))
- [1T-Y SR](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv36) ([KV36](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV36))
- [1T-Y TP](https://www.udir.no/lk20/mat09-01/kompetansemaal-og-vurdering/kv35) ([KV35](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV35))

der BA, EL FD osv refererer til utdanningsprogram - altså et eget kompetansemålsett i dette faget for de som tar, f.eks [BA](https://data.udir.no/kl06/v201906/utdanningsprogram/BA), "[Bygg og anlegg](https://www.udir.no/kl06/BA)" osv.

I bildet nedenfor, har vi stilt to kompetansemålsett ved siden av hverandre, og da ser du at flere av kompetansemålene er likelydende, og det siste som bare nesten er likelydende.<br>

![Illustrasjon: diff mellom to kompetansemålsett](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/diff_to_km.png)<br>

Så til den siste delen av spørsmålet - om norsk på 2. og 4. trinn.<br>
Nei, innenfor samme læreplan, og samme årstrinn, vil det ikke forekomme likelydende kompetansemål i flere kompetansemålsett. Et lite tips kan være å se på kompetansemålsettets "benyttes-paa-aarstrinn" i kildekoden.

## Kan de opptre på tvers av fag?
Nei ikke med samme kode, men du vil kunne finne flere eksempler på at du har likelydende kompetansemål, for eksempel:<br>
**Læreplan:**  [Læreplan i matematikk fellesfag Vg1 praktisk (matematikk P)](https://www.udir.no/lk20/mat06-04/) ([json](https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT08-01)),
- Kompetansemålsett: [Kompetansemål og vurdering matematikk 1P](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/kv31) (json)
- Kompetansemål: [KM372](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM372) (json)

og

Læreplan: [Læreplan i matematikk fellesfag 2P-Y – Vg3 påbygging til generell studiekompetanse](https://www.udir.no/lk20/mat06-04) ([json](https://data.udir.no/kl06/v201906/laereplaner-lk20/MAT06-04))<br>

- Kompetansemålsett: [Kompetansemål og vurdering matematikk 2P-Y](https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV47) (json)
- Kompetansemål: [KM460](https://data.udir.no/kl06/v201906/kompetansemaal-lk20/KM460)

har begge kompetansemålet: "bruke digitale verktøy i utforsking og problemløysing knytt til eigenskapar ved funksjonar, og diskutere løysingane"

## Konklusjon:
Alle kompetansemål er unike, med hver sin kompetansemålkode i hver sin kontekst.
