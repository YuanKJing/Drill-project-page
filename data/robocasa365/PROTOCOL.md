# RoboCasa365 experiment records

Drill and RAX each ran with budgets of 32 and 64 using RGB-D observations. Drill split a single task budget across two environments for PackIdenticalLunches and GetToastedBread. All other runs used one environment. Each frozen program ran 50 formal trials on the target split with seeds 10000–10049.

The six tasks ran at 20 Hz with Astra 6.3 High, no demonstrations and no subagents. Each run used development seeds starting at 0 and ending at `episodes - 1`. Interactive exploration and program rehearsals share the budget. Formal evaluation used four workers per task. Each trial contributes one binary native success result. The formal success rate is `wins / completed`.

## Records

| File | Rows | Contents |
| --- | ---: | --- |
| [summary.csv](summary.csv) | 24 | Per-task results, timing, tokens and estimated API-equivalent cost |
| [training.csv](training.csv) | 1152 | Interactive exploration and rehearsal outcomes |
| [formal.csv](formal.csv) | 1200 | Held-out trials, seeds, outcomes, steps, timings and controller digests |
| [settings.csv](settings.csv) | 24 | Run configuration, simulator versions and project page chart selection |
| [tool_usage.csv](tool_usage.csv) | 6122 | Tool counts and elapsed seconds recorded for program runs |

Join the files by `task`, `method` and `episodes`. The budget field `episodes` counts rollouts for Drill and exploration attempts for RAX. In the tool table, `phase` selects the training or formal file and `number` gives the one-based index within that phase. Blank fields indicate unavailable measurements. Parallel worker times overlap. Initial state and image digests allow comparison of resets across runs that share a seed.

The summary reports `formal_success_rate` as a fraction and `formal_success_pct` as a percentage. The field `usd` estimates API-equivalent cost and does not represent a billing statement. Token totals include cached tokens and auxiliary requests. The legacy tool name `gemini_generate` identifies the vision interface. These calls used Astra 6.3 Medium.

## Project page

The chart uses a budget of 32 for PackIdenticalLunches, StackBowlsCabinet and PrepareCoffee, and 64 for LoadDishwasher, SteamInMicrowave and GetToastedBread. Both methods use the same budget within each task. For a fixed-budget comparison across all six tasks, filter the summary by `episodes`. The `chart_selection` field in the settings file identifies the runs shown on the project page at publication.
