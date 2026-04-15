# Research Methodology Standards

> WHY: Without explicit source quality criteria, Claude treats Reddit comments and academic papers as equivalent evidence.
> Searching with only one preferred keyword reinforces confirmation bias rather than testing the hypothesis.
> Without cross-validation requirements, errors from a single source propagate into conclusions unverified.
> Define minimum search depth, source tiers, and validation labels to enforce research integrity
> in every workflow that uses WebSearch or WebFetch.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-IS-015 | Information quality tiers and credibility classification used in research methodology | INDUSTRY_STD | Academic citation standards; IEEE, ACM peer-review practices |
| E-AD-001 | Structured prompts with explicit constraints produce more consistent LLM behavior | ANTHROPIC_DOCS | Anthropic prompt engineering guide |
| E-EM-003 | Selecting a mode (quick scan vs deep analysis) before starting work reduces rework | EMPIRICAL | dari team internal experience |

## Scope

- paths: all projects
- target: Any skill or workflow that invokes WebSearch or WebFetch to gather factual information

## 1. Core Principles

Apply all 5 principles when conducting research via WebSearch or WebFetch.

1. **Minimum 3 searches**: Search at least 3 times with different keywords or angles per question
2. **Angle diversification**: Do not repeat the same keyword set -- use synonyms, related terms, opposing perspectives
3. **Cross-validation required**: Mark only information confirmed by 2+ independent sources as "Validated"
4. **Latest-first**: Include the current year in search queries to obtain the latest information
5. **Official sources first**: Trust in the order of official docs > primary source > secondary source

### CONSTRAINT

- Single-angle search: one keyword set confirms rather than tests the hypothesis -- angle diversification is mandatory
- Skipping recency: omitting the year risks presenting outdated data as current fact
- Treating all sources equally: a D-tier forum post and an S-tier academic paper are not interchangeable evidence

## 2. Source Quality Tiers

Before using a source as evidence, assign it a tier.

| Tier | Source Type | Trust | Examples |
|:----:|-------------|:-----:|----------|
| S | Peer-reviewed academic papers | Highest | IEEE, ACM, arXiv (reviewed) |
| A | Government statistics / official reports | High | Statistics office, World Bank, BLS |
| A | Market research firm reports | High | Gartner, Statista, CB Insights |
| B | Corporate official announcements | Medium | Annual reports, IR materials, press releases |
| B | Official technical documentation | Medium | MDN, official docs, GitHub release notes |
| C | Professional media articles | Moderate | TechCrunch, The Verge, ZDNet |
| C | Personal tech blogs | Moderate | Medium, dev.to -- verify author expertise |
| D | Online communities | Low | Reddit, Stack Overflow, forums |
| F | Unattributed sources | Prohibited | Blogs without attribution, SNS rumors, anonymous wikis |

### Usage Rules by Tier

- **S/A tier**: Can stand alone as evidence for a core claim
- **B tier**: Supplementary evidence. Can be promoted to core evidence when cross-validated with S/A
- **C tier**: For trend perception and directional reference only. Cannot serve as the sole evidence for key figures or facts
- **D tier**: Reference information only. When cited, explicitly label the source character (e.g., "community opinion")
- **F tier**: Prohibited for any purpose. If encountered, ignore and search for a substitute

### CONSTRAINT

- Using C/D tier as sole evidence for numerical claims: citing figures from blogs or forums without S/A/B corroboration leaves them unvalidated facts rather than conclusions
- Citing F tier in any form: unattributed sources are to be discarded, not published

## 3. Search Execution Protocol

### Automatic Depth Progression (depth 1->2->3)

Progress automatically through Depth 3. Execute each Depth consecutively without user confirmation.

```
[Depth 1] Broad search -- the whole picture
  Keywords: core terms + year
  Goal: grasp major players, market size, core trends
  3 searches (native language / English / synonyms)

    | (automatic)

[Depth 2] In-depth search -- dig into key points from Depth 1
  Keywords: specific questions derived from Depth 1 insights
  Goal: verify figures, detailed data, explore opposing views
  3 searches (specific keywords)

    | (automatic)

[Depth 3] Verification search -- cross-validation + filling gaps
  Keywords: unvalidated items, conflicting information, missing areas
  Goal: all core claims are backed by 2+ independent sources
  3 searches (verification keywords)
```

**Minimum 9 searches per topic (3 Depths x 3 searches)**

### Per-Depth Search Procedure

```
1. Prepare 3 keyword sets
   - Set A: core keywords (native language)
   - Set B: core keywords (English)
   - Set C: synonyms/expanded keywords (or derived from the previous depth)

2. Execute WebSearch (3 times)

3. WebFetch promising results (2-3)
   - Prioritize B-tier and above sources
   - Prioritize recent materials

4. Cross-validate
   - Core figures/facts: confirmed by 2+ independent sources
   - Single-source info: mark as "Unvalidated"

5. Per-depth output
   - Depth 1: overall overview + derived key questions
   - Depth 2: in-depth analysis + figure verification
   - Depth 3: final validation + list of unvalidated items
```

### Early Termination Conditions

Depth 3 is unnecessary if:

| Condition | Criterion |
|-----------|-----------|
| Sufficient evidence secured | All core questions answered at Depth 1 with S/A-tier sources |
| Category not applicable | Research topic unrelated to the current project |

Early termination handling:
- Record "Sufficient information secured at Depth N, terminating" in the output
- State the basis for termination (tier of secured sources, list of answered questions)
- Proceed immediately to the next topic

### CONSTRAINT

- Stopping at Depth 1 without early termination criteria: broad search alone cannot satisfy cross-validation requirements
- Skipping Depth 3 verification: Depth 2 unvalidated claims become implicit conclusions

## 4. Cross-Validation Rules

### Validation Grade Classification

| Grade | Condition | Label |
|:-----:|-----------|:-----:|
| Validated | Matching info from 2+ independent sources (at least 1 B-tier or above) | [Validated] |
| Partially Validated | 2 sources mostly match but differ on specific figures | [Partially Validated] |
| Unvalidated | Confirmed only in a single source | [Unvalidated] |
| Conflicting | Contradictory information from 2+ sources | [Conflicting] |

Apply labels inline to each fact or figure cited in the research output.

### Conflict Resolution

1. Compare the tiers of both sources
2. Prefer information from the higher-tier source
3. If tiers are equal, prefer the more recent material
4. If unresolvable, record both sides and mark "[Conflicting -- further verification needed]"

### CONSTRAINT

- Missing validation labels: unlabeled facts appear equally trustworthy regardless of actual validation state
- Resolving conflicts by picking the preferred conclusion: only tier and recency are valid resolution criteria

## 5. Handling Search Failures

| Situation | Response |
|-----------|----------|
| Insufficient search results | Change keywords, try English search, broaden to parent category |
| Conflicting information found | Record both sides, compare source tiers, attempt resolution in Depth 3 |
| No recent data available | Use the most recent material + annotate "as of YYYY" |
| Only paid reports exist | Use summary/preview, label "Unvalidated -- full paid report needed" and proceed |

### CONSTRAINT

- Giving up on a topic after a single failed search: only after trying alternative keywords, language switch, and broader scope can "no results" be declared
- Missing "as of YYYY" annotation when using old data: undated past figures are mistaken for current information by readers

## 6. Output Format

Write each topic's research result in the following format:

```markdown
# {topic name} Research -- Depth {N}

## Core Insights

1. [Insight 1] -- Source: [source name, tier] [Validated/Unvalidated]
2. [Insight 2] -- Source: [source name, tier] [Validated/Unvalidated]
3. ...

## Detailed Analysis

### [Sub-topic 1]
...

### [Sub-topic 2]
...

## Source List

| # | Source | Tier | URL | Access Date |
|---|--------|:----:|-----|-------------|
| 1 | ... | A | ... | YYYY-MM-DD |

## Unvalidated Items

- [Unvalidated fact 1] -- single source, further verification needed
- ...

## Depth {N+1} Key Questions

- [Depth 1->2: points to investigate more deeply]
- [Depth 2->3: items requiring cross-validation]
(At Depth 3, replace this section with "Final list of unvalidated items")
```

### CONSTRAINT

- Missing source list: claims without traceable URLs and access dates cannot be re-verified
- Missing unvalidated items section: unvalidated facts blend in with validated conclusions without distinction

## Exceptions

- Exploratory brainstorming (no factual claims): source-tier and cross-validation requirements do not apply
- Internal project data (team-owned metrics, own logs): tier classification does not apply; instead, note data owner
- Urgent searches where recency is explicitly more important than depth: document the trade-off and apply [Unvalidated] labels broadly

## DEPENDS

- `workflow.md` -- mode selection (quick scan vs deep analysis) applies before search-depth selection
- `skill-design.md` -- skills that invoke WebSearch/WebFetch must reference this rule in SKILL.md
