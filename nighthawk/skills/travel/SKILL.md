---
name: travel
description: Plan or update a trip in Archive, including layovers, mapped stops, bookings and transport.
license: Apache-2.0
---

# What comes next on the trip?

Use [Archive authoring](../authoring/SKILL.md). Start with existing
bookings and itinerary rows. Keep local dates, time zones, confirmation status
and currencies. Distinguish researched options from reservations.

- For one destination, embed its map. For ordered stops, prefer a `route`.
  Use a ready image File as the overview; if missing, make a clearly labelled
  schematic using [visuals](../authoring/reference/visuals.md).
  Position normalized pins on that image. Set `place` to a verified venue,
  branch and city for the interactive map; `transit` describes the transfer.
  Keep booking codes out of map queries. Check ambiguous matches against the
  itinerary. Never infer travel time from pin spacing.
- For several days use a `plan` with a `register` linking daily routes.
  Keep an existing `collection` for a guide. Link booking Files and filtered
  itinerary views; group spending by currency. Compare options only when
  there's a choice to make.
- For a layover, work backwards from check-in with transfer and queue buffers.
  Identify the first optional stop to drop. Use verified schedules when
  available; mark estimates. Check midnight rollover and RFC3339 offsets.

On rescheduling, reconcile the itinerary and affected pins by ID: routes
aren't live table views. Verify order, adjacent connections and the return
deadline. Check map selection and directions separately from Canvas preview.
