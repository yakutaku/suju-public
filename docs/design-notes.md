# Suju design notes

A summary of the main product, sound and interface decisions behind Suju 1.0.0, and the places where Suju departs from the sunshower audio design rules.

## Identity and formats

- VST3 and AU, universal (arm64 and x86_64), macOS 12.0 or later.
- The AU is an effect, not a music effect: there's no MIDI in v1, and music-effect AUs load awkwardly in Logic.
- The name hosts see is plain ASCII, "Suju", so it's easy to find in a DAW's browser. The macron (Sūjū) appears only in the artwork.

## Controls

- **Pitch:** semitones from C1 to C7, default A3, shown as note names.
- **Ring:** 0.05 to 10 s on a log scale, default 1 s.
- **Wild:** 0–100%, default 0. Three behaviours, weighted per machine: Bend raises a partial's pitch when the input drives it hard; Smear delays the input to each partial a little more than the last; Feed, above about two thirds of the knob, feeds the output back into the input.
- **Mix:** 0–100%, equal power, default 50%.
- **Machine:** eight, in a fixed order. Prev and Next wrap at the ends, so a press never does nothing.
- **Sleep** is the host's bypass, with a crossfade so it doesn't click.
- **Dance:** an on/off toggle. The 24 partials are the cells of an elementary cellular automaton (Rule 90 for now), one generation per sixteenth note, locked to the host's song position so the same passage always plays the same pattern.
- Every parameter glides over 20 ms.

## Sound

- Each resonator peaks at 0 dB. Its damping is solved from the exact decay time, because the textbook Q formula let partials near 12 kHz ring about 36% too long.
- Filter state is double precision, since Q passes 40,000 at long Ring times.
- Partials fade out between 12 and 16 kHz; silent ones are skipped.
- The order is: resonators, then a compressor and soft clip on the wet path only, then the Mix. The dry signal is never processed, so Mix 0 and Sleep return the input bit for bit.
- **Loudness:** wet level was calibrated offline (BS.1770-4) on pink noise and a drum loop at five Ring settings, so switching machines or Ring keeps the level roughly steady. One curve can't hold every source within 1 dB (the worst case is 3.6 dB, because long rings fill the gaps between drum hits); that residual was accepted rather than adding parameters.
- **Listening changes:** Prime and Squish sounded piercing, so their upper partials were made quieter and shorter. The wet path sits 3 dB lower after listening on real music.
- Drum's and Zeta's ratios come from committed generator scripts (Bessel zeros, Riemann zeta zeros), not typed in or computed at startup.

## The pocket slot

- **Eat:** hold the Eat icon while audio plays (or press it from the keyboard or VoiceOver for a fixed 2 s). Suju averages the spectrum, picks up to 24 peaks between 40 Hz and 12 kHz, and makes a ninth machine from them.
- **Merge** pools the current machine with the previous one, fuses partials within 30 cents of each other, and keeps the 24 strongest.
- After a Merge or a successful Eat the slot plays straight away, so the result is heard at once.
- The slot is plugin state, not a ninth choice in the host's Machine list: hosts can't automate it, and choosing a machine leaves it.
- When the slot plays, the LCD reads POCKET and shows a fox with a full belly. Beta feedback said Eat looked like it reset the plugin, because the slot used to look like Harmonic's screen.
- When Eat finds too little to work with, the LCD shows HUNGRY for a second, so Eat never silently does nothing.

## The LCD

- An 80 × 54 cell screen drawn in code from the Figma design, with a 3 × 5 pixel font.
- Each machine has its own fox, made by one transform of a single sprite: Bell drops columns, Drum and Squish stretch, Golden leans, Rise scrolls, and so on. Changing machine plays a short morph. Every fox fits inside the screen, never clipped.
- The partial bars are staggered on two rows so neighbours never share a column, placed on a log frequency scale so every machine spans the width.
- With Sleep on, the fox closes its eyes, Zs appear and every bar rests.
- Hovering or focusing a screen icon shows its name on the LCD.
- With Reduce Motion on, the fox doesn't morph or scroll.

## Performance

- The goal is under 1% of one core per instance at 48 kHz / 512 samples on an M1, DSP and UI together.
- The shell is composed once per display scale and then copied; only the LCD, the knob being turned and the controls whose state changed repaint, at 15 fps or less.
- Wild's cost was cut by about a quarter without changing a single output sample (null-tested on both architectures).
- The release binaries link no frameworks Suju doesn't use (no WebKit).

## Accessibility and input

- VoiceOver reads every control with a name, role and value: Prev, Next, Eat and Merge as buttons; Sleep and Dance as toggles; Pitch, Ring, Wild and Mix as sliders with units.
- VoiceOver announces Eat's and Merge's results, which otherwise only the LCD shows.
- One click in the window gives Suju keyboard focus; Tab then moves through the controls in reading order. Focus rings show only when focus came from the keyboard.
- Knobs: vertical drag, Shift for fine drag, the scroll wheel, arrow keys, double-click to reset.
- Some hosts don't reliably give plugin windows keyboard focus; Suju doesn't work around the host.

## Where Suju departs from the family design rules

Each exception was approved for Suju, with its reason.

| # | Rule | Suju's exception and reason |
|---|---|---|
| S1 | Every UI uses the design tokens and passes review | Local development builds have a panel of tuning sliders in JUCE's default look. It's a temporary dev tool and is compiled out of every release. |
| S2 | Everything that shows information has an accessible name and value | The LCD is hidden from VoiceOver. What it shows (note, machine) is also exposed through the controls, and Eat's and Merge's results are announced. |
| S3 | Sentence case for on-screen text | The LCD's words are in capitals (HARMONIC, POCKET, EAT, DANCE, MERGE, HUNGRY): a 3 × 5 pixel font has no legible lowercase, and each is one word. The screen ink keeps 6.85:1 contrast. |
| S4 | One text alignment per component | The LCD's note is left-aligned and its machine name right-aligned: two readouts in opposite corners, each anchored to its edge so neither moves as the other changes length. |
| S5 | Clickable custom controls use the system pointing hand | Suju's keys and screen icons use a pixel glove pointer: a custom-drawn control has no other sign that it can be clicked, and the glove fits Suju's toy-hardware character. Suju only. |
