> Dette er en kladd

# Egenskapene "gyldighet" og "gyldighetsperiode"

Liste over grep-typer som har egenskapen gyldighet, med punktliste over egenskaper (json-objekter) der gyldighet er med (og om gyldig-fra/til har verdien "null" eller om datoer er fylt ut

### gyldighet (med gyldig-fra/til)
- fagtype
   - opplaeringsnivaa, null
- fagomraade
   - fagkategori, null
- hovedomraade
   - underliggende-hovedomraader, null
- kjerneelement_lk20
   - tilhoerer-laereplan, null
- kompetansemaal
   - "self" TODO: forklar
   - tilhoerende-kompetansemaalsett, null
- kompetansemaal_lk20
   - tilknyttede-kjerneelementer/referanse, null
   - tilknyttede-grunnleggende-ferdigheter, null
   - bygger-paa/referanse, null
   - tilhoerer-kompetansemaalsett, null
   - tilhoerer-laereplan, null
   - benyttes-paa-aarstrinn??? sjekk
   - etter-aarstrinn??? sjekk
- kompetansemaalsett, 
   - etter-fag, datoer
   - programfag, null
   - kompetansemaal, null
   - kompetansemaal/tilhoerer-hovedomraade, null
   - tilhoerer-laereplan, null
   - benyttes-paa-aarstrinn, null
   - etter-aarstrinn, null
- kompetansemaalsett_lk20,
   - kompetansemaal, null
   - etter-fag, dato
   - benyttes-paa-aarstrinn, dato
   - etter-aarstrinn, dato
   - tilhoerer-laereplan, null
- laereplan
   - fagtype, null
   - tilgjengelige-spraak, null
   - opplaeringsnivaa, null
   - erstatter, null
   - erstattes-av, null
   - merkelapper, null
- laereplan_lk20
   - fagtype, null
   - tilgjengelige-spraak, null
   - opplaeringsnivaa, null
   - erstatter, null
   - erstattes-av, null
   - ordforklaring, null
   - merkelapper, null
   - kjerneelementer, null
   - tverrfaglige-temaer/referanse, null
   - grunnleggende-ferdigheter/referanse, null
   - kompetansemaalsett, null
- merkelapp
   - tilknyttede-fag, null
   - tilknyttede-laereplaner, null
- merknad
   - opplaeringsnivaa, null
- opplaeringsfag
   - merkelapper, null
   - programomraader-referanse, dato
   - laereplan-referanse, dato
   - laereplan-referanse/tilhoerende-kompetansemaalsett, dato
   - fagkode-referanser, dato
   - fagomraade-referanser, null
   - fagtype, null
   - opplaeringsnivaa, null
   - bygger-paa-fag, null
   - for-aarstrinn, null
   - erstatter, null
   - erstattes-av, null
- ordforklaring_lk20
   - tilhoerer-laereplan, null
- programfag
   - underliggende-hovedomraader, null
- programomraade
   - merkelapper, null
   - utdanningsprogram-referanse, null
   - aarstrinn, null
   - bygger-paa-programomraade, null
   - erstatter, null
   - erstattes-av, null
- tidligere-navn
   - tidligere-navn-for, dato (alltid begge)
- utdanningsprogram
   - erstatter, null
   - erstattes-av, null
- verb_lk20
   - tilhoerer-laereplan, null


### gyldighetsperiode (med gf/t)
   - laereplan
   - laereplan_lk20
   - merknad







