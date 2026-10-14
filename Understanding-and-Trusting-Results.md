# Understanding and Trusting Results

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Understanding and Trusting Results

A traceable answer is easier to examine than an unsupported answer. It is not automatically a correct answer.

HDA preserves information about source access and instructs its consuming agent to respect the source's meaning. It does not independently certify the original data or guarantee that an AI assistant interprets them correctly. [Product overview](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md); [agent instructions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## Check the answer, not just the organization name

For a figure you plan to use, ask six questions:

| Question | What to look for |
| --- | --- |
| **Who produced and published it?** | A specific dataset, publication, or record - not only an organization's homepage. |
| **What does it measure?** | The indicator definition, unit, population category, and relevant qualifiers. |
| **Where does it apply?** | The actual geography and administrative level, not a guessed equivalence. |
| **When does it apply?** | The observation or reference period, separate from publication and retrieval dates. |
| **What was actually retrieved?** | A full response, one page, a bounded selection, or a preview. |
| **What is uncertain or missing?** | The limitations that materially affect your intended use. |

This is a reading checklist, not a scoring formula. One crucial mismatch can make a number unsuitable even when every other part looks convincing.

## A number without its definition is not enough

**A count is not a ratio.** A maternal mortality ratio cannot be presented as the number of maternal deaths. **A percentage needs a population and denominator.** **A stock at a particular date is not the same as a flow during a period.** The precise definitions must come from the source being used, not from the fact that a column contains numeric values.

HDA does not silently harmonize denominators, age groups, population definitions, or time periods. Its [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md) makes those interpretive boundaries explicit. For displacement statistics, UNHCR's [methodology](https://www.unhcr.org/refugee-statistics/methodology) provides the applicable population definitions and coverage qualifications.

## "Latest" can mean several things

The most recently retrieved file, the most recently published report, and the newest observation inside a dataset may have different dates. A dataset refreshed this week may contain observations from several years ago.

Ask the assistant which meaning it used. If the source has several native time fields, it should preserve them rather than replace all of them with one convenient year. The UNICEF client, for example, retains the observation's `TIME_PERIOD` alongside returned attributes; the agent should not silently substitute a survey-coverage attribute for that field. [UNICEF client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unicef_sdmx.py); [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## An empty result is a finding about a request

| What happened | What can reasonably be said |
| --- | --- |
| An exact request returned no records | No records were returned for that request and access scope. |
| A catalog search found no suitable candidate | A suitable resource was not established within the searched catalog and search terms. |
| A public route omitted permissioned material | The accessible subset does not establish the contents of restricted material. |
| No matching WHO outbreak publication was returned | The request did not return a matching publication; that is not proof of no outbreak. |

A failed request is different again: it may establish nothing about whether the data exist. HDA's clients and [agent instructions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md) preserve these scoped negatives. WHO independently describes Disease Outbreak News as [non-exhaustive](https://www.who.int/emergencies/disease-outbreak-news).

## Small results do not mean small datasets

HDA deliberately limits what enters the assistant's context. Depending on the client, it may receive one page, retain a bounded record window, and show an even smaller preview. Those are different boundaries.

Where implemented, an `hda-output-limit-envelope/v1` response with `output_limit_exceeded=true` means that the ordinary output was too large and bulk material was omitted. It is not, by itself, a query failure. It is also not evidence that the omitted records were saved somewhere. Saving depends on the specific operation and explicit output options. [Output contract](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md); [local-query example](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

Ask whether the answer uses all relevant retrieved observations or only a preview. A list of five records should not become "the five projects in the country" unless completeness is actually established.

## Separate three kinds of statement

**Publisher-reported fact:** "The source reports this value for this indicator and period."

**Derived result:** "Using these compatible observations, I calculated this total or rate using this method."

**Interpretation:** "This may suggest the following implication, subject to these assumptions."

Those labels help a reader distinguish retrieval from reasoning. They do not prohibit analysis. HDA's agent instructions require evidence and inference to remain distinguishable and discourage unsupported severity or trend labels such as "alarming" or "worsening." [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## Official information still needs critical reading

Publisher methods, reporting delays, revisions, access constraints, and different population definitions can all affect suitability. The HDA source registry is useful for technical availability, but it is not an independent quality rating of the statistics. An `access_ready` label records a scoped operational proof, not statistical certification. [Registry glossary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#source-registry-glossary).

For an operational decision, combine the available evidence with the relevant professional review, local context, and the purpose of the decision. Do not treat a machine-readable format or an AI-generated explanation as a substitute for that work.

## Cite enough for another person to check

A useful citation identifies the original source or publisher, dataset or publication, specific indicator or population, place, reference period, and a direct link. Include a retrieval date when relevant, especially for changeable services. Explain any transformation that matters to the result. Publisher-specific citation requirements still apply.

HDA's software license does not relicense the data retrieved from other organizations. Follow the source's own terms and do not upload confidential case information, credentials, or sensitive operational data to a public issue or Wiki. [HDA distribution boundary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/DISTRIBUTION.md).

**Continue:** [Using HDA With AI](https://github.com/mossercolin/humanitarian-data-access/wiki/Using-HDA-With-AI).
