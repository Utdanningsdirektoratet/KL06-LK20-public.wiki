> This page is part of [[Superordinate concepts in the Udir namespace|engOverbegrep-under-Udir-navnerommet]]. Norwegian version: [[udir:Reform|udir_Reform]]

> **Grep's proposed definition.** This is a superordinate concept in the Udir namespace `psi.udir.no/ontologi`. The concept is not technically implemented in Grep. It is intended as guidance for understanding the concepts in Grep in the light of an overarching concept framework at Udir.

# udir:Reform
- URI: `http://psi.udir.no/ontologi/Reform`
- term: reform

## Definition
- @nob: _omfattende, planlagt endring av innholdet, strukturen eller organiseringen av utdanningssystemet_
- @eng: _extensive, planned change to the content, structure or organisation of the education system_

**Note:** In Grep there is one reform: the Knowledge Promotion (KL06). The curriculum renewal (fagfornyelsen) is not a new reform, but a revision of the Knowledge Promotion (see [[KL06, LK06 og LK20 – hva er greia???]]).

## Instances (Grep's proposal)
| Instance | URI | Type | Note |
|:---|:---|:---|:---|
| The Knowledge Promotion (KL06) | `http://psi.udir.no/ontologi/KL06` | reform | |
| LK06 | `http://psi.udir.no/ontologi/LK06` | revision 1 of KL06 | The national curriculum framework for the Knowledge Promotion, introduced from 2006 |
| LK20 (the curriculum renewal) | `http://psi.udir.no/ontologi/LK20` | revision 2 of KL06 | The revision of the Knowledge Promotion (fagfornyelsen), introduced from 2020 |

## Technical implementation in Grep
There is no class or property for this in Grep. Which revision a type belongs to is evident from the name of the type:
- LK06: `laereplan, kompetansemaal, kompetansemaalsett, hovedomraade, programfag`
- LK20: `laereplan_lk20, kompetansemaal_lk20, kompetansemaalsett_lk20, kjerneelement_lk20, tverrfaglig_tema_lk20, grunnleggende_ferdighet_lk20, ordforklaring_lk20, verb_lk20` (the suffix `_lk20`)
- Types that apply to both revisions (for example subject code and teaching subject) do not belong to one revision.

See [[KL06, LK06 og LK20 – hva er greia???]].

The definitions follow [Termlosen](https://data.norge.no/specification/termlosen) (the Norwegian guidelines for term work).
