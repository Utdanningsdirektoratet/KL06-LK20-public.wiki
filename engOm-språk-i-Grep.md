> For Norwegian, see [[Om språk i Grep]]

# About languages in Grep
About half of all literals in Grep have values in two or more languages (for the same property and resource). Why not "one or more"?<br>
In Grep we have "invented" a special language called "default", which refers to the language an element is established in. Most (if not all) elements in the sphere around subject codes, the programme structure (education programmes and programme areas) and the other code sets are established in Norwegian Bokmål ("nob").

For curricula the picture is a little different. They can be established in one of the following languages or written forms of Norwegian:
- Norwegian Bokmål, "nob"
- Norwegian Nynorsk, "nno" or
- Northern Sami, "sme"

### How do I find out which language to use for a curriculum?
The concept of establishment is an important point here. All the curricula in the Knowledge Promotion (both LK06 and LK20, the curriculum renewal) have the status of regulations, so establishment becomes a legal matter that we have to take into account in many cases. The language or written form a curriculum is established in is given in the curriculum's property `fastsatt-spraak`.

In addition, you can use the curriculum's property `tilgjengelige-spraak` to see which languages the curriculum is available in. This can be useful if you are making a system where the user chooses which language to read the curriculum in.

If you want the curriculum in the language it is established in, whatever that is, you do not need to look up `fastsatt-spraak` first and then use it as a key. You can go straight to the language we invented and use it as a fallback language, namely the language "default". So if you ask for "default", you get values in the language the curriculum is established in, be it "nob", "nno" or "sme".

### Curriculum content that inherits the language of the curriculum
The elements that are part of the content of a curriculum and exist as types of their own "inherit" the language of the curriculum itself, such as (here we concentrate on LK20):
- kompetansemaalsett_lk20
  - kompetansemaal_lk20
- verb_lk20 (any "local" verbs)
- ordforklaring_lk20

But be aware that the curriculum is also related to other types of elements, such as:
- grunnleggende_ferdighet_lk20
- kjerneelement_lk20
- tverrfaglig_tema_lk20
- verb_lk20 (the "global" ones)

These are not a direct part of the curricula, but are used by them. In such cases it can be smart to fetch these resources in the language or written form the curriculum is established in. It is easy to be misled here, because the curriculum object itself also contains things like basic skills, core elements and interdisciplinary topics, but there as text fields describing how these elements are to be understood in the context of THIS curriculum.

In almost all the examples we write that involve language-versioned text, in both this wiki and the [SPARQL wiki](https://github.com/Utdanningsdirektoratet/Grep_SPARQL/wiki/engHome), we consistently use the "default" language.

Example from SPARQL:
```SPARQL
FILTER(LANG(?tittel) = "default")
```

### Clarification: when does @default actually make sense?
In Grep data, @default is present as long as a value is language-versioned, that is, when there is a value with a given language, such as @nob, @nno or @sme. This applies both to curricula and to all the other types in the code sets.

But it is worth noting that:
- The curricula (LK06 and LK20) are actually established in a language. Here @default has a clear semantic function: it gives you the value in the language the curriculum is legally established in.
- Other types, such as fagkode, utdanningsprogram, programomraade and others, always have values with @nob, and in some cases also @nno, @eng or other languages, and you will always find @default here too. But these types are not established in a language. Here @default is more a technical simplification than a linguistic necessity (at least for now).

📌 So: even though @default is available in all types, it makes the most sense in the context of curriculum-related content. Still, we usually use @default in SPARQL queries in general. It simplifies the language handling and works consistently.

## The language of language subjects
Subject codes in Grep that we can call "language subjects" have a property `iso-639-2-kode`, which gives the language the code is a language subject for. There is not much more to say than that we refer to the URI of the language code in the ISO 639-2 framework, e.g. http\:\/\/psi.oasis-open.org/iso/639/#sqi, Albanian.
