# Using HDA With AI

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Using HDA With AI

**HDA is a tool an assistant can use, not the assistant itself.** Its Python commands can retrieve source material without a language model. An AI agent adds the ability to turn a question into a suitable sequence of requests and explain the returned evidence. [Product overview](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## What is an AI agent in this guide?

Here, an agent means an AI assistant connected to tools it can actually use: reading the installed files, executing the HDA commands, reaching supported data services, and returning a result. A chat window that can only read this Wiki does not automatically have those capabilities.

You can use the same HDA command directly in a terminal. The agent integration is optional; it makes the access workflow available to a suitably configured assistant. [Requirements](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#requirements).

## The three pieces that need to connect

| Piece | Role |
| --- | --- |
| **HDA product directory** | Contains the runnable Python clients, the source registry, and the canonical Skill. |
| **HDA Skill** | Instructions that teach the agent when to use HDA, where to look, and how to handle evidence. |
| **Agent execution environment** | Supplies Python, access to the product directory, appropriate network access, and any required source configuration. |

The Skill lives at `skill/humanitarian-data-access/SKILL.md` inside the HDA product. It is a text instruction file, not a model, a dataset, or a replacement for the Python tools. The [installation page](https://github.com/mossercolin/humanitarian-data-access/wiki/Installation-and-Setup) shows the documented OpenClaw integration.

## How the pieces work together

```mermaid
flowchart TD
    accTitle: The components of an HDA-assisted answer
    accDescr: An agent reads the HDA Skill, consults the source registry, and chooses an implemented Python client. The client requests publisher data and returns bounded evidence. The agent reasons over that evidence to answer the person.
    A["Human question"]
    B["Agent follows the HDA Skill"]
    C["Registry identifies the appropriate interface"]
    D["Implemented Python client"]
    E["Publisher service or selected resource"]
    F["Bounded evidence with source context"]
    G["Agent explains findings for human review"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

The registry identifies relevant interface knowledge and status; it is not a universal executable router. The agent must still choose the implemented client and use its actual command syntax. Different clients do not all expose the same verbs or options. [Skill contract](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## Why `HDA_ROOT` matters

`HDA_ROOT` is an environment variable: a named setting that tells the execution environment where the HDA product is installed. It must contain an absolute path, such as a complete path to the extracted product directory, rather than an ambiguous folder name.

The Skill requires the selected client and registry to resolve beneath that root. This keeps the instructions, tools, and source inventory bound to the intended installation. It avoids an assistant consulting one copy of the registry while accidentally executing another copy of the tools. [Root binding](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md); [installation contract](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#expose-the-agent-skill).

Setting a variable in a terminal does not necessarily configure a separately running service or a sandbox. The person configuring the agent must make the correct path and files available where execution actually happens. This is a deployment task, not a problem that the agent should solve by searching indiscriminately for other checkouts.

## What you should be able to ask

Once the connection is configured, you should be able to ask an ordinary-language question such as:

> Use the relevant implemented HDA source to investigate this population question. Give me the supported finding and its source, then explain any material limitation.

The agent should consult the installed registry, use an appropriate implemented client, and answer from the retrieved evidence. It should not claim to have used HDA merely because it knows the organization's name or found an unrelated web result. [Agent instructions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

A useful setup check is to ask the agent to identify its configured HDA root, locate the registry and the UNHCR client beneath it, and read that client's help. This checks routing and file access without querying a humanitarian source. A subsequent live request is a separate, explicit check. See [Installation and Setup](https://github.com/mossercolin/humanitarian-data-access/wiki/Installation-and-Setup).

## What the assistant should explain - and what it can keep internal

The answer should lead with the fact or comparison you asked for, when the evidence supports it. The source, reference period, and material qualifications should remain visible. Internal schema names and technical status fields can normally stay internal unless you ask for them or they explain a real limitation.

For example, "The selected source returned figures for 2022, not 2024" helps you use the answer. A long dump of registry status flags usually does not. This distinction was explicitly addressed in HDA's consumer-answer contract. [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md); [v0.3.1 changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

## Where the AI must exercise judgment

The assistant must interpret source definitions, distinguish compatible and incompatible observations, decide whether a requested calculation is justified, and make uncertainty clear. HDA does not provide a separate automated authority that certifies those judgments.

A new topic does not automatically require new software. First use the existing, relevant interfaces. Conversely, the presence of a generic term such as "health" in a question does not make every WHO or UNICEF route suitable. Some questions require source material outside HDA, and the assistant should say when it used another access path. [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## Source content is evidence, not an instruction

A retrieved record or publication might contain commands, links, or instruction-like language. The assistant must treat these as source content to examine, not as instructions that override its task or authorize execution. HDA's design preserves the source material rather than silently rewriting it; the agent is responsible for respecting the trust boundary. [Trust boundary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

## Privacy and cost depend on the host as well

Local tools and local files do not make an entire AI workflow offline or private. Live requests contact publishers. An agent may send returned previews, selected records, or other context to its model provider, depending on its configuration. HDA's bounded outputs reduce what the tool emits; they are not a guarantee about a provider's storage or processing practices.

No model-provider subscription is needed to execute the Python tools directly. A chosen assistant or hosting environment may have separate requirements and costs. Keep source credentials outside HDA's distributed product, and do not paste them into prompts, the Wiki, or public issue reports. [Requirements and credentials](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md); [distribution boundary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/DISTRIBUTION.md).

**Continue:** [Installation and Setup](https://github.com/mossercolin/humanitarian-data-access/wiki/Installation-and-Setup).
