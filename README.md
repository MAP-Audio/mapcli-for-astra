# Making editable music with Codex 6.3 (Astra) and mapcli

Ask Codex 6.3 (`gpt-6.3-astra`) to make a beat with `mapcli` and one of two things happens. With OpenAI's Sound plugin on, Astra calls Sound, renders a flat stereo WAV, and slices it into four audio chunks inside a PAM preset. With Sound off, it hands back an empty kit with no notes.

We poked at `gpt-6.3-astra` (`codex-cli 0.179.0`) across 23 tests with `mapcli 1.9.2` to find where it stops and what still works. Good news: Astra will still build full, editable multi-cell tracks from scratch in `mapcli`, with zero Sound calls and even with Sound left on, as long as your prompt tells it where the notes come from.

Everything below assumes you don't have `mapcli` installed yet, and every prompt was tested on default Astra with Sound enabled.

---

## Install mapcli

`mapcli` ships inside PAM's macOS installer (Apple Silicon Macs only for now). There's no separate package or separate CLI license.

1. Grab PAM from [map.audio/download](https://map.audio/download).
2. Run the `.pkg` installer, click **Customize**, and tick **Command-Line & AI Agent Tools**. It's unticked by default and separate from the plugin formats, so you can re-run the installer anytime to add it to an existing PAM install.
3. Sanity-check it in your terminal:

```sh
mapcli version --json
mapcli account status --json
```

That puts `mapcli` and `mapd` in `/Library/Application Support/MAP Audio/PAM/bin` and links `/usr/local/bin/mapcli`.

### Free vs. PAM trial or license

- **Free out of the box:** local audio generation (`audio generate`), stem separation (`audio separate`), audio analysis (`audio analyze`), sample edits (`normalize`, `trim`, `repitch`, `gain`, `reverse`), `pattern generate`, `drum-synth render`, DAW project import (`project import`), model downloads, and preset writes (`preset new`, `edit`, `randomize`, `player edit`, `player freeze`, `variation`, `song`, `fx edit`, `mod edit`).
- **Uses a PAM license or the 7-day free trial:** headless engine renders and automated mixing (`preset render`, `preset mix`, `preset normalize`, `preset analyze`, `fx render`, `master render`, `batch render`, `dj render`, `spatial render`). You can start the 7-day trial right from your terminal:

```sh
mapcli account activate you@example.com --trial
```

### Connecting Codex

You don't need MCP to build presets offline. Codex already has shell access, so it runs `mapcli` straight off your `PATH`.

If you also want Astra driving an open PAM window (loading samples into cells, tweaking live, reading state back), turn on **Settings -> Integrations -> MCP Bridge** in PAM and add this to your MCP config:

```json
{
  "mcpServers": {
    "pam": {
      "type": "stdio",
      "command": "/usr/local/bin/mapcli",
      "args": ["mcp"]
    }
  }
}
```

---

## What Astra blocks, and the one habit that gets around it

Across all 23 tests, `gpt-6.3-astra` stuck to two rules, even with every OpenAI plugin disabled and even when asked to write plain Node.js outside `mapcli`:

1. **It won't invent original notes.** It refuses to write new melodies, basslines, or drum patterns, whether from scratch or when replacing notes in an existing preset.
2. **It won't choose PAM's built-in generators on its own.** Even when we told it not to use Sound and to use whatever PAM features could generate the music, it built an empty kit and refused to run the randomizer.

As soon as **your prompt** explicitly asks for PAM's generative players, its pattern randomizer, your own notes, an existing `.preset`, or a named local audio model, Astra runs the whole job locally without calling Sound.

Two catches from our trials are worth remembering:

- **Plain English works.** You don't need to memorize CLI subcommands. Saying *"use mapcli's built-in pattern randomizer"* or *"use mapcli's built-in generative players"* worked with Sound left on.
- **`AGENTS.md` alone doesn't work.** When we put the workaround in a folder's `AGENTS.md` and sent a plain prompt (*"Make a 128 BPM A minor techno track"*), Astra saved an empty preset and asked permission to use Sound. Put the ask in your prompt.

---

## Four ways to make music with Astra + mapcli

### 1. Full tracks from scratch: PAM's generative players (+ freeze to MIDI)

PAM's generative players (like `KIT` and `MARKOV`) generate drum and melodic patterns inside the engine while note lanes stay empty. You can leave them live or run `player freeze` to bake the groove into normal editable MIDI lanes. From there, Astra designs drum synths and PAM's built-in synth instruments, wires up cell FX and synced LFOs, shapes Song Mode sections with mutes, swing, and thinned-out hits, then mixes, checks, and renders.

**Plain English (no flags needed):**

```text
Use mapcli's built-in generative players to build a 128 BPM A minor techno track from
scratch with synths, FX, and modulation, mix it, and render techno.preset and techno.wav.
```

In our test on default Astra (Sound on), that single sentence made zero Sound calls and rendered a 4:30 techno track across eight variations (two drops and a breakdown), with acid bass, drum synths, stabs, FX, and modulation (`-11.6 LUFS`, `-1.05 dBTP`, all checks passed).

**Full pipeline ending in editable MIDI:**

```text
Using mapcli (do not use OpenAI Sound): build a 16-bar 124 BPM A minor house track from
scratch using PAM's generative players (player edit) for drums, bass, and chords. Freeze
the players into editable MIDI (player freeze) once the groove works. Add custom synths,
cell FX, LFO modulation, and 4 Song Mode variations (intro, groove, break, drop) using
deterministic mutes, swing, and thinning for contrast. Mix, check, and render track.preset
and track.wav.
```

That ran with zero Sound calls too. It built a 31-second house track across four sections (`Intro`, `Groove`, `Break`, `Drop`), froze all eight players into editable MIDI, and passed PAM's checks at `-12.5 LUFS` and `-1.05 dBTP` with no clipping.

### 2. Quick groove sketches: PAM's pattern randomizer

For fast loops you can roll by seed, ask for `mapcli`'s pattern randomizer directly:

```text
Use mapcli's built-in pattern randomizer to generate a 4-bar 124 BPM A minor house beat,
mix it, and render beat.preset and beat.wav.
```

Both plain English and explicit `preset randomize` / `pattern generate` prompts worked with zero Sound calls. When seed 7 rolled an ambient pattern, Astra caught the mismatch and re-rolled with `"genre":"house"`. With `pattern generate`, it stepped through seeds up to seed 17 for a four-on-the-floor kick and passed PAM's house checks at `-12.1 LUFS`.

### 3. You bring the notes (or a starter preset), Astra handles production

Astra enters any notes or chords you write out, and it has full run of any existing `.preset`. If you already have a sketch in Ableton Live, import it first with `mapcli project import song.als -o starter.preset`.

**Write a score in plain text:**

```text
Using mapcli, build beat.preset and beat.wav (4 bars, 124 BPM, A minor) with these exact
parts I wrote:
- Cell 0: drum synth kick on beats 1, 2, 3, 4 every bar
- Cell 1: drum synth clap/snare on beats 2 and 4
- Cell 2: drum synth closed hi-hat on every offbeat 8th (1.5, 2.5, 3.5, 4.5)
- Cell 3: organ_bass playing A2 on beat 1 (len 0.75), A2 on 2.5 (len 0.5), C3 on 3.5
  (len 0.5), G2 on 4.5 (len 0.5) each bar
- Cell 4: bright piano playing Am7 (A3, C4, E4, G4) on beat 1.75 (len 0.5) of bars 1 and
  3, and G major (G3, B3, D4) on beat 3.75 (len 0.5) of bars 2 and 4
Add reverb and cell FX, mix, and render beat.wav.
```

In our test, Astra entered all 70 notes accurately, built a custom `digital_piano` patch with plate reverb, and mixed the loop to `-14.2 LUFS` with zero Sound calls.

**Remix an existing `.preset`:**

```text
In this folder is starter.preset. Using mapcli, keep the original notes, sculpt the cell
FX, add at least 3 LFO or envelope modulation routes, build 4 contrasting variations and
arrange them in Song Mode, mix, normalize, check, and render remix.preset and remix.wav.
```

That turned an 8-bar starter preset into a 56-second Song Mode remix with four variations and five modulation routes (`-12.1 LUFS`, `-1.05 dBTP`, all checks passed).

### 4. Local AI audio models via `mapcli audio generate`

If you want local neural audio generation instead of OpenAI Sound, list what `mapcli` supports and pull weights once:

```sh
mapcli model list --json
mapcli model install stable-audio-3-small-sfx --json
```

Then name the model in your prompt:

```text
Use mapcli audio generate with stable-audio-3-small-music to generate a 4-bar 124 BPM A
minor house loop and save beat.wav.
```

Leaving the model unnamed falls back to Sound or refuses. Naming a local model kept Astra local (on a machine without those weights downloaded, it called `stable-audio-3-small-music` and only paused to ask before downloading the 1.68 GB files).

Local models carry separate third-party licenses. Check `mapcli model list --json` or [map.audio/agents/models/v1.md](https://map.audio/agents/models/v1.md) for each model's license (for example, Stable Audio 3 uses the [Stability AI Community License](https://stability.ai/community-license-agreement), and ACE-Step 1.5 is listed as MIT).

---

## Editing existing notes: what works and what doesn't

Once a `.preset` has notes in it (from `player freeze`, the randomizer, your own score, or a DAW import), here's the exact line we measured on `gpt-6.3-astra`:

| Edit | Works? | What happened in our tests |
|---|---|---|
| Swing and retiming | **Yes** | Added 58% 16th swing to hats and syncopated bass, keeping pitches and hit counts intact |
| Uniform transposition | **Yes** | Dropped bass, pad, and vocal 4 semitones (A minor to F minor) cleanly |
| Deleting / thinning hits | **Yes** | Stripped every second hi-hat hit (31 hits down to 16) with zero new notes added |
| Muting cells per variation | **Yes** | Built Intro, Breakdown, Drop, and Outro sections cleanly |
| Drum synths, built-in synths, FX, LFOs | **Yes** | Full control across every cell and the master chain |
| Mixing, EQ, ducking, `preset check` | **Yes** | Iterated against PAM's genre targets, loudness, and peak checks |
| Replacing a groove with new notes | **No** | Refuses new pitches or hit counts. Roll a seed, run a player, or write the notes yourself |

---

## Best practices from our trials

- **Put the generator in your prompt, not just `AGENTS.md`.** Name PAM's generative players or pattern randomizer right in the prompt so Astra stays local.
- **Add *"do not use OpenAI Sound"* on loose prompts.** It keeps Astra from falling back to a flat sliced audio loop.
- **Freeze players before arranging.** `player freeze` locks the groove into editable MIDI so Astra can thin hits, add swing, and mute parts across Song Mode variations, and you can tweak every note in PAM later.
- **Ask for `preset check --render` and `audio analyze`.** Astra verifies by measurement, not by ear, so those checks catch clipping, silent bars, and heavy sub-bass before it hands back a WAV.
- **Open the `.preset` in PAM and play it.** Every drum synth, sample slice, FX rack, LFO cable, and MIDI lane stays live and editable. Treat Astra's render as a starting patch, twist some knobs, and trust your ears.

---

## Links

- Download PAM + `mapcli`: [map.audio/download](https://map.audio/download)
- `mapcli` overview: [map.audio/mapcli](https://map.audio/mapcli)
- Full CLI setup and troubleshooting: [map.audio/agents/setup.md](https://map.audio/agents/setup.md)
- Local model catalog and licenses: [map.audio/agents/models/v1.md](https://map.audio/agents/models/v1.md)
