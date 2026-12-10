# BALROG Parity proposal

**Pending confirmation.** I propose **18 of 255 fixed instances (7.06%)** covering all six environments. I selected seed 0 for each family to cover distinct mechanics, keeping all ten sanity cases. No model scores were used for selection.

| Environment | Cases | Seed-0 families |
|---|---:|---|
| BabyAI | 4 | GoTo, Pickup, Open, PutNext |
| Baba Is AI | 6 | GoToWin, MakeWin with and without a distractor rule, two-room GoToWin, break-stop GoToWin with distractor objects, MakeYouMakeWin |
| TextWorld | 3 | Treasure Hunter, Cooking, Coin Collector |
| Crafter | 1 | Default |
| NetHack | 1 | NetHackChallenge |
| MiniHack | 3 | Medium Boxoban, MazeWalk 9×9, Quest Easy |

**Agent and model.** Run BALROG's pinned text-only `naive` agent directly and via Harbor's `balrog-native` bridge on Daytona. Use DeepSeek V4.1 Flash via 2077ai on both sides. Confirm the gateway ID (candidate `deepseek-flash`) and thinking mode first. Match prompts, temperature 1, 8,192 output tokens, 16 text observations, native action limits, timeouts and scoring.

**Schedule.** Start with 10 sanity tasks per side, excluded from statistics. Run all 18 cases once on both sides, inspect the pair, then complete two more paired runs. That gives **108 formal episodes and 20 sanity episodes**. No additional CLI sweep is scheduled.

**Estimated model cost.** Assuming 100 calls per episode averaging 2,000 input and 200 billed output tokens each, 128 episodes use 25.6M input and 2.56M output tokens. At [DeepSeek's public peak rates](https://api-docs.deepseek.com/quick_start/pricing/) of $0.30/$1.20 per million, that is **$10.75** ($1.68 sanity, $9.07 formal), excluding Daytona. This is a planning scenario. Actual 2077ai rates, reasoning and long games may change it substantially. At these rates 1,000 extra calls add $0.84. NLE allows 100,000 actions. Check usage during sanity and pause before scaling if projected costs exceed the agreed budget.

**Comparison.** Average native progression within each environment, then weight the six means equally. Report raw scores and mean ± sample SEM over three runs per side. Report paired-run MSE (mean of the three squared score differences) and check run-score range overlap overall and by environment. Investigate disjoint ranges or uninformative scores before rerunning. Preserve logs, submissions and grades. Infrastructure failures remain separate from game scores.

Could you confirm this scope, the exact model ID and the API budget, and provide Daytona access privately? The three oracle questions below remain open.

## Reproduction

See [exact IDs](../src/balrog/fixtures/parity_ids.json), [plan](plan.proposed.json) and [settings](settings.proposed.json). The original 255-case manifests remain intact. The seed-0 sample covers interaction types and does not estimate variability across seeds. The ten sanity families are listed in the plan. Formal runs start with fresh histories and new output paths.

From the adapter directory, use the locked Harbor interpreter and pinned sources described in the README.

```bash
python scripts/prepare_parity.py --split sanity --assets-dir /path/to/assets --output-dir prepared-sanity
python scripts/prepare_parity.py --split parity --assets-dir /path/to/assets --output-dir prepared-parity
```

Use the corresponding dataset per environment and pass the same split and `--selection-plan parity/plan.proposed.json` to both launchers. Validate Daytona isolation, collection and correct/wrong controls before inference. Start at concurrency one with no automatic job retries. Record the actual model ID, token use, retries and latency. Agree a common deadline per environment using sanity measurements. The proposed 1,800-second diagnostic timeout is not a formal action cap. Stop on missing artifacts, model drift or budget exhaustion. Do not pool different revisions.

## Oracle limitations and proposed treatment

Our preferred comparison preserves the **current published BALROG pin, task selection, budgets and scorer**. We request explicit acceptance of the following reference limitations before paid experiments. If maintainers require corrected benchmark rules, agree a new shared source pin, regenerate both sides and revise this experiment first.

| Environment | Evidence and reason | Proposed treatment |
|---|---|---|
| MiniHack | Hard Boxoban seed 0 needs **104 legal moves**, independently established by A* and exhaustive single-action BFS; the original **100-action** game truncates at zero. This is an upstream-budget constraint, not adapter-induced failure. | Retain the case in the full oracle suite outside the sample with an approved oracle exception. The alternative [upstream budget PR #70](https://github.com/balrog-ai/BALROG/pull/70) would change all ten Boxoban cases symmetrically. Its separate 40/40 result is not evidence for the original limit. |
| Crafter | V45 completes **40/40 native games**, **10/10 fresh Harbor games**, and **10/10 saved-result regrades** at full score. It uses privileged reference access; all ten fresh-game replays diverged and grading used protected native state. | Accept the V45 oracle-only approach, then package/integrate it reproducibly. Separately approve native-state scoring when replay diverges. Both model agents retain the original public text interface. |
| NLE | The scorer ignores native ascension and its implemented keys have a ceiling of about **0.8068**. Separately, none of our five AutoAscend v2 runs descended or ascended. | Preserve fractional progression and request acceptance of partial references. A scorer correction must be shared between sides; it would not supply the missing winning trajectories. |

Detailed evidence: [MiniHack](../docs/minihack_seed_and_budget_review.md), [Crafter V45](../docs/crafter_v45_validation.md), [Crafter scoring](../docs/crafter_scoring_review.md), [NLE scoring](../docs/nle_scoring_review.md), [NLE controller](../docs/nle_autoascend_v2_validation.md). The [canonical migrated run](../docs/separate_verifier_full_validation.md) remains 239 full-score references plus 16 diagnostics; newer V45 evidence does not rewrite that completed run.
