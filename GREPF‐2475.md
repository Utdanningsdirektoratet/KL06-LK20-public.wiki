> Denne siden er en del av [[videreutvikling]]<br>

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