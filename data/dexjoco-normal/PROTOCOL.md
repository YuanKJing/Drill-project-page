# DexJoCo · Drill (normal)

[Explore individual trials](https://yuankjing.github.io/Drill-project-page/data/dexjoco-normal/) · [Overview](https://yuankjing.github.io/Drill-project-page/#dexjoco-overview)

Drill (normal) succeeded in **1,619 of 1,650 formal trials (98.1%)**. Nine tasks reached 150/150. Water Plant reached 149/150. Fold Glasses reached 120/150. The denominator includes 29 early controller exits and two trials that reached the step limit without success.

## Inputs and budget

Each task started in a fresh workspace with three terminal images from distinct successful human trials. The images match the final overview frames of the three verified reference trajectories. The agent received no demonstration videos, actions or state sequences. During interaction it could observe live RGB-D images, calibration and the robot's own state. No earlier solution was inherited. The independent [three-demo runs](../dexjoco/) are stored separately.

The six segmented runs are Click Mouse, Pick Bucket, Fold Glasses, Unlock iPad, Hanoi and Microwave Cook. Each used eight whole exploration episodes and 24 local practice units. A whole run costs one unit. A segment costs the fraction of program phases requested, including phases requested but skipped after an early stop.

The remaining five tasks used Flex, which allows whole episodes and local practice to draw from the same 32 units. All five spent their budgets entirely on whole episodes.

The model was GPT-6.3 Astra with xhigh reasoning. Each session had one exploration environment. Segmented tasks allowed up to three subagents. Flex tasks used none. See [settings.csv](settings.csv) for each controller identifier and configuration.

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
