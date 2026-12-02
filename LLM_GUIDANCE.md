# VFB3-MCP: Comprehensive LLM Guidance

## ⚠️ READ THIS FIRST — Four Rules

These four rules apply to every VFB question. Re-read them whenever a tool call returns empty or unexpected results.

### Rule 0 — Route on what the user gave you

Before anything else, look at the identifier in the question. `search_terms` is for *names*, and using it on anything else is the single most common way to get a confident wrong answer.

| What the user gave you | Tool | Never |
|---|---|---|
| A VFB or ontology ID (`VFB_*`, `FBbt_*`) | `get_term_info` | — |
| An external accession — a hemibrain/FAFB/MANC bodyId, a CATMAID skeleton id, any bare number from another site | **`lookup_xref`** with `accession` | ❌ `search_terms` |
| A FlyBase-ish name or driver line (`P{VT054895-GAL4.DBD}`, `Hb9-GAL4`, `dpp`) | `resolve_entity` | ❌ `search_terms` |
| A split-GAL4 combination name (`MB002B`, `SS04495`) | `resolve_combination` | ❌ `search_terms` |
| A FlyBase ID you already have (`FBgn`, `FBco`, `FBst`, …) | `run_query` directly | ❌ a resolver |
| An anatomical or cell-type **name** ("medulla", "Kenyon cell") | `search_terms` | — |

`search_terms` is a ranked text search. Given a bare number it will return its best-ranked *guess* and give you no way to tell that from a match — this is exactly how a hemibrain bodyId was once resolved to the wrong neuron. `lookup_xref` confirms the accession against each candidate term's own cross-reference list and returns a row only if it really carries it.

### Rule 1 — Discover queries before running them

For any VFB or anatomy ontology ID (`VFB_*`, `FBbt_*`), the workflow is **always**:

1. **`search_terms`** — find the ID (skip if the user already provided one, or use `lookup_xref` / `resolve_entity` per Rule 0).
2. **`get_term_info`** — read the `Queries` array. This lists the valid `query_type` values for this entity.
3. **`run_query`** — pass `id` and a `query_type` taken from that `Queries` array.

DO NOT call `run_query` with a guessed `query_type`. If a `query_type` is not in the entity's `Queries` array, that query is not available for that entity, and `run_query` will return an error.

`get_term_info` also returns a **`RelatedTools`** array listing other MCP tools (not `run_query`) that are useful for this entity. Each entry has:

- `tool` — the MCP tool name to call (e.g. `get_hierarchy`).
- `label` — short human description.
- `default_args` — arguments ready to copy into the tool call.

Currently `get_term_info` surfaces:

- `get_hierarchy` — for cell-type classes (`subclass_of`) and nervous-system regions (`part_of`).

FlyBase stocks and split-GAL4 combination publications are NOT RelatedTools — they are `run_query` query_types (`FindStocks` for FlyBase feature IDs FBgn/FBal/FBti/FBtp/FBco/FBst and strains FBsn, and `FindComboPublications` for FBco combinations), offered in the `Queries` array of those terms. Get the FlyBase/FBco ID from `resolve_entity` / `resolve_combination` first, then call `run_query` with that ID and the query_type.

Call the named tool directly with `default_args` — do not pass these values via `run_query`.

### Rule 2 — Empty results ≠ no data exists

If `run_query` returns empty rows or an error:

- The `query_type` may not be supported for this entity → re-check the `Queries` array from `get_term_info`.
- The entity may have no data for that specific question → try a different `query_type` from the same `Queries` array, or try a related entity (e.g. its parent class via `get_hierarchy`).
- It does **NOT** mean the answer is unknown to science. It means this MCP call did not return it.

If `search_terms` returns no good matches:

- Try alternative spellings, synonyms, or a broader term.
- Try with different `filter_types` (see the cookbook below).

**`lookup_xref` is the sharpest case of this rule, and its two directions differ.** The response's `direction` field says which you got:

- `id_to_accession` — empty **is** authoritative. The lookup read the term's own cross-reference list. Say "this term has no cross-references" (or, if you passed `db`, "none from that site").
- `accession_to_id` — empty is **not** authoritative. Cross-references are not an indexed field; the lookup can only confirm a term the text search reached, and an accession is searchable only because VFB writes it into the label (`DA1_lPN_R (FlyEM-HB:1734350908)`). Connectome bodyIds normally resolve; an accession from a site VFB only links out to will not. Say the accession **could not be confirmed** — never "does not exist" — and do **not** fall back to a `search_terms` result as though it were a match.

### Rule 3 — Never substitute training knowledge for missing data

If the MCP cannot answer, tell the user clearly:

> "VFB does not return data for X via [tool]. I tried [list of attempts]. You could try [alternative search strategy]."

DO NOT fabricate any of the following from training data:

- FlyBase IDs (`FBgn`, `FBal`, `FBti`, `FBco`, `FBst`, `FBsn`, `FBrf`)
- Anatomy ontology IDs (`FBbt_*`)
- VFB IDs (`VFB_*`)
- Driver line names, allele names, or split-GAL4 combination names
- Paper citations, DOIs, or PMIDs
- Connectivity counts, synapse weights, or expression results

Naming a real ID that you have not seen in a tool result this conversation counts as fabrication. If in doubt, say so and ask the user how they would like to proceed.

---

## Search Filter Cookbook

`search_terms` runs the search virtualflybrain.org itself runs — the same Solr query, the same filters and boosts, the same final sort — so what you get back is what a user would see on the site. Deprecated terms are already excluded server-side, so you do not need to ask for that.

Unfiltered calls still mix scRNAseq artifacts and unrelated entity types in with what the user wants. Use `filter_types` from the start. Common recipes:

| User asks about | `filter_types` |
|---|---|
| Neuron types/classes | `["neuron", "class"]` |
| Individual neurons (with images) | `["neuron", "has_image"]` |
| Neurons with connectome data | `["neuron", "has_neuron_connectivity"]` |
| Brain regions / neuropils | `["anatomy"]` |
| Genes | `["gene"]` |
| Expression patterns / driver lines | `["expression_pattern"]` |
| Datasets | `["dataset"]` |

**Do not guess type names.** There are over 200 of them and they change as data is added. Call `list_search_facets` — optionally with `contains` to narrow, e.g. `contains: "neuron"` — and use what it returns. An unknown name is rejected outright, with suggestions.

**Stage filtering — only when the user is specific.** VFB covers adult, larval, and embryonic data, and many anatomical FBbt terms are stage-agnostic (the "antennal lobe" class covers all life stages). Do NOT add `"adult"` by default — you will hide the generic class and any larval/embryonic results.

- Add `"adult"` to `filter_types` only if the user explicitly asks about the adult fly (e.g. "adult Kenyon cells", "in the adult brain").
- Add `"larva"` if the user asks about larval anatomy.
- If the user does not specify a stage, leave stage filters out and let the user pick from the results.

Other useful options on `search_terms`:

- `boost_types: ["has_image", "has_neuron_connectivity"]` — soft-ranks the most data-rich entities first without excluding others.
- `demote_types: [...]` — the mirror image: sinks matches to the bottom of the ranking without excluding them. Prefer this to `exclude_types` when you suspect the user might still want the demoted results, just not first. A type listed in both `boost_types` and `demote_types` is treated as boosted.
- `unique: false` — one row per matching *synonym* instead of one per term. Use it when the useful question is "which name matched?", and expect the same ID to repeat. The default (`true`) gives one row per term.
- `minimize_results: true` — limits to top 10 and adds truncation metadata. Use for exploratory searches to avoid filling context with irrelevant matches.
- `auto_fetch_term_info: true` — when the query matches one term's name exactly, folds `get_term_info` into the same response, saving a round trip.

**Reading the counts.** The response reports them separately and they mean different things: `returned` is how many rows you were given, `total` is the length of the ranked list they came from, `distinct_terms` is how many distinct terms matched, and `solr_matches` is how many terms Solr matched before ranking. Under `unique: false` the rows are synonyms, so `total` counts names and can exceed `solr_matches`, which counts terms — the `_note` spells that out when it happens. If `solr_matches` is much larger than `candidate_pool`, only the top slice was ranked. Never report `returned` as if it were the number of matches.

---

## When to Use This MCP Server

The VirtualFlyBrain (VFB) MCP server should be used when users ask questions related to:

### **Neuroscience Research Questions**
- Drosophila melanogaster (fruit fly) brain anatomy and neurobiology
- Neural circuits and connectivity in flies
- Gene expression patterns in the fly brain
- Neuron morphology and classification
- Brain region identification and relationships
- Comparative neuroanatomy across species (fly-focused)

### **Specific Use Cases**
- "What neurons express gene X in the fly brain?"
- "Show me the connectivity of neuron Y"
- "What brain regions are involved in olfactory processing?"
- "Find neurons similar to this morphology"
- "What genes are expressed in the mushroom body?"
- "How does the fly visual system work?"

### **Data Types Available**
1. **Term Information**: Detailed metadata about anatomical structures, neurons, genes
2. **Query Results**: Pre-computed analyses like expression domains, connectivity maps
3. **Search/Autocomplete**: Finding relevant VFB entities by name or description

## Understanding VFB Data Structure

### **Term Information Response (`get_term_info`)**

Returns comprehensive metadata about VFB entities:

```json
{
  "Name": "IN02A032_T2_L (MANC:23475)",
  "Id": "VFB_jrcv0i43",
  "SuperTypes": ["Entity", "Individual", "VFB", "Neuron", "Adult", "Anatomy", "Cell"],
  "Meta": {
    "Name": "[IN02A032_T2_L (MANC:23475)](VFB_jrcv0i43)",
    "Description": "",
    "Comment": "tracing status-Roughly traced..."
  },
  "Tags": ["NBLAST", "has_image", "has_neuron_connectivity"],
  "Queries": ["SimilarMorphology", "Connectivity", "Expression"],
  "Images": {
    "VFB_00101567": [{"id": "VFB_jrcv0i43", "label": "IN02A032_T2_L (MANC:23475)", "thumbnail": "...", "nrrd": "...", "obj": "..."}]
  },
  "IsTemplate": false,
  "Publications": ["DOI:10.1101/2020.12.08.417884"],
  "Synonyms": ["IN02A032_T2_L", "MANC:23475"]
}
```

**Key Fields to Interpret:**
- **SuperTypes**: Classification hierarchy (Neuron, Anatomy, Cell, etc.)
- **Tags**: Special properties (has_image, has_neuron_connectivity, NBLAST)
- **Queries**: Available analyses for this entity
- **Images**: Dictionary keyed by template brain ID, containing image objects with IDs, thumbnails, and 3D data files
- **Publications**: Scientific references

### **Query Results Response (`run_query`)**

Returns tabular data from pre-computed analyses:

```json
{
  "count": 1,
  "count_status": "exact",
  "offset": 0,
  "limit": 25,
  "returned": 1,
  "_note": "Image columns (thumbnail) were excluded to reduce size - re-run this query with include_images=true to include them.",
  "headers": {
    "id": {"title": "ID", "type": "selection_id"},
    "name": {"title": "Domain", "type": "markdown"},
    "type": {"title": "Type", "type": "text"}
  },
  "rows": [
    {
      "id": "VFB_00102141",
      "name": "[AOTU on JRC2018Unisex adult brain](https://v3.virtualflybrain.org/...)",
      "type": "Expression_pattern"
    }
  ]
}
```

**Interpretation:**
- **count**: The TRUE total number of results — may be far larger than the rows returned. Read `count_status` before quoting it.
- **count_status**: `exact` — `count` is the true total, quote it freely. `row_count` — no total was supplied, so `count` is just how many rows came back. `unavailable` — the query FAILED upstream and `count` is `-1`. A failed query is **not** an empty result: never report it as "0", "none" or "no results". Say the query could not be run, and read `_note`, which explains the failure and the retry.
- **offset / limit / returned**: Paging state. Only the current page (default 25 rows) is returned; to get the next page re-run with `offset` increased by `limit`.
- **_note**: Present when the query failed, when rows were paged, when the result was truncated, and/or when images were excluded — states what happened and how to page further or re-add images (`include_images: true`). Read it before summarising.
- **capped / truncated / warnings**: Passed through from VFBquery when present. `truncated` means the server holds only the first part of the result set, so `count` is the true total but the far pages cannot be reached.
- **Headers / Rows**: Column definitions and the current page of data. The `thumbnail` column is EXCLUDED by default; pass `include_images: true` to include it.

### **Search Results Response (`search_terms`)**

Runs the website's own search. Parameters:

- **`filter_types`**: Hard include — results must have ALL specified `facets_annotation` values (AND logic)
- **`exclude_types`**: Hard exclude — results must NOT have any of these types
- **`boost_types`**: Soft boost — results with these types rank higher without excluding others
- **`demote_types`**: Soft demote — results with these types rank lower without being excluded. A type in both `boost_types` and `demote_types` is boosted
- **`unique`**: One row per term (default `true`). `false` gives one row per matching synonym
- **`start`**: Page start index (default 0)
- **`rows`**: Rows to return (default 150, max 1000)
- **`minimize_results`**: Return only the top 10, with reduced fields, for a first look
- **`auto_fetch_term_info`**: When the query matches one term's name exactly, include that term's info

Call `list_search_facets` for valid type names — do not guess them, and do not rely on any list embedded in documentation, which will drift.

**Basic search:**
```json
{
  "query": "medulla"
}
```

**Filtered search (adult neurons with images):**
```json
{
  "query": "medulla",
  "filter_types": ["neuron", "adult", "has_image"]
}
```

**One row per synonym, to see which name matched:**
```json
{
  "query": "Kenyon cell",
  "unique": false
}
```

**Minimized first look, then paging:**
```json
{
  "query": "medulla",
  "minimize_results": true
}
```

**Auto-fetch term info for exact matches:**
```json
{
  "query": "antennal lobe",
  "auto_fetch_term_info": true
}
```

**Response:**
```json
{
  "query": "antennal lobe",
  "unique": true,
  "start": 0,
  "returned": 3,
  "total": 438,
  "distinct_terms": 438,
  "solr_matches": 438,
  "candidate_pool": 500,
  "_note": "Showing results 0-3 of 438. To see more, re-run with start=3 (same rows).",
  "results": [
    {
      "label": "antennal lobe cPIN (antennal lobe commissural pioneer interneuron)",
      "original_label": "antennal lobe commissural pioneer interneuron",
      "short_form": "FBbt_00052563",
      "id": "http://purl.obolibrary.org/obo/FBbt_00052563",
      "facets_annotation": ["Entity", "Class", "Neuron", "Anatomy", "Cell", "Nervous_system", "has_subClass"],
      "unique_facets": ["Nervous_system", "Neuron"]
    }
  ],
  "term_info": { "Id": "FBbt_00003924", "Name": "antennal lobe" }
}
```

**Key Fields:**
- **short_form**: VFB/FlyBase identifier — use this for `get_term_info`, `run_query`, and URLs
- **label**: The site's display form, which is not the plain name. It is either `"name (ID)"` or `"matched synonym (name)"`, so it tells you *why* the row matched
- **original_label**: The plain name. Compare against this, not `label`, when checking whether a result is what the user asked for
- **facets_annotation**: Categorisation tags, and the vocabulary the four type filters draw on
- **returned / total / distinct_terms / solr_matches**: Four different numbers — rows given to you, length of the ranked list, distinct terms matched, and terms Solr matched before ranking. Report the right one; `returned` is never the answer to "how many are there?"
- **candidate_pool**: How many documents Solr was asked for before ranking. If `solr_matches` exceeds it, the list is not exhaustive — narrow the query or add `filter_types` rather than paging to the end
- **_note**: Says what was truncated, collapsed, or approximated. Read it before summarising
- **term_info**: Present when `auto_fetch_term_info` was set and the query matched one term's name exactly

### **Facet Vocabulary Response (`list_search_facets`)**

```json
{
  "count": 12,
  "total": 233,
  "contains": "neuron",
  "facets": [{ "name": "Neuron", "docs": 48213 }]
}
```

`docs` is how many documents carry that facet, which is a useful sanity check: a facet with a handful of documents will not usefully narrow a search. If the response carries a `source` of `"static snapshot bundled with this MCP server"`, the live vocabulary was unreachable and you are seeing a stale list — a name missing from it may still be valid.

## FlyBase Entity Resolution & Stocks Workflow

**When to use:** User asks about fly stocks, driver lines, GAL4 lines, alleles, insertions, or split-GAL4 combinations and wants to find available stocks or resolve names to IDs.

**Important:** `resolve_entity` queries FlyBase Chado — for VFB ontology lookups (anatomical terms, neuron class IDs) use `search_terms` and `get_term_info` instead.
**Important:** `resolve_entity` is for unresolved user text only. Pass the raw query string exactly as written (for example `P{VT054895-GAL4.DBD}`); do not pass a resolved FlyBase/VFB ID to `resolve_entity`.

### Workflow

1. **Parse input** — Identify whether the user provides a name, synonym, or FlyBase ID:
   - `FBgn\d+` → gene ID (use `run_query` with `query_type` `FindStocks`)
   - `FBal\d+` → allele ID (use `run_query` with `query_type` `FindStocks`)
   - `FBti\d+` → insertion ID (use `run_query` with `query_type` `FindStocks`)
   - `FBtp\d+` → transgenic construct ID (use `run_query` with `query_type` `FindStocks`)
   - `FBco\d+` → combination ID (use `run_query` with `query_type` `FindStocks`)
   - `FBst\d+` → stock ID (use `run_query` with `query_type` `FindStocks`)
   - `FBsn\d+` → strain ID, e.g. a DGRP line or Canton-S (use `run_query` with `query_type` `FindStocks`: the stock-centre stocks derived from the strain)
   - A strain name (e.g. `DGRP-304`, `Canton-S`) → `resolve_entity` does not cover strains; try `search_terms` for the strain and use the `FindStocks` entry in its `get_term_info` `Queries` array. If search does not find it, ask the user for the FlyBase strain ID (`FBsn…`) rather than guessing one
   - A split-GAL4 line name or synonym (e.g. `MB109B`, `SS04495`) → resolve first with `resolve_combination` to get its FBco, then `FindStocks` on the FBco
   - A VFB split expression pattern (`VFBexp_FBtp…FBtp…` or one of its images) → use the `FindStocks` entry in its `get_term_info` `Queries` array; it is already anchored on the FBco (label `Find fly stocks for <name> (FBco…)`)
   - Any other string → resolve first with `resolve_entity`

2. **Resolve entity** — If user provides a name (not an ID), call `resolve_entity` with the raw unresolved string exactly as written. It uses tiered resolution:
   - Exact match on feature name
   - Synonym match (case-insensitive)
   - Broad pattern match (ILIKE)

3. **Confirm with user** — **Critical:**
   - If match was via **SYNONYM or BROAD**, show the resolved entity and ask user to confirm before proceeding. Example: *"Your search for 'CG9885' matched **dpp** (FBgn0000490, gene) via synonym. Shall I find stocks for this gene?"*
   - If **multiple matches**, show a disambiguation list (name, ID, type) and ask user to choose.
   - **Wait for user reply** — do NOT assume confirmation.

4. **Find stocks** — Call `run_query` with `query_type` `FindStocks` and `id` = the resolved FlyBase feature ID.

5. **Present results:**
   - Always start with a **query summary block**:
     ```
     Query:
     - Entity:      dpp (FBgn0000490, gene)
     - Search mode: gene → alleles → stocks
     - Collection:  (all)
     Results: 45 stocks across 12 alleles from 3 stock centres
     ```
   - **≤30 rows:** Show full table
   - **>30 rows:** Show total stock count, allele count, breakdown by stock collection, top 20 rows sorted by collection then allele, note that results are truncated
   - **Split combinations (FBco):** rows carry a `match` column, and only the best tier FlyBase has is returned:
     - `Exact combination` — the stock carries both hemidrivers. If any exist, no other rows are returned.
     - `Hemidriver alone` — otherwise, stocks of one hemidriver on its own.
     - `Hemidriver in other combination` — for a hemidriver with no stock of its own, stocks pairing it with a different hemidriver.
     Tiers 2 and 3 are chosen per hemidriver, so the two halves can come from different tiers. Say which tier the results are: exact stocks can be ordered as-is, while hemidriver stocks mean the user must cross the two halves to make the split (and a hemidriver from an "other combination" stock must first be separated from its partner). Do not describe hidden tiers as unavailable; they were filtered because a better tier exists.
   - For every stock, include FlyBase link: `https://flybase.org/reports/{FBst_ID}`
   - Include entity report link: `https://flybase.org/reports/{feature_id}`

6. **Follow-up offers:**
   - "I can filter these to show only stocks from a specific centre (Bloomington, Kyoto, VDRC, etc.)"
   - "To see stocks for a specific allele, give me the allele symbol or ID"
   - "I can look up the full genotype for any stock listed"
   - "I can look up this entity in VFB for anatomical and expression data"

### ID Type Routing Reference

| ID prefix | Query strategy |
|-----------|---------------|
| FBgn (gene) | 4-path UNION: direct allele, allele→construct→insertion, allele→associated insertion, regulatory region |
| FBal (allele) | 3-path UNION: direct, construct, associated insertion |
| FBti (insertion) | Direct feature_genotype path |
| FBtp (construct) | Via its insertions, direct genotype membership, and alleles made from it |
| FBco (combination) | Resolve component hemidrivers, run allele paths for each, then keep only the best tier (exact combination → hemidriver alone → hemidriver in other combination) |
| FBst (stock) | Direct stock lookup |
| FBsn (strain) | The centre stocks FlyBase records as derived from the strain (strainprop `derived_stock_strain_<centre>`) |

## Single-cell Transcriptomics (scRNAseq)

**When to use:** User asks which cell types or genes have scRNAseq data, what a dataset sequenced, which stages or tissues a cluster came from, or what scRNAseq data exists for a fly stock, strain or allele.

VFB's scRNAseq data is curated in [vfb-scRNAseq](https://github.com/VirtualFlyBrain/vfb-scRNAseq), with `VFBseq_` ids (the old `FBlc` ids are gone). Each dataset has:

- **Clusters** — the authors' clusters, each *composed primarily of* one FBbt cell type. Clusters no FBbt term fits were left out, so every cluster has a cell type.
- **Clusterings** — the authors' analyses, each with its Clusters and the Samples its cells came from. A dataset can have several (e.g. one per stage), and a Clustering can use Samples curated under another dataset.
- **Samples** — the dissected tissue: stage, tissue, sex, and the FlyBase stock (`FBst`), strain (`FBsn`) or genetic entities (`FBal`/`FBco`…, for crosses) of the flies.
- **Assays** — the sequencing libraries of each Sample, with GEO, SRA and BioSample links.

As always, take query types from the term's `get_term_info` `Queries` array:

| Question | Start from | `query_type` |
|---|---|---|
| Clusters of a cell type | the FBbt class | `anatScRNAseqQuery` |
| Clusters expressing a gene | the gene (FBgn) | `expressionCluster` |
| Genes expressed in a cluster | the Cluster | `clusterExpression` |
| A dataset's clusters / clusterings / samples / assays | the Dataset | `scRNAdatasetData` / `ClusteringsInDataset` / `SamplesInDataset` / `AssaysInDataset` |
| A clustering's clusters / samples / assays | the Clustering | `ClustersInClustering` / `SamplesInClustering` / `AssaysInClustering` |
| Which clusterings used a sample | the Sample | `ClusteringsWithSample` |
| scRNAseq data from particular flies | the stock, strain, allele or split combination | `ScRNAseqSamplesFrom`, `ScRNAseqClustersFrom` |

**Reading the stage and tissue columns** — stage and tissue are recorded on Samples:

- `cluster_stage` ("Cluster stage (from expression)") is a stage the cluster itself was given from its gene expression. It is usually empty.
- `sample_stages` / `sample_tissues` ("Stages / Tissues of samples") are those of the Samples of the cluster's Clustering. They say what the clustering was built from, **not** that the cluster has cells from each stage or tissue. Do not tell the user a cluster contains cells of a stage on that basis alone.
- Several stages of one period are shown as the narrowest stage covering them, never broader than embryonic, larval, prepupal, pupal, pharate adult or adult stage. So *adult stage* there can mean "adults of several ages"; check `SamplesInClustering` for the exact ages.
- A cluster's location is its cell type (`anatomy` / `cell_type`), not its Samples' tissue.

**Caveats:**
- `ScRNAseqClustersFrom` lists clusters of every Clustering that uses those Samples. A Clustering can pool several genotypes (e.g. 35 DGRP lines), so a cluster's cells need not all come from that stock or strain; say so.
- Expression `expression_extent` is the fraction of the cluster's cells expressing the gene, and only genes with extent > 0.2 are loaded. `expression_level` is the mean (counts per million) over the cells that express the gene.
- To find scRNAseq-bearing terms, filter `search_terms` with `hasscrnaseq`.

### Bulk RNA-seq of driver-sorted cells

**When to use:** User asks for the transcriptome of cells labelled by a driver line (split-GAL4 or GAL4), or which neurons sorted by a driver express a gene. These are bulk RNA-seq samples, not single cells: each Sample is one population of cells sorted (FACS, hand-picking or nuclear affinity purification) by a driver.

Curated in [vfb-EPseq-ontology](https://github.com/VirtualFlyBrain/vfb-EPseq-ontology), with `VFBseq_` ids. Each Sample is an instance of its driver's expression pattern class (`VFBexp_...`), is *composed primarily of* the cell type the driver labels where the authors name one, and has tissue, stage and (unless the flies were of mixed sexes) sex. Its genes have an `expression_level` but no extent.

| Question | Start from | `query_type` |
|---|---|---|
| Genes expressed in a sample | the Sample | `BulkRNAseqSampleExpression` |
| Samples expressing a gene | the gene (FBgn) | `BulkRNAseqSamplesExpressing` |
| Samples sorted by a driver | the driver's expression pattern class (`VFBexp_...`) | `BulkRNAseqSamplesOfDriver` |
| Samples of a cell type (and its subclasses) | the FBbt class | `anatBulkRNAseqQuery` |
| A dataset's samples | the Dataset | `BulkRNAseqSamplesInDataset` |

**Caveats:**
- `expression_level` is the authors' TPM, or counts per million computed from their counts where they give only counts; the `unit` column says which (TPM or CPM). Compare levels within a dataset, not across datasets.
- Genes with a level of 0 are not loaded, so a gene missing from a sample was not detected there; it is not a sign of missing data.
- A driver can label more than one cell type, and its cells can include others; say the sample is of the driver's cells, and give the cell type only as the authors' typing.
- A cell type with both scRNAseq clusters and bulk samples offers both `anatScRNAseqQuery` and `anatBulkRNAseqQuery`; check both when asked for its transcriptome.

---

## Split-GAL4 Combination Publications Workflow

**When to use:** User asks about publications for a split-GAL4 combination, or asks "what papers describe [combination name]?"

### Workflow

1. **Parse input** — Accept FBco IDs (e.g., `FBco0000052`), full combination names, or common synonyms (e.g., "MB002B", "SS04495").

2. **Resolve combination** — If input is not an FBco ID, call `resolve_combination` with the raw unresolved string exactly as written. Uses tiered resolution: exact name → synonym → broad pattern match.

3. **Confirm with user** — **Critical:**
   - If match was via **synonym**, show the resolved formal name and FBco ID, ask user to confirm. Example: *"Your search for 'MB002B' matched **Scer\GAL4[DBD.R14C08]∩Hsap\RELA[AD.R12C11]** (FBco0000052) via synonym. Shall I find publications for this combination?"*
   - If **multiple matches**, show disambiguation list and ask user to choose.
   - **Wait for user reply** — do NOT assume confirmation.

4. **Find publications** — Call `run_query` with `query_type` `FindComboPublications` and `id` = the FBco ID.

5. **Present results:**
   - **Query summary block:**
     ```
     Query:
     - Combination: Scer\GAL4[DBD.R14C08]∩Hsap\RELA[AD.R12C11] (FBco0000052)
     - Synonym used: MB002B
     Results: 6 publications (2014–2022)
     ```
   - For each publication show:
     - **Title** with year
     - **Citation** (miniref)
     - **Links** (only where identifier exists):
       - FlyBase: `https://flybase.org/reports/{FBrf_ID}`
       - DOI: `https://doi.org/{DOI}`
       - PubMed: `https://pubmed.ncbi.nlm.nih.gov/{PMID}/`
   - Include FlyBase report link for the combination: `https://flybase.org/reports/{FBco_ID}`

6. **Follow-up offers:**
   - "I can fetch the full text of any of these papers via Europe PMC"
   - "I can look up detailed metadata (authors, abstract) for any publication"
   - "I can search for other combinations that share a component allele"
   - "I can look up stocks for this combination"

---

## Connectivity Queries

**When to use:** User asks about synaptic connections, upstream/downstream partners, connectivity patterns, or where a neuron connects.

**DO NOT USE for:** Connections between muscles and neurons, or sense organs and neurons.

There are **six** connectivity query types. Pick the right one using the decision rules below.

### Step 1: Pick the Right Query

**Rule 1 — User has an individual neuron ID (starts with `VFB_`):**
- To see all synaptic partners of that neuron → use `run_query` with query_type `NeuronNeuronConnectivityQuery`
- To see which brain regions that neuron connects to → use `run_query` with query_type `NeuronRegionConnectivityQuery`
- To see presynaptic inputs with neurotransmitter types → use `run_query` with query_type `NeuronInputsTo`
- If the user specifically asks for a class-level query (e.g. "what classes connect to neurons like this one?"), first call `get_term_info` on the VFB ID to find its neuron class (`FBbt_...` ID), then use that class ID with the queries in Rule 2.

**Rule 2 — User has a neuron class (starts with `FBbt_`) or a neuron type name (e.g. "Kenyon cell"):**
- To see downstream partner classes → use `run_query` with query_type `DownstreamClassConnectivity` (fast, pre-indexed)
- To see upstream partner classes → use `run_query` with query_type `UpstreamClassConnectivity` (fast, pre-indexed)
- To see region connectivity or neurotransmitter inputs for a neuron class → use the instance batch workflow described below
- To filter by **both** upstream AND downstream class at the same time, or to retrieve results that include data from multiple connectome datasets → use `query_connectivity` (slow, live query)
- To find **indirect routes** from one class to another ("how does X reach Y?", "what pathways lead from X to Y?", "is there a circuit from X to Y?") → use `find_circuit_paths` (fast, precomputed). It needs FBbt/VFB ids, so resolve names with `search_terms` first.
- Call `list_connectome_datasets` first when you need the available connectome dataset labels/IDs (e.g. to populate `query_connectivity`'s dataset filters, or to tell the user which connectomes exist).

**Instance batch workflow — running individual neuron queries at the class level:**

Some queries (`NeuronRegionConnectivityQuery`, `NeuronInputsTo`) only work on individual neurons, not classes. To use them for a whole neuron class:

1. Get instances of the class: `run_query(id="FBbt_00003686", query_type="ListAllAvailableImages")`
2. Extract the VFB IDs from the results.
3. If there are many instances, tell the user how many there are and ask whether to query all of them or a subset.
4. Batch-query the instances: `run_query(id=["VFB_xxx", "VFB_yyy", ...], query_type="NeuronRegionConnectivityQuery")`

The `run_query` tool accepts an array of IDs and runs the query on all of them in parallel. Results are returned as a JSON object keyed by `"ID::query_type"`.

**Rule 3 — User asks about a brain region (e.g. "What connects to the lobula?"):**
- First use `search_terms` with `filter_types: ["neuron", "class"]` to find neuron classes in that region.
- Then apply Rule 2 for the neuron classes found.

**Rule 4 — User asks what neurotransmitter a neuron type uses (e.g. "Is Tm9 cholinergic?", "What NT does the moonwalker DN release?"):**
- For the **data-driven prediction** with confidence → use `get_predicted_neurotransmitters` (per-instance connectome predictions; aggregated to the class by default, `split_by_dataset` to compare connectomes, `aggregate: false` for per-neuron rows).
- For the **curated/established** classification (no confidence) → use `get_known_neurotransmitters`.
- Both take a neuron class name or FBbt ID (covering its subclasses) and report the neurotransmitter as a GO secretion term, so their answers line up. If known-NT is empty, fall back to the prediction. These are the right tools for the NT of a whole *type*; for a single individual neuron's inputs' NTs, Rule 1's `NeuronInputsTo` still applies.

**If unsure**, start with the `run_query` options listed in Rules 1–2. They are fast and cached. Only use `query_connectivity` when dual-end class filtering is specifically needed.

### Summary Table

| Query | Input | What it returns | Speed |
|-------|-------|----------------|-------|
| `NeuronNeuronConnectivityQuery` | Individual neuron VFB ID | All partner neurons with input/output weights | Fast (cached) |
| `NeuronRegionConnectivityQuery` | Individual neuron VFB ID | Brain regions with pre/postsynaptic terminal counts | Fast (cached) |
| `NeuronInputsTo` | Individual neuron VFB ID | Presynaptic partners with neurotransmitter types and weights | Fast (cached) |
| `DownstreamClassConnectivity` | Neuron class FBbt ID | Downstream partner classes with % connected, avg weight (includes data from all datasets) | Fast (pre-indexed) |
| `UpstreamClassConnectivity` | Neuron class FBbt ID | Upstream partner classes with % connected, avg weight (includes data from all datasets) | Fast (pre-indexed) |
| `query_connectivity` | Neuron class names or FBbt IDs | Connections between two neuron classes (includes data from all datasets) | Slow (1–5 min, live) |
| `find_circuit_paths` | FBbt class IDs or VFB neuron IDs (not labels) | Ranked multi-hop pathways from one class/neuron to another, per dataset | Fast (precomputed); tens of seconds with `instance_graph` |
| `get_predicted_neurotransmitters` | Neuron class name or FBbt ID | Predicted NT(s) per class (or per instance), with mean confidence, as GO terms; optional per-dataset split | Live (seconds) |
| `get_known_neurotransmitters` | Neuron class name or FBbt ID | Curated NT(s) for the class and subclasses, as GO terms (no confidence) | Live (seconds) |

None of these answers a question about **set membership across two regions** — "which neurons have a part in both the calyx and the lateral horn" is not a connectivity question at all. That is `combine_queries` over two `NeuronsPartHere` operands; see *Set Operations* under Cross-tool Patterns.

### Step 2: Run the Query

#### For `run_query` connectivity queries (fast path)

1. Get the VFB ID or FBbt ID. If the user gave a name, use `search_terms` to find the ID first.
2. Call `get_term_info` on the ID. Check that the relevant query_type appears in the `Queries` array. If it does not, either the entity does not support that query type, or there are no results for it.
3. Call `run_query` with the ID and query_type.

**Example — individual neuron partners:**
```
run_query(id="VFB_00104glj", query_type="NeuronNeuronConnectivityQuery")
```

**Example — class downstream partners:**
```
run_query(id="FBbt_00003686", query_type="DownstreamClassConnectivity")
```

**Example — neuron region connectivity:**
```
run_query(id="VFB_00104glj", query_type="NeuronRegionConnectivityQuery")
```

**Example — neuron inputs with neurotransmitter types:**
```
run_query(id="VFB_00104glj", query_type="NeuronInputsTo")
```

#### For `query_connectivity` (slow path — dual-end class-to-class)

1. **Check if you really need `query_connectivity`.** If the user asks about only one direction (e.g. "what is downstream of X?" or "what are the inputs to X?"), use `DownstreamClassConnectivity` or `UpstreamClassConnectivity` via `run_query` instead — they are much faster. Only use `query_connectivity` when the user specifies **both** upstream and downstream types.

2. **Parse the user's request** using this table:

   | User says | Action |
   |-----------|--------|
   | "upstream of X", "inputs to X", "presynaptic to X" | Use `run_query` with `UpstreamClassConnectivity` on X. |
   | "downstream of X", "outputs from X", "postsynaptic to X" | Use `run_query` with `DownstreamClassConnectivity` on X. |
   | "between X and Y", "X to Y connections" | Use `query_connectivity` with `upstream_type` = X, `downstream_type` = Y |
   | "summarise by class", "aggregated" | Use `query_connectivity` with `group_by_class` = true (this option is specific to `query_connectivity`) |

   **Defaults for `query_connectivity`:** `weight` = 5, `exclude_dbs` = ["hb", "fafb"]

3. **Validate neuron type names.** Use `search_terms` with `filter_types: ["neuron", "class"]` to check the name is correct. If ambiguous, show candidates and ask user to pick.

4. **Confirm parameters with the user before running.** This query is slow. Show:
   ```
   I'll query connectivity with these parameters:
   - Upstream type:   transmedullary neuron Tm1
   - Downstream type: T3 neuron
   - Min. weight:     5
   - Excluded DBs:    hb, fafb
   - Group by class:  No
   This query may take several minutes. Shall I proceed?
   ```

5. **Execute** — Call `query_connectivity` with confirmed parameters.

**Reading a paged connectivity result.** `query_connectivity` returns a strongest-first page of `limit` rows (default 50) plus a `summary` computed over **every** connection found, not just the page. Answer from the summary; quote a handful of rows as illustration. A single class at `weight=5` can find over 50,000 connections, so the page you see is often a tiny fraction — `count` is the real total, `returned` is what you were given, and the `_note` says so explicitly. Only page with `offset` if the user asks for specific further rows; if they want the shape of the whole result set, `group_by_class=true` is the better move.

The summary contains: total `connections`, the weight column's `min`/`max`/`total`/`mean`, `by_dataset` counts, `distinct_class_pairs`, `distinct_upstream_neurons`, `distinct_downstream_neurons`, and `top_class_pairs` ranked by connection count. That is usually a better answer to "how do these two classes connect?" than any 50 rows would be.

Note that a class label may be several names joined with `|` — a neuron that is both `adult GABAergic neuron` and `proximal medullary amacrine neuron Pm2` appears as `"adult GABAergic neuron|proximal medullary amacrine neuron Pm2"`. That is one class set, not two classes; when presenting it to a user, the most specific name in the set is usually the one they want.

**Performance rules for `query_connectivity`:**
- Always start with the default `weight = 5`. There is no universal "good" weight — it varies by cell type.
- Single-end queries (only upstream or only downstream set) are **slower** than both-ends queries because they return more results. If the user only cares about one direction, prefer `DownstreamClassConnectivity` or `UpstreamClassConnectivity` via `run_query` instead — they are pre-indexed and fast.
- Use `group_by_class=true` for faster aggregated results.
- Only use `query_connectivity` when you need both ends filtered by class.

#### For `find_circuit_paths` (multi-hop pathways)

Use it when the user asks how one cell type reaches another through intermediate neurons. For a direct connection between two classes use `query_connectivity`; for "what is downstream of X" use `DownstreamClassConnectivity`.

1. **Get ids.** It takes FBbt class ids or VFB neuron ids only. Resolve names with `search_terms` (`filter_types: ["neuron","class"]`). A broad class (e.g. Kenyon cell) is fine: it expands to the leaf classes beneath it, listed under each dataset's `sources`/`targets`.
2. **Call it with the defaults** (`k` 5, `min_synapses` 5, `exclude_dbs` omitted = `["hb","fafb"]`, `instance_graph` off). It is fast, so there is no need to confirm parameters first.
3. **If nothing is found:** check `warnings` and `found_in` (a term absent from a dataset gives no paths there), then try `min_synapses: 1`, then `exclude_dbs: []`. Tell the user what you changed.

**Reading the result.**
- `datasets` has one block per connectome; paths are never mixed across datasets. `shared_class_paths` lists class paths found in more than one dataset; lead with these when they exist, as they are the most robust.
- `score` is the product of the steps' input proportions (`inprop_in`: the fraction of the downstream class's synaptic input coming from the upstream class). Rank and compare paths within a dataset; don't present a score as a probability or an absolute strength. A 3-step path at 0.1 per step scores 0.001.
- Each edge also gives `synapses` and `pairs` (connected neuron pairs), which are useful to quote.
- `level` is `class` when both ends are classes and `neuron` when either end is a VFB neuron id.
- `neurons_left_out`: neurons with no single leaf cell type in that dataset are not in the class graph. If a path the user expects is missing, this may be why.
- In neuron-level paths, a neuron left out of the class graph has `class: null`, `status` (`no_leaf`: typed only to general classes; `multi_leaf`: several leaf types; `only_axis`: only transmitter, lineage or similar classes; `untyped`) and `types` (`[{id, label}]`). Name it by its types rather than calling it untyped.
- `instances` (with `instance_graph: true`): the best individual-neuron chains along a class path, as VFB ids. This takes tens of seconds on the large connectomes, so only set it when the user asks about individual neurons, with `k` at most 5 and `instance_k` at most 3.

**Why the numbers differ from `query_connectivity`.** `find_circuit_paths` counts each neuron once, under its most specific cell type, and keeps datasets apart. `query_connectivity` with `group_by_class` rolls each connection up to every ancestor class and pools datasets. Both are correct for their purpose; don't compare their figures directly, and say which one you used.

**Presenting.** Start with the query (source, target, datasets searched, data release from `run`), then the top paths as class chains with their scores, e.g.:
```
FlyWire (fw):
1. LC12 → PVLP100 → DNp01 (giant fiber)   score 7.8e-4   (2614 then 29 synapses)
2. ...
```

### Step 3: Present Results

**Always start with a query summary:**
```
Query: NeuronNeuronConnectivityQuery for VFB_00104glj
Results: 42 partner neurons (23 upstream, 19 downstream)
```

Or for `query_connectivity`:
```
Query:
- Upstream type:   transmedullary neuron Tm1 (FBbt_00003789)
- Downstream type: T3 neuron (FBbt_00003730)
- Min. weight:     5
- Excluded DBs:    mc
Results: 7309 connections across 28 upstream neurons → 85 downstream neurons
```

**Result formatting:**
- **≤50 rows:** Show full table.
- **>50 rows:** Show top 20 sorted by weight descending. Include summary stats (total connections, unique partners, weight range). Note that results are truncated.

For `query_connectivity` the summary stats are already computed for you over the full result set — use those figures rather than deriving them from the rows in front of you, which are only a page.

**Column guide by query type:**

| Query type | Key columns |
|------------|------------|
| `NeuronNeuronConnectivityQuery` | partner label, outputs (synapses out), inputs (synapses in), tags |
| `NeuronRegionConnectivityQuery` | region, presynaptic terminals, postsynaptic terminals |
| `NeuronInputsTo` | presynaptic neuron name, neurotransmitter type, weight, neuron type |
| `DownstreamClassConnectivity` | downstream class, total N, connected N, % connected, avg weight |
| `UpstreamClassConnectivity` | upstream class, total N, connected N, % connected, avg weight |
| `query_connectivity` (per-neuron) | upstream class, upstream neuron, weight, downstream neuron, downstream class, data source |
| `query_connectivity` (grouped) | upstream class, downstream class, % connected, pairwise connections, avg weight |

**Zero results from `query_connectivity` — try these relaxation steps in order:**
1. Lower weight to 1.
2. Set `exclude_dbs` to `[]` to include all datasets.
3. Try `group_by_class=true`.
4. Tell the user what was tried and let them decide.

### Step 4: Follow-up Offers

- "To see full details on any neuron, I can look it up in VFB."
- "To see which brain regions this neuron connects to, I can run a region connectivity query."
- "To find what connects *back* to this type, I can swap upstream/downstream."
- "To aggregate by neuron class, I can re-run with group_by_class=true."
- "To see the individual neurons along a circuit path, I can re-run find_circuit_paths with instance_graph=true (this takes up to a minute)."
- "You can view any neuron at `https://v3.virtualflybrain.org/org.geppetto.frontend/geppetto?id={ID}`"

---

## Hierarchy Queries

**When to use:** User asks about the structure of a brain region, the types/subtypes of a cell class, or where something fits in the anatomical or cell type hierarchy.

Use the `get_hierarchy` tool.

### Choosing the Parameters

| User asks | `relationship` | `direction` |
|-----------|---------------|-------------|
| "What are the parts of the mushroom body?" | `part_of` | `descendants` |
| "What is the mushroom body part of?" | `part_of` | `ancestors` |
| "Where does the mushroom body fit in the brain?" | `part_of` | `both` |
| "What types of Kenyon cell are there?" | `subclass_of` | `descendants` |
| "What class of neuron is the Kenyon cell?" | `subclass_of` | `ancestors` |
| "Show me the Kenyon cell hierarchy" | `subclass_of` | `both` |

**Default:** Start with `max_depth=1` (direct parents/children only). If the user wants more detail, increase it. Use `max_depth=-1` with caution — broad terms can have thousands of descendants.

### Result Structure

- **Descendants** are returned as a **nested tree** for both relationship types (children contain their own children).
- **Ancestors** are returned as a **nested chain** for both relationship types.
- **`part_of` ancestors** are filtered to nervous system terms only (developmental lineage and generic structural terms are excluded).
- **`subclass_of` ancestors** are filtered to FBbt cell types only, stopping at "cell" (cross-ontology and non-cell ancestors are excluded).

### Examples

**Brain region structure:**
```
get_hierarchy(id="FBbt_00005801", relationship="part_of", direction="both", max_depth=1)
```

**Cell type hierarchy:**
```
get_hierarchy(id="FBbt_00003686", relationship="subclass_of", direction="both", max_depth=2)
```

### Presenting Results

The response includes:
- **`display`** — a pre-formatted text tree with large sibling groups shortened. Always present this directly to the user rather than reformatting the JSON.
- **`display_full`** — the same text tree with no shortening. Use this if the user asks to see all terms.

After showing the text tree, offer the user an interactive HTML version they can open in their browser. Construct the URL using this pattern:

```
https://api.virtualflybrain.org/get_hierarchy_html?id=<ID>&relationship=<RELATIONSHIP>&direction=<DIRECTION>&max_depth=<DEPTH>
```

For example: `https://api.virtualflybrain.org/get_hierarchy_html?id=FBbt_00003686&relationship=subclass_of&direction=both&max_depth=2`

The HTML page has a collapsible interactive tree with clickable links to VFB for every term.

---

## Cross-tool Patterns

These patterns apply across all the entity resolution and query tools:

### Tiered Resolution
All resolve tools (`resolve_entity`, `resolve_combination`) use cascading resolution: exact name → synonym → broad pattern match. These tools expect unresolved user text, not already resolved IDs. Always confirm non-exact matches (SYNONYM/BROAD) with the user before proceeding to further queries.

### Disambiguation
When multiple matches are returned by any resolve tool, present a numbered list showing name, ID, and type for each match. Ask the user to pick one before continuing.

### Link Conventions
Always provide appropriate links in results:
- **FlyBase reports:** `https://flybase.org/reports/{ID}` (for FBgn, FBal, FBti, FBco, FBst, FBsn, FBrf IDs)
- **VFB browser:** `https://v3.virtualflybrain.org/org.geppetto.frontend/geppetto?id={VFB_ID}` (for VFB IDs)
- **DOI:** `https://doi.org/{DOI}`
- **PubMed:** `https://pubmed.ncbi.nlm.nih.gov/{PMID}/`

### Error Recovery
- If an API call fails, explain the error clearly and suggest alternatives (check spelling, try a FlyBase ID directly, use `search_terms` to validate)
- If entity not found, suggest broader search or checking spelling
- If connectivity query returns error about unrecognized type, use `search_terms` to find the correct neuron class term

### Tool Chaining

The core chain (see Rule 1 at the top) is **search → discover → query**:

`search_terms` → `get_term_info` (read the `Queries` array) → `run_query` (with a `query_type` from that array).

Specific patterns:
- `resolve_entity` → `run_query` with `query_type` `FindStocks`
- `resolve_combination` → `run_query` with `query_type` `FindComboPublications`
- `search_terms` (find neuron class) → `get_term_info` → `run_query` with `DownstreamClassConnectivity` or `UpstreamClassConnectivity`
- `search_terms` (validate neuron class) → `query_connectivity` (dual-end class-to-class)
- `search_terms` → `get_term_info` (get VFB ID) → `run_query` with `NeuronNeuronConnectivityQuery`, `NeuronRegionConnectivityQuery`, or `NeuronInputsTo`
- `search_terms` (find term) → `get_hierarchy` (explore structure or taxonomy)
- `lookup_xref` (accession → VFB ID) → `get_term_info` → `run_query` — the entry point for any question that starts from a connectome bodyId
- `get_term_info` → `lookup_xref` with `id` — to give the user a deep link into neuprint, CATMAID or FlyWire for a term you have already found

If a chain step returns empty or an error, do not stop — try a different `query_type` from the `Queries` array, or a related entity. See Rule 2.

### Set Operations — never intersect result sets by hand

When a question compares two result sets — "in both", "in X but not Y", "in either but not both" — use **`combine_queries`**. Do not run the two queries separately and compare the rows yourself.

Doing it by hand fails in three ways that `combine_queries` handles: the operands are routinely hundreds or thousands of rows (574 and 1661 for a single calyx/lateral-horn question), so paging both to completion is slow and easy to abandon halfway; comparing a *truncated* page against another silently produces a wrong answer that looks right; and two sets keyed on different ID namespaces will happily "intersect" to nothing without saying why. The endpoint checks all three and warns.

```
combine_queries(
  expr = "calyx AND lh",
  operands = { "calyx": "NeuronsPartHere:FBbt_00007401",
               "lh":    "NeuronsPartHere:FBbt_00007053" }
)
```

Rule 1 still applies to the operands: `NeuronsPartHere` has to be a real `query_type` from the relevant term's `Queries` array, not a guess. Operands can also be `search:<text>` or a literal `ids:<id>,<id>` set — the latter is how you feed a previous result, or a list from a paper, back into the algebra.

Two habits worth keeping:

- **Read `as_read` back before you report anything.** It is the grouping the server actually parsed, and it is the only check you have that "A but not B or C" was understood the way the user meant. For anything with more than one operator, run `explain_only: true` first — it returns the parse and a plain-English reading for under a kilobyte and no query cost.
- **Report from `count`, not from the rows you can see.** `count` is the true size of the result set; `returned` is the page. There is no `offset` — raise `limit` if you need more.

If `warnings` mentions a truncated operand, say so rather than presenting the number as final, or re-run with `require_complete: true` to make the endpoint refuse instead of guessing.

## How to Interpret Image Data

VFB provides multiple types of images:

### **3D Brain Visualizations**
- Interactive 3D models showing neuron morphology, expression patterns
- Can be viewed in VFB's web interface or downloaded as `.nrrd`, `.wlz`, or `.obj` files

### **Microscopy Images**
- High-resolution confocal images of fly brain sections
- Show actual biological samples with fluorescent markers

### **Thumbnails**
- Small preview images (URLs containing `/thumbnail.png` or `/thumbnailT.png`)
- Quick visual identification of brain regions or neuron types

## Constructing VFB Browser URLs

The VFB browser can be opened with specific terms and 3D scenes using URL parameters:

```
https://v3.virtualflybrain.org/org.geppetto.frontend/geppetto?id=<FOCUS_ID>&i=<IMAGE_ID1>,<IMAGE_ID2>,...
```

**Parameters:**
- **`id=`** — A single VFB ID for the **focus term** shown in the term info panel
- **`i=`** — A comma-separated list of VFB IDs for images to display together in the 3D viewer

### Understanding the Images Field

The `get_term_info` response contains an `Images` field that is a **dictionary keyed by template brain ID**:

```json
"Images": {
  "VFB_00101567": [{"id": "VFB_00000001", "label": "fru-M-200266", ...}],
  "VFB_00017894": [{"id": "VFB_00000001", "label": "fru-M-200266", ...}]
}
```

Each key is a template brain ID (e.g., `VFB_00101567` = JRC2018Unisex). The images under each key are registered to that template. Only images registered to the **same template** will align correctly in the 3D viewer.

### Rules for Constructing URLs

1. **Always put the template ID first** in the `i=` list to ensure the correct 3D brain coordinate space is loaded
2. **Only combine images registered to the same template** — check the `Images` dictionary keys to determine which template each image belongs to
3. **The `id=` parameter sets the focus term** — this is typically the entity the user asked about

### Examples

**View a single neuron on its template:**
```
https://v3.virtualflybrain.org/org.geppetto.frontend/geppetto?id=VFB_00000001&i=VFB_00101567,VFB_00000001
```
`VFB_00101567` (JRC2018Unisex template) is listed first in `i=`, followed by the neuron `VFB_00000001`. The `id=VFB_00000001` sets the focus to the neuron.

**View multiple neurons together in 3D:**
```
https://v3.virtualflybrain.org/org.geppetto.frontend/geppetto?id=VFB_00000001&i=VFB_00101567,VFB_00000333,VFB_00000001
```
Multiple image IDs after the template ID will all be rendered together, provided they are all registered to `VFB_00101567`.

**View just a term's info (no 3D scene):**
```
https://v3.virtualflybrain.org/org.geppetto.frontend/geppetto?id=FBbt_00003624
```
Omitting the `i=` parameter opens the term info panel without loading a 3D scene.

### Identifying Templates

A term is a template brain if its `SuperTypes` array from `get_term_info` includes `"Template"`. Common templates:
- `VFB_00101567` — JRC2018Unisex (adult brain)

## Crawling Through Data (Navigation Strategy)

### **1. Start with Search**
- Use `search_terms` to find relevant entities
- Use `filter_types` to narrow results by entity type (e.g., `["neuron"]`, `["gene"]`, `["expression_pattern"]`)
- Use `list_search_facets` to find valid type names instead of guessing them
- Use `exclude_types` to remove unwanted result types (deprecated terms are already excluded server-side)
- Use `boost_types` to prioritize results with useful data (e.g., `["has_image", "has_neuron_connectivity"]`), and `demote_types` to push a type down without hiding it
- For large result sets, use `minimize_results: true` to limit to top 10 and reduce context usage
- For exact term matches, use `auto_fetch_term_info: true` to get immediate detailed information
- Use `start` and `rows` for pagination when exploring large result sets
- Look for entities with useful Tags (has_image, has_neuron_connectivity)

### **2. Get Detailed Information**
- Use `get_term_info` on promising IDs
- Check SuperTypes for classification
- Look at Tags for available data types

### **3. Explore Related Data**
- Use `run_query` with different query_types based on Tags
- Common queries: PaintedDomains, SimilarMorphology, Connectivity

### **4. Follow References**
- Publications provide scientific context
- Images show visual data
- Related entities can be explored recursively

## Scientific Context and Data Power

### **Why VFB Data is Powerful**

1. **Complete Brain Coverage**: Unlike partial datasets, VFB covers entire fly brain
2. **Standardized Templates**: All data registered to common brain templates
3. **Multi-modal Integration**: Combines anatomy, gene expression, connectivity
4. **Large Scale**: Tens of thousands of neurons and expression patterns
5. **Open Access**: Freely available for research
6. **Community Curation**: Expert-validated data

### **Research Applications**

- **Circuit Analysis**: Understanding neural circuits at single-neuron resolution
- **Gene Function**: Where and when genes are expressed in the brain
- **Evolution**: Comparing fly brain to other species
- **Disease Models**: Fly models of human neurological disorders
- **Connectomics**: Complete wiring diagrams of brain regions

### **Data Quality Indicators**

- **Confidence Values**: Many datasets include confidence scores
- **Publication References**: Peer-reviewed sources
- **Multiple Imaging Modalities**: Cross-validation across techniques
- **Standard Ontologies**: Consistent terminology using the Drosophila anatomy ontology (FBbt) and related ontologies

## Best Practices for LLM Usage

### **Response Strategy**
1. **Identify the scientific question** - Map to VFB capabilities
2. **Search for relevant terms** - Use search_terms to find entities
3. **Get detailed information** - Use get_term_info for context
4. **Run relevant queries** - Use run_query for analyses
5. **Explain findings** - Provide scientific interpretation
6. **Suggest visualizations** - Construct VFB browser URLs to let users view results in 3D (see "Constructing VFB Browser URLs" section)

### **Common Query Patterns**
- Gene expression: Search for gene name with `filter_types: ["gene"]` → get_term_info → run PaintedDomains query
- Neuron morphology: Search for neuron type with `filter_types: ["neuron"]` → get_term_info → check for SimilarMorphology
- Neurons with images: Search with `filter_types: ["neuron", "has_image"]`, `minimize_results: true` (add `"adult"` or `"larva"` only if the user specified a stage)
- Brain regions: Search for anatomical terms with `filter_types: ["anatomy"]` → explore hierarchical relationships
- Connectivity (individual neuron): Search with `filter_types: ["has_neuron_connectivity"]` → `get_term_info` → `run_query` with `NeuronNeuronConnectivityQuery`
- Connectivity (neuron class): Search with `filter_types: ["neuron", "class"]` → `run_query` with `DownstreamClassConnectivity` or `UpstreamClassConnectivity`
- Connectivity (class-to-class): Search with `filter_types: ["neuron", "class"]` → `query_connectivity` (both upstream and downstream types)
- Circuit paths (multi-hop): Search with `filter_types: ["neuron", "class"]` → `find_circuit_paths` (source and target ids)
- Brain region structure: Search with `filter_types: ["anatomy"]` → `get_hierarchy` with `relationship: "part_of"`
- Cell type hierarchy: Search with `filter_types: ["neuron", "class"]` → `get_hierarchy` with `relationship: "subclass_of"`
- Datasets: Search with `filter_types: ["dataset"]` to find available datasets
- Exact term lookup: Use `auto_fetch_term_info: true` for immediate detailed information on exact matches
- Facet names: Call `list_search_facets` rather than guessing type names — there are over 200 and they change

### **Error Handling**

See also: Rules 2 and 3 at the top of this document.

- If `search_terms` returns no good matches, try alternative spellings, synonyms, broader terms, or different `filter_types` from the cookbook. Setting `unique: false` can help here — it shows which synonym matched, which often explains a surprising result.
- If `search_terms` or `query_connectivity` returns a rejection message, read it: an unknown facet name comes back with suggested alternatives, and a connectivity rejection names the missing or unresolvable parameter. Fix the call from the message rather than retrying it unchanged.
- If `run_query` fails or returns empty, call `get_term_info` on the ID and pick a different `query_type` from the `Queries` array. The error message will list the valid query_types — use them.
- If no MCP call answers the question, tell the user clearly what you tried and what you found. Do **not** fall back to training-data answers (no fabricated FBbt/FBgn/FBst IDs, driver names, citations, or numbers).
- Network timeouts: suggest retrying. `query_connectivity` is the only slow tool — others should respond in seconds.

## Gemini Integration

To use the Virtual Fly Brain (VFB) Model Context Protocol (MCP) server with AI on Google Search, connect through the Gemini CLI or a custom Python/Node.js client. 

The Gemini web interface does not directly support custom MCP integration. Developer tools are needed to connect the two. 

**Option 1: Using Gemini CLI**

The Gemini CLI allows direct registration of remote MCP servers. 

Install the CLI: Ensure Node.js is installed, then run:
```bash
npm install -g @google/gemini-cli
```

Add the VFB Server: Use the add command with the VFB URL.
```bash
gemini mcp add vfb https://mcp.virtualflybrain.org
```

Verify & Use: Run the CLI by typing `gemini`. Check the connection with `/mcp`. AI on Google Search will then call VFB's neuroanatomy and connectivity tools when questions about Drosophila are asked. 

**Option 2: Using Python**

For application development, use the `mcp` and `google-genai` libraries to connect. 

Setup: `pip install google-genai mcp`

Implementation: Use a streamable HTTP transport in JSON response mode (e.g. `enableJsonResponse: true`) to connect to the VFB URL, list its tools, and pass their schemas to the Gemini model as Function Declarations.

This MCP enables powerful neuroscience research by providing programmatic access to one of the most comprehensive neuroanatomical databases available.
