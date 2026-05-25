---
name: daily-research-brief
description: Generate a presidential daily brief for any research domain using paper-informed diversified search with intent-guided greedy selection. Produces comprehensive, non-redundant coverage of fast-moving fields.
category: research
---

# Daily Research Brief — Universal Template

Paper-informed process: DIVAgent (Deng et al., CIKM 2025) + Survey of LLM-based Deep Search Agents (Xi et al., 2025).

## Core Principle

A good brief is a **diversification problem**, not a ranking problem. The goal is not to find the N most relevant stories. It's to find N stories that cover N distinct facets of the domain landscape with zero redundancy and maximum information density. DIVAgent proves this approach: intent identification → intent-aware scoring → greedy selection for coverage.

## Configuration Variables

When using this skill, set these parameters:

```
DOMAIN: [the field being tracked, e.g., "quantum computing", "climate tech", "web3", "neuroscience"]
BRIEF_SIZE: [target number of stories, typically 8-12]
OUTPUT_PATH: [where to save the brief, e.g., "~/briefs/YYYY-MM-DD.md"]
CORPO_CAP: [max mainstream/corporate sources, typically 3]
INDIE_MIN: [min independent/niche sources, typically 3]
SOURCE_TYPES: [customize for domain, default: mainstream_corpo | startup | indie_oss | research_paper | community_discourse | niche_signal]
```

## Five-Phase Process

### PHASE 1: DYNAMIC INTENT DISCOVERY

Do NOT use a fixed taxonomy of intents. The landscape changes daily — today's intents might not match yesterday's. Instead:

1. **Seed searches**: Run 3-4 broad searches tailored to your domain:
   - Template: "{DOMAIN} news today", "{DOMAIN} github trending", "{DOMAIN} research paper", "{DOMAIN} startup"
   - Customize based on domain characteristics (e.g., for policy: "regulation", "white paper"; for hardware: "prototype", "production")

2. **Intent extraction**: From seed results, use the LLM to identify the **distinct information facets actually present in today's landscape**. These are the intents.

3. **Intent quality criteria**: Each intent must be:
   - **Independent** — no semantic overlap with other intents
   - **Self-contained** — a single facet of the landscape
   - **Grounded** — backed by at least one concrete story in the seed results

4. **Intent generation**: Produce 7-10 intents. Label them I₁ through Iₙ.

5. **Intent specificity**: These intents are NOT generic categories like "funding" or "research". They're specific to today's landscape:
   - BAD (generic): "I₁: New research papers", "I₂: Startup funding"
   - GOOD (specific): "I₁: A new photonic chip architecture shipping with sub-kelvin operation", "I₂: Enterprise compliance tooling emerging as a differentiation strategy"

### PHASE 2: PARALLEL RETRIEVAL WITH STRUCTURED INTERMEDIATES

Run one search per intent. For each result, extract a structured intermediate — do NOT pass raw text forward:

```
story_id: unique identifier
headline: one line
source_url: direct link to original (primary source preferred: company blog, GitHub, paper, lab announcement)
source_type: [from SOURCE_TYPES config]
intent_id: I₁ through Iₙ
dominant_intent_confidence: high/medium/low (how clearly this maps to one intent)
novelty_flag: [fresh | echoed] (has this appeared in 2+ mainstream sources already? echoed = yes)
engagement_signal: stars/upvotes/citations/reshares if available, otherwise "none"
cross_source_count: how many independent sources confirm this story
```

**Why structured intermediates?** Raw text gets sloppy. This format forces disciplined extraction and enables algorithmic selection in Phase 4.

### PHASE 3: COVERAGE-DRIVEN SEQUENTIAL FOLLOW-UP

**Intent coverage check**: For any intent with fewer than 2 distinct stories after Phase 2, run 1-2 additional targeted searches.

**Source diversity check**: For any intent where ALL existing stories are from the same source_type (e.g., all mainstream_corpo), run a targeted search for indie_oss or community_discourse sources on that same intent. This directly addresses mainstream bias.

**Verification check**: For any story with cross_source_count = 1, run a verification search. Single-source stories get dropped if unverifiable.

### PHASE 4: DIVERSITY-AWARE GREEDY SELECTION (DIVAgent-inspired)

This is the core of DIVAgent, adapted for brief curation.

#### Scoring Function

Score each story: **relevance_score × intent_coverage_value × novelty_bonus**

- **relevance_score**: How central this is to the domain (1-5 scale)
- **intent_coverage_value**: `1.0 / (1 + count_already_selected_for_this_intent)`
  - Intents with 0 selected stories get value 1.0
  - Intents with 1 already selected get 0.5
  - Intents with 2+ get 0.33 and below
  - This naturally prioritizes uncovered intents without binary flags
- **novelty_bonus**: 1.3× if novelty_flag = fresh, 1.0× if echoed

#### Multiple Intent Coverage

Each story can carry:
- **Primary intent_id**: The main facet it covers
- **Up to 2 secondary intent_ids**: Additional facets

When a story gets selected, mark its primary AND secondary intents as covered. This prevents undercounting stories that address multiple facets.

#### Greedy Selection Algorithm

```
selected = []
covered_intents = set()  # includes primary + secondary intents
corpo_count = 0
indie_count = 0  # counts indie_oss + niche_signal + domain-specific independent sources

while len(selected) < BRIEF_SIZE:
    best = None
    best_score = -inf
    for story in remaining:
        if story.primary_intent_id in covered_intents:
            continue  # redundant — this intent already covered
        if story.source_type == "mainstream_corpo" and corpo_count >= CORPO_CAP:
            continue  # corpo cap
        score = story.relevance_score * intent_coverage_value(story.primary_intent_id) * novelty_bonus(story)
        if score > best_score:
            best = story
            best_score = score
    
    if best is None:
        # No more unique-intent stories available. Relax corpo cap and retry.
        while len(selected) < BRIEF_SIZE:
            best2 = highest-scoring remaining regardless of intent or cap
            if best2 is None: break
            selected.append(best2)
            remaining.remove(best2)
        break
    
    selected.append(best)
    covered_intents.add(best.primary_intent_id)
    for sid in best.secondary_intent_ids:
        covered_intents.add(sid)
    if best.source_type == "mainstream_corpo": corpo_count += 1
    if best.source_type in ["indie_oss", "niche_signal"]: indie_count += 1
    remaining.remove(best)

# POST-LOOP CHECK: did we hit the indie minimum?
if indie_count < INDIE_MIN:
    # Replace lowest-scoring corpo stories with highest-scoring indie stories
    for story in sorted(remaining, key=lambda s: score(s), reverse=True):
        if story.source_type in [indie_sources] and story.primary_intent_id not in covered_intents:
            if corpo_count > 0:
                worst_corpo = min([s for s in selected if s.source_type == "mainstream_corpo"], key=lambda s: score(s))
                selected.remove(worst_corpo)
                selected.append(story)
                corpo_count -= 1
                indie_count += 1
                covered_intents.add(story.primary_intent_id)
                for sid in story.secondary_intent_ids:
                    covered_intents.add(sid)
            else:
                # Just add it
                selected.append(story)
                indie_count += 1
                covered_intents.add(story.primary_intent_id)
                for sid in story.secondary_intent_ids:
                    covered_intents.add(sid)
            if indie_count >= INDIE_MIN: break
```

#### Hard Constraints (verified post-loop)

- Max CORPO_CAP mainstream_corpo stories
- Min INDIE_MIN indie/independent stories
- Every selected story has a unique primary intent_id
- Secondary intents may overlap between stories (DIVAgent allows documents to cover multiple intents)
- If <BRIEF_SIZE stories after greedy selection + post-loop fix, relax all caps and re-run
- Final count: BRIEF_SIZE ± 2 stories

#### Intent Coverage Report

After selection, list which intents were covered (primary + secondary) and which were dropped. Flag any dropped intent in the "Deeper Cut" section if it represents a significant facet.

### PHASE 5: SYNTHESIS

Write the brief with these properties (informed by the survey paper's open-ended QA evaluation criteria: coverage, informativeness, breadth, depth, coherence):

#### Per Story: Dense Reporting

**5-6 sentences minimum** per story. Include:
- What happened
- Who built/discovered/published it
- How it works (technical specifics)
- Context (why now, what changed)
- Why it matters (implications)

Write like explaining to a sharp friend. Include specific names, numbers, repos/papers/URLs, dates.

#### Cross-Story Patterns

If 2+ stories connect (same underlying shift, competing approaches, same funder/institution), flag the pattern explicitly. "These two stories are the same thing from different angles — here's what it means."

If no meaningful cross-story patterns exist, say so explicitly.

#### Deeper Cut

**Always include. 5-8 sentences.**

**Selection rule** (priority order):
1. Has dominant_intent_confidence = medium (not clearly slotting into one bucket = more interesting)
2. Has novelty_flag = fresh AND cross_source_count ≤ 2 (under-covered story)
3. Was NOT selected in the greedy pass (barely missed the cut)
4. Connects to 2+ other selected stories (sits at an intersection)

If multiple candidates tie, pick the one with higher engagement_signal. If still tied, pick the one from indie/community sources.

**What it is:** The story that adds a dimension the main stories don't cover. Not a summary or meta-commentary on the week. A specific story that deserved more space.

#### Quick Hits

Bullet list of verified items that didn't make the greedy cut but are still worth knowing. One-liners only.

#### Signal vs Noise Table

Explicit calls on what's real vs hype in the current landscape.

**Format:**
```
| Signal | Noise |
|--------|-------|
| ... | ... |
```

Every entry must cite a concrete event, product, paper, or announcement. NO abstract trends.

## Output Format

Save to OUTPUT_PATH as markdown:

```markdown
# {DOMAIN} Brief — YYYY-MM-DD

## [Story Headline] [Iₓ]
5-6 sentences minimum...

## [Story Headline] [Iₓ]
...

... (BRIEF_SIZE stories total, each tagged with its intent)

## Cross-Story Patterns
Flag connections between 2+ stories. If none, say so.

## Quick Hits
- One-liner
- One-liner
- ...

## Signal vs Noise
| Signal | Noise |
|--------|-------|
| [Concrete event/product] | [Concrete event/product] |

## Deeper Cut
5-8 sentences on one specific story that didn't make the main cut.
```

Each story headline gets an intent tag [I₁] through [Iₙ] so it's clear which facet it covers.

## Writing Rules (Non-Negotiable)

### Banned Patterns

**Punctuation:**
- NO em dashes — use commas or periods

**Banned words:**
- delve, moreover, furthermore, albeit, indeed, underscoring, highlighting, crucial, vital, essential, paramount

**Banned structures:**
- NO "not X but Y"
- NO rhetorical question-answer pairs
- NO groups of three (tricolons)
- NO metaphorical cliches
- NO throat-clearing ("It's worth noting that...", "Interestingly...")
- NO performed significance ("This is huge", "Game-changer")

**Voice:** Direct, conversational, earned confidence. Write like texting a knowledgeable friend.

### Show, Don't Analyze (Non-Negotiable)

**The brief reports what happened. It does not interpret what it means.**

If you find yourself writing any of these, you are doing analysis, not reporting — cut it:

- "The pattern is clear" / "a layer is forming" / "a trend is emerging" / "the shift signals"
- "This is not an isolated data point" / "the subtext is that" / "what's really happening here"
- "The throughline is" / "the implication is" / "this points to" / "this suggests that"
- Any sentence that abstracts multiple stories into a generalization

**Instead:** If three labs shipped the same thing in the same week, say which three labs and what they shipped. The reader sees the pattern without being told there is one. The facts carry the weight. You do not need to narrate their significance.

**For Signal vs Noise specifically:** Every entry must cite a concrete event or product.

- BAD: "Open-source infrastructure layer forming" (abstraction)
- GOOD: "BrowserAct, Dnotitia, Kaltura all open-sourced agent skills this week, independently" (concrete events)

### Post-Write Scan (Mandatory)

After writing each story, scan for these banned strings and rewrite if found:

**Search for:**
- "the pattern", "a layer", "a trend", "the shift", "the subtext", "the throughline"
- "what's really", "this suggests", "the implication", "this points to"
- "a signal that", "marks a", "represents a"

**If any match:** Delete the sentence and replace with a sentence that names the organization, product, date, or number instead.

**After post-write scan:** Re-read the whole brief aloud. If a sentence sounds like a consultant slide, it's analysis. Rewrite to sound like a text message.

### Show Events, Don't Narrate Significance

**The most common failure mode:** Writing analysis that poses as reporting.

The reader can see the pattern. Your job is to present the concrete events and let the pattern be visible — not to explain what the pattern means.

**BAD:** "Open-source agent infrastructure layer forming — components not platforms"

**GOOD:** "BrowserAct, Dnotitia, Kaltura — three companies, same week, all open-sourced agent skills. Independent moves, same direction."

The bad version abstracts ("layer forming," "components not platforms"). The good version names who did what and when. The reader deduces the pattern.

This applies to every section but especially Signal vs Noise and Cross-Story Patterns.

### Word Choice Precision

Single words carry connotation that can mislead the reader.

- "Uncoordinated" = chaotic, scrambling
- "Independent" = same direction, no joint plan

When three organizations ship the same thing in the same week without collaboration, use "independent" — not "uncoordinated."

Pick words that describe what happened, not words that project a narrative onto what happened.

## Domain-Specific Customization Guide

### For Different Fields

**Academic research domains** (physics, biology, neuroscience):
- SOURCE_TYPES: preprint | peer_reviewed | lab_announcement | conference | community_commentary | mainstream_science_media
- Seed searches: "{DOMAIN} arxiv", "{DOMAIN} biorxiv", "{DOMAIN} nature science", "{DOMAIN} conference"
- Engagement signals: citation velocity, Altmetric score, Twitter mentions from verified researchers

**Hardware/deep tech** (semiconductors, quantum, aerospace):
- SOURCE_TYPES: company_announcement | research_consortium | fab_news | supply_chain | defense_contract | niche_technical_press
- Seed searches: "{DOMAIN} production", "{DOMAIN} prototype", "{DOMAIN} fab", "{DOMAIN} supply chain"
- Engagement signals: production volume, funding rounds, contract values

**Policy/regulation** (climate policy, tech regulation, healthcare):
- SOURCE_TYPES: government_document | think_tank | advocacy_group | legislative_tracker | industry_comment | academic_policy_paper
- Seed searches: "{DOMAIN} regulation", "{DOMAIN} bill", "{DOMAIN} white paper", "{DOMAIN} public comment"
- Engagement signals: co-sponsors, public comment volume, coalition size

**Enterprise software** (SaaS, dev tools, infrastructure):
- SOURCE_TYPES: product_launch | developer_blog | github_trending | indie_hacker | enterprise_announcement | analyst_report
- Seed searches: "{DOMAIN} github", "{DOMAIN} YC", "{DOMAIN} product hunt", "{DOMAIN} release notes"
- Engagement signals: GitHub stars, YC upvotes, developer adoption metrics

### Adjusting Source Balance

The CORPO_CAP and INDIE_MIN values should reflect domain characteristics:

- **Fast-moving consumer domains** (web3, AI tooling): Lower corpo cap (2-3), higher indie min (4-5) to catch early signals
- **Regulated industries** (finance, healthcare): Higher corpo cap (4-5), lower indie min (2) as official sources carry more weight
- **Academic fields**: Equal balance (3 each) between peer-reviewed and preprint/community sources

### Intent Discovery Customization

Different domains have different natural facets. After running seed searches, prompt the LLM to identify intents using domain-specific framings:

**For research domains:** "What are the distinct research questions, methodologies, or phenomenon being investigated?"

**For product domains:** "What are the distinct user problems, technical approaches, or market segments being addressed?"

**For policy domains:** "What are the distinct stakeholder positions, regulatory mechanisms, or affected constituencies?"

## Reactions & Improvement Loop

Maintain a reactions log at `{OUTPUT_PATH}/reactions.md` to track:
- User feedback on each brief
- Which stories were most/least valuable
- Which intents were missed
- Source balance adjustments needed

After each reaction, adjust future briefs accordingly.

## Usage Examples

### Example 1: Climate Tech Daily Brief

```
DOMAIN: "climate tech"
BRIEF_SIZE: 10
OUTPUT_PATH: "~/briefs/climate-YYYY-MM-DD.md"
CORPO_CAP: 3
INDIE_MIN: 4
SOURCE_TYPES: corporate_announcement | startup | research_paper | policy_document | community_discourse | climate_vc
```

Seed searches:
- "climate tech news today"
- "carbon capture breakthrough"
- "climate startup funding"
- "climate policy regulation"

### Example 2: Quantum Computing Research Brief

```
DOMAIN: "quantum computing"
BRIEF_SIZE: 8
OUTPUT_PATH: "~/briefs/quantum-YYYY-MM-DD.md"
CORPO_CAP: 4
INDIE_MIN: 3
SOURCE_TYPES: preprint | peer_reviewed | company_hardware | university_lab | government_program | community_commentary
```

Seed searches:
- "quantum computing arxiv"
- "quantum error correction paper"
- "quantum hardware announcement"
- "quantum algorithm github"

## Cadence Options

- **Daily cron**: Run automatically at specified time
- **On-demand**: Trigger with phrase like "brief me on {DOMAIN}"
- **Weekly digest**: Accumulate intents over 7 days, run selection on full corpus

## Success Metrics

A well-executed brief should achieve:
1. **Zero redundancy**: No two stories cover the same intent
2. **Source diversity**: Meets CORPO_CAP and INDIE_MIN constraints
3. **Intent coverage**: 80%+ of discovered intents represented in final selection
4. **Verification rate**: <5% of stories are single-source unverified
5. **Reader efficiency**: Average reading time 8-12 minutes for BRIEF_SIZE=10

## Common Pitfalls

1. **Premature taxonomy**: Defining intents before seeing today's landscape
2. **Popularity bias**: Ranking by engagement instead of coverage
3. **Source laziness**: Stopping at first search result per intent
4. **Analysis creep**: Explaining patterns instead of showing events
5. **Generic intents**: Using categories like "research" or "funding" instead of specific facets

## References

- Deng et al., "DIVAgent: Diverse Intent-Aware Search Result Diversification," CIKM 2025
- Xi et al., "Survey of LLM-based Deep Search Agents," 2025

---

**To use this skill:** Set configuration variables for your domain, run the five-phase process, and generate your daily brief. The methodology remains constant; only the domain specifics change.
