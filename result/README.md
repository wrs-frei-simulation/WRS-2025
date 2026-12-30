# Point Allocations and Task-Level Results of the World Robot Summit 2025 Simulation Disaster Challenge

This dataset accompanies the manuscript **Competition Analysis of the World Robot Summit 2025 Simulation Disaster Challenge: Task-Level Performance Evaluation Using Success-Rate Metrics**.

The three CSV files contain the counts and scoring information needed to reproduce the success rates and scores for each competition round.

## Data files

| File | Value in `Round` | Teams | Data rows |
| --- | --- | ---: | ---: |
| [preliminary-result](./preliminary-result.csv) | `Preliminary` | 10 | 480 |
| [semi-result](./semi-result.csv) | `Semi` | 6 | 288 |
| [final-result](./final-result.csv) | `Final` | 4 | 184 |

Each row represents one team, round, area and task type. Team IDs are consistent across rounds. The files contain 952 data rows in total, excluding headers.

## Columns

| Column | Meaning |
| --- | --- |
| `Team ID` | Team identifier ranging from `Team A` to `Team J`. |
| `Round` | Competition round. |
| `Area` | Area where the task was located, or the extended area for a final-round return. |
| `Task` | Task type as labeled in the manuscript. |
| `Successful Task Instances` | Number of instances in which the team met all completion criteria. |
| `Task Opportunities` | Number of task instances available to the team, including those it did not attempt. |
| `Points per Completion` | Points awarded for each full completion before the return penalty. |
| `Partial Score` | Total partial credit for this row before the return penalty. |

## Notes

**Zero opportunities.** A row with zero opportunities indicates that the task was absent from the area. Such rows do not contribute to the total number of successes or opportunities.

**Return.** Each team has one return opportunity per area or extended area. Both robots must return within the time limit for the team to succeed. The two scoring fields are blank because `Return` carries no separate points. If either robot fails to return within the time limit, the score obtained in the corresponding area or extended area is halved.

**Fire.** A successful instance requires completion of the full firefighting sequence. Partial credit contributes to the total score but does not count as a successful task instance. For example, Team H earned 30 partial points for `Fire` in Area 2 of the final round and recorded zero successful instances.

**Bonus points.** Bonus points awarded for the development of original robots and for 3D mapping are excluded from this dataset. Consequently, rankings based on the scores calculated from these data may differ from the official competition rankings. However, the exclusion of these bonus points did not affect which teams advanced to the semifinal and final rounds.
