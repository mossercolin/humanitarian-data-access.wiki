# Frequently Asked Questions

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Frequently Asked Questions

## Is HDA a website or chatbot?

No. The v0.4.1 product is a set of Python tools, a source registry, and instructions for a compatible AI agent. This Wiki is its documentation, not a chat interface. [Product overview](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## Do I need to know how to program?

Not to read this guide or formulate a humanitarian question. Running the tools directly involves terminal commands, while agent setup requires a suitable execution environment. A technical colleague can follow [Installation and Setup](https://github.com/mossercolin/humanitarian-data-access/wiki/Installation-and-Setup); ordinary-language use follows only after that integration exists.

## Do I need an AI subscription?

Not to run the HDA Python commands. HDA's published runtime uses the Python standard library; a chosen assistant or hosting service may have its own requirements and costs. [Requirements](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#requirements).

## Is HDA free?

The software is open source under [Apache-2.0](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/LICENSE). Your computer, connectivity, hosting or AI service may have costs. A publisher's access conditions and the terms for its datasets remain separate from HDA's software license.

## Will pasting the repository link into a chat install HDA?

No. The assistant needs real access to the product files, Python execution, the intended environment settings, and the relevant network routes. Reading documentation is not installation. [Using HDA With AI](https://github.com/mossercolin/humanitarian-data-access/wiki/Using-HDA-With-AI).

## Does it contain all the data already?

No. Its registry describes sources and interfaces; it is not a bundled copy of those datasets. Live queries contact the selected sources. Explicit acquisition and some output options can retain local files. [README](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## Can I use it offline?

Live discovery and source queries require connectivity. Some mechanical operations, such as querying an appropriately acquired local CSV and reading UNHCR's local operation catalog, do not need a new source request. That does not make an entire AI-hosted workflow offline. [Local query](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py); [UNHCR client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py).

## Does `access_ready` mean the source is working right now?

No. It records a dated and scoped operational proof. A publisher can change its service, and the proof may cover only a representative route or request. [Registry glossary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#source-registry-glossary).

## Does a source in the registry mean HDA can query it?

Not necessarily. Some entries are only catalog knowledge or have unresolved access requirements. An agent must use an implemented, suitable route rather than assume every entry is operational. Credentials alone do not implement a missing client. [Registry](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/source_registry.json).

## What health information is supported?

The baseline includes implemented UNICEF immunisation, nutrition, and child-mortality flows, a fixed WHO xMart object, a fixed UNFPA maternal-mortality layer, and WHO Disease Outbreak News publication retrieval. These are scoped routes, not every dataset from those organizations. See [Data Sources](https://github.com/mossercolin/humanitarian-data-access/wiki/Data-Sources#health-and-population-indicators).

## Can it tell me every outbreak happening now?

No such coverage is established. WHO's Disease Outbreak News is selective, and the client retrieves authored publications rather than providing a normalized, comprehensive surveillance database. [WHO description](https://www.who.int/emergencies/disease-outbreak-news); [DON client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_don.py).

## Why is the answer from an earlier year?

The newest available observation may concern an earlier period. Retrieval date, publication date, and observation period mean different things. Ask the assistant which source and period actually support its finding. [Where the Information Comes From](https://github.com/mossercolin/humanitarian-data-access/wiki/Where-the-Information-Comes-From).

## Why did an empty search not prove that no data exist?

A result is limited to the request, access permissions, and source searched. The selected route may not cover another portal, a restricted subset, or an unreturned page. [Understanding and Trusting Results](https://github.com/mossercolin/humanitarian-data-access/wiki/Understanding-and-Trusting-Results).

## Can HDA make a map?

It can obtain supported geographic data and preserve source identities and spatial-reference declarations. Styling, rendering, and justified transformations belong to separate mapping software. [Geographic client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_geo.py).

## Can it read my Excel files or PDFs?

Do not assume universal file support. HDA's local tabular query is CSV-based and requires acquisition lineage; its acquisition inspector is CSV-only. A catalog resource link to an Excel file or PDF does not mean HDA can interpret that file. Another tool may be needed. [Acquisition/inspection](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py); [local query](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

## Why is the result a block of JSON?

JSON is structured text that software can read predictably. Direct CLI use exposes that structure. A configured assistant should explain the relevant evidence in ordinary language rather than dump every internal field. [Consumer-answer contract](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## Does an output-limit message mean the source request failed?

Not necessarily. The documented omission envelope is a successful bounded-output result when bulk data cannot fit. Read its fields and the command's options. It does not imply that omitted records were saved. [Output behavior](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## Where are my results saved?

Routine queries do not silently create durable outputs. Saving is explicit and client-specific. Read the relevant `--help` and use a supported output option; existing files are not replaced by default. [Installation and Setup](https://github.com/mossercolin/humanitarian-data-access/wiki/Installation-and-Setup#saving-results-and-finding-help).

## Is everything kept private on my computer?

That is not a promise HDA can make for the whole workflow. Publisher requests leave the computer, and an AI host may send selected results or context to a model provider. Review the host's practices and your organization's requirements. Never put source credentials or sensitive operational records in the public Wiki or issue tracker. [Using HDA With AI](https://github.com/mossercolin/humanitarian-data-access/wiki/Using-HDA-With-AI#privacy-and-cost-depend-on-the-host-as-well).

## Is HDA endorsed by the organizations it accesses?

This guide makes no such claim. Accessing a public service or naming its publisher is not evidence of a partnership, endorsement, or statistical certification.

## What does "vibe-coded" mean here?

The public README uses the phrase for AI-generated software developed under human guidance informed by humanitarian experience. It is development provenance, not an assurance that the code or every answer is correct. [README](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#development-provenance); [Development History](https://github.com/mossercolin/humanitarian-data-access/wiki/Development-History).

## How do I report a problem?

Use the [public issue tracker](https://github.com/mossercolin/humanitarian-data-access/issues) for a shareable software or documentation problem. Include the release, affected command or page, expected behavior, and the small error or discrepancy that matters. Remove credentials, personal details, private paths, and sensitive data. A publisher outage or unsupported dataset may require a source-specific response rather than a software change.

## A small glossary

| Term | Meaning in this guide |
| --- | --- |
| **API** | An application programming interface: a defined way for software to request information. |
| **CLI / terminal command** | A command-line interface: instructions typed into a terminal or executed by a tool-capable agent. |
| **CSV** | A text-table format used by HDA's local tabular query. |
| **JSON** | A structured text format used for many source responses and HDA results. |
| **Metadata** | Information describing data, such as a field name, source, period, or access condition. |
| **Provenance / lineage** | Information about a result's origin and relevant acquisition or transformation steps. |
| **Interface** | One access route for a source, not all of its information holdings. |
| **L1 / L2** | Catalog knowledge / dated scoped operational access proof, as defined in HDA's registry. |
| **Bounded** | Subject to a stated limit, such as bytes, pages, or returned records. |
| **Artifact** | A retained file produced by an explicit acquisition or output operation. |
| **Skill** | Instructions teaching an agent how and when to use tools; not the tools themselves. |
| **`HDA_ROOT`** | The absolute product-directory setting used to bind the Skill, clients, and registry. |
| **CRS** | Coordinate reference system: information needed to interpret coordinates in geographic data. |

These short definitions support reading this Wiki. Exact source-specific terms and field meanings still come from the publisher and selected client.

**Return to [Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home).**
