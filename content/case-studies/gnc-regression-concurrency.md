---
title: "Cutting GNC regression waits from hours to minutes"
summary: "Regressions ran one at a time on a machine shared with Monte Carlo. Running 12 at once, with a fair way to share the cores, saved about 81 engineer-hours of waiting in 7 weeks."
weight: 10
tags: ["CI/CD", "Concurrency", "Skyryse"]
where: "Skyryse · fly-by-wire avionics"
role: "Designed and built"
stack: "GitLab CI, shared 24-core compute"
---


## Stakes

GNC engineers had to wait on regression results before they could move on. Each regression took roughly 20 minutes (my working estimate from running them, not a measured figure), and they ran **one at a time** on a 24-core machine that also ran Monte Carlo simulations. With a queue in front of you, a result could take **4–6 hours** to come back.

## Decision

Run regressions concurrently — but not on all 24 cores. The same machine had to stay usable for Monte Carlo, so I set the ceiling at **12 concurrent runners**, the most the machine could take safely alongside its other work. That also meant the machine needed a sharing policy, not just more parallelism.

## Action

- Parallelized the regression jobs to 12 concurrent runners.
- Added **FIFO arbitration** for the shared compute:
  - a Monte Carlo run gets every core when it runs;
  - only one Monte Carlo runs at a time;
  - in-flight regressions are **never killed** to make room.

## Evidence

Measured over the 7 weeks it ran:

| | Waiting time |
| --- | --- |
| Projected (one at a time) | ~85 hours |
| Actual (12 concurrent) | ~4 hours |

Typical waits dropped from **~4–6 hours to ~20–40 minutes**, about **81 hours** of engineer waiting saved.

## What's next

Right now the "waiting for compute" state shows only in terminal output. Surfacing it in the pipeline UI, so engineers can see why a job is queued, is in progress.
