> For Norwegian, see [[REST (json)|REST-(json)]]

# REST (json)

> **Tips about curricula:**
> Start from
> - https://data.udir.no/kl06/v201906/laereplaner-lk20 for the new curricula (valid from 1 August 2020), and
> - https://data.udir.no/kl06/v201906/laereplaner for those of the LK06 type (those that were valid between 1 August 2006 and 31 July 2020).
>
> See also [[Liste over alle typene i Grep|engListe-over-alle-typene-i-Grep]] to find all available types in Grep that you can list.

If you have used or know our API from before the "curriculum renewal" (_fagfornyelsen_), we recommend starting with the short article _[[Hva er nytt med v201906]]_ (in Norwegian).

# Lists and lookups of instances
Lists are useful for getting references to all instances of the types of objects we offer in Grep. You can then traverse further to get all the information available for a given instance in the list.

**Lists have the following URL syntax:**<br>
`https://data.udir.no/kl06/v{version}/{type}`, for example https://data.udir.no/kl06/v201906/fagkoder

**An instance of a given type has the following URL syntax:**<br>
`https://data.udir.no/kl06/v{version}/{type}/{kode}`, for example https://data.udir.no/kl06/v201906/fagkoder/NOR1260

Note the difference between the expected {type} in a URL request, and "grep-type", which is an attribute found in every instance.
- **NOR1260** occurs in the array http://data.udir.no/kl06/v201906/fagkoder (plural)
- **NOR1260** is of "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode" (singular)

The value for {type} in the GET requests for lists is the "grep-type" in plural form, e.g. "fagkoder". A request for e.g. /kl06/v201906/fagkoder returns an array of all subject codes in Grep, while the same request followed by e.g. /NOR1260 looks up the given instance of the grep-type "fagkode", which is found in the array "fagkoder". There are exceptions to the plural rule, see [[Naming conventions in Grep|engNavnekonvensjoner]].

## Traversing further from lists
The data you get in the JSON objects in the array (per type) is only meant as references for further traversal, and here the attribute "url-data" is the way forward.

> _A classic mistake is to parse directly from the array per type, since these only contain a small amount of basic information. A good rule is to traverse (look up) each element using the reference in the property "url-data" and parse from there._

- See [[Liste over alle typene i Grep|engListe-over-alle-typene-i-Grep]] to find all available types in Grep that you can list.
- See [[Graphs of Grep|engGrafer-om-Grep]] for a simplified model showing how the most important types in Grep are related.


### A note on identifiers
Our REST APIs do not clearly show which are primary keys or foreign keys. But every element in Grep has four different identifiers that can be (and historically have been) used for different purposes/settings, and thus as identifiers (and can be used as primary keys):

Take for example the subject code https://data.udir.no/kl06/v201906/fagkoder/NOR1260:
- "id": "uuid:13d564c8-562a-4ed8-986b-7cc758ae7cd7" (UUID, globally unique)
- "kode": "NOR1260" (unique code within Grep)
- "uri": "http://psi.udir.no/kl06/NOR1260": globally unique, URL-based identifier used in ontology contexts (if you open http://psi.udir.no/kl06/NOR1260 in a browser, you see which grep-type the element is, with links to the formats the element is available in. Append .json to get a version of the URL you can parse from: http://psi.udir.no/kl06/NOR1260.json).
- "url-data": "https://data.udir.no/kl06/v201906/fagkoder/NOR1260" (globally unique, URL-based identifier used for lookup (and traversal) of the data the element holds)

In a REST context we recommend the property "url-data". That way it is easier to get hold of the content behind the reference, and it can also be used as an identifier. Be aware, however, that "url-data" is version-sensitive (see /v201906/ in the path). If you want a permanent URL, use "uri" instead, but then it is a longer way to look up the data (look up the "uri" and then follow the "url-data" value of the URI lookup).

|`i` | For users of [our SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome), it is "uri" that is the key for further traversal/querying, not "url-data"|
|-|:-|

<a name="NS4180"></a>

|`i` |For those who use codes from Grep when tagging learning resources with metadata according to [the NS4180 standard](https://github.com/Utdanningsdirektoratet/ns4180), we recommend using "uri" values, precisely because they are permalinks/"permanent identifiers". As mentioned above, these resolve with the "grep-type" and a "url-data" reference.|
|-|:-|
