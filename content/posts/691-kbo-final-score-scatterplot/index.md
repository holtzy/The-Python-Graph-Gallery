---
title: "Show repeated scores in a scatterplot"
description: 'Repeated values can hide observations in a <a href="/scatter-plot/">scatterplot</a>. Group 2,880 Korean baseball games by final score. Use the area of each marker to show how often that score occurred.'
seoDescription: "Build a Matplotlib scatterplot with marker sizes proportional to the frequency of KBO final scores."
keywords: "python, matplotlib, scatterplot, overplotting, marker size, baseball"
family: "correlation"
chartType: "scatter"
slug: "691-kbo-final-score-scatterplot"
---

The most frequent final score in this dataset was 3-2 to the home team. A regular scatterplot puts all 69 of those games at the same point. Use Python's `Counter` to group identical score pairs, then map the number of games to the area of each marker. The markers stay at the original integer scores.

## Data and attribution

The [Gyeonggipan KBO innings study](https://gyeonggipan.com/resources/kbo-2023-2026-inning-leads/) covers 2,880 KBO regular-season games from 2023 through 2026. The input is Gyeonggipan's `linescores.csv`, pinned to the commit that published the data. It supplies one row per game and the two final-score fields, `away_runs` and `home_runs`. Gyeonggipan derived the innings and final scores from [KBO Play-by-Play 2023-2026 by slothman3878](https://huggingface.co/datasets/slothman3878/kbo_playbyplay/tree/e2cd82b064902a4d42de128de6bf9043e62c6d80). The source, derived scores and score-pair counts are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This example keeps the two final-score columns and counts repeated pairs. See the [dataset's license and attribution notes](https://gyeonggipan.com/resources/kbo-2023-2026-inning-leads/v1/LICENSE.txt) for the source transformations.

## Libraries

Python's built-in `csv` and `collections.Counter` read and group the game scores. [Matplotlib](/matplotlib/) draws the markers and legends.

## Draw the scatterplot

The x-coordinate is the away team's final score and the y-coordinate is the home team's final score. The diagonal marks equal scores. With the same axis limits and unit scale on both axes, points above it are home wins and points below it are away wins. Matplotlib's `s` argument measures marker area in square points, so multiplying the counts by a constant preserves the area ratios.

```python
import csv
import os
import sys
from collections import Counter
from io import StringIO
from pathlib import Path
from urllib.request import urlopen

import matplotlib.pyplot as plt

source_url = (
    "https://raw.githubusercontent.com/jaeyjd2-boop/gyeonggipan/"
    "211f7d1d679e4aad78f1f2c753d163b4a6c5d160/"
    "data/research/kbo-inning-leads/linescores.csv"
)
local_csv = os.environ.get("KBO_SCORES_CSV")
if local_csv:
    scores_text = StringIO(Path(local_csv).read_text(encoding="utf-8-sig"))
elif sys.platform == "emscripten":
    from pyodide.http import open_url

    scores_text = open_url(source_url)
else:
    with urlopen(source_url, timeout=20) as response:
        scores_text = StringIO(response.read().decode("utf-8-sig"))

# Count exact integer score pairs before drawing.
frequency = Counter(
    (int(row["away_runs"]), int(row["home_runs"]))
    for row in csv.DictReader(scores_text)
)
if frequency.total() != 2880:
    raise ValueError("Expected 2,880 regular-season games")

palette = {"Home win": "#137C72", "Away win": "#48698F", "Tie": "#A35D24"}
area_per_game = 2.5
fig, ax = plt.subplots(figsize=(8, 8), dpi=160, facecolor="white")
fig.subplots_adjust(left=0.13, right=0.96, top=0.83, bottom=0.18)
ax.set_axisbelow(True)
ax.grid(color="#E5EBEA", linewidth=0.7)
ax.plot([0, 30], [0, 30], color="#53615F", linewidth=1, linestyle="--", zorder=1)

# Draw frequent scores first so smaller markers remain visible.
away_scores, home_scores, marker_areas, colors = [], [], [], []
for (away, home), count in frequency.most_common():
    if home > away:
        outcome = "Home win"
    elif home < away:
        outcome = "Away win"
    else:
        outcome = "Tie"
    away_scores.append(away)
    home_scores.append(home)
    marker_areas.append(area_per_game * count)
    colors.append(palette[outcome])

ax.scatter(away_scores, home_scores, s=marker_areas, c=colors,
           alpha=0.78, linewidths=0, zorder=2)

ax.set(xlim=(-0.8, 31), ylim=(-0.8, 31), xlabel="Away runs", ylabel="Home runs")
ax.set_aspect("equal")
ax.set_xticks(range(0, 31, 5))
ax.set_yticks(range(0, 31, 5))
ax.spines[["top", "right"]].set_visible(False)

outcome_handles = [
    ax.scatter([], [], color=color, s=38, linewidths=0, label=outcome)
    for outcome, color in palette.items()
]
size_handles = [
    ax.scatter([], [], color="#53615F", s=area_per_game * count,
               linewidths=0, label=str(count))
    for count in (1, 10, 40)
]
fig.legend(handles=outcome_handles, loc="lower left", bbox_to_anchor=(0.14, 0.085),
           ncols=3, frameon=False)
fig.legend(handles=size_handles, title="Games at one score", loc="lower right",
           bbox_to_anchor=(0.90, 0.07), ncols=3, frameon=False)
fig.text(0.15, 0.94, "Where final scores repeat", fontsize=23, weight="bold")
fig.text(0.15, 0.898, "KBO regular season, 2023-2026  |  2,880 games", color="#435451")
fig.text(0.15, 0.048, "Data: Gyeonggipan and slothman3878 / CC BY 4.0",
         fontsize=9, color="#435451")
plt.show()
```

:::output
![Away and home runs on equal scales. Most results cluster below 10 runs on both axes, and the biggest dot is a 3-2 home win.](./output-1.png)
:::

## Read the chart

The 2,880 games produce 269 distinct score pairs. The largest marker is at `(2, 3)`, a 3-2 home win. A point on the diagonal counts games that ended tied. The chart describes final scores across the four seasons. Final scores describe outcomes. Comparing them alone cannot estimate home advantage or scoring rates.

To run offline, download the pinned CSV and point the `KBO_SCORES_CSV` environment variable to the local file before running the block. With the gallery checkout and its Python dependencies installed, regenerate the image with `uv run python scripts/render_post.py 691-kbo-final-score-scatterplot`.
