# Will It Fit In A Quarter?

A single-file capacity planner for the Control Center EOL migration roadmap. Change velocity, capacity buffer, priority order or completed work, and the roadmap re-derives instantly.

No build step, no dependencies, no backend. Open `index.html` in a browser and it works.

## Publish to GitHub Pages

This repo is intended to be published from the `main` branch root via GitHub Pages.

Live URL format: `https://andyl2020.github.io/willitfitinaquarter/`

## Using it

Controls: velocity in SP per sprint, sprints per quarter, pod count, capacity percentage, period granularity (quarters, halves or years) and start period. Capacity per period is derived as velocity × sprints × quarters in period × pods.

Initiatives: every field is editable. Drag rows by the handle to change priority, which drives allocation order. Toggle the checkbox to include or exclude an initiative. Archive Administration and Reports Administration ship toggled off.

Roadmap: each line item gets its own row so overlapping work in a period is visible. Cells read `(SP allocated this period / total SP for that line)`. The capacity ribbon above the grid fills as each period is consumed.

Export: copy the grid as markdown for Confluence, or download a CSV for Miro.

State saves to browser localStorage, so it survives a refresh. It does not sync across devices. Use Reset to defaults to return to the current agreed plan.

## Calculation rules

1. Completed SP is retired at base SP, without the capacity buffer. Remaining work is divided by the capacity percentage, so the buffer is visible in the numbers rather than hidden in an assumption.
2. Each initiative splits into a transition line and a migration line using its own ratio. Items with migrations baked into the estimate stay as a single line.
3. Work is allocated greedily in priority order: fill the current period to capacity, spill the remainder into the next.
4. Transition always precedes migration for the same initiative.
5. Zero-SP items appear as checkpoints and consume no capacity.

## Known limits

Dependencies are not modelled. The app will not warn you if the priority order puts a migration ahead of something it depends on.

The pod count multiplies available capacity per period. It does not model specialization or hand-offs, so treat multi-pod numbers as a rough ceiling rather than a plan.

Estimate accuracy is the underlying risk and this tool does not address it. M365 tooling was estimated at 14 base SP and consumed 40.
