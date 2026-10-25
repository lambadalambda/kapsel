# Stable subtitle track ids in the video detail

## Summary

The video detail lists subtitle tracks without an id. A client that saves a choice (the kallisti-tv bot: "burn in subtitle 1") can only use the track's place in the list, and that place moves when a track is added later (the automatic "-orig" track comes in a second pass) or a file goes missing.

## Requirements

- Each entry in `subtitles` of `GET /api/videos/{id}` has `id`: the `subtitles` row id (stable: re-downloads update the row in place).

## Acceptance Criteria

- The detail test checks that a track's `id` is its row id.
