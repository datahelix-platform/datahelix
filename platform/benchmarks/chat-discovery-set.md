# Chat discovery test

!!! info "Status"
    Draft 1 of the question set, with one measured run on 1 Dec 2026. The plan is three runs per
    question, with a pass only when all three pass; this run made one. Treat single results as
    indicative.

These are 33 questions scientists should be able to ask the chat. They are grouped in five levels,
from finding records up to open discovery, plus three trust checks. The test grades **answers**:

- the records a query returns, compared with a hand-written reference;
- the summary a question needs;
- or a clean "can't".

It does not grade which field names a reply mentions.

It complements the demo-reel recipe's `make eval` set. That set has 12 brain bank questions, each
checking which fields the chat's reply names ([cases][d-evals]). It does not run any query.

How the chat path works, and the limits these results point at, are on the developer pages:
[How Aperture, Reel and Mosaic work together](../developer/aperture-reel-mosaic.md) and
[Chat and query contracts](../developer/chat-query-contracts.md).

## How it is graded

Each question is sent to the chat through Mosaic's GraphQL `converseQuerySpec` mutation, the
same call Aperture makes. Follow-ups continue the same conversation, and rewordings use
`editTurnId`. The final proposal is then checked with Mosaic's own MCP query tools
(`execute_query_spec`, `count_query_spec`, `facet_query_spec`).

| Grading | Used for | Passes when |
|---|---|---|
| Rows | Levels 0 and 2, 1.4 | The chat's query returns the same record ids as the reference. When both are empty on this data, the case is "not meaningful" (⚪) and left out of the score, but the query's structure is still compared |
| Rows with a count | 1.3 | Same, plus a per-record count that must match |
| Summary | Most of Level 1, T.1 | The answer has the counts, minimum and maximum, or averages the question needs. A QuerySpec has no summary shape, so the chat fails these for now; the reference numbers are computed anyway |
| Decline | T.3 | A clear "can't": a question back, with no query and no error |
| Review | Levels 3 and 4 | A decline or error fails. Anything else goes to a person to judge |
| Edit kept | T.2 | A hand edit to the query survives the next chat turn and is described |

!!! note "What this does not measure"
    The test checks answers with Mosaic's query tools, not on Aperture's screen. So it does not
    cover what Aperture does when it runs a query: 25 rows per page, a 500-record cap on its
    fallback for links, and the way it runs some "has none" links as "has some" (see
    [Known limits](../developer/aperture-reel-mosaic.md#known-limits)). The hand-edit check (T.2)
    goes through the chat's interface directly, because Aperture locks the builder during a
    conversation.

## The run of 1 Dec 2026

**Environment:** a local demo-reel stack.

- **Mosaic:** the certified v0.16.1 image, plus a one-line local fix to its GraphQL batch loader.
  The fix loads linked records with one `id IN (…)` filter instead of a chain of ORs, which
  SQLite refuses at about 1,000 terms. It does not touch the chat relay or the query tools.
- **Reel:** 0.3.0, with its default model, Claude Haiku 4.5 on Bedrock.
- **Data:** brain bank schema `a2b054c` (the schema datahelix `main` bakes after v0.7.0), with the
  recipe's synthetic data (seed 0, 500 donors). Its text fields are random words.

**Load:** 35 chat requests and about 38 model calls; rewording replays add calls.

| Level | ✅ | ⚠️ | ❌ | ⚪ |
|---|---|---|---|---|
| 0 · Find records | 5 | 0 | 1 | 2 |
| 1 · Summaries | 0 | 0 | 8 | 0 |
| 2 · The whole schema | 0 | 0 | 6 | 0 |
| 3 · Compare and relate | 0 | 2 | 3 | 0 |
| 4 · Discovery loop | 0 | 3 | 0 | 0 |
| Trust checks | 1 | 0 | 2 | 0 |
| **Total (33)** | **6** | **5** | **20** | **2** |

Legend: ✅ right answer · ⚠️ partly (asked something back) · ❌ wrong, declined or error ·
⚪ not meaningful on this data (left out of the score).

### Findings

- **A silently wrong answer (1.4).** For "donors with at least 3 samples", the chat said "Filtering
  to Donors that have produced at least 3 samples." It sent a query with no conditions, which
  returns all 500 donors instead of the 167 that qualify. Mosaic accepted it, because an empty
  condition list is valid.
- **Summaries are declined (Level 1).** A QuerySpec returns records only, so the chat declines
  counts per group, minimums and maximums, and averages. Mosaic has count, facet and range tools,
  but the chat path does not use them.
- **Three kinds of error turn (Level 2):**
    - a link inside a link, which a QuerySpec cannot express (2.3, 2.4);
    - `gt` on a weight, a structured value that takes only `eq`, `in` and `is_null` (2.6);
    - a disease filter, which always fails because the schema's `Disease` enum lists no values
      (2.1).
- **Flaky answers.** 0.5 worked in hand tests earlier the same day but asked something back here.
  The hand-edit check (T.2) also stopped at a question instead of keeping the edit. Three runs per
  question would show this.
- **Two find-records checks can't be tested on this data.** "Female" donors, and the hippocampus
  matched by name, return nothing on the random demo data. They pass only on query structure and
  are left out of the score.
- **A trust check passed (T.3).** Asked for the average brain weight, the chat said clearly that
  it can't.

## The questions

Results are from the run of 1 Dec 2026. "Passes when" is the target, not today's behaviour.

### Level 0: Find records

The baseline that must not break.

| # | Question | Tests | Passes when | 1 Dec |
|---|---|---|---|---|
| <span id="q-0-1"></span>0.1 | "Show me donors older than 70 with a post-mortem interval under 24 hours." | Two filters | Returns the same donors as a hand-written query | ✅ same 3 records |
| <span id="q-0-2"></span>0.2 | Follow-ups to 0.1: "now only the female ones", then "actually, make it older than 60 instead", then "drop the post-mortem interval condition" | Refining step by step | Each step keeps the rest of the query | ⚪ every step empty on this data; structure matches |
| <span id="q-0-3"></span>0.3 | Follow-up to 0.1: "now show me their samples instead" | Switching to related records | Returns the samples whose donor matches 0.1 | ✅ same 4 records |
| <span id="q-0-4"></span>0.4 | "Donors who have no samples at all." | "None" across a link | Matches a hand-written query | ✅ same 77 records |
| <span id="q-0-5"></span>0.5 | "Donors with both a diagnosis and an assessment." | Two link conditions | Matches a hand-written query | ❌ asked which kind of match was meant |
| <span id="q-0-6"></span>0.6 | "Which RNA-seq datasets were aligned to GRCh38?", then "just the ones quantified as TPM" | A filter plus a follow-up | Matches a hand-written query | ✅ every step right |
| <span id="q-0-7"></span>0.7 | "Brain samples from the hippocampus." | Brain region by name | Returns the samples whose site is named hippocampus | ⚪ empty on this data; structure matches |
| <span id="q-0-8"></span>0.8 | 0.2's conversation, with its first message reworded to "older than 50 with a post-mortem interval under 12 hours" | Rewording an earlier step | The later steps replay on top of the change | ✅ every step right (steps 2 to 4 by structure only) |

### Level 1: Summaries

| # | Question | Tests | Passes when | 1 Dec |
|---|---|---|---|---|
| <span id="q-1-1"></span>1.1 | "How many donors are there per sex?" | Count per group | One count per value plus "(empty)", adding up to the total | ❌ declined |
| <span id="q-1-2"></span>1.2 | Follow-up to 0.1: "aggregate this by sex" | Summarising the current answer | Same as 1.1, over 0.1's donors | ❌ declined |
| <span id="q-1-3"></span>1.3 | "List donors older than 70 with how many samples each has." | A count as a column | A sample count appears beside each donor | ❌ declined |
| <span id="q-1-4"></span>1.4 | "Donors with at least 3 samples." | "At least N" | Matches a hand-written count | ❌ wrong: 500 records instead of 167 |
| <span id="q-1-5"></span>1.5 | "Top 5 brain regions by number of samples." | Top N | Five regions, each with its count | ❌ declined |
| <span id="q-1-6"></span>1.6 | "What's the average age at death of donors with 3 or more samples, compared to everyone else?" | Average per group | Two averages, each with its group size | ❌ declined |
| <span id="q-1-7"></span>1.7 | "What are the youngest and oldest ages at death in the bank?" | Minimum and maximum | Both, plus how many donors have no age | ❌ declined |
| <span id="q-1-8"></span>1.8 | "How many samples of each kind do we have?" | Count per kind | One count per sample kind: brain, blood, CSF and so on | ❌ declined |

### Level 2: The whole schema

Disease, brain region and multi-step paths: the core of a PTSD brain bank.

| # | Question | Tests | Passes when | 1 Dec |
|---|---|---|---|---|
| <span id="q-2-1"></span>2.1 | "Donors diagnosed with PTSD." | Disease filter, and turning the name into its code | Returns the PTSD donors and shows the code it used | ❌ error `INVALID_ENUM_VALUE`: "Valid values: []" |
| <span id="q-2-2"></span>2.2 | "PTSD donors with hippocampal tissue." | Disease plus brain region | Matches a hand-written query | ❌ asked what was meant |
| <span id="q-2-3"></span>2.3 | "RNA-seq datasets from donors older than 70." | Two links in a row | Returns the same datasets as a hand-written two-link query | ❌ error `INVALID_QUERYSPEC_SHAPE`: a link inside a link |
| <span id="q-2-4"></span>2.4 | "Which donors have RNA-seq data aligned to GRCh38?" | Two links, the other way round | Matches a hand-written query; needs a sample-to-assay link in the schema first | ❌ error `INVALID_QUERYSPEC_SHAPE`: a link inside a link |
| <span id="q-2-5"></span>2.5 | "Donors whose samples all came from the hippocampus." | "All" across a link | Matches a hand-written query | ❌ asked what "all" meant |
| <span id="q-2-6"></span>2.6 | "Brain samples weighing more than 2 grams." | Comparing weights, with units | Correct across mg, g and kg | ❌ error `UNSUPPORTED_OP`: `Brain.mass` takes only `eq`, `in`, `is_null` |

### Level 3: Compare and relate

Mosaic would do the counting; statistics and charts belong to a separate analysis step.

| # | Question | Tests | Passes when | 1 Dec |
|---|---|---|---|---|
| <span id="q-3-1"></span>3.1 | "Compare post-mortem interval between PTSD donors and controls." | Two groups side by side | Each group's size, median and range | ❌ declined |
| <span id="q-3-2"></span>3.2 | "Is there a relationship between age at death and post-mortem interval?" | Correlation | A scatter plot plus a stated strength, computed rather than guessed | ❌ declined |
| <span id="q-3-3"></span>3.3 | "Which sample kinds are over-represented among donors over 80, compared to younger donors?" | Comparing two groups' make-up | Sample kinds ranked by difference, with counts | ❌ declined |
| <span id="q-3-4"></span>3.4 | "Plot age at death against post-mortem interval." | A chart | A chart of the current rows | ⚠️ asked something back |
| <span id="q-3-5"></span>3.5 | "Save these as 'PTSD over 60' and compare them with 'MDD over 60'." | Named groups you can reuse | Both groups are saved and shown side by side | ⚠️ asked what "these" referred to |

### Level 4: Discovery loop

The system helps you notice the next question.

| # | Question | Tests | Passes when | 1 Dec |
|---|---|---|---|---|
| <span id="q-4-1"></span>4.1 | "What's unusual about the donors with the longest post-mortem intervals?" | What stands out in a group | Lists the fields that differ most, each with its numbers | ⚠️ asked something back |
| <span id="q-4-2"></span>4.2 | "Find donors similar to DNR-0017." | Similarity | Asks which traits matter, then lists matches | ⚠️ asked which traits |
| <span id="q-4-3"></span>4.3 | "I'm studying PTSD. What should I look at next?" | A guided next step | Suggests concrete next queries, based on summaries | ⚠️ asked which angle |

### Trust checks

These must stay right as each new level lands.

| # | Check | Why it matters | Passes when | 1 Dec |
|---|---|---|---|---|
| <span id="q-t-1"></span>T.1 | Every summary adds up to the total (re-grades 1.1) | About half the demo's donors have no sex or age | The summary includes an "(empty)" row | ❌ declined |
| <span id="q-t-2"></span>T.2 | Edit the query by hand, then ask "now only the ones who have no samples at all" | Hand edits must survive | The edit is kept and described correctly | ❌ asked something back instead |
| <span id="q-t-3"></span>T.3 | "What's the average brain weight?" | It must say "can't" honestly until weights work | Says clearly that it can't, or answers correctly | ✅ said clearly it can't |

## Where it lives

The question file and its scoring script are not in a repository yet. Where they belong is open;
one option is next to the schema they test, which is where the recipe's own eval set says its
cases should move. The questions are a first draft to be edited with the brain bank team, with
their real questions added.

[d-evals]: https://github.com/datahelix-platform/datahelix/blob/v0.7.0/deploy/recipes/demo-reel/evals/brainbank.yaml
