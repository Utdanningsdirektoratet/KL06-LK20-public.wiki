> For Norwegian, see [[Hvordan traversere fra fagkode til kompetansemål, og omvendt i REST?|Hvordan-traversere-fra-fagkode-til-kompetansemål,-og-omvendt-i-REST]]

# How do I traverse from subject code to competence aim, and vice versa, in REST?

> This page is part of [[Frequently asked questions|engOfte-stilte-spørsmål]]

## Question:
> _We use Swagger (https://data.udir.no/kl06/swagger/v201906), but we cannot find the foreign keys that would let us, for example, traverse from 'opplaeringsfag' (teaching subject) to 'fagkode' (subject code), or vice versa – from 'fagkode' to 'opplaeringsfag'. The same goes for going from 'kompetansemaal-lk20' (competence aim) to 'opplaeringsfag' or 'fagkode'._

## Answer:
It is true that our REST APIs do not clearly show what are primary and foreign keys. But every element in Grep has four different identifiers that can be used (and historically have been used) for different purposes/settings – and as identifiers they can be used as primary keys:

Take the subject code as an example<br>
https://data.udir.no/kl06/v201906/fagkoder/NOR1204:
- "id": "uuid:76ca56d2-6bcd-47ff-9d89-3d3f873df136" (UUID, globally unique)
- "kode": "NOR1204" (unique in a Grep context)
- "uri": "http://psi.udir.no/kl06/NOR1204" (global, URL-based identifier, used in an ontology context)
- "url-data": "https://data.udir.no/kl06/v201906/fagkoder/NOR1204" (globally unique, URL-based identifier, used for looking up the data the element holds)

See the section [A bit about identifiers](https://github.com/Utdanningsdirektoratet/KL06-LK20-public/wiki/REST-%28json%29#litt-om-identifikatorer) to read more about our recommendations for using identifiers.

If you use Swagger, you get a "Request URL" that looks like this:
https://prod-grep4-rest.azurewebsites.net/v201906/opplaeringsfag
or, if you look it up directly at https://data.udir.no/kl06/v201906/opplaeringsfag,
you get an array of (in this case) 'opplaeringsfag'. But this array does not contain everything that the individual [[teaching subjects|Opplæringsfag]] have. You have to look up each one to see all the data/properties.

If you look up one of the instances you got from the "Request URL", e.g. https://data.udir.no/kl06/v201906/opplaeringsfag/NOR1Z44, you will see that it has the property 'fagkode-referanser' (subject code references).

Below we have illustrated this, based on the model you can find on draw.io. It shows arrows between properties and types/classes, where you can see how to go from subject code to competence aim, and vice versa – from competence aim to subject code (all via 'kompetansemaalsett-lk20' and 'opplaeringsfag'). <br>**Tip: Follow the direction of the arrow.**<br>
![Illustration: Traversing from subject code to competence aim, and vice versa](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/km_til_fagkode.png)<br>
