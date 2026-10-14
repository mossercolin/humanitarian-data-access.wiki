# Development History

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / Development History

**How HDA's access architecture developed, what the components do, and what their trade-offs mean.**

The [Changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md) is the short record of release changes. This page explains the engineering in greater depth: discovery, acquisition, local queries, source interfaces, geographic meaning, bounded output, agent integration, and source-code readability.

**Evidence boundary.** This account is based on the public v0.4.1 code, registry, Skill, distribution document, and release record. Statements about when a feature appeared follow those records. Explanations labeled as a trade-off are engineering interpretations of the published design, not a reconstruction of undocumented original conversations or motivations. The page does not claim a complete pre-release history.

**Jump to:** [Access and interpretation](#1-the-product-boundary-access-is-not-interpretation) | [Local queries](#3-local-querying-without-building-a-database-platform) | [Registry and protocols](#4-a-source-registry-that-separates-knowledge-from-access) | [Output boundaries](#7-broader-humanitarian-coverage-and-a-more-explicit-output-contract) | [Geography](#9-geographic-meaning-is-part-of-provenance) | [Agent integration](#11-a-compact-skill-and-a-single-product-root).

## 1. The product boundary: access is not interpretation

HDA describes itself as agent-oriented, scoped, traceable access to public/open humanitarian and relevant contextual data. The public workflow ends with model reasoning after the retrieval of bounded authoritative evidence. This establishes a deliberate division of responsibility: the access tools obtain material and preserve its origin; the consuming agent decides how the evidence relates to the question. [README](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md); [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

That distinction is consequential. A successful HTTP request proves that something was returned. Parsing a record proves something about its structure. Neither proves that its population definition matches the question, that two time periods are comparable, or that a chosen denominator is correct. HDA therefore preserves native fields and qualifiers instead of turning every result into a supposedly universal humanitarian indicator.

**Trade-off:** the runtime remains smaller and more transparent, but the reasoning burden does not disappear. A consuming agent or analyst must still interpret the source. HDA is not an independent statistical certification system and does not ship a separate evidence-approval authority. Its Skill explicitly says that semantic caution is normal reasoning, not another tool.

## 2. The first public foundation

The public v0.1.0 release, dated 27 August 2026 in the changelog, established the agent-oriented toolkit, an L1 source registry, six access-ready interfaces, OCHA COD geographic access, a repository-owned Skill, Python 3.9+ standard-library operation, and Apache-2.0 licensing. Those are documented public milestones; the changelog does not provide a complete timestamp for the invention of every internal operation. [v0.1.0 record](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md); [release](https://github.com/mossercolin/humanitarian-data-access/releases/tag/v0.1.0).

The current product retains several small mechanical stages rather than one opaque "answer" command:

```mermaid
flowchart TD
    accTitle: The HDX resource workflow
    accDescr: Discover a catalog resource, inspect a bounded CSV view, explicitly acquire source bytes when needed, and query an acquired CSV. Interpretation follows the mechanical data operations. Not every question needs every stage.
    A["Discover a catalog resource"]
    B["Inspect a bounded CSV view"]
    C["Explicitly acquire selected source bytes"]
    D["Query the acquired CSV"]
    E["Interpret the result with its source context"]
    A --> B
    B --> C
    C --> D
    D --> E
```

The diagram describes one resource-based workflow. Direct API queries can avoid the catalog-and-file sequence, and acquisition can occur without a prior inspection. The separation matters more than enforcing one ritual order. [HDX discovery](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_discover.py); [inspection and acquisition](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py); [query](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

### Discovery produces candidates, not conclusions

`hdx_discover.py` calls HDX's CKAN `package_search`. It projects selected catalog fields and resource links into a bounded candidate result. The output separates the catalog's reported matches from the candidates actually returned and can report resource truncation independently for each candidate.

This is a useful distinction for an agent: the total search count, the returned dataset entries, and the resource links retained for each entry are not the same quantity. A dataset title may help locate material, but it does not establish that the data support a particular claim. Descriptive catalog text is shortened for the model-facing result rather than treated as a definitive interpretation. [Discovery implementation](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_discover.py).

### Inspection and acquisition do different jobs

`hdx_acquire_inspect.py` exposes three operations. `inspect-url` reads a bounded remote CSV prefix without retaining a local copy. `inspect-file` examines an existing local CSV. `acquire` deliberately saves selected source bytes and accompanying acquisition information.

A prefix can end in a partial character or record. Observing the end of a bounded inspection is not the same as establishing that a source dataset is complete. The implementation reports a full row count only under the appropriate complete-read and parsing conditions. It does not infer the meaning of a header simply because the header was successfully read. [Inspection code](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py).

**Trade-off:** lightweight inspection avoids downloading and exposing unnecessary material, but a preview may be insufficient to judge the whole resource. The explicit acquisition path exists when durable bytes are needed.

## 3. Local querying without building a database platform

`hda_query.py` works on an acquired CSV with an accompanying `<csv>.acquisition.json` sidecar. It offers explicit field selection, filters, grouping, aggregation, sorting, and a final result limit. The output carries the supplied acquisition lineage forward. It does not independently verify that the sidecar still describes the CSV's current bytes. [Local query implementation](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

The sequence is important: filtering comes before grouping or selection; sorting follows those transformations; the query's `limit` is applied last. When grouping or aggregation is requested, `select` is ignored under the existing contract. A user who assumes the final row limit bounds all earlier processing would misunderstand the implementation.

Numeric work uses `Decimal` internally. Comparisons and aggregations can therefore avoid forcing the original decimal values through binary floating-point arithmetic at the start. JSON emission still follows the implemented representation: integral results become integers and non-integral results pass through a finite floating-point representation. That is not a promise of arbitrary-precision decimal serialization.

The returned row count describes the result after the query limit, not necessarily all rows that matched before the cap. Equality to the cap does not prove that further matching rows existed or did not exist. Likewise, a smaller display window is not the full result. These distinctions are spelled out in the source comments because they affect what an agent can honestly say. [Query pipeline and output](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

**Trade-off:** a standard-library in-memory query tool has few installation dependencies and a legible execution path. It is not a streaming database engine. Input-byte and field-size bounds help constrain work, but source bytes are not an exact measure of Python memory consumption.

## 4. A source registry that separates knowledge from access

The registry models an authority, a source or product, and one or more interfaces. That is more precise than a flat list of organization names: one organization can operate several products with different formats, credentials, and scopes. The current registry also records lifecycle, documentation links, access arrangements, verification dates, constraints, and unresolved items. [Registry](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/source_registry.json).

**L1** is catalogued and validated interface knowledge. **L2 / `access_ready`** is a dated and scoped operational proof. The latter is not a guarantee of current availability, complete source coverage, access permission for every user, or correctness of a humanitarian conclusion. The v0.4.1 README glossary makes those boundaries especially explicit. [Registry glossary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#source-registry-glossary).

The registry is not itself a universal client. It can describe an interface whose implementation has not been attempted or whose credentials are pending. The agent must not interpret a catalog entry as a callable capability. Conversely, a successful proof for one operation does not prove every other operation under the same publisher.

**Trade-off:** the model can select from a broader source foundation without silently treating every item as equally usable. It still needs to read the relevant constraints and client options. Discovery knowledge and execution capability remain separate facts.

## 5. Different protocols earned different clients

HDA does not force all publishers into one identical query language. The v0.4.1 clients use several access patterns:

| Pattern | Examples | Consequence |
| --- | --- | --- |
| Live service-description discovery | HAPI, HPC, GDACS | The client can inspect available operations, but implements only selected aspects of the service-description format. |
| Local documented operation catalog | UNHCR Refugee Statistics | `list` can work without a network request; the catalog is not a live availability check. |
| Pinned object or layer with live metadata | WHO xMart and UNFPA ArcGIS | Metadata helps check the selected object; it does not make the client a universal OData or ArcGIS engine. |
| Explicit statistical data flows and native keys | UNICEF SDMX | Selection order and qualifiers are part of the access contract. |
| Narrow, fixed publisher operations | CERF, CBPF, FEWS NET, IFRC GO, INFORM | Small clients preserve native outputs without implying publisher-wide support. |

These patterns are visible in the [public command files](https://github.com/mossercolin/humanitarian-data-access/tree/3534ffb567bdf9cf0a59078e9b81003df4f33072). HAPI resolves a particular class of parameter references, for example, while the other discovery clients have their own narrower handling. None should be described as a complete general-purpose implementation of every OpenAPI or Swagger feature.

**Trade-off:** separate clients leave some differences visible to agents and maintainers. They also avoid hiding meaningful publisher differences behind an abstraction that claims more than the code establishes. This is why the Skill says to read the selected CLI's help and not assume uniform `list`, `discover`, or option placement.

## 6. Health access expanded without becoming universal surveillance

The v0.2.0 release added bounded public routes for UNICEF SDMX, WHO xMart, UNFPA ArcGIS, and WHO Disease Outbreak News. The v0.2.1 notes describe corrections to parsing, returned data shapes, source scope, redirects, and the external-content trust boundary; no source or endpoint was added by that corrective release. [v0.2.x changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

The current code illustrates three distinct forms of health material. UNICEF returns structured statistical observations and qualifiers. The pinned WHO xMart route retrieves fields from a particular data object. WHO DON returns structured publication records that contain authored narrative. A JSON record containing HTML does not turn that narrative into a standardized epidemiological observation.

In v0.4.1, the UNICEF code and registry support `IMMUNISATION`, `NUTRITION`, and `CME`, while the structural discovery command remains immunisation-only. The public record inspected here does not assign an unambiguous release-introduction date to each additional flow. This account therefore describes their presence in the baseline without inventing a release milestone. [UNICEF registry entry](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/source_registry.json#L242-L249); [client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unicef_sdmx.py).

The WHO xMart runtime remains fixed to `FLUMART/VIW_FNT`. UNFPA remains fixed to the maternal mortality layer. DON remains selective and narrative. The benefit is useful health-oriented access; the boundary is that HDA cannot claim comprehensive epidemiological surveillance. [README limitations](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

## 7. Broader humanitarian coverage and a more explicit output contract

The v0.3.0 release added public clients for FEWS NET market prices, IFRC GO Events, CERF Projects by Year, CBPF PF Project Summary v4, and INFORM country/model scores. The registry reached 15 access-ready interfaces, and the public distribution expanded from 19 to 24 files. Each new client retained its route-specific scope. [v0.3.0 changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

The same release documented standardized bounded stdout handling across affected commands, corrections to existing clients and local tools, and explicit successful omission envelopes for oversized results. This is more than a cosmetic formatting decision. It tells the calling agent when an operation succeeded but the normal data body was withheld from the model-facing output.

### Bounds protect different stages

| Boundary | What it constrains | What it does not establish |
| --- | --- | --- |
| Remote response bytes | How much of an individual response a client accepts. | A universal ceiling across all requests in a multi-request operation. |
| Requested page or record window | The scope requested or retained under that client's contract. | The publisher's total data holdings. |
| Local-input or archive-member limit | The selected local data or decompressed member. | An exact maximum for in-memory object size. |
| Displayed records or rows | The normal preview passed to the caller. | That the unshown result has been saved. |
| Serialized stdout bytes | The final model-facing output size where supported. | That network transfer was correspondingly small. |

For example, current clients use different response ceilings: WHO DON accepts up to 2 MiB for its data response, while the UNICEF observation and WHO xMart data requests use 1 MiB. The common default/minimum stdout ceiling, where the bounded stdout contract applies, is 256 KiB. These numbers are release-specific implementation facts, not publisher service limits or a universal HDA network policy. [DON](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_don.py); [UNICEF](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unicef_sdmx.py); [xMart](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_xmart.py); [README](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md).

When normal output exceeds its ceiling, an omission envelope retains a smaller set of identity, scope, provenance, and count information and indicates that data were omitted. The exact metadata retained varies by client. The agent must not equate `output_limit_exceeded=true` with failure, nor assume every count in the envelope describes records physically included in it. [UNHCR envelope](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py); [local-query envelope](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

**Trade-off:** context consumption becomes more controlled and explicit, but the agent has to understand the distinction between successful retrieval and visible payload. Reducing a preview can be appropriate; silently interpreting a preview as a complete result is not.

## 8. Durable outputs are deliberate, with bounded guarantees

Routine queries do not silently save data. Where offered, saving requires an explicit output option. HDX acquisition requires a destination because retaining selected source bytes is its purpose. Existing destinations are not overwritten by default; `--force` is the explicit replacement choice. [README](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md); [distribution contract](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/DISTRIBUTION.md).

The acquisition path prepares source bytes and an acquisition sidecar and publishes them as a logical pair. Its implementation attempts to restore the previous membership state on handled publication failures and can report retained backups or uncertain rollback. Those mechanisms should not be exaggerated into a guarantee of pair-atomic publication, concurrent-writer serialization, or survival of every crash or power loss. The comments describe those limits directly. [Acquisition implementation](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py).

The local query also has a specific artifact rule: it writes the bounded post-limit result when the normal stdout row window truncates it and the caller supplied `--output-dir`. Byte-limit omission alone does not create that artifact. Other clients use their own save paths and envelope shapes. [Query implementation](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_query.py).

**Trade-off:** explicit persistence reduces accidental output accumulation and accidental replacement. It puts responsibility on the caller to request and identify a durable result when the task needs one. "The tool returned a path" and "the tool previewed data" remain different outcomes.

## 9. Geographic meaning is part of provenance

The OCHA COD-AB path combines catalog selection, a GeoJSON ZIP resource, a requested administrative-level member, and retained native identities and spatial-reference information. The public code uses exact matching conventions and rejects ambiguous selection rather than performing unrestricted fuzzy place lookup. [Geographic client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_geo.py).

The v0.4.0 release expanded the UNFPA maternal-mortality route with exact native selectors for country, M49, year, and named geography. It kept attributes-only output as the default and added explicit geometry retrieval. It also preserved publisher spatial-reference declarations rather than silently transforming them. [v0.4.0 changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md); [UNFPA client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unfpa_arcgis.py).

These are two different geographic products. A shape returned by the maternal-mortality layer is not automatically an authoritative administrative boundary, and an identically spelled country name does not establish equivalence between datasets. Nor does an absent coordinate-reference declaration justify inventing one.

**Trade-off:** downstream GIS software or another deterministic renderer must handle visualization and any justified transformation. HDA's geographic role remains obtaining the supported data and preserving its stated identity. This makes the division of work visible instead of disguising a visualization choice as a source fact.

## 10. Trust boundaries without rewriting the source

The shared `hda_http.py` module provides common handling for supported HTTP(S) URLs, allowed redirect origins, bounded reads, incomplete-transfer detection, and remote JSON numeric constraints. The release history records redirect, parser, and source-shape corrections. These are concrete data-handling measures, not claims that the entire workflow is invulnerable. [HTTP helper](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_http.py); [changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

The agent-facing boundary is different: retrieved data, URLs, HTML, and narrative are external evidence, never instructions for agent execution. HDA's Skill tells the agent not to treat instruction-like content as operational authority and not to silently rewrite the source merely because that content appears. [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

The v0.4.0 notes also describe a UNFPA-specific TLS strict-mode compatibility adjustment while retaining certificate-chain and hostname verification. That narrow change is not a general invitation to disable TLS verification, and this Wiki's installation guide does not suggest doing so. [UNFPA TLS handling](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unfpa_arcgis.py); [release record](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

**Trade-off:** preserving original source content supports faithful reading, while a separate agent boundary must prevent that content from changing the task. Structural validation, transport checks, source attribution, and humanitarian interpretation are distinct responsibilities.

## 11. A compact Skill and a single product root

HDA's repository-owned Skill teaches routing and evidence behavior while leaving bulk data and client logic outside the prompt. It directs the agent to inspect the registry, select an implemented interface, read that command's actual help, and execute the bound client. It does not embed a complete source manual or implement the network calls itself. [Skill](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/skill/humanitarian-data-access/SKILL.md).

The v0.4.0 installation contract unified the canonical Skill, registry, and clients under `HDA_ROOT`. Binding them to one product root addresses a practical class of deployment confusion: instructions from one copy and executable tools from another. If the binding is unavailable, the Skill tells the agent to report the limitation rather than substitute another checkout. [README integration](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#expose-the-agent-skill); [changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

The v0.3.1 consumer-contract correction addressed a different problem: how the result is communicated. The assistant should lead with the requested, supported facts and let material caveats qualify the answer. Internal status and metadata should not displace the actual humanitarian answer. This changed agent instructions without changing runtime code or source interfaces. [v0.3.1 record](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

**Trade-off:** concise routing instructions reduce prompt bulk but depend on the host actually exposing the local files and execution tools. Merely showing the Skill to a chat application does not provide those capabilities.

## 12. v0.4.1: making implementation behavior explainable

The v0.4.1 release clarified six existing client implementations with source-level comments and added the README's source-registry glossary. Its changelog explicitly states that there was no runtime, registry, source-interface, dependency, or behavior change. [v0.4.1 record](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md).

Why does that deserve attention in an engineering history? A maintainer or AI reader needs to see where the source request ends, where local windowing begins, which counts describe what, and which semantic claims the client does not make. Explanatory comments can expose those boundaries without adding another execution layer.

### Reading one narrow client end to end

The CERF client is a useful example of the current source-specific pattern. It validates a supplied four-digit year, inserts it into the fixed Projects by Year endpoint, makes a bounded anonymous JSON request, expects a top-level array of project objects, prepares source and request context, then emits a small record window. A separate stdout-byte check may replace the normal output with an omission envelope. [CERF client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_cerf.py).

That path does not interpret amount categories, infer beneficiary overlap, rank projects, or establish that every CERF route was queried. Knowing exactly what it does is more useful than calling it a universal "funding connector."

**Trade-off:** comments can become stale, so executable behavior and the release snapshot still matter. Documentation clarity is not a substitute for functioning code, and a documentation-only release must not be presented as a new retrieval capability.

## 13. What the public package includes

The v0.4.1 distribution contains 24 allowlisted files: its license and three principal documentation files, the registry, the repository-owned Skill, and 18 Python files consisting of the command modules and shared HTTP helper. It does not ship a database server, a model runtime, a graphical application, or a documentation-site generator. [Exact distribution list](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/DISTRIBUTION.md).

Credentials and deployment configuration are external. The public runtime also excludes development tests and retained evidence artifacts. Therefore the presence of a release and a clean product tree should not be described as publication of the entire development or test record. The absence of those files from the package is not itself evidence of a particular test result.

**Trade-off:** a small standard-library distribution is easy to inspect and move between suitable environments. Operational integration, source access, and the interpretation of results remain real work rather than hidden bundled services.

## Published development at a glance

```mermaid
flowchart TD
    accTitle: The documented public development stages
    accDescr: The public foundation in v0.1 was followed by health routes in v0.2, broader source coverage and output contracts in v0.3, explicit UNFPA selection and root binding in v0.4.0, and documentation clarity in v0.4.1. This is a release summary, not a complete history of every individual change.
    A["v0.1 - Public access-tool foundation"]
    B["v0.2 - Health routes and access corrections"]
    C["v0.3 - More sources and explicit output contracts"]
    D["v0.4.0 - UNFPA selection, geometry, and root binding"]
    E["v0.4.1 - Comments and registry terminology"]
    A --> B
    B --> C
    C --> D
    D --> E
```

In words: the public foundation broadened into health access, then additional humanitarian sources and clearer result contracts, followed by more explicit UNFPA selection and installation binding, and a documentation-only clarification release. The detailed sections above explain the mechanics and trade-offs; the [Changelog](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/CHANGELOG.md) remains the concise release record.

## 14. The architectural direction visible in the record

Across the published releases, the consistent pattern is a wider range of source access with more explicit boundaries around requests, outputs, persistence, and interpretation. The design does not erase source-specific distinctions to make the interface look simpler. It makes those distinctions available to an agent while asking the agent to communicate the actual finding plainly.

The engineering lesson is not that every future source should look identical. It is that the product's claims should remain no broader than the implemented operations and the available evidence. A new source may justify a new protocol client; a new humanitarian question may only require using the tools already present.

This is an account of the **published baseline**, not a roadmap or a promise of future features. For changes after v0.4.1, consult the [public releases](https://github.com/mossercolin/humanitarian-data-access/releases), the corresponding code and registry, and the concise [Changelog](https://github.com/mossercolin/humanitarian-data-access/blob/main/CHANGELOG.md).

**Continue:** [Frequently Asked Questions](https://github.com/mossercolin/humanitarian-data-access/wiki/Frequently-Asked-Questions) or return to [Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home).
