# CrossPad App Registry

The app catalog of the CrossPad SDK, and the tools built around it:

- **`registry.json`**: every published CrossPad app, rebuilt by CI from GitHub (see [Registry contract](#registry-contract)).
- **`crosspad_app_manager.py`**: CP Tools, the app manager (command line and full-screen menu). Each platform has a thin wrapper that downloads it from here: `tools/app_manager.py` in platform-idf, `scripts/app_manager.py` in crosspad-pc.
- **`install/`**: the one-line installer for Windows, macOS and Linux.
- **`template/`**: the app template that `idf.py app-new` and `cptools new` generate from.

## Documentation

The CrossPad SDK docs are at **https://crosspad.app/docs/**:

- [Start here](https://crosspad.app/docs/start-here/): toolchain, first build, first flash
- [Install and remove apps](https://crosspad.app/docs/how-to/install-apps/), [Create a new app](https://crosspad.app/docs/how-to/new-app/), [Publish an app](https://crosspad.app/docs/how-to/publish-app/)
- [App catalog](https://crosspad.app/docs/reference/app-catalog/), generated from `registry.json`
- [Command-line tools](https://crosspad.app/docs/reference/cli/): CP Tools commands and the `idf.py app-*` actions
- [App manager](https://crosspad.app/docs/subsystems/app-manager/): screens, workspace policy, feature flags
- [Troubleshooting → Apps](https://crosspad.app/docs/troubleshooting/#apps)

Not on the site yet: [docs/app-manager.md](docs/app-manager.md) (what an app follows, backups, feature flags, the device check, profiles, the PC and Arduino wrappers, VS Code buttons).

## Quickstart

The recommended setup is by hand, with [Start here](https://crosspad.app/docs/start-here/). The shortcut is one line that installs everything and opens CP Tools. It takes 15–30 minutes the first time; run it again any time and it repairs only what is missing.

**Windows** (PowerShell)
```powershell
powershell -ExecutionPolicy Bypass -c "irm https://raw.githubusercontent.com/CrossPad/crosspad-apps/main/install/install.ps1 | iex"
```

**macOS / Linux**
```bash
curl -fsSL https://raw.githubusercontent.com/CrossPad/crosspad-apps/main/install/install.sh | bash
```

Step by step, with screenshots: [install/README.md](install/README.md). Afterwards open **CP Tools** from the desktop shortcut (Windows) or type `cptools`.

## Latest Updates

<!-- LATEST_UPDATES_START -->
- **Arrange v0.47.0** — Arrange says when a song is not saved: the card does not take the changes, another card is in, or a song's scenes wait in memory -- and when they are on the card again. A song that does not open says why: it cannot be read, or this song's last changes are not on the card (opened once more, it opens without them). The open song picked in the list opens again when the card has another one of its name. A failed merge also names a clip that cannot be read. Requires core 2.69.
- **Arrange v0.46.2** — baking while you are away waits while you play: with a kit loaded it did not see the pads being hit.
- **Arrange v0.46.1** — SEQS follows a launch at once. Every change of what plays redrew all sixteen tiles and the keys, a quarter of a second a time while the pads launch sequences; now only the tiles that changed are redrawn.
- **Arrange v0.46.0** — says where in it the CrossPad is (crosspad-gui twin/place.h), so a computer that follows the CrossPad (CrossPad --follow) and comes late, or missed something, goes to the same page, tool and selection. Nothing changes on the CrossPad; needs crosspad-gui 2.26 and crosspad-core 2.65.
- **Arrange v0.45.0** — its lengths go through crosspad-gui's UI scale (CP_S / cp_unscale), so the PC simulator draws it at its window's own resolution (--hires); it fills an area larger than 320x200; nothing changes at 320x240. Requires gui 2.25.
- **Arrange v0.44.0** — Sequences (Steve's Sequences and Song planner): sixteen parts of the song on the pads -- SEQS grid in pad order (launch live on NOW/BEAT/BAR/END, hold A + press B copies, an empty pad makes one), EDIT (name, length, colour, pad, launch, then; DUP, CLEAR), the SONG planner (the order with repeats, a strip to scale, pads insert); Arrange shows one sequence at a time, its bars from 1, looped, with keys to the neighbours and SEQS while no block is picked (a picked block's MOVE/DUP/DEL/CLIP EDIT take the row, BACK gives it back); opened as Song it starts on SEQS (it replaces the Song app). Arrange opens on SEQS, keys OPEN · EDIT · Q · SONG; BACK goes Sequencer → lanes → SEQS → out, and out of SEQS stops what plays; Arrange left from the lanes for another app comes back to them; OPEN while sequences play live launches the one opened; the SEQS pads are buttons only (the song's notes no longer launch, copy or make sequences). ARM stops what plays and holds the screen, the pads and PLAY/REC/DUB until every track it is not on is frozen and the armed kit track's kit is in; the same freeze runs at once, by itself, whenever a track ARM is not on stops being frozen as it is (a sequence duplicated or copied, a block DUP'd, bars pasted, the tempo, a song opened, CLIP EDIT's ARM) -- no more waiting for 5 s of a board left alone -- and what played plays on after it; EDIT's LENGTH takes the loop with it. Needs core 2.58. Arrange (and Song) opens on the songs on the card: a song is its sequences, so it is picked first -- its SEQS next -- and BACK goes lanes, SEQS, songs, out; the song's name on the lanes is its settings (tempo, name, export, delete). The armed kit track's menu has Pad mix: the Pad Mixer on its kit, the song playing on, Back comes back to Arrange. Kit edit beside it: the Sampler's pad editor on that kit, the song playing on, BACK comes back to Arrange. Needs crosspad-sampler 0.28. On a Slice-kit track also Slicer edit: the Slicer on the kit's loop and cuts, KIT puts the recut kit on the track. Needs crosspad-slicer 0.8. The songs list scrolls to the last song on the card and back as one list (24 rows in memory, moved on by 12 at either end), no more More/Back pages. The song windows' lists scroll to the row the encoder is on (it went off the bottom of the list).
<!-- LATEST_UPDATES_END -->

## CrossPad Official

<!-- APP_TABLE_START -->
| App | Version | Description | Platforms | Requires | Repo |
|-----|---------|-------------|-----------|----------|------|
| **Acid** | 0.3.1 | CrossPad ACID: a synthesised 808-style drum machine and acid bass, each with its step sequencer on one clock; the one app of the acid firmware kit, and in the synth kit | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-acid](https://github.com/CrossPad/crosspad-acid) |
| **App Store** | 0.2.0 | Browse, install, and manage CrossPad apps from the registry | pc | core >=1.70.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-appstore](https://github.com/CrossPad/crosspad-appstore) |
| **Arrange** | 0.47.0 | Four audio tracks of bounced clips on a timeline | esp-idf, pc | core >=2.69.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-arrange](https://github.com/CrossPad/crosspad-arrange) |
| **Beat Flow** | 0.17.0 | Beat Flow: a beat in a few minutes on one loop, from what the studio's apps make -- a kit's drums, a take from the Recorder or a Slicer kit on the pads, an 808 and a Pitch Play instrument in one scale; eight sequences and a chain, overdub with undo, played by CrossPad Studio's engines, saved to BEATS by itself; the one app of the beatflow firmware kit | esp-idf | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-beatflow](https://github.com/CrossPad/crosspad-beatflow) |
| **Choir** | 0.5.0 | A small choir that sings under the fingers: hold a pad and voices sing it, press harder and the mouth opens from u to i; the bottom row is four chords whose parts walk to the nearest note, the rest solo voices in key; synthesised, no samples | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-choir](https://github.com/CrossPad/crosspad-choir) |
| **DAW Control** | 0.6.0 | DAW controller surface: pads play the DAW, the DAW lights the pads and fills the screen (FL Studio, Ableton Live, REAPER) | esp-idf, pc | core >=1.70.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-dawcontrol](https://github.com/CrossPad/crosspad-dawcontrol) |
| **DOOM** | 0.2.1 | DOOM (doomgeneric) on the pads, the encoder and the panel; the one app of the doom firmware kit | pc, esp-idf | core >=2.0.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-doom](https://github.com/CrossPad/crosspad-doom) |
| **Drift** | 0.3.1 | An ambient machine that plays itself; you only steer it: four drones, four melody instruments, four textures and four pulses on the pads, all in key, an XY surface for brightness and space, scenes, evolve, a sleep timer, mic seed and REC to the card; the one app of the drift firmware kit, and in the synth kit | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-drift](https://github.com/CrossPad/crosspad-drift) |
| **FX Pad** | 0.4.3 | The board as a performance multi-effect: line 1/2, line 3/4, the mics and the computer through thirty-two effects in two banks the pads hold, an XY surface for their parameters; the one app of the fxpad firmware kit | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-fxpad](https://github.com/CrossPad/crosspad-fxpad) |
| **Grain** | 0.3.1 | CrossPad GRAIN: a granular synth and Repeater over one sample (the card, a take from the inputs or the demo), with filter, crush, delay and reverb; the one app of the grain firmware kit | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-grain](https://github.com/CrossPad/crosspad-grain) |
| **Instructions** | 0.5.0 | Markdown-based instructions and help viewer | esp-idf, arduino, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-instructions](https://github.com/CrossPad/crosspad-instructions) |
| **Medusa** | 0.2.0 | A chord synth: one finger is a chord of the key, the upper pads change it, the knob walks its voicing; ten sounds, a bass, strum, harp and arpeggios; the chord is a medusa whose arms are its notes | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-medusa](https://github.com/CrossPad/crosspad-medusa) |
| **Mixer** | 0.26.0 | Audio mixer/router — dynamic IAudioNode channels, multi-output routing | pc, esp-idf | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-mixer](https://github.com/CrossPad/crosspad-mixer) |
| **Neon** | 0.1.0 | An arpeggio synth of the eighties: a pad is a chord and the chord runs; sixteen presets, sixteen patterns, eight moves to play it with, a bass and a drum machine; the notes drive in on a neon road | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-neon](https://github.com/CrossPad/crosspad-neon) |
| **Orbit** | 0.1.0 | A live loop station: four loops from the microphone, a line or the computer, a column of pads each; record, overdub, undo, play them backwards or in halves, and save the mix or the tracks | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-orbit](https://github.com/CrossPad/crosspad-orbit) |
| **Pad Mixer** | 0.5.0 | Sixteen faders, one per pad | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-pad-mixer](https://github.com/CrossPad/crosspad-pad-mixer) |
| **Piano** | 0.2.0 | Synth piano with parameter sliders, presets, octave control | pc | core >=1.70.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-piano](https://github.com/CrossPad/crosspad-piano) |
| **Piano Tiles** | 0.1.0 | Piano Tiles for the pads: tiles fall in four lanes, the pads show what comes, each tile plays the next note of a public-domain tune on a small piano synth; levels speed it up, best scores saved on the card; the one app of the pianotiles firmware kit | pc, esp-idf | core >=2.0.0,<3.0.0, gui >=2.0.0,<3.0.0 | [CrossPad/crosspad-pianotiles](https://github.com/CrossPad/crosspad-pianotiles) |
| **Pitch Play** | 0.17.1 | One sample or many, played chromatically on the pads and from a MIDI keyboard | esp-idf | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-pitchplay](https://github.com/CrossPad/crosspad-pitchplay) |
| **Pong** | 0.2.0 | Pong against the CPU over nine levels, or two players: encoder and pads as paddles, the pads light the court, square-wave effects; the one app of the pong firmware kit | pc, esp-idf | core >=2.0.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-pong](https://github.com/CrossPad/crosspad-pong) |
| **Recorder** | 0.12.1 | Record a sample from the mics, the line-in or the pads, and trim it to a loop | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-recorder](https://github.com/CrossPad/crosspad-recorder) |
| **REPS** | 0.2.1 | CrossPad REPS: finger-drumming lessons. 15 courses, 117 one-bar grooves that loop; every hit judged (PERFECT / GOOD / MISS / EXTRA), reps counted, AUTO tempo in practice and 1-3 stars for a scored run of four reps; a built-in drum kit, a daily goal and a streak; the one app of the reps firmware kit | pc, esp-idf | core >=2.46.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-reps](https://github.com/CrossPad/crosspad-reps) |
| **Sampler** | 0.31.1 | Sample player with 16 pads, waveform editing, kit management | esp-idf, arduino | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-sampler](https://github.com/CrossPad/crosspad-sampler) |
| **SDR** | 0.1.2 | The board's own Wi-Fi radio as a receiver (ESP-SDR): the 2.4 GHz band as a spectrum, a waterfall or an I/Q constellation on the panel, frequency, rate, gain, filter and averaging on the encoder; the one app of the sdr firmware kit | esp-idf, pc | core >=2.0.0,<3.0.0, gui >=2.0.0,<3.0.0 | [CrossPad/crosspad-sdr](https://github.com/CrossPad/crosspad-sdr) |
| **Sequencer** | 0.18.4 | Record, loop and erase scenes on the pads | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-pattern-seq](https://github.com/CrossPad/crosspad-pattern-seq) |
| **Serial Monitor** | 0.2.1 | UART serial monitor with baud rate selection, auto-scroll, clear | pc | core >=1.70.0,<3.0.0, gui >=2.25.0,<3.0.0 | [CrossPad/crosspad-serial-monitor](https://github.com/CrossPad/crosspad-serial-monitor) |
| **Slicer** | 0.10.0 | Chop a loop into slices -- by its hits, into equal parts, or live on the pads -- and save it as a kit | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-slicer](https://github.com/CrossPad/crosspad-slicer) |
| **Song** | 0.3.1 | Arrange scenes on a timeline | esp-idf, pc | core >=1.70.0,<3.0.0, gui >=1.28.0,<3.0.0 | [CrossPad/crosspad-song](https://github.com/CrossPad/crosspad-song) |
| **Synthesizer** | 0.1.0 | Polyphonic synth with 3 oscillators, ADSR, filter, effects | arduino | core >=0.3.0, gui >=0.2.0 | [CrossPad/crosspad-synthesizer](https://github.com/CrossPad/crosspad-synthesizer) |
| **Wire** | 0.6.0 | Sixteen physically modelled strings: a hit strikes one, leaning on the pad bows it, and the strings in tune with it ring along; four materials, six tunings, strum across the screen; in the synth firmware kit | esp-idf, pc | core >=2.65.0,<3.0.0, gui >=2.26.0,<3.0.0 | [CrossPad/crosspad-wire](https://github.com/CrossPad/crosspad-wire) |

*30 official app(s)*
<!-- APP_TABLE_END -->

## Top 10 Community Apps

<!-- COMMUNITY_TOP_START -->
*No community apps yet — [add yours!](external-apps.json)*
<!-- COMMUNITY_TOP_END -->


## Registry contract

How an app gets into the catalog (walkthrough: [Publish an app](https://crosspad.app/docs/how-to/publish-app/)):

1. Its repo has a `crosspad-app.json` at the root. A repo without a readable one is skipped.
2. **CrossPad org repo:** it has the GitHub topic `crosspad-app`. **Any other repo:** it is public and listed in [`external-apps.json`](external-apps.json), added by pull request. CP Tools opens that pull request for you: Developer tools → **Submit an app to the catalog**.
3. The next registry build lists it (see below).

### `crosspad-app.json`

```json
{
  "id": "my-app",
  "name": "My App",
  "version": "0.1.0",
  "description": "What it does",
  "platforms": ["esp-idf", "pc"],
  "category": "music",
  "icon": "my-icon.png",
  "component_path": "components/crosspad-my-app",
  "requires": { "crosspad-core": ">=0.3.0", "crosspad-gui": ">=0.2.0" },
  "changelog": ["0.1.0: Initial release"]
}
```

| Field | | Meaning |
|---|---|---|
| `id` | required | The app's key in the catalog (`idf.py app-install --app <id>`). Without it the build uses the repo name minus `crosspad-` |
| `name`, `description` | required | Shown in CP Tools and the catalog |
| `version` | required | Semver `x.y.z` |
| `platforms` | required | Any of `esp-idf`, `pc`, `arduino` |
| `category` | | `music`, `audio`, `tools` or `other` (what `new --category` offers) |
| `icon` | | Icon file name |
| `component_path` | | Where the app goes in an ESP-IDF project |
| `requires` | | Minimum `crosspad-core` / `crosspad-gui` versions (a list means any version) |
| `screenshot` | | A path in the repo or a URL; CP Tools opens it from the app's page |
| `changelog` | | `"x.y.z: what changed"` entries; they feed Latest Updates above and are not copied into `registry.json` |

"Required" is what CP Tools checks before it submits an app; the template fills all five.

### `external-apps.json`

One entry per repo in `repos`. Only `repo` is needed; `url` defaults to `https://github.com/<repo>.git` and `branch` to the repo's default branch.

```json
{ "repo": "you/crosspad-my-app", "url": "https://github.com/you/crosspad-my-app.git", "branch": "main" }
```

A pull request that adds an entry is merged when the repo is public and outside the CrossPad org (org repos use the topic), its `crosspad-app.json` has the required fields and a semver version, and its `id` is not already in the catalog: the catalog is keyed by `id`, and a later entry replaces an earlier one without a warning.

### How the registry is built

[`build-registry.yml`](.github/workflows/build-registry.yml) runs [`build_registry.py`](build_registry.py) every 6 hours, when an app repo's release workflow sends `app-released`, on a push to `main` that changes `build_registry.py` or `external-apps.json`, and by hand (`workflow_dispatch`). It:

1. finds the CrossPad org repos with the `crosspad-app` topic and adds the repos in `external-apps.json`;
2. reads each repo's `crosspad-app.json` from its default branch (or the `branch` given);
3. writes `registry.json` (`{"version": 1, "apps": {"<id>": {name, version, description, repo, component_path, icon, category, platforms, requires, screenshot}}}`), the three generated blocks of this README and [`COMMUNITY_APPS.md`](COMMUNITY_APPS.md), and commits them as `chore: update registry.json [automated]`.

[`diff_registry.py`](diff_registry.py) compares the old and new registry and writes the new apps, new platforms and version changes as workflow outputs. Clients read `registry.json` from `main` over plain HTTPS (no GitHub account) and keep a copy in `app-registry.json` in the project for an hour.

Do not edit between the `<!-- …_START -->` and `<!-- …_END -->` markers: the build rewrites them.

## License

GPL-3.0-or-later — see [LICENSE](LICENSE).
