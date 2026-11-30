# Cheat sheet for our Swagger solution

> For Norwegian, see [[Swagger]].

> Feel free to suggest changes and improvements

Some of the GET requests in Grep's Swagger solution are not very intuitive when it comes to which values can be entered in the fields {type}, {kode}, {format} etc. Here we describe what to expect for the different kinds of GET requests.

Note the difference between the expected {type} in a URL request, and "grep-type" as an attribute in every instance.
- **NOR1260** occurs in the array http://data.udir.no/kl06/v201906/fagkoder (plural)
- **NOR1260** is of "grep-type": "http://psi.udir.no/ontologi/kl06/fagkode" (singular)

The value for {type} in the GET requests below is the grep-type in plural form, e.g. "fagkoder". A request for e.g. /kl06/v201906/fagkoder returns an array of all subject codes in Grep, while the same request followed by e.g. /NOR1260 looks up the given instance of the grep-type "fagkode".

See also [[List of all the types in Grep|engListe-over-alle-typene-i-Grep]]

> _TODO:_
_Write more about {filter} and {format}_

## Links to the Swagger solution
* UI: https://data.udir.no/kl06/swagger/ui/
* Definitions:
  * v201906: https://data.udir.no/swagger/docs/201906

Remember that anonymous REST calls are rate limited; use an API key, sent as the HTTP header `x-api-key`. See [[API keys|engAPI-nøkler]] and [[Troubleshooting|engFeilsøking]].
