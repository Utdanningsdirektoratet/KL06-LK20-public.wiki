> For Norwegian, see [[vurderingsordninger-kapittel]]

# The examination and assessment chapter (vurderingsordninger-kapittel) in laereplan_lk20

## Definisjon | Definition
- @nob: "vurderingsordninger-kapittel": _egenskap for læreplan (LK20) som inneholder kapittelet «Vurderingsordning», fordelt på egne deler (blant annet standpunktvurdering, eksamen for elever og eksamen for privatister)_
- @eng: "examination-and-assessment-chapter": _property of curriculum (LK20) that holds the chapter "Vurderingsordning" (examination and assessment), divided into separate parts (including overall achievement grade, examination for pupils and examination for external candidates)_
---
> Summary:<br>- Do not use "vurderingsordning-kapittel"; use "vurderingsordninger-kapittel" instead in this version of Grep (v201906)<br>- "vurderingsordning-kapittel" will disappear in the next version of Grep<br>- In the next version of Grep we may restructure this whole chapter

> See also the corresponding article in the [SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/vurderingsordninger-kapittel) (in Norwegian)

This page describes how the chapter under the heading "Vurderingsordning" (examination and assessment) in the curriculum is handled in Grep. To get straight to the point, there are two properties of the grep-type laereplan_lk20 that deal with this:
- "vurderingsordninger-kapittel" and
- "vurderingsordning-kapittel" (the old chapter, which is always empty today)

![image](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/vurderingsordninger-kapittel_1.png)<br>
_Excerpt of the chapter in the curriculum_

When the first curricula were written, the whole chapter was gathered in one text object, linked to the property "vurderingsordning-kapittel". Later, the curriculum administrators were instructed to divide this text into the new property "vurderingsordninger-kapittel". This was mainly to meet WCAG requirements for headings such as "Standpunktvurdering" (overall achievement assessment), "Eksamen for elever" (examination for pupils) and "Eksamen for privatister" (examination for external candidates).

We could add the new property "vurderingsordninger-kapittel" without breaking the contract (Grep version), but we could not delete "vurderingsordning-kapittel". Both properties are therefore still present in the REST API, but only "vurderingsordninger-kapittel" has data. In the next version of Grep (the one after v201906) we may restructure this whole chapter.

## In REST (JSON)
- `vurderingsordninger-kapittel` is an object with `overskrift` (heading) and a list `vurderingsordninger`. Each part in the list has its own `overskrift` and `beskrivelse` (description), for example overall achievement assessment, examination for pupils and examination for external candidates.
- `vurderingsordning-kapittel` still exists as a field on all LK20 curricula, but its value is always `null`. (Previously most curricula had data in both fields, and only curricula adopted after March 2021 lacked data in the old one. That is no longer the case.)

## In RDF/SPARQL (JSON-LD)
When the JSON-LD is flattened, neither chapter becomes a node of its own. Instead, the text in each part of `vurderingsordninger-kapittel` becomes a separate property directly on the curriculum:

| Property | Part of the chapter |
|---|---|
| `u:vurderingsordning-standpunkt` | overall achievement assessment |
| `u:vurderingsordning-eksamen-elev` | examination for pupils |
| `u:vurderingsordning-eksamen-privatist` | examination for external candidates |
| `u:vurderingsordning-eksamen-deltaker` | examination for participants (adult education) |
| `u:vurderingsordning-sluttvurdering` | final assessment |
| `u:vurderingsordning-modulvurdering` | module assessment |

The headings (for the chapter and for each part) are not carried over to RDF. The old chapter has no counterpart in RDF: `u:vurderingsordning` exists neither in the ontology nor in the data.

This query shows which parts a curriculum has, here NOR01-08:
```sparql
PREFIX u: <http://psi.udir.no/ontologi/kl06/>
SELECT ?egenskap ?tekst WHERE {
  <http://psi.udir.no/kl06/NOR01-08> ?egenskap ?tekst .
  FILTER(STRSTARTS(STR(?egenskap), "http://psi.udir.no/ontologi/kl06/vurderingsordning-"))
  FILTER(lang(?tekst) = "default")
}
```

See also [DataProperties L–Z](DataProperties_L‐Z#vurderingsordninger-kapittel) (labels and definitions in both languages) and [[Types and properties in Grep; REST vs SPARQL|engTyper-og-egenskaper-i-Grep;-REST-vs-SPARQL#laereplan_lk20]].
