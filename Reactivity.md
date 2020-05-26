# reactiveValues()

We use Shiny's reactiveValues() function to store a number of objects in the scoreboard. The object is creatively named `vals`.  Below is a listing of `vals`' content.

## `vals`

### ID variables

- `game_id`: NULL until game start, then pulls max `game_id` value from **`game_stats_players`** (maybe change to `games`?)
- `new_player_id`: Pulls max `player_id` from **`players`** table
- `score_id`: Set to 0
- `shot_num`: Set to 1

### Temporary tables

Example rows for each table

- `game_history_db`

    | game_id | game_start | game_end |
    |---------|--------------------|----------|
    |    1    |2020-05-23 21:48:57 | 2020-05-23 22:37:44 |


- `game_stats_db`

    |game_id |player_id |total_points |paddle_points |ones |twos |threes |impossibles |points_per_round |shots |off_ppr |def_ppr |toss_efficiency|
    |--------|-------|---------|-------------|---------|--------|------|------------|---|---|---|---|---|
    |    1   |   1   |   14    |      3      |    7    |  2 | 1  |   0     | 0.7| 20  | 0.55  | 0.15  | 0.35  |
- `players_db`

    | player_id | player_name |
    |---------|----------|
    |    1    | Mark |

- `scores_db`

    |score_id|game_id|round_num|points_scored|player_id|shooting|paddle|scoring_team|
    |--------|-------|---------|-------------|---------|--------|------|------------|
    |    1   |   1   |   1A    |      3      |    1    |  TRUE  | FALSE|   TRUE     |
- `current_scores`  

    |team_a|team_b|
    |------|------|
    |  0   |  0   |

### Rebuttal

- `rebuttal`: Set to `NULL`
- `rebuttal_tag`: Set to `FALSE`

### Scoring

- `score`
- `error_msg`
- `print`
- `score_to`
- `trolls`

### Extra player expected inputs

As part of the player input, these values indicate whether we should be expecting each individual player inputs

- `want_a3`: Set to `FALSE`
- `want_a4`: Set to `FALSE`
- `want_b3`: Set to `FALSE`
- `want_b4`: Set to `FALSE`