# Welcome to Grep (_"KL06 with both LK06 and LK20"_)
> For Norwegian, see [[Home]]

> <img align="left" width="150" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/udir-logo_med_undertekst_w150.png">
> This wiki is about Grep in general, and Grep's REST API in particular. See also <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome">Grep's SPARQL service</a>.
>
> _Grep is the national database for subjects, curricula, and educational offerings in primary and secondary education. All established curricula in the Knowledge Promotion (Kunnskapsløftet) are entered into Grep. Additionally, it contains code lists ("kodeverk") and information about subjects in primary and secondary education (vgo), including assessment schemes, as well as subject and diploma remarks used in the documentation of the education._
>
> _Grep is not a standalone website, but a database from which web services and others can retrieve data and present it further to end users. Examples of this are [the directorate's own presentation of the content](https://www.udir.no/laring-og-trivsel/lareplanverket/), and [vilbli.no](https://www.vilbli.no), which is an external service. In this way, we are our own data consumer on par with any of our external users._


## Get started
1. **Get an API key.** Register in the [API management portal](https://grep-apikeys.udir.no/), select the product "Ubegrenset tilgang" ("Unlimited access") and create a subscription. Subscriptions are approved manually by the Grep team, so please expect it to take some time, especially outside office hours. See [[API keys|engAPI-nøkler]] for the procedure.
2. **Make a first call.** Send the key in the `x-api-key` header:
   ```
   curl -H "x-api-key: <your key>" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
   ```
3. **Find out what you got.** The response is a JSON object. See [[List of all types in Grep|engListe-over-alle-typene-i-Grep]] to read what the fields mean, and [[REST (json)|engREST-(json)]] for how to list and look up instances. Feel free to try the calls in [[Swagger|engSwagger]]. See also [[Recipes for the REST API|engOppskrifter]] for ready-made examples (subject code, current curriculum, competence aims, language).

> You can also call the API without a key, for example while waiting for approval, but anonymous calls have been throttled with *rate limiting* (approx. 100 calls per 60 seconds) since 1 October 2026. With a key, you avoid this.

## Which way should I choose?
All the ways give the same data. Choose according to what you want to do:

| You want to … | Use | Start here |
|---|---|---|
| build a web service or app that fetches curricula and code lists | **REST (json)** | [[REST (json)\|engREST-(json)]] |
| load the whole dataset into your own database | **Dump** (zip, updated every night) | [[Dump\|engDump]] |
| ask questions across the data and find connections (semantic graph search) | **RDF/SPARQL** | [Grep's SPARQL service](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHvordan-bruke-Greps-SPARQL-tjeneste) |

The documentation is divided into two GitHub wikis: **this one** deals with the regular API (REST), and the **[SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome)** deals with the same data as RDF. If you come from the SPARQL wiki and want to see what a property is called in JSON, you will find it in [[Types and properties in Grep; REST vs SPARQL|engTyper-og-egenskaper-i-Grep;-REST-vs-SPARQL]].

You are also welcome to use [our open Slack channel](https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-4gyicqzjm-exGfMhF0R7P5gZg1zvn8wA) to follow notifications and ask questions. You can also write to [teknisk.grep@udir.no](mailto:teknisk.grep@udir.no).

## Licence and terms of use
The data in Grep is open and can be used freely, including commercially, under the [Norwegian Licence for Open Government Data (NLOD)](https://data.norge.no/nlod/en). State the Norwegian Directorate for Education and Training as the source, for example like this: "Contains data under NLOD, made available on data.udir.no". See the [terms of use](https://www.udir.no/om-udir/data/vilkar-for-bruk/#en) for details, including that Udir's logo must not be used without a specific agreement.

## What does Grep contain?
[<img align="left" width="300" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grep_som_grafer_l_trsp_eng.png">](../wiki/engGrafer-om-Grep)
Grep mainly consists of two main parts.

1. The curriculum sphere<br>The first can be called the "curriculum sphere," i.e., everything related to the curricula in LK06 and LK20 and their content, such as competence aim sets and competence aims.

2. The administrative sphere<br>The second part consists of administrative data, such as subject codes (including those typically related to assessment, diplomas, and other documentation), year levels, and the educational structure with education programmes and underlying programme areas.

In the article [[Graphs of Grep|engGrafer-om-Grep]] you will see a slightly more detailed model describing the content of Grep and read about how these parts are connected, which will hopefully make it easier to start using data from Grep.

## Current version of Grep: v201906
<img align="left" width="100" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/kontinuerlig_arbeid_hv_bg.png" /> We are continuously working on further development and improving Grep. The current version includes both the old curricula in LK06 and the new ones that came with LK20 (also called the curriculum renewal/fagfornyelsen), as well as other code lists for both LK06 and LK20.

Remember that versions of Grep must not be confused with versions of content elements, e.g., versions of the various curricula.

> See also (both in Norwegian):
> * [[Versioning policy|engVersjoneringspolicy]] (with list of available versions)<br>
> * [[KL06, LK06 og LK20 – hva er greia???|KL06, LK06 og LK20 – hva er greia]]

## Further reading
- [[List of all types in Grep|engListe-over-alle-typene-i-Grep]]: all classes/types in the data model, with descriptions
- [[Graphs of Grep|engGrafer-om-Grep]]: how the parts fit together
- [[Ordliste]] (Norwegian and English side by side): the terms we use
- [[Ofte stilte spørsmål]] (in Norwegian)
- [[More in depth|engMer-i-dybden]]: selected topics
