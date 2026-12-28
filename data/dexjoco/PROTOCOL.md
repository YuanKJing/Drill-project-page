# DexJoCo · Drill at 32 units

[Explore individual trials](https://yuankjing.github.io/Drill-project-page/data/dexjoco/) · [Task chart](https://yuankjing.github.io/Drill-project-page/#dexjoco) · [Overview](https://yuankjing.github.io/Drill-project-page/#dexjoco-overview)

Drill succeeded in **1,647 of 1,650 formal trials (99.8%)**. Nine tasks reached 150/150. Fold Glasses reached 149/150 and Pinch Tongs reached 148/150. The project page rounds the pooled result once, after summing the raw counts.

## Run selection

The six segmented runs are Click Mouse, Pick Bucket, Fold Glasses, Unlock iPad, Hanoi and Microwave Cook. Each used eight whole exploration episodes and 24 local practice units. A whole run costs one unit. A segment costs the fraction of program phases requested, including phases requested but skipped after an early stop.

Hammer Nail, Pinch Tongs, Water Plant, Assembly and Photo use the five independent Flex reruns with object and scene state removed from the reference data. Each spent its shared 32-unit allowance on whole episodes. The original five Flex runs, the separate higher-budget experiment and the terminal-image-only control are excluded. Run selection follows the experimental condition regardless of the outcome.

The input settings, model, subagent limits, budget definitions and frozen controller identifiers appear in [settings.csv](settings.csv). Robot state contains 23 values per arm. Each run used one exploration environment. The two methods have different training conditions. The RAX numbers on the main page are from [Table 5, budget 32](https://arxiv.org/html/2610.22496#S5.SS2.SSS4) and are not included in the Drill trial logs.

## Formal evaluation

Each frozen controller ran without an online agent on 150 held-out layouts in the [DexJoCo rand_obj environment](https://github.com/brave-eai/dexjoco/tree/8d23b0fab23b17a58c4b55f3942e17013aaf8267). Four workers evaluated 50 resets for each official seed 0, 1 and 2. Each native success counts as one, and every other outcome counts as zero. The 11 tasks have equal weight. We checked every outcome against the simulator, the formal score file and the batch totals. No trials are missing. Training and practice do not contribute to the formal score.

## Downloadable records

- [summary.csv](summary.csv) contains one row per task. The token total includes cached input. Estimated USD is the equivalent model cost and does not represent a subscription charge.
- [settings.csv](settings.csv) records the task configuration. Native and practice maxima share one cap for Flex.
- [formal.csv](formal.csv) contains the 1,650 formal trials. Trial numbers start at one within a task. Layout and reset indices start at zero. The click task has 30 initialization steps before control.
- [training.csv](training.csv) contains 208 interactive episodes and controller rehearsals. Exploration starts from seed 1000. A blank timing field means that the runner did not record it.
- [practice.csv](practice.csv) contains the practice service ledger, including zero-cost tools. The per-event units can have rounding error. Use the cumulative units at the end of each task for budget accounting.
- [tool_usage.csv](tool_usage.csv) contains recorded call counts and times by tool and episode. Match it to the formal or training table by phase, task and trial number.

The export omits source programs, model conversations, credentials, raw video, private simulator state and machine paths.
