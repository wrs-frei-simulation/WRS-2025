# Results of World Robot Summit 2025 Simulation Disaster Challenge

This dataset accompanies the manuscript **Competition Analysis of the World Robot Summit 2025 Simulation Disaster Challenge: Task-Level Performance Evaluation Using Success-Rate Metrics**.

The three CSV files contain the counts and scoring information needed to reproduce the success rates and scores for each competition round.

## Data files

| File | Value in `Round` | Teams | Data rows |
| --- | --- | ---: | ---: |
|  | `Preliminary` | 10 | 480 |
|  | `Semi` | 6 | 288 |
|  | `Final` | 4 | 184 |

Each row represents one team, round, area and task type. Team IDs are consistent across rounds. The files contain 952 data rows in total, excluding headers.

## Columns

| Column | Meaning |
| --- | --- |
| `Team ID` | Team identifier, such as `Team F`. |
| `Round` | Competition round. |
| `Area` | Area where the task was located, or the extended area for a final-round return. |
| `Task` | Task type as labeled in the manuscript figures. |
| `Successful Task Instances` | Number of instances in which the team met all completion criteria. |
| `Task Opportunities` | Number of task instances available to the team, including those it did not attempt. |
| `Points per Completion` | Points awarded for each full completion before the return penalty. |
| `Partial Score` | Total partial credit for this row before the return penalty. |
