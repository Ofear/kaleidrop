# Music

Two tracks are wired in. To swap or add, drop `.ogg`/`.mp3` files here and edit
`manifest.json`:

```json
{ "crossfadeSeconds": 1.8,
  "tracks": [
    { "file": "track-01.ogg", "bpm": 120.0, "offset": 0.0435, "fromLevel": 0 },
    { "file": "track-02.ogg", "bpm": 122.0, "offset": 0.0232, "fromLevel": 2 }
  ] }
```

- `bpm` is **per track** and drives the visual pulse. Get it wrong and the screen
  pulses off the beat.
- `offset` is the time in seconds to the track's first downbeat, so the pulse
  locks to the music rather than to the start of the file.
- `fromLevel` is the zero-based level this track takes over at. The track with
  the highest `fromLevel` at or below the current level wins, so gaps are fine.
- Empty `tracks` falls back to the built-in synth, which layers by level.

**Prefer .ogg (Vorbis).** MP3 decoders insert encoder delay, so an MP3 loop is
never quite seamless. Vorbis loops clean.

Loudness-match your tracks before shipping them, or the crossfade jumps. The two
here were normalised to −9 LUFS with a −1 dBTP ceiling.
