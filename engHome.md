# Welcome to Grep (_"KL06 with both LK06 and LK20"_)
> <img align="left" width="150" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/udir-logo_med_undertekst_w150.png">
> This wiki is about Grep in general, and Grep's REST API in particular. See also <a href="https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki">Grep's SPARQL service</a>.
>
> _Grep is the national database for subjects, curricula, and educational offerings in primary and secondary education. All established curricula in the Knowledge Promotion (Kunnskapsløftet) are entered into Grep. Additionally, it contains code works and information about subjects in primary and secondary education (vgo), including assessment schemes, as well as subject and diploma remarks used in the documentation of the education._
>
> _Grep is not a standalone website, but a database from which web services and others can retrieve data and present it further to end users. Examples of this are [the directorate's own presentation of the content](https://www.udir.no/laring-og-trivsel/lareplanverket/), and [vilbli.no](https://www.vilbli.no), which is an external service. In this way, we are our own data consumer on par with any of our external users._


## The documentation is divided into two GitHub wikis
- **This one** which deals with what we often refer to as "the regular API"
- **[SPARQL](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki)** which deals with the same data as in REST, but here as RDF/SPARQL (semantic graph search).

We have chosen to separate these two since they represent two quite different ways of processing the data.

In addition, you are welcome to use [our open Slack channel](https://join.slack.com/t/data-udir-no-kl06/shared_invite/zt-6i746mfa-9UZ66SuquKrFYEvWvK~0Eg). Here you can follow notifications and ask questions.

## What does Grep contain?
[<img align="left" width="300" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/grep_som_grafer_l_trsp.png">](../wiki/Grafer-om-Grep)
Grep mainly consists of two main parts.

1. The curriculum sphere (_læreplansfæren_)<br>The first can be called the "curriculum sphere," i.e., everything related to the curricula in LK06 and LK20 and their content, such as competence goal sets and competence goals.

2. The administrative sphere (_fagkoder_ and offering structure)<br>The second part consists of administrative data, such as subject codes (including those typically related to assessment, diplomas, and other documentation), grade levels, and the educational structure with education programs and underlying program areas.

In the article [[Grafer om Grep]], you will see a slightly more detailed model describing the content of Grep and read about how these parts are connected, which will hopefully make it easier to start using data from Grep.

## Current version of Grep: v201906
<img align="left" width="100" src="https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/kontinuerlig_arbeid_hv_bg.png" /> We are continuously working on further development and improving Grep. The current version includes both the old curricula in LK06 and the new ones that came with LK20 (also called the subject renewal/fagfornyelsen), as well as other code works for both LK06 and LK20.

Remember that versions of Grep must not be confused with versions of content elements, e.g., versions of the various curricula.

> See also:
> * [[Versjoneringspolicy]] (with list of available versions)<br>
<!-- * [[KL06, LK06 og LK20 – hva er greia???]] -->

## A good place to start
A good place to start is to get an overview of all classes/types in Grep's data model and their descriptions. You can find this on the page [[Liste over alle typene i Grep]].