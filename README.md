# دليلك للدكتوراه في أوروبا | European PhD Opportunities Explorer

A multilingual, Europe-only guide to PhD opportunities, academic supervisors, and universities and research institutes in chemistry, natural products, and the life sciences.

**Developed by Samah Hussien**
Medicinal Chemistry Researcher | Theodor Bilharz Research Institute (TBRI)

[Report an Issue](../../issues)

## Overview

This is an independent research and information-organisation project. It brings together publicly available information about European PhD opportunities and academic supervisors in a searchable, structured interface, in five languages: Arabic (RTL), English, German, Spanish, and French.

A supervisor listing is not an open vacancy. Only the tracked opportunities below carry application deadlines, and each one links to its official source.

### Guide at a Glance

| Metric | Result |
|---|---:|
| Academic supervisors | **749** |
| Universities and research institutes | **285** |
| European countries | **17** |
| Tracked PhD opportunities | **6** |
| Opportunities with a future deadline | 4 |
| Unconfirmed opportunity | 1 (LSBU CHLS26_10) |
| Closed opportunity | 1 (UCL AMR CDT) |
| Interface languages | 5 (Arabic, English, German, Spanish, French) |
| Last data review | **25 December 2026** |

Countries covered: Austria, Belgium, Czech Republic, Denmark, Finland, France, Germany, Greece, Italy, Luxembourg, Netherlands, Norway, Portugal, Spain, Sweden, Switzerland, and the United Kingdom.

## Tracked Opportunities

| Opportunity | Institution | Deadline | Funding note |
|---|---|---|---|
| PhD Position, Schmidt Group (ref. 2026_11_28) | University of Münster, Germany | 31 December 2026 | Part-time 50% position, E13 TV-L, 3 years, including teaching duties. Not a full-time post. |
| LLIMIT Doctoral Network DC13 / DC14, Siglec-8 Ligands | University of Basel, Switzerland | 15 January 2027 | MSCA Doctoral Network position. |
| DARA Doctoral Funding Call | Denmark, host institution to confirm | 10 February 2027 | DARA covers 80% of the funding; the host institution guarantees the remaining 20%. Not fully funded by DARA alone. |
| Accelerated Medicines CDT, PhD Programme | University College London (UCL), United Kingdom | 12 February 2027 | Up to 13 fully funded 4-year studentships (UCL and Nottingham). |
| PhD Studentship CHLS26_10, Research Degree Programme | London South Bank University (LSBU), United Kingdom | Unconfirmed | Deadline and funding are not confirmed on the official LSBU page. Not shown as open or fully funded; check the official source. |
| Antimicrobial Resistance (AMR) CDT, PhD Programme | University College London (UCL), United Kingdom | Closed 13 December 2026 | Fully funded 4-year studentships. Applications are closed. |

## Features

- **Unified search:** Search supervisors, universities and institutes, and opportunities from one place.
- **Filters with counts:** Filter by country, scientific field, funding, and deadline.
- **Path Finder:** Answer a few questions and get explained matches, with the reasons shown.
- **Compare:** Compare 2 to 3 opportunities or supervisors side by side.
- **Shortlist workspace:** Save entries locally, add status, notes, and follow-up dates, then export or share the list.
- **Deadline bell and timeline:** See approaching deadlines at a glance.
- **Verification cards:** Each opportunity shows its source, funding note, and confidence level, based on source and freshness, not on admission chances.
- **Five languages:** Arabic with full RTL layout, English, German, Spanish, and French.

## Data Verification and Quality

Counts are recomputed from the data itself: 749 supervisor records, 285 universities and research institutes, and the supervisor counts per institution sum to 749. Duplicate supervisor records were removed, non-European records were excluded, and confirmed emeritus or retired supervisors were removed. One supervisor, Bruni (University of Parma), remains listed by surname only because the full name could not be confirmed from an official source.

The six opportunity links point to official sources and were checked live on 25 December 2026. Funding descriptions follow the official announcements, including the part-time terms at Münster and the 80/20 funding split at DARA. The LSBU entry is explicitly labelled unconfirmed.

This review is not a guarantee that every detail will remain current. Deadlines, funding, and supervisor availability change. Always confirm on the official source before applying.

## Methodology

1. **Supervisor identification:** European supervisors in chemistry, natural products, and related life sciences were identified from official university and laboratory pages.
2. **Europe-only cleanup:** Records outside Europe, exact duplicates, and confirmed emeritus or retired supervisors were removed.
3. **Name completion:** Surname-only records were completed only where an official source confirmed the full name and institution.
4. **Opportunity tracking:** A small set of funded opportunities is tracked with official links, deadlines, and funding notes, including closed and unconfirmed entries, clearly labelled.
5. **Privacy:** No email addresses, correspondence status, or personal notes are published. Shortlist data stays in the visitor's browser.

**Last data review: 25 December 2026.**

## Screenshots

![Guide overview](docs/screenshot-overview.png)

![Search and filters](docs/screenshot-search-filters.png)

![Mobile view](docs/screenshot-mobile.png)

## Technology

The project is a standalone web application built with HTML, CSS, and JavaScript in a single `index.html` file. It uses structured records, client-side search and filtering, and local browser storage for the shortlist. No account or backend service is required. The only external request is the IBM Plex Sans Arabic font from Google Fonts.

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Samah-Hussien/european-phd-opportunities-explorer.git
cd european-phd-opportunities-explorer
```

Then either open `index.html` directly in a modern web browser, or serve the folder locally:

```bash
python -m http.server 8000
```

and visit `http://localhost:8000`.

## Limitations and Disclaimer

This guide is an independent research and information-organisation project based on publicly available information reviewed on 25 December 2026.

- It is not an official European Union publication, government register, or institutional database.
- A supervisor listing does not mean that supervisor has a vacancy, funding, or capacity to supervise.
- Inclusion does not imply endorsement, partnership, or affiliation.
- One opportunity (LSBU CHLS26_10) is unconfirmed and one (UCL AMR CDT) is closed; both are labelled as such.
- Information may change after the review date. Users should consult the official source before relying on it for application decisions.

## Responsible Use

- Consult original official sources before making decisions or making contact.
- Respect the terms and conditions of external websites.
- Do not interpret a listing as a confirmed opportunity.
- Independently verify deadlines, funding, and eligibility before applying.

This guide is intended for exploratory research and informational purposes.

## Data and Privacy

The published project contains supervisor names, institutions, countries, and fields compiled from public official pages. It contains no email addresses and no private correspondence or application records. Shortlist entries, notes, and follow-up dates are stored only in the visitor's own browser.

## Contributing and Corrections

Corrections and updates are welcome through GitHub Issues. Please include a link to an official source and the date the information was checked. Proposed changes that add personal contact details or unsupported funding claims will not be accepted.

## Licensing

### Source Code

The original source code in this repository is licensed under the MIT License. See the `LICENSE` file for the applicable terms.

### Guide Data

The MIT License applies to the original code, not automatically to third-party information or the compiled guide data. Names, trademarks, source materials, and other third-party information remain subject to their respective rights and applicable terms. The availability of information on a public website does not automatically grant permission to reproduce or redistribute all associated content. Users are responsible for consulting original sources and respecting applicable copyright, database rights, privacy requirements, and website terms. No ownership of third-party information is claimed. See `DATA-NOTICE.md`.

## About the Developer

**Samah Hussien** is a Medicinal Chemistry Researcher at Theodor Bilharz Research Institute (TBRI). Her professional interests include medicinal chemistry, natural products chemistry, and pharmaceutical research. This project reflects her interest in combining scientific knowledge, structured information, and practical digital tools to make research-related information more accessible and organised.

GitHub: [@Samah-Hussien](https://github.com/Samah-Hussien)

---

**Independent research. Structured information. Better exploration.**

## Related Projects

- [European Life Sciences Directory](https://github.com/Samah-Hussien/european-life-sciences-directory)

