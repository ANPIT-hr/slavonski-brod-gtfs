# Slavonski Brod GTFS Feed

GTFS (General Transit Feed Specification) feed for the city bus network of **Slavonski Brod**, operated by **Terzić-bus d.o.o.**

This repository is the source of truth for the feed. Each release publishes a single `slavonski-brod-gtfs.zip` to GitHub Releases at a stable URL that Google Maps polls automatically:

```
https://github.com/ANPIT-hr/slavonski-brod-gtfs/releases/latest/download/slavonski-brod-gtfs.zip
```

The `latest/download/` URL never changes across versions — every new release replaces the file Google fetches.

---

## Status: alpha

The feed validates cleanly (0 errors) with the official MobilityData GTFS Validator and is being tested with Google. Remaining known gaps — stop-coordinate field verification, L0 route geometry, the L4 short-pattern simplification — are tracked internally.

---

## Repository layout

The GTFS files are built from the operator's PDF timetables via hand-checked transcriptions; those working materials and internal docs are kept out of this public repository.

```
.
├── README.md                   ← this file
├── .gitignore
│
├── gtfs/                       ← the GTFS source files (CSV, .txt extension)
│   ├── agency.txt
│   ├── feed_info.txt
│   ├── calendar.txt
│   ├── calendar_dates.txt
│   ├── routes.txt
│   ├── stops.txt
│   ├── trips.txt
│   ├── stop_times.txt
│   └── shapes.txt              ← hand-traced route geometry (primary path + branch spurs)
│
├── scripts/
│   ├── build_feed.py           ← builds dist/slavonski-brod-gtfs.zip (composes per-trip shapes)
│   └── validate.sh             ← runs the MobilityData GTFS validator
│
├── web/                        ← interactive map viewer, timetable & trip planner
│
└── dist/                       ← build output, gitignored
    └── slavonski-brod-gtfs.zip ← regenerated each release, attached to GitHub Releases
```

`gtfs/shapes.txt` holds the hand-traced geometry the map editor saves: one primary
polyline per route plus detached branch spurs. The build script composes one
continuous GTFS shape per trip pattern from those pieces — the composed shapes and
the `shape_id` column on `trips.txt` exist only inside the released zip.

The published `slavonski-brod-gtfs.zip` is **not committed** — it's a build artifact, regenerated on each release and uploaded to GitHub Releases.

---

## Quick start

```bash
# Build the feed bundle (composes per-trip shapes, strips internal markers)
python3 scripts/build_feed.py

# Validate (requires Java 11+)
scripts/validate.sh dist/slavonski-brod-gtfs.zip
```

---

Source: timetables published at slavonski-brod.hr (January 2024 edition).

## Usage stats

`.github/workflows/download-stats.yml` runs daily (03:00 UTC) and appends the cumulative download count of every release asset to `stats/downloads.csv`. Daily downloads = difference between consecutive days. Manual run: `gh workflow run download-stats.yml`. Live check: `gh api repos/ANPIT-hr/slavonski-brod-gtfs/releases --jq '.[] | [.tag_name, .assets[0].download_count]'`.

Note: counts measure feed fetches by consumers (Google, Apple, validators, us), not end users. Viewing a route in Google Maps does not download the feed.
