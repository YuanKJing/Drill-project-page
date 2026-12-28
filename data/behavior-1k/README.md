# BEHAVIOR-1K run archive

These files preserve individual runs from a mixed evaluation protocol. The evaluation mode varies by task. See [experiment settings](settings.csv) for the configuration.

| File | Contents |
| --- | --- |
| [training.csv](training.csv) | Development rollouts |
| [training_runs.csv](training_runs.csv) | Environment slots, step limits and termination flags |
| [formal.csv](formal.csv) | Per-instance test observations |
| [formal_runs.csv](formal_runs.csv) | Seed, step count, timing and agent activity for each test run |
| [excluded_attempts.csv](excluded_attempts.csv) | Refunded, interrupted and excluded attempts |
| [tool_usage.csv](tool_usage.csv) | Tool calls and elapsed time by episode |

Join training records on `task` and `rollout`, and test records on `task` and `instance`. Blank fields indicate missing or inapplicable values.
