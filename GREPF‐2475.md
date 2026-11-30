> Denne siden er en del av [[videreutvikling]]<br>
> For English, see [the English version below](#english)<br>

---
Vår referanse: GREPF-2475, release-dato: 2025.01.14

# GREPF-2475 – Nye vannmerker og stempel på utgåtte nedlastbare læreplaner + PDF/A (alle)

## Bakgrunn
I APIet leverer vi læreplaner i HTML-versjon, og konverterer disse til ulike dokumentformater. Vi har gått igjennom gjengivelsesmotoren vi bruker til dette, og har gjort følgende endringer:

- Harmonering av LK06 og LK20-planer for de tilgjengelige nedlastningsformatene (samme CSS, utgått-stempel og vannmerke)
- Tilby PDF/A i tillegg til vanlig PDF (bruk filendelsen .pdfa)
  - PDF/A-filene skal verken inneholde utgått-stempel eller vannmerke, siden det er dette formatet som brukes for leveranse til Arkivverket ved langtidslagring av læreplaner

Prøv disse lenkene etter releasen tirsdag kveld 12.01.2025:
- Utgått LK06-plan: 
  - https://data.udir.no/kl06/v201906/laereplaner/NOR1-05.pdf
  - https://data.udir.no/kl06/v201906/laereplaner/NOR1-05.pdfa
- Utgått LK20-plan:
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06.pdf
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06.pdfa
- Gjeldende LK20-plan:
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-07.pdf
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-07.pdfa

<br>

---
<a name="english"></a>
> **English version.** This page is part of [[Further development|engVidereutvikling]]<br>

Our reference: GREPF-2475, release date: 2025.01.14

# GREPF-2475 – New watermarks and stamp on expired downloadable curricula + PDF/A (all)

## Background
In the API we deliver curricula as HTML and convert them into various document formats. We have reviewed the rendering engine we use for this and made the following changes:

- Harmonisation of LK06 and LK20 curricula for the available download formats (same CSS, expired stamp and watermark)
- PDF/A offered in addition to ordinary PDF (use the file extension .pdfa)
  - The PDF/A files contain neither the expired stamp nor the watermark, since this is the format used for delivery to the National Archives (Arkivverket) for long-term preservation of curricula

Try these links after the release on Tuesday evening 12.01.2025:
- Expired LK06 curriculum:
  - https://data.udir.no/kl06/v201906/laereplaner/NOR1-05.pdf
  - https://data.udir.no/kl06/v201906/laereplaner/NOR1-05.pdfa
- Expired LK20 curriculum:
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06.pdf
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-06.pdfa
- Current LK20 curriculum:
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-07.pdf
  - https://data.udir.no/kl06/v201906/laereplaner-lk20/NOR01-07.pdfa
