# What Information Can HDA Access

[Home](https://github.com/mossercolin/humanitarian-data-access/wiki/Home) / What Information Can HDA Access

HDA provides several different routes into humanitarian information. Some search a catalog of datasets; others retrieve records from a specific publisher service. They are not interchangeable.

**Baseline: v0.4.1.** Its public registry marks **15 interfaces as `access_ready`**. This means a dated, scoped access proof exists for the stated interface. It does not mean every operation, country, indicator, or date has been tested, or that the publisher is available now. [Release README](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md); [source registry](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/source_registry.json).

## How to read this page

A **source** is a publisher or information product represented by HDA. An **interface** is one way to access it. For example, UNHCR's Refugee Statistics service is distinct from its other portals. Having access to one does not establish access to all the others.

This page describes the routes implemented in the baseline, grouped by practical use. It is not an inventory of every dataset the organizations publish. Technical operation names are included for the colleague or assistant doing the setup.

## Discovering datasets and administrative areas

| Route | What the baseline does | Important limit |
| --- | --- | --- |
| **Humanitarian Data Exchange (HDX) catalog** | Searches public catalog entries and their resource links through CKAN, the catalog software's interface. | A matching catalog entry is a lead, not a finding about suitability or completeness. |
| **OCHA Common Operational Datasets - Administrative Boundaries (COD-AB)** | Selects a country dataset through HDX and obtains a supported GeoJSON archive member for an administrative level. | Country coverage, file structure, levels, and source identifiers vary. HDA is not a general place-name search or map-rendering system. |
| **HDX Humanitarian API (HAPI)** | Discovers supported public v2 data endpoints from the service's published description and makes bounded queries. | Query access needs a non-secret application identifier. An endpoint being described is not proof that every query is supported or suitable. |
| **OCHA Humanitarian Programme Cycle (HPC)** | Discovers public v2 GET operations and retrieves the selected source records. | This route does not establish comprehensive Financial Tracking Service coverage or a universal humanitarian funding database. |

The HDX workflow separates discovery, a small inspection of a CSV, explicit acquisition of source bytes, and a later local query. Acquisition is not a general document-reading engine: the accompanying inspector is CSV-only. Geographic acquisition is handled separately. [Discovery](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_discover.py), [inspection and acquisition](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hdx_acquire_inspect.py), [geography](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_geo.py), [HAPI](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_hapi.py), [HPC](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_hpc.py).

## Population and displacement

**UNHCR Refugee Statistics** uses the implemented v1 service. The client contains a local catalog of operations including population, demographics, asylum applications and decisions, solutions, reference countries and years, and other listed routes. That operation list is not a fresh availability check; its `list` command is local. Queries need publisher-defined parameter names and values. [Client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unhcr.py); [publisher API documentation](https://api.unhcr.org/docs/refugee-statistics.html).

Keep country of origin separate from country of asylum and preserve population categories. UNHCR's [methodology](https://www.unhcr.org/refugee-statistics/methodology) also explains that its own internal-displacement statistics do not constitute a complete account of global internal displacement. The existence of an `idmc` or `unrwa` operation is not a license to merge categories without reading their definitions.

Publisher websites may introduce newer portals. This guide documents HDA's existing v1 client; it does not claim automatic compatibility with every new UNHCR interface.

## Health and population indicators

### UNICEF: three implemented data flows

The baseline uses UNICEF's public Statistical Data and Metadata eXchange (SDMX) service. Its current code implements:

| Flow | HDA operation | Required scope |
| --- | --- | --- |
| Immunisation (`IMMUNISATION`) | `query` | Reference area, indicator, vaccine, age, and period range. |
| Nutrition (`NUTRITION`) | `query-nutrition` | Reference area, indicator, sex, age, wealth quintile, residence, maternal education, head-of-household selector, and period range. |
| Child mortality (`CME`) | `query-cme` | Reference area, indicator, sex, wealth quintile, and period range. |

These are exact native selection codes, not ordinary-language arguments. A field present in the key does not imply that every breakdown exists for every indicator. The `discover` operation remains limited to the immunisation structure: it is **not a discovery tool for all three flows or the whole UNICEF warehouse**. The runtime requests XML and preserves native observation periods, values, series selectors, and returned attributes. [Public registry, UNICEF entry](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/source_registry.json#L242-L249); [client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unicef_sdmx.py).

The overview README emphasizes the original immunisation proof. The fuller three-flow description here comes from the same release's registry and executable code, not from an assumption that all UNICEF data have become supported.

### WHO: public xMart data

The implemented WHO World Health Data Hub / xMart route is fixed to **`FLUMART/VIW_FNT`**. It reads metadata for that object, then requests an explicitly selected set of fields and a publisher-native filter. This is not a universal WHO health-data client and cannot be redirected to an arbitrary mart by changing an ordinary query option. [Client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_xmart.py).

### UNFPA: maternal mortality ratio

The UNFPA Population Data Portal route is pinned to the public ArcGIS FeatureServer layer **`pdp2_hv/hv_i52_gl2`, layer 0**. It exposes exact native selectors for country, M49 country-code string, year, and named geography. It returns attributes by default; geometry is an explicit option. [Client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_unfpa_arcgis.py).

It does not expose arbitrary SQL, perform fuzzy place matching, or retrieve all UNFPA indicators. HDA preserves the returned spatial-reference declaration rather than silently converting it. Geometry from this layer must not automatically be treated as equivalent to an OCHA administrative boundary. [Public registry, UNFPA entry](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/source_registry.json#L233-L240).

### WHO: Disease Outbreak News

This client retrieves selected fields from structured records of **authored outbreak publications**. Those records can include narrative HTML and publication metadata. HDA does not turn the prose into an automatically normalized collection of cases, deaths, or case-fatality ratios. WHO's collection is selective and non-exhaustive. [Client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_who_don.py); [WHO description](https://www.who.int/emergencies/disease-outbreak-news).

## Disasters and event information

**Global Disaster Alert and Coordination System (GDACS).** The client reads the public service description and retrieves a selected GET operation. It keeps a bounded local view of one data response; it does not automatically traverse every event page or establish a complete disaster inventory. [GDACS client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_gdacs.py).

**International Federation of Red Cross and Red Crescent Societies (IFRC) GO.** The implemented route retrieves one anonymous v2 Event page. It preserves the publisher's page metadata but does not follow the next page automatically. Authenticated and non-public routes are outside this implementation. [IFRC GO client](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_ifrc_go.py).

An alert, a published event record, a needs assessment, and the number of people affected are different kinds of information. Consult the source's definitions before treating one as a substitute for another.

## Markets, pooled funding, and risk

| Route | Implemented operation | What must remain explicit |
| --- | --- | --- |
| **Famine Early Warning Systems Network (FEWS NET)** | One public `marketpricefacts` page for a supplied country code. | Public subset, market, commodity, unit, currency, and period as provided. This is not a complete food-security analysis. |
| **Central Emergency Response Fund (CERF)** | Projects by Year. | The selected year and the source's project and amount definitions. Other CERF routes are not established by this client. |
| **Country-Based Pooled Funds (CBPF)** | PF Project Summary v4 (`PF_PROJ_SUMMARY_V4`) for a selected pool fund and allocation-year range. | The particular fund, period, native amounts and statuses; not CBPF-wide completeness. |
| **INFORM** | `Countries/Scores` with a workflow, country, and indicator explicitly supplied. | A workflow identifies a particular model/release, not the API version. Other INFORM products are not automatically covered. |

These route descriptions are drawn from the release's [FEWS NET](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_fews.py), [CERF](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_cerf.py), [CBPF](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_cbpf.py), and [INFORM](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_inform.py) clients. A successful result does not independently establish the humanitarian meaning or comparability of its fields.

## Why some organizations are listed but not usable through HDA

The registry also contains catalog knowledge about interfaces that are not access-ready. Examples in this baseline include routes described as credential-pending or not attempted. **Catalogued is not implemented; having credentials is not itself an implementation.** The assistant must select an implemented, appropriate route rather than advertise every registry entry as a working feature. [Registry status definitions](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/README.md#source-registry-glossary).

For a route that genuinely requires access configuration, the user or deploying organization supplies it separately. HDA does not distribute credentials or confer permission to use a publisher's restricted data. HAPI's non-secret application identifier should not be confused with a secret API key. [Distribution boundary](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/DISTRIBUTION.md); [HAPI configuration](https://github.com/mossercolin/humanitarian-data-access/blob/3534ffb567bdf9cf0a59078e9b81003df4f33072/hda_hapi.py).

## Formats are not guarantees

A catalog may advertise Excel, PDF, CSV, or geographic material without HDA having a universal reader for those formats. Likewise, a source can publish several representations while a particular client accepts only one. Use the actual command and its documented operation, not the full format list in a publisher's website, to determine what HDA can process.

For current use, check the installed registry, the selected client's `--help`, and the relevant publisher documentation. Do not change the question's meaning just to fit an available route.

**Continue:** [Where the Information Comes From](https://github.com/mossercolin/humanitarian-data-access/wiki/Where-the-Information-Comes-From).
