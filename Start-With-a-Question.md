# Start With a Question

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Start With a Question

You do not need to know a database's name before you can ask a useful question. Start with the decision or document you are working on. Then make the place, people, measure, and time as clear as possible.

The examples below are **questions to investigate**, not precomputed answers or promises of coverage. They are intended for an assistant that already has HDA installed and configured. [How that connection works](https://github.com/mossercolin/humanitarian-data-access/wiki/Using-HDA-With-AI).

## Turn a broad question into an answerable one

Consider: "How many refugees are there in Sudan?"

Before selecting a figure, the assistant needs to distinguish people hosted in Sudan from people who left Sudan and are hosted elsewhere. It also needs a reference date and the population category: refugees, asylum-seekers, or another category. These are different questions, not alternative wordings for the same number. UNHCR's [methodology](https://www.unhcr.org/refugee-statistics/methodology) explains why categories and data structure matter.

A clearer request is:

> Find UNHCR's published figure for refugees hosted in Sudan at the end of 2023. Keep asylum-seekers separate. Show the source, the reference period, and any important limitation. Do not substitute Sudanese refugees living in other countries.

The assistant should use the implemented Refugee Statistics route, check the publisher's parameter definitions, and preserve the returned categories. It should not guess a parameter from the wording of the question. [HDA UNHCR client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py).

## Questions HDA can help investigate

### A briefing on population and displacement

> Find the relevant UNHCR population statistics for the country and year I specify. Explain which groups are counted, and keep country of origin separate from country of asylum.

The useful output is a figure or short table with population definitions and time coverage, not a pile of technical records. The supported route is UNHCR Refugee Statistics, which is distinct from other UNHCR portals and does not establish every form of displacement coverage. [Source guide](https://github.com/mossercolin/humanitarian-data-access/wiki/Data-Sources#population-and-displacement).

### A health background note

> Check which implemented UNICEF data flow can answer my question about immunisation, nutrition, or child mortality. Tell me the exact indicator and population before comparing observations.

The v0.4.1 UNICEF client contains three specific flows. It does not automatically support every UNICEF dataset. Some selection codes must be resolved from publisher documentation rather than discovered by HDA itself. [UNICEF implementation](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unicef_sdmx.py).

> Retrieve the available maternal mortality ratio records for the exact country and year I specify from HDA's implemented UNFPA route. Preserve the source description and year. Do not describe a ratio as a number of deaths.

This is a request to the implemented maternal-mortality layer, not a search across every UNFPA indicator. [UNFPA implementation](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unfpa_arcgis.py).

### An outbreak publication search

> Find WHO Disease Outbreak News publications relevant to this disease and country during the period I specify. Give me the publication dates and links. Distinguish the dates in the narrative from the dates of the publications.

An answer should not equate "no matching publication returned" with "no outbreak occurred." WHO describes Disease Outbreak News as selective rather than exhaustive. The HDA client preserves the narrative; it does not independently extract a standardized case-count database. [WHO's description](https://www.who.int/emergencies/disease-outbreak-news); [HDA client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_don.py).

### A funding question

> Look for CERF projects for this year, or the implemented CBPF project-summary records for this fund and allocation period. Explain what each amount represents before adding anything together.

CERF is the Central Emergency Response Fund. CBPFs are Country-Based Pooled Funds. A project record, approved amount, contribution, disbursement, or expenditure must not be treated as interchangeable merely because each contains a number. HDA retrieves native fields; the interpretation must follow the particular source. [CERF client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_cerf.py); [CBPF client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_cbpf.py).

### A map for an operational discussion

> Find the available OCHA Common Operational Dataset administrative boundaries for this country and administrative level. Keep the source identifiers and spatial-reference information. Explain what a separate mapping tool must do to display them.

HDA can obtain the supported geographic data, but map styling and rendering are separate tasks. A country boundary file does not by itself establish access conditions, operational presence, or a service catchment. [Geographic client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_geo.py).

## A reusable request

Copy this into a configured assistant and replace the bracketed fields:

```text
I am preparing [a briefing / assessment / presentation / other purpose].

My question: [the fact or comparison I need].
Place: [country or exact administrative area].
People or measure: [population group or indicator].
Time: [year, reference date, or interval].

Use HDA's implemented sources when they can establish the answer.
Lead with the supported finding, then show the source and reference period.
Keep different population definitions, units, and geographies distinct.
Tell me what is missing; do not fill gaps with invented values.
Say explicitly when evidence comes from outside HDA.
```

This is a communication aid, not an installation command. A chat system without access to the HDA tools cannot carry it out simply because you pasted this text.

## What a useful answer should contain

For a straightforward factual question, the answer should start with the finding. It should then identify the original publisher or source, the relevant date or period, the place and population, and any limitation that materially changes its meaning. The [HDA Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md) explicitly asks consuming agents to answer the humanitarian question rather than replace the answer with internal status reports.

For example, an **answer template**, not a real statistic, is:

> [Publisher] reports [value and unit] for [population] in [place] during [reference period]. The information was published or updated on [date, where supplied]. [Link to the specific source.] This does not establish [the most important remaining gap].

The template intentionally does not supply an imaginary figure or source. Actual answers need actual retrieved evidence.

## When the answer is incomplete

A useful partial answer can explain that a national series exists but district-level records were not established, or that a publication covers an earlier period than the requested one. It should describe what was checked and what remains missing.

The next decision is yours: accept the limited answer for its appropriate purpose, narrow or clarify the question, or consult another authoritative source. HDA's access boundary should not become a reason for an assistant to pretend that information outside that boundary does not exist. [Evidence and scope rules](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

**Continue:** [What Information Can HDA Access](https://github.com/mossercolin/humanitarian-data-access/wiki/Data-Sources).
