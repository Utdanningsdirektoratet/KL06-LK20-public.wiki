> For Norwegian, see [[Faktasnutt om context i JSON‐LD|Faktasnutt-om-context-i-JSON‐LD]]

# Fact snippet about context in JSON-LD

> This is a fact snippet for the article [[Types and properties in Grep; REST vs SPARQL|engTyper-og-egenskaper-i-Grep;-REST-vs-SPARQL]]


### Fact snippet: What is `@context` in JSON-LD?

At the very start of a `.jsonld` file you will find a field called `@context`. This is a key component of JSON-LD, and it is what makes the data *become* Linked Data, that is, RDF (and thus available to SPARQL queries).

`@context` works as a kind of "lookup book" that says what all the field names in the document mean. It gives the short forms (e.g. `"tittel"`, `"status"`, `"kode"`) an unambiguous URI, so that both machines and humans understand that `"tittel"` in this dataset means the same as `http://psi.udir.no/ontologi/kl06/tittel`.

```json
  "@context": {
    "@vocab": "http://psi.udir.no/ontologi/kl06/",
    "uriId": "@id",
    "uri": {
      "@type": "@id"
    },
    "url-data": {
      "@type": "@id"
    },
    "grepType": "@type",
    "grep-type": {
      "@type": "@id"
    },
    "verdi": "@value",
    "spraak": "@language",
    "status": {
      "@type": "@id"
    }
  },
```

Note that:
- `@id` and `@type` are standard RDF fields.
- Fields such as `tittel` and `status` get a more detailed definition of *both* what they point to (URI) and how they are structured (e.g. with a language container or ID type).
- It is `@context` that makes it possible to use SPARQL against this data.

Here is a table showing the relationship between the field names in the data, the definitions in `@context`, and what it means in practice:

| Field in JSON       | Definition in `@context`                         | What it means (simply explained) |
|---------------------|--------------------------------------------------|----------------------------------|
| `@vocab`            | `"http://psi.udir.no/ontologi/kl06/"`           | Base for all field names without an explicit URI |
| `uriId`             | `"@id"`                                          | This field is to be interpreted as the object's own ID |
| `grepType`          | `"@type"`                                        | The object's RDF type – which "class" it belongs to |
| `grep-type`         | `{ "@type": "@id" }`                         | This field is a URI to another resource (not a text string) |
| `uri`               | `{ "@type": "@id" }`                         | Also a URI – typically an external link or identifier |
| `url-data`          | `{ "@type": "@id" }`                         | URI to the data resource itself on the web (used as a link) |
| `verdi`             | `"@value"`                                       | Used as the actual content of a text (in language-versioned texts) |
| `spraak`            | `"@language"`                                    | Which language the text is in (nob, nno, eng, sme, default, etc.) |
| `status`            | `{ "@type": "@id" }`                         | This is a reference to a URI that describes the status of the element (e.g. published/expired) |

You do not need to understand the whole `@context` object in order to use the data – but it is useful to know that it exists, and what it does.


> [Read more about our SPARQL solution in its own wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome)
