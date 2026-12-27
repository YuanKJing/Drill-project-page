# HumanoidArena · Drill with 32 rollouts

[Interactive results and downloads](https://yuankjing.github.io/Drill-project-page/data/humanoidarena/)

Drill succeeded in **350 of 420 formal trials (83.3%)**. Each of seven tasks contributes 60 trials, so the overall rate equals the arithmetic mean of the seven unrounded task rates. Only formal trials contribute to this score.

## Run selection and evaluation

Each run started independently with three full teleoperation demonstrations and terminal images available during exploration. DoubleDesk and Pick & Place Box use their separate 32-rollout runs. No data from the larger-budget runs are included.

Each task used one exploration environment and no subagents. Interactive trials and controller rehearsals shared 32 rollouts. The agent used GPT-6.3 Astra with xhigh reasoning. Each frozen controller ran without the agent in four parallel workers, with a fresh simulator process per trial. The simulator used Isaac Sim 6.1 in a Python environment, Unitree G1, SONIC, a 50 Hz control loop and an egocentric RGB-D camera. The time limit in seconds was 600 plus the task's step limit.

The [HumanoidArena backend](https://github.com/robot-agent-exploration/rax/tree/5d39d245d30e5ef36a7f53602c35465fab1f6534) derives exploration seeds from layout IDs 1–32, excluding all official test seeds. Formal layouts 0–59 correspond to group seeds 0, 1 and 2, with 20 repeats per group. The CSV field `seed` gives the derived simulator seed. The configuration fields `eval_seed` and `formal_eval_seed` identify the layout collections.

## Files

| File | Rows | Contents |
| --- | ---: | --- |
| [summary.csv](summary.csv) | 7 | Success counts, percentages, run times, model usage and estimated cost |
| [settings.csv](settings.csv) | 7 | Task limits, software versions, model configuration and controller digests |
| [training.csv](training.csv) | 224 | Interactive and rehearsal attempts in budget order |
| [formal.csv](formal.csv) | 420 | All held-out trials with seeds, binary outcomes, step counts and timing |
| [tool_usage.csv](tool_usage.csv) | 1927 | Per-tool counts and elapsed seconds reported by program runs |

Join records on `task`, `method` and `episodes`. The field `episodes` is the exploration budget. Trial numbers start at one within each phase. Match tool rows by `phase` and `number`. Empty fields mean unavailable or inapplicable. Times in the summary are UTC. Task durations overlap.

## Reading the records

- The evaluator returned a binary score for all 420 formal trials. Of the 70 unsuccessful trials, 51 controllers exited before a terminal condition, 10 reached the step limit and 9 ended in a fall. The 51 early exits have `native_status=incomplete` and count as zeros. There were no formal execution errors.
- Warehouse Navigation rehearsal 20 timed out before a native result was recorded. It consumed a rollout. Its training row retains the scheduled seed, timeout and recording-error count, with the unavailable result and steps left blank.
- `tokens` includes cached input and generated tokens. `estimated_usd` is the monitor's API-equivalent estimate, not an invoice. For inputs up to 272,000 tokens, the monitor used $8 per million uncached input tokens, $0.40 for cached input and $40 for output. Above that threshold the rates were $16, $0.80 and $60. The optional Gemini budget was $10 per task across both phases. The runs recorded no Gemini calls.
- Files contain structured experiment records only. Controller code, private agent sessions, images, demonstration assets and credentials are excluded.
