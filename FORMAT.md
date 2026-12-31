# MUSIC.md · Format 0.1

A study is one UTF-8 Markdown document named `MUSIC.md`. The YAML header identifies the study and the passage under discussion. The prose tells a musician how to use it.

[Template](MUSIC.md) · [Finished study](examples/kuwo/MUSIC.md) · [Draft study](examples/room-trio/MUSIC.md)

## Header

```yaml
---
audio_style: '0.1'
kind: music
state: draft
name: The part I keep humming
source:
  file: rehearsal-a
  layer: full-mix
  span_s: [12.5, 28.5]
---
```

| Field | Meaning |
|---|---|
| `audio_style` | Quoted version string. Use `'0.1'` for this format. |
| `kind` | Set to `music`. |
| `state` | Use `draft` while testing. Use `ready` when someone has listened, filled in the findings and can hand the directions to another musician. |
| `name` | A short title a person can recognize later. |
| `source.file` | A reference alias, relative filename or `null` for an idea with no recorded source. |
| `source.layer` | Which source you could inspect, such as `full-mix`, `music-only`, `project` or `unknown`. |
| `source.span_s` | A pair of seconds on the source clock, including the start and excluding the end. Use `null` for the whole source or an unselected span and explain which in the body. |

Keep those fields in a portable study. Optional `source` details include `sample_rate`, `channels`, `sha256` and `access`. Use `measured` for observations and `style` for choices another musician can reuse. Give numbers units, for example `starting_tempo_bpm`. A missing value can stay `null`. A reader can skip unfamiliar fields and still use the prose.

A study of several pieces can put its main example in the header and label other examples in *Evidence*. Count alternate saves carefully before making claims about frequency.

## Body

Start with one sentence about the experience you want someone to have. Use the following headings so a collaborator can find the part they need. A sentence under each can be enough.

| Heading | What it should answer |
|---|---|
| Keep | What should happen, under which condition, and what should the listener notice? |
| Change | What can be replaced or cut? |
| Pulse and phrasing | Where are the pulse, accents, breath and exceptions? Can the beat be counted two ways? |
| Musical language | How do contour, register, harmony and repetition set up a return? |
| Players and space | Who carries the phrase? How close, wide, sharp or sustained is each role? |
| Arc | What changes over time? Give bars or times and identify the clock. |
| Evidence | What did someone hear, measure, infer or decide? |
| New brief | How could a new piece use those decisions with fresh material? |
| Checks | Which listening test, measurement or substitution would challenge the rule? What happened? |

Optional `## Recipe` sections may document a renderer with a named profile and a fenced YAML block. Describe the renderer and units. The format has no built-in playback engine.

## Evidence vocabulary

| Label | Use it for | Example |
|---|---|---|
| **Heard** | An observation made by ear | The pickup sounds late against the claps. |
| **Measured** | A value computed from material you inspected | The two attacks are 625 ms apart. |
| **Source** | A verified event or setting in the project | Two clips start on the same bar. |
| **Estimate** | An interpretation with alternatives | The pulse might be 96 BPM or a subdivision at half that tempo. |
| **Choice** | A direction for the next piece | Leave one beat unfilled before the return. |
| **Unknown** | Something the available source cannot establish | The master alone does not identify the compressor. |

A volume dip in a recording is something you can hear. Calling it a particular automation curve takes more evidence. A producer can still choose to draw that curve in the next session.

## Timing and revisions

- Label the original clock and the new arrangement separately. The header example covers 16 seconds. An event 2 seconds into that excerpt is at 14.5 seconds in the source.
- State the meter and counting convention before converting bars to seconds. In 4/4 at 120 quarter-note beats per minute, eight bars last 16 seconds.
- When the pulse is free, use timestamps or cue words. Leave intentional silence visible.
- Keep contradictory examples. Narrow the condition of a rule when it fails. A new performance can change a choice without changing what happened in the source.
- Treat the current brief as the goal. If it conflicts with a saved rule, name the trade-off and keep a note of the decision.
