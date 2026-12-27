# RoboCasa-GR1 experiment records

Drill ran with a budget of 64. RAX ran with budgets of 32 and 64. Both methods used one environment per task with RGB observations. Each frozen program ran 20 formal trials with seeds 10000–10019.

The six tasks ran at 20 Hz with Astra 6.3 High, no demonstrations and no subagents. Each run used development seeds starting at 0 and ending at `episodes - 1`. Interactive exploration and program rehearsals share the budget. Formal evaluation used four workers per task. Each trial contributes one binary native success result. The formal success rate is `wins / completed`.

## Records

| File | Rows | Contents |
| --- | ---: | --- |
| [summary.csv](summary.csv) | 18 | Per-task results, timing, tokens and estimated API-equivalent cost |
| [training.csv](training.csv) | 960 | Interactive exploration and rehearsal outcomes |
| [formal.csv](formal.csv) | 360 | Held-out trials, seeds, outcomes, steps, timings and controller digests |
| [settings.csv](settings.csv) | 18 | Run configuration, simulator versions and project page chart selection |
| [tool_usage.csv](tool_usage.csv) | 2849 | Tool counts and elapsed seconds recorded for program runs |

Join the files by `task`, `method` and `episodes`. The budget field `episodes` counts rollouts for Drill and exploration attempts for RAX. In the tool table, `phase` selects the training or formal file and `number` gives the one-based index within that phase. Blank fields indicate unavailable measurements. Parallel worker times overlap. Initial state and image digests allow comparison of resets across runs that share a seed.

The summary reports `formal_success_rate` as a fraction and `formal_success_pct` as a percentage. The field `usd` estimates API-equivalent cost and does not represent a billing statement. Token totals include cached tokens and auxiliary requests. The legacy tool name `gemini_generate` identifies the vision interface. These calls used Astra 6.3 Medium.

## Project page

The chart uses the 64 budget for all six tasks. The RAX 32 results are also available in the CSV files. The `chart_selection` field in the settings file identifies the runs shown on the project page at publication.
