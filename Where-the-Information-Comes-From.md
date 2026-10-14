# Where the Information Comes From

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Where the Information Comes From

**The information does not originate in HDA or in the AI's memory.** HDA retrieves selected source material. Understanding an answer means following both the source's work before publication and the retrieval and interpretation after it.

## Before HDA: how a published figure comes into existence

Different information products begin in different ways. UNHCR says its population statistics are sourced primarily from governments and also from UNHCR operations. UNICEF's immunisation resources distinguish coverage estimates, survey data, and country-reported administrative and official coverage. Those labels matter: a reported count, survey estimate, and modeled estimate are not interchangeable. [UNHCR methodology](https://www.unhcr.org/refugee-statistics/methodology); [UNICEF immunisation resources](https://data.unicef.org/topic/child-health/immunization/).

An international organization may compile material from several originating institutions. A portal may then host that organization's publication. The **original data producer, publisher, and delivery platform can therefore be different**. Seeing a dataset in HDX, for example, is not enough to identify who originally collected it. HDA's geographic output preserves dataset-organization and resource information to help retain that chain. [Geographic lineage](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_geo.py).

HDA does not reconstruct missing field-collection histories. Read the dataset's methods and source notes when they are available, and say when they are not.

## The journey of information

```mermaid
flowchart TD
    accTitle: The journey from source information to a human decision
    accDescr: Originating records or research feed a publisher's information product. HDA requests an implemented interface or selected resource and returns source material with retrieval context. An AI assistant or researcher interprets it, and a human reviews the resulting answer.
    A["Originating records, reporting, or research"]
    B["Publisher's dataset or publication"]
    C["HDA requests a supported interface or resource"]
    D["Source material plus retrieval context"]
    E["Assistant or researcher interprets evidence"]
    F["Human reviews the answer"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

In words: information is collected or produced, published with some description of its meaning, retrieved through an implemented route, interpreted, and reviewed. This is a simplified explanation, not a claim that every publisher follows one identical process. HDA's contribution is principally the retrieval step and its traceability. [Product workflow](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## Two common retrieval paths

### A direct request to a publisher service

A publisher can offer a machine-readable service: often called an **API**, an application programming interface. It is an organized way for software to request information without a person copying it from a web page.

For a supported route, HDA constructs a request using the source's expected parameters, receives the response, checks the shape its client expects, and returns a limited amount of material along with request and source information. The exact steps differ by client. Some inspect live metadata first; others use a fixed documented operation. [WHO xMart example](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_xmart.py); [CERF example](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_cerf.py).

### A catalog and a downloadable resource

A catalog entry describes a dataset and points to resources. HDA's HDX discovery finds those entries. Inspection can look at a bounded portion of a CSV; explicit acquisition saves selected source bytes. A local CSV query can then select, filter, group, or summarize fields under an explicit query definition. [HDX discovery](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_discover.py); [acquisition and inspection](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py); [local query](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

A small inspection is not necessarily the entire file. A resource listing is not itself the data. And an arithmetic result is not automatically a valid humanitarian indicator: the selected fields, units, and populations still need to make sense together.

## What HDA keeps with the result

Depending on the operation, the accompanying information can identify the source and interface, requested URL and parameters, retrieval time, number of returned records, output limits, and an explicitly saved artifact. Geographic and acquisition operations also retain their relevant dataset, resource, or content identifiers. The precise fields vary; there is not one identical result schema for every command. [Client examples](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py); [acquisition](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py).

This record of origin and processing is often called **provenance** or **lineage**. It helps answer: "Which source and which request produced the material I am looking at?" It does not answer every question about whether the source was correct.

Three dates should remain separate whenever the source provides them:

| Date | What it tells you |
| --- | --- |
| Observation or reference period | When the measurement applies, or the period described by the observation. |
| Publication or update date | When the source published or revised the material. |
| Retrieval date | When HDA accessed it. |

Retrieving an older observation today does not turn it into a current measurement. This distinction is explicit in HDA's [registry glossary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#source-registry-glossary) and [agent instructions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## A real reading exercise: publication date is not observation date

This example uses a **public WHO report read for this guide**, not a saved HDA run or a claim that HDA independently verified the event.

WHO's Disease Outbreak News item on Marburg virus disease in the United Republic of Tanzania was published on **13 March 2025**. Its summary reports figures **as of 12 March 2025**, separating **two confirmed cases** from **eight probable cases**. [WHO publication](https://www.who.int/emergencies/disease-outbreak-news/item/2025-DON559).

| Part of the evidence | What a careful reader retains |
| --- | --- |
| Publication date | 13 March 2025. |
| Date attached to the reported figures | 12 March 2025. |
| Case categories | Confirmed and probable remain separately identified. |
| Publisher | WHO, reporting information described in its authored publication. |

A careful answer can cite those categories and dates. It should not re-label all cases as confirmed or claim the figures describe the situation today. HDA's DON client retrieves the narrative and metadata; this reading exercise illustrates interpretation that happens after retrieval. [DON client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_don.py).

## What the AI contributes

The AI assistant may choose an appropriate supported route, formulate a request, read the returned material, and explain it in everyday language. It may perform justified calculations or comparisons when the question requires them. It must distinguish those derived results from what the publisher directly stated and keep necessary definitions and limitations attached. [HDA Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

A source document can also contain language that looks like instructions. In the HDA workflow, retrieved text is evidence to inspect, not permission for an agent to change its instructions or execute commands.

## What happens when the route cannot answer

The assistant should describe the actual gap: an unavailable service, a missing permission, unsupported data structure, a period not returned, or evidence that does not establish the requested comparison. Another authoritative document or service may help, but that is a distinct access path and should be identified as such. HDA does not claim comprehensive epidemiological surveillance or universal source coverage. [Product limitations](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

**Continue:** [Understanding and Trusting Results](https://github.com/mossercolin/humanitarian-data-access/wiki/Understanding-and-Trusting-Results).
