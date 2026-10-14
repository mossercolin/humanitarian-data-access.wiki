# Humanitarian Data Access

**Find the information. Keep its meaning. Know where it came from.**

You may be preparing a briefing, checking a population figure, researching a health question, or trying to understand what information is available for a response. You should not have to become a software developer to understand the evidence you receive.

Humanitarian Data Access (HDA) is an open-source toolkit that helps a suitably configured AI assistant find and retrieve information from humanitarian and relevant contextual sources. Its job is access: retrieving source material and keeping information about its origin and the request that produced it. Interpretation remains the responsibility of the assistant and the people using the result. [Product overview](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## Start here

| What would you like to do? | Where to go |
| --- | --- |
| See the kinds of questions HDA can help investigate | [Start With a Question](https://github.com/mossercolin/humanitarian-data-access/wiki/Start-With-a-Question) |
| Find out which information sources are supported | [What Information Can HDA Access](https://github.com/mossercolin/humanitarian-data-access/wiki/Data-Sources) |
| Understand the journey from a source to an answer | [Where the Information Comes From](https://github.com/mossercolin/humanitarian-data-access/wiki/Where-the-Information-Comes-From) |
| Understand dates, definitions, gaps, and uncertainty | [Understanding and Trusting Results](https://github.com/mossercolin/humanitarian-data-access/wiki/Understanding-and-Trusting-Results) |
| Use HDA through an AI assistant | [Using HDA With AI](https://github.com/mossercolin/humanitarian-data-access/wiki/Using-HDA-With-AI) |
| Put HDA on a computer | [Installation and Setup](https://github.com/mossercolin/humanitarian-data-access/wiki/Installation-and-Setup) |
| Explore the engineering and the reasons behind the design | [Development History](https://github.com/mossercolin/humanitarian-data-access/wiki/Development-History) |
| Resolve a quick question or unfamiliar term | [Frequently Asked Questions](https://github.com/mossercolin/humanitarian-data-access/wiki/Frequently-Asked-Questions) |

## What using HDA looks like

```mermaid
flowchart TD
    accTitle: From a question to an evidence-based answer
    accDescr: A person asks a configured AI assistant a question. The assistant uses HDA to obtain source material, explains the evidence, and returns an answer for human review.
    A["Your humanitarian question"]
    B["A configured AI assistant"]
    C["HDA retrieves source material"]
    D["The assistant explains the evidence"]
    E["You review and use the answer"]
    A --> B
    B --> C
    C --> D
    D --> E
```

In words: you ask a question; the assistant selects a supported source and uses HDA to retrieve evidence; the assistant explains what it found; you check whether the answer is suitable for your purpose. This describes the intended workflow, not a guarantee that every question has an available answer. [Agent instructions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## What HDA is - and is not

HDA provides access to selected public interfaces from organizations such as the United Nations Office for the Coordination of Humanitarian Affairs (OCHA), the UN Refugee Agency (UNHCR), the World Health Organization (WHO), UNICEF, and the United Nations Population Fund (UNFPA). A supported interface is a particular way of obtaining data, **not access to everything an organization knows**. The [source guide](https://github.com/mossercolin/humanitarian-data-access/wiki/Data-Sources) explains those boundaries.

HDA is not itself a conversational AI, a complete humanitarian database, or an independent authority that certifies statistics. The published package consists of Python tools and instructions for an AI agent. It does not include a ready-made chat website or a graphical desktop application. A person can also run the tools directly without an AI assistant. [Requirements and command surface](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

**New to technical setup?** Start with the question and source guides. You can ask a trusted technical colleague to follow the installation page and connect the toolkit to an appropriate assistant. Installing HDA and configuring an assistant are separate steps.

## About the project

HDA is developed under Lucas Ercolin's humanitarian direction with Moss, an AI collaborator. The public project describes its development as human-guided and entirely AI-generated, or "100% vibe-coded." This describes how the software was made; it is not a claim of institutional endorsement or independently certified reliability. [Development provenance](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#development-provenance).

The software is distributed under the [Apache License 2.0](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/LICENSE). Source datasets and third-party material retain their own terms.

## About this guide

This edition documents **HDA v0.4.1**, using public commit [`3534ffb`](https://github.com/mossercolin/humanitarian-data-access/commit/3534ffb567bdf9cf0a59078e9b81003df4f33072), reviewed on **14 October 2026**. Links to implementation details are pinned to that snapshot. The [releases page](https://github.com/mossercolin/humanitarian-data-access/releases) shows later releases when available. This Wiki explains the product; the release's code and source registry establish what that version implements.

**A useful answer should tell you what was found, where it came from, which people and period it describes, and what remains uncertain.**
