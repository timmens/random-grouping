![image](.image.png)

[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![image](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![image](https://codecov.io/gh/timmens/random-grouping/branch/main/graph/badge.svg)](https://codecov.io/gh/timmens/random-grouping)
[![image](https://results.pre-commit.ci/badge/github/timmens/random-grouping/main.svg)](https://github.com/timmens/randomg-grouping/actions?query=branch%3Amain)

# Introduction

Use `randomgroups` to split attendees into small groups for recurring meetings.
It samples candidate groupings and scores them against past meetings to discourage
repeat pairings. A new partner every time is not guaranteed.

# Installation

From the root of this checkout, run `python -m pip install .` in your virtual
environment. The examples below use the API on this branch.

# Usage

## Preview a meeting

Save this as `names.csv` in an empty directory. Keep each integer `id` unique
and stable across meetings. Set `joins` to 1 for attendees and 0 for absentees.
Use `name` for the label to display. The last two columns are optional.

```csv
id,name,joins,status,wants_mixing
1,Ada,1,student,0
2,Bo,1,student,0
3,Cam,1,faculty,0
4,Dee,1,faculty,0
5,Eli,0,student,1
```

Run the following snippets in order from that directory, in one Python session.

```python
from pathlib import Path

from randomgroups.create_matching import create_matching

preview = create_matching("names.csv", min_size=2, return_results=True)
print(preview["matching_str"])
```

You should see two pairs. Eli is absent. With `return_results=True`, you also
get the groups as a list of DataFrames in `preview["matching"]` and the updated
pair counts in `preview["updated_history"]`. Omitting `output_path` keeps the
preview in memory.

## Save two meetings and carry the history forward

```python
first = Path("meeting-1")
second = Path("meeting-2")
first.mkdir()
second.mkdir()

create_matching("names.csv", output_path=first, n_groups=2)
create_matching(
    "names.csv",
    matchings_history_path=first / "updated_matchings_history.csv",
    output_path=second,
    n_groups=2,
)
print((second / "matching.txt").read_text())
```

Each directory contains `matching.txt` for the attendees and
`updated_matchings_history.csv` for the next meeting. Keep absent members in
the roster and append new members with fresh IDs. Use a new directory for
each meeting. With an existing output file, the default is to prompt for a
filename. Set `overwrite=True` only if you intend to replace the files.

## Prefer groups with a shared status

```python
grouped = create_matching(
    "names.csv",
    assortative_matching=True,
    mixing_multiplier=5.0,
    return_results=True,
)
print(grouped["matching_str"])
```

With `assortative_matching=True`, include at least one column whose name
contains `status`. For mixed groups, a positive multiplier adds a penalty for
members with `wants_mixing=0` (the default). A value of 1 opts a member out
of that penalty. A negative multiplier favors mixing instead. These are
preferences, not constraints. For multiple columns, supply a single multiplier
or a dictionary with one entry per column, e.g.
`{"status": 5.0, "status2": 1.0}`.

## Adjust group size and search

- `names_path` accepts a local file path. The reader supports CSV, Excel
  and Stata files via pandas. Export shared spreadsheets to a local CSV first.
- `min_size` defaults to 2. Set `n_groups` to request a group count compatible
  with the minimum. A `max_size` cap can exclude participants. Those with the
  most prior matches are excluded first.
- `n_draws` controls how many candidates to compare (default 1,000).
  `seed` initializes the random generator (default 12345).
- `penalty_func` scores past pair counts. It defaults to `numpy.exp`. A custom
  function must return a NumPy array of the same length as its input.

# Contributing

If you want to contribute to this repository feel free to open a pull request or submit
an issue. You can also simply contact me, see [here](https://github.com/timmens).
