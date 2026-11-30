# Suju

Suju (Sūjū, model SJ-01) is a resonator plugin for macOS, VST3 and AU, by sunshower audio. It runs your audio through 24 band-pass resonators in parallel, tuned by one of eight machines. Four knobs (Pitch, Ring, Wild, Mix), three side keys (Prev, Next, Sleep) and an LCD with a pixel fox. Eat listens to a sound and turns its spectrum into a ninth machine in the pocket slot; Merge combines two machines into it; Dance steps the partials through a cellular automaton in time with the host. Version 1.0.0, universal (Apple silicon and Intel), macOS 12.0 or later.

**Get it:** GUMROAD_URL

<img src="images/editor-2x.png" width="640" alt="The Suju editor: the LCD shows A3, HARMONIC, the fox and the partial bars, above the Pitch, Ring, Wild and Mix knobs">

The pocket slot after Eat or Merge: the LCD reads POCKET and the fox has a full belly.

<img src="images/slot-look.png" width="320" alt="The LCD with the pocket slot selected: A3, POCKET, the pocket fox and the partial bars">

## Machines

Each machine sets the 24 partials' frequency ratios, gains and decays.

| Machine | Partial ratios |
|---|---|
| Harmonic | n: the harmonic series |
| Bell | n^1.12: stretched harmonics |
| Drum | the 24 lowest circular-membrane modes (Bessel function zeros) |
| Squish | n^0.6: compressed harmonics |
| Golden | powers of the golden ratio, three steps per power |
| Prime | the first 24 primes, halved |
| Zeta | the first 24 nontrivial Riemann zeta zeros, divided by the first |
| Rise | partials a third of an octave apart that glide up and wrap, under a Hann window |

## CPU

Target: under 1% of one core per instance at 48 kHz / 512 samples on an M1, DSP and UI together.

Last benchmark: 2026-11-12, an M4 Max (not an M1), three runs. DSP is the full chain on 10 s of stereo noise, per machine, as a share of real time on one core. UI is the editor at 15 fps, as a share of one core.

| Measurement | Result |
|---|---|
| DSP, default settings | 0.386–0.422% |
| DSP, Wild at 100% | 0.463–0.498% |
| UI, steady state, 1× | 0.044–0.046% |
| UI, steady state, 2× | 0.059–0.060% |
| UI, first paint | 30–32 ms to construct, then 9.4 ms at 1× or 1.9–2.0 ms at 2× |
| LCD, full repaint (worst case) | 0.100 ms per frame |

## How it's built

- Native C++20 with JUCE 8, CMake. No web view.
- 24 band-pass resonators in parallel, double-precision filter state, each tuned to decay in its exact T60. A compressor and soft clip work on the wet path only, so the dry signal is never processed: Mix 0 and Sleep return the input bit for bit.
- Wet loudness calibrated offline (BS.1770-4) across every machine and five Ring settings.
- Nothing allocates, locks or logs on the audio thread. The LCD repaints only what changed, at 15 fps or less, and stops when hidden.
- Unit tests for the DSP (stability, null tests, held sines), the machines, Eat and Merge, and the UI (the foxes and partial bars checked against the Figma cards cell by cell), plus a CPU benchmark.
- Every build passes pluginval at strictness 10 on the VST3 and AU, and auval.
- Signed with a Developer ID and notarised by Apple.
- Designed in Figma; the plugin's colours and sizes come from design tokens. VoiceOver reads every control, and Tab moves through them.

More: [design notes](docs/design-notes.md).
