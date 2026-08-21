# boatstory-data

Public dataset for **Boat Story** (Studio AM): marine maintenance task templates
with engine-hour and month intervals, seasonal anchors (winterize /
commission), and typical DIY-to-yard cost ranges.

- `data/boat-tasks.json` — the dataset (schema 1). 10 systems, applicability
  by boat type (outboard / sterndrive / inboard / sailboat / PWC / pontoon),
  safety items carry their real expiries (flares 42 months, EPIRB batteries
  ~60 months).
- `data/manifest.json` — version + sha256, rebuilt by CI on data changes,
  served via GitHub Pages for over-the-air app updates without a release.

## Honesty contract

Intervals are **standard marine-maintenance recommendations, not
engine-manufacturer service data**. The app presents them as such. Engine
manuals, surveyors, and local conditions (salt vs fresh, climate) take
precedence; corrections welcome via issues.

Sibling repos: [carstory-data](https://github.com/studioamart/garage-story-data) ·
[homestory-data](https://github.com/studioamart/home-story-data)

## Disclaimer

This dataset is provided for **general informational purposes only**. The
intervals, schedules, and cost figures are **typical-case estimates** — many are
derived from generic, rule-based heuristics rather than manufacturer or expert
data, and some descriptions are produced with the help of automated (AI) tools.

It is **not** professional, medical, veterinary, or manufacturer advice. Always
verify against your owner's manual or a qualified professional before acting. The data is provided "as is", without
warranty of any kind, and you use it at your own risk. Studio AM is not affiliated
with any manufacturer or brand referenced.

Full terms: https://studioam.art/terms

## Why the download URL still says `support-teamam`

`data/manifest.json` points at `https://support-teamam.github.io/...`. That host
is the endpoint the **already-shipped** app builds fetch from, and it is still
live. Renaming it silently breaks data downloads for every installed copy, so it
stays until a released app version points somewhere else. Everything
brand-facing here is Studio AM; this one string is plumbing.
