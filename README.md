# Singapore trip planner — a working experiment

A single self-contained HTML page. Pick your dates, the kind of trip you
want, and the experiences you would book first — the page builds a day-by-day
itinerary around those fixed points and tells you why each stop is there.

**Open it:** https://gvsgautam.github.io/singapore-trip/

## What it is testing

The usual trip planner hands you a list of places and leaves the hard part to
you. This one commits: it decides the order, the timings and the travel, and
shows its reasoning.

The hypothesis is **anchor-first scheduling** — book the time-constrained
things first and fill around them. Garden Rhapsody runs at 7.45pm and 8.45pm;
CapitaSpring's rooftop needs a slot before 10.30am booked fourteen days
ahead. Those are the fixtures a real trip is built around, so the planner
places them first and arranges everything else to fit.

## Things to try

- Switch **relaxed / balanced / packed** — the whole plan and the maps redraw
- Set a **hotel** — every day then starts and ends there
- Pick conflicting must-haves and watch what it drops, and what it says

## Feedback welcome

Does the day it builds look like a day you would actually want? That is the
only question that matters here.

75 places, each with opening hours, a dwell time and a nearest MRT station.
