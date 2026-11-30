> For Norwegian, see [[Grafer om Grep]]

# Graphs of Grep

> **– A small cheat sheet on how Grep fits together**<br>
> In this article we present a simplified model describing the content of Grep, and you can read a little about how these parts are connected, which will hopefully make it easier to start using data from Grep.

<img align="left" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grep_som_grafer_s_trsp_4_eng.png"><br>
<SUP>_See also [a variant of the graph that also includes the properties that connect the types (in Norwegian)](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grep_som_grafer_s_trsp_4_med_detaljer.png)_</SUP>


If we were to make a graphical representation of Grep, it would be natural to divide it into two graphs:

1. Curriculum graph<br>This part is about everything related to the curricula in LK06 and LK20 and their content, such as competence aim sets and competence aims.

2. Graph for administrative codes<br>The second part consists of administrative data, such as subject codes (including those typically related to assessment, diplomas and other documentation), year levels, and the programme structure with education programmes and underlying programme areas.

The list of element types in this model is not exhaustive. It is only a simplified illustration meant to give an overall impression of the content of Grep and how these elements relate to each other. For a full overview of the types, go to the [[list of all types in Grep|engListe-over-alle-typene-i-Grep]]. All these types also have a number of properties, which are described on the page [Liste over properties/egenskaper i Grep](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/liste_properties) (in Norwegian).

On this page we limit ourselves to describing some main principles for how you can navigate Grep, and what you should know when you want to get an overview of, fetch and traverse the data.

### Some of the most important properties
Here is a list of the most important properties that all elements in Grep have:

- Properties for identification (more or less unique)
  - "id": globally unique (UUID or URI)
  - "kode": unique in Grep (under the namespaces data.udir.no/kl06 and psi.udir.no/kl06)
  - "uri": globally unique URI
    - used for traversal (reference) in an RDF/SPARQL context
  - "url-data": globally unique URI (from v201906 version-specific, in the namespace data.udir.no/kl06/v201906/)
    - used for traversal (reference) in a REST/json context
- Properties for references to other objects
  - either as objects or as lists/arrays
    - here the reference consists of the fixed identifier properties of the referenced objects (follow "url-data" for REST and "uri" for RDF/SPARQL to go to the object being referenced)

This last point is particularly important to notice when you are on one of the type lists (e.g. https://data.udir.no/kl06/v201906/laereplaner-lk20/, which is the list of all curricula of the LK20 type). Each object in this large array does not show the whole curriculum. They are only references that you have to look up, either via "url-data" or "uri" (see also the [[list of all types in Grep|engListe-over-alle-typene-i-Grep]] for more details on this).

**Example of a reference:**<br>
Below is an example of a curriculum that is adopted in Northern Sami (hence the Sami title) and that has references to its competence aim sets:
```json
"kompetansemaalsett": [
      {
        "kode": "KV229",
        "uri": "http://psi.udir.no/kl06/KV229",
        "url-data": "https://data.udir.no/kl06/v201906/kompetansemaalsett-lk20/KV229",
        "tittel": "Gealbomihttomearit ja árvvoštallan jo2 fidnofágalaš oahppoprográmmat",
        "gyldighet": {
          "gyldig-fra": null,
          "gyldig-til": null
        },
        "id": "326a6dac-96dc-4394-903b-7e3a392991e7",
        "grep-type": "http://psi.udir.no/ontologi/kl06/kompetansemaalsett_lk20",
        "status": "https://data.udir.no/kl06/v201906/status/status_publisert"
      },
...etc.
]
```
To get the title of the competence aim set in Norwegian Bokmål, you look up the reference and choose the language there.

Good luck!
