> Norwegian version: [[Overbegrep under Udir-navnerommet]]

# Superordinate concepts in the Udir namespace

> **Grep's proposed definition.** This is a superordinate concept in the Udir namespace `psi.udir.no/ontologi`. The concept is not technically implemented in Grep. It is intended as guidance for understanding the concepts in Grep in the light of an overarching concept framework at Udir.

Grep has its own ontology in the namespace `http://psi.udir.no/ontologi/kl06/` (prefix `u:`). Some concepts in Grep apply across the revisions of the Knowledge Promotion (LK06 and LK20), and in principle also belong in a more general concept framework at Udir, in the namespace `http://psi.udir.no/ontologi/` (prefix `udir:`). Here we describe Grep's proposals for such superordinate concepts.

## What this is, and what it is not
- These are **Grep's proposed definitions**, written so that they can sit under the Udir umbrella as general concepts.
- They are **not technically implemented**: the superordinate concepts do not exist as classes in Grep's data or in the REST API.
- They are **guidance**: the purpose is to understand the concepts in Grep in the light of an overarching concept framework.
- The definitions follow [Termlosen](https://data.norge.no/specification/termlosen) (the Norwegian guidelines for term work).
- The proposal is also available as a Turtle file: [udir-forslag.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/udir-forslag.ttl). Grep's own ontology (`u:`) is in [grep.ttl](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/ontologi/grep.ttl).

## Pages
- [[udir:Laereplan|eng_udir_Laereplan]] (curriculum)
- [[udir:Kompetansemaal|eng_udir_Kompetansemaal]] (competence aim)
- [[udir:Kompetansemaalsett|eng_udir_Kompetansemaalsett]] (set of competence aims)
- [[udir:Reform|eng_udir_Reform]] (reform)
- [[udir:Revisjon|eng_udir_Revisjon]] (revision)

## Superordinate concepts
| Concept | Definition | Technical implementation in Grep |
|:---|:---|:---|
| [udir:Laereplan](eng_udir_Laereplan) | regulation in the curriculum framework that expresses the overall competence a pupil, apprentice, training candidate or participant must have after completing training at a given level or year level in one or more subjects | [u:laereplan](eng_type_laereplan) (LK06), [u:laereplan_lk20](eng_type_laereplan_lk20) (LK20) |
| [udir:Kompetansemaal](eng_udir_Kompetansemaal) | aim in a curriculum that specifies part of the competence a pupil, apprentice, practice candidate or participant must have achieved after completing training at a given level or year level | [u:kompetansemaal](eng_type_kompetansemaal) (LK06), [u:kompetansemaal_lk20](eng_type_kompetansemaal_lk20) (LK20) |
| [udir:Kompetansemaalsett](eng_udir_Kompetansemaalsett) | set of competence aims that applies to specified year levels or levels | [u:kompetansemaalsett](eng_type_kompetansemaalsett) (LK06), [u:kompetansemaalsett_lk20](eng_type_kompetansemaalsett_lk20) (LK20) |
| [udir:Reform](eng_udir_Reform) | extensive, planned change to the content, structure or organisation of the education system | no class |
| [udir:Revisjon](eng_udir_Revisjon) | edition of a reform, with its own national curriculum framework | no class (the revision is evident from the type names) |

## Concepts without a superordinate concept
- Concepts that exist in only one revision (for example core element, interdisciplinary topic, basic skill, word explanation and verb in LK20, and main area and programme subject in LK06) are themselves the concept and have no superordinate concept.
- Main area (LK06) and core element (LK20) have a similar place in the curriculum, but are regarded as different concepts. There is no link between them.
- Concepts that already apply to both revisions (for example subject code and teaching subject) do not need a superordinate concept.

## Background: the ontology work
The superordinate concepts come from the work on an ontology for Grep, described in the SPARQL wiki (in Norwegian):
- [Ontologi for Grep](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engOntologi-for-Grep) collects the articles about the ontology.
- [Eksperimentering med Ontologi, versjon 0.1](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/Eksperimentering-med-Ontologi,-versjon-0.1) (2024) is the first draft where the superordinate concepts are listed: `udir:Laereplan`, `udir:Kompetansemaal` and `udir:Kompetansemaalsett`, with the types for LK06 and LK20 as subclasses. The article is marked as outdated, but shows the thinking behind them.
- In the [Grep sandbox](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen) the superordinate concepts are loaded together with the Grep data, so you can try them out with SPARQL, for example by asking for all instances of `udir:Laereplan` and getting curricula from both LK06 and LK20.

See also [[List of all types / classes in Grep|engListe-over-alle-typene-i-Grep]].
