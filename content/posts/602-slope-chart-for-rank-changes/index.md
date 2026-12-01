---
title: "Show rank changes with a slope chart"
description: "Build a <b>slope chart</b> with <a href='/matplotlib/'>Matplotlib</a>. Rank the same seven footballers by their recorded follower counts on two platforms. Put rank 1 at the top and highlight the player with the largest difference in position."
seoDescription: "Build a Matplotlib slope chart with shared rank positions, direct labels and a highlighted change."
keywords: "matplotlib, python, slope chart, rank, football"
family: "ranking"
chartType: "parallel"
slug: "602-slope-chart-for-rank-changes"
---

## Libraries

Use [Matplotlib](/matplotlib/) for drawing. Python's built-in sorting assigns the ranks, so this example needs no other package.

## Dataset

The seven observations come from [FameMetric's Instagram and X comparison](https://famemetric.com/en/charts/ig/football-players?via=fm-python-graph-gallery#football-platform-comparison). Each row holds a player name and two follower counts observed November 16–19, 2026 UTC. Use the [dated CSV](https://famemetric.com/data/research/football-instagram-x.csv) to inspect the original account links and rounding flags. The observations cover a selected group of matched accounts. They represent a snapshot of follower counts within that group.

## Give both columns the same rank scale

Sort by follower count, largest first, independently for each platform. Enumerating works here because the recorded counts are distinct within each column. With ties, choose and document your rank rule before plotting. A shared inverted y-axis keeps the rank numbers aligned across both columns.

```python
import matplotlib.pyplot as plt

players = [
    ("Cristiano Ronaldo", 681_000_000, 114_438_732),
    ("Neymar", 241_000_000, 66_353_417),
    ("Kylian Mbappé", 137_000_000, 24_215_731),
    ("Ronaldinho", 81_000_000, 18_313_204),
    ("Karim Benzema", 74_000_000, 20_999_960),
    ("Sergio Ramos", 70_000_000, 18_972_571),
    ("Mohamed Salah", 68_000_000, 19_519_356),
]

def rank_by(column):
    ordered = sorted(players, key=lambda player: player[column], reverse=True)
    return {player[0]: rank for rank, player in enumerate(ordered, start=1)}

instagram, x = rank_by(1), rank_by(2)
largest_gap = max(instagram, key=lambda name: abs(instagram[name] - x[name]))
```

## Draw the connecting lines and endpoints

Draw one segment for each person. The endpoints carry the names and ranks so readers can follow a player without looking up a color in a legend. Draw the highlighted segment last so that crossings do not obscure it.

```python
fig, ax = plt.subplots(figsize=(6.8, 6.8), dpi=120)
fig.subplots_adjust(left=0.04, right=0.96, top=0.77, bottom=0.12)
fig.text(0.06, 0.92, "Same seven players, two rankings", fontsize=20, weight="bold")
fig.text(0.06, 0.87, "Recorded followers within a matched footballer sample", fontsize=11)
fig.text(0.06, 0.06, "Source: FameMetric · Observations from November 16–19, 2026", fontsize=9)

ax.set(xlim=(-0.58, 1.58), ylim=(7.55, 0.25))
ax.set_axis_off()
for position, platform in enumerate(("Instagram", "X")):
    ax.text(position, 0.42, platform, ha="center", weight="bold", fontsize=12)
    ax.vlines(position, 1, 7, color="#dbe2ea", linewidth=1)

for name in sorted(instagram, key=lambda player: player == largest_gap):
    left, right = instagram[name], x[name]
    highlight = name == largest_gap
    color = "#086c62" if highlight else "#6b7e90"
    weight = "bold" if highlight else "normal"
    ax.plot([0, 1], [left, right], marker="o", color=color, lw=2.5 if highlight else 1.2)
    ax.text(-0.045, left, f"{name}  {left}", ha="right", va="center", weight=weight)
    ax.text(1.045, right, f"{right}  {name}", ha="left", va="center", weight=weight)

plt.show()
```

:::output
![](./output-1.png)
:::

Ronaldinho moves from fourth in the Instagram sample to seventh in the X sample, the largest difference among the seven. A crossing means the two players' order differs between platforms. A three-place slope measures a gap in positions. The underlying number of followers can vary widely for the same gap in rank.
