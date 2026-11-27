> For Norwegian, see [[KL06, LK06 og LK20 – hva er greia]]

> This page is part of [[Frequently asked questions|engOfte-stilte-spørsmål]]

# KL06, LK06 and LK20 – what is going on???

## Question:

> "_In the version we have used before, v201802, the path was https://data.udir.no/kl06..._<br>
> _Now, with the curriculum renewal and v201906, I expected it to be something like https://data.udir.no/lk20_<br>
> _but it is still /kl06. Why is that?_"

## Answer:
To answer this, we first need to look at some history.

Right at the start, when we developed this API for curricula and code lists, launched in 2006, the official abbreviation for the Knowledge Promotion (Kunnskapsløftet) was expected to be KL06. Both the directorate and the ministry used KL06 (Kunnskapsløftet 2006) in the beginning. That is why we chose to use it in the path. But some time after the launch, and after our data users had already started writing against our APIs, the abbreviation was changed to LK06 (Læreplaner for Kunnskapsløftet 2006, i.e. the curricula of the Knowledge Promotion). By then we considered it too late to change the path/URL – it would have forced everyone who uses data from us to rewrite their systems.

But over time we have come to think that this is not so bad after all. The curriculum framework of the Knowledge Promotion contains more than what we have digitised in Grep, and Grep, for its part, contains more than what strictly speaking belongs to the curriculum framework. For example, the Core Curriculum (Overordnet del, formerly Generell del) is not part of Grep, and in Grep we have more freedom to create constructs such as "opplæringsfag" (teaching subject) and "kompetansemålsett" (competence aim set) to tie together elements in the official structure.

### Conclusion so far:
data.udir.no/kl06 contains LK06 elements.

### Then came the curriculum renewal:
When we were to incorporate the curriculum renewal (fagfornyelsen) into Grep, we of course had some choices. We could, for example, have let data.udir.no/kl06 live its own life, and thus be history archived in /kl06. But remember, first, that the curriculum renewal is not a new curriculum reform, but a revision of the Knowledge Promotion. Second, some of the curricula are being introduced gradually, year level by year level, which means we have to handle transitional arrangements. In addition, many elements still apply to both LK06 and LK20, e.g. subject codes and what we call the programme structure (education programmes and programme areas). That is why we chose to let LK06 and LK20 live side by side in /kl06.

# Conclusion so far:
data.udir.no/kl06 contains both LK06 and LK20 elements.

# Keeping your wits about you:
We are aware that this means our data users have to keep their wits about them. On the other hand, we also have a complete dataset that includes the history, which is useful in many contexts. For example, it is easy to browse back from a current curriculum and see what applied in 2014. Most elements have metadata such as gyldig-fra/gyldig-til (valid from/to) and foerste-semester/siste-semester (first/last semester), but also status information such as publisert/utgaatt (published/expired), which it is important to take into account when using data from Grep. That ensures that you always work with current and up-to-date data. And you find everything in one place.

The image below illustrates the relationship between LK06 and LK20 content that you find in /kl06/v201906:
![Illustration: the relationship between LK06 and LK20 content found in /kl06/v201906](https://raw.githubusercontent.com/wiki/Utdanningsdirektoratet/KL06-LK20-public/bilder/lk06_og_lk20_i_kl06.svg)<br>
