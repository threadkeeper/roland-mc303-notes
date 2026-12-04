# Freestyle Liquid DnB · MC-303

**Good Looking after midnight · 2 patterns · 8 bars each · `172.0` BPM · A Minor**

`U13` (*The Roller*) & `U14` (*The Sky Break*).
At `172.0` BPM, 8 bars = **11 seconds** per pass — fast to lay down, zero tedium, and pure half-time (`86` BPM feel) soul floating over rolling jungle breaks.

> **Vibe & inspiration:** Built in the spirit of **LTJ Bukem** (*Good Looking / Logical Progression* — lush Roland D-50/JV-style pads, jazz rides, shakuhachi flute), **Calibre** (warm restraint, melodic gliding sub-bass, dubby space), **Lenzman** & **LSB** (late-night Rhodes 9th chords, soulful vocal haze, smooth rolling two-step) and **London Elektricity** (organic live interplay over fast drums).

> **Verification note:** Button sequences, Part parameters (`PORTAMENTO`, `LFO`, `ENVELOPE`, effects, `SHUFFLE`, `TRANSPOSE`) and the **Rhythm Set `d06` (`Jungle Set`)** pad map are cross-checked against the 1996 Roland MC-303 Owner's Manual (pp. 14–35, 38–41, 46–66, 90–91, 98), [record_cheat.md](./record_cheat.md) and [next_steps.md](./next_steps.md). Tone codes follow [sample_bank.md](./sample_bank.md). The TR Drum Grid (`Step Rec 2`), `PART [R–3]` drum-velocity mixing, `PART [5]` grimy ghost snare (`t27-02`, `OCTAVE -1`, Pad `4`) and `PART [2]` (`t08-02` `saw in saw`) have been confirmed on hardware; the remaining sections are untested on a physical unit and unverified display strings or shortcuts are marked *(unconfirmed)*.

**No rules:** every break, chord voicing and sub line below is a **starting spark**, not a strict sheet. Strip hits, swap tones mid-loop, hold a pad for 16 bars, drop the drums out whenever it feels right — the only rule is having fun.

*Still waiting on your `SELECT [<]`, `[SHIFT]` or `OCTAVE [+]` switch repair?* See [repair.md](./repair.md) (put `SHIFT` on a pedal, steal `175.0`/`168.0` BPM in Step 6 or use Tap Tempo at 172 BPM in Step 11, and note that **almost every drum sound in `d06` lives at `OCTAVE -2`**!).

---

## What You're Building

- **Tempo:** **`172.0` BPM** — rolling drums at 172 while Rhodes, pads and sub glide at half-time (`86` BPM feel).
- **Zero fast-tapping stress:** all **`PART [R]`** drums are placed directly on the **16-pad TR Drum Grid (`Step Rec 2`)** while the beat loops, setting each drum's volume right on the **`PART [R]–[3]`** buttons (`20` / `64` / `100` / `127`) as you build it!
- **Key:** **A Minor** (`Fmaj9 → G6 → Am9 → Em7`) — all white keys on the MC-303 pads, and only **one finger shifts** between chords.
- **Melodic velocity kept simple:** set Pad Velocity **once** to **`100`** for Parts `1–4` and mix them live with the **`LEVEL`** knob.
- **5 Parts** *(plus optional `PART [5]` for a filtered grimy ghost snare, leaving `6–7` spare)*:
  - **`R` Drums:** **`d06`** (`Jungle Set`) — punchy `Jungle BD 1`, snappy `Jungle SD 2`, ghost `Jungle SD 1`, `Real CH 1`, rolling `Jungle Tamb` & `Room OH` (all at `OCTAVE -2`!) + optional acoustic `Ride Cymbal` (`OCTAVE -1`).
  - **`1` Rhodes:** **`t10-03`** (`e.piano 1`) — warm soulful Rhodes chords panned slightly left (`L25`; 1 voice per note, zero voice-stealing).
  - **`2` Hypnotic Counter-Groove:** **`t08-02`** (`saw in saw`) — interlocking modulated saw texture filtered dark and panned slightly right (`R25`) so it answers the Rhodes in stereo! *(Also great with **`t14-03`** `jazz guitar`, **`t11-03`** `organ 2`, **`t14-11`** `wah guitar` or **`t05-27`** `OB soft pad`.)*
  - **`3` Gliding Sub:** **`t02-09`** (`101 bass 2`) — warm SH-101 sub-bass with **Portamento ON** (mono + Calibre glides!), tucked dark so it doubles as a pure sub *and* a growly liquid bass when you twist `CUTOFF` live. *(Want pure glass sub? Swap to `t02-12` `sine bass`.)*
  - **`4` Freestyle Toy:** **`t16-22`** (`shakuhachi`) — classic '90s Good Looking bamboo flute for live solos (with a Tone Swap menu in Round 4).
  - **`5` Grimy Ghost Snare *(optional upgrade)*:** **`t27-02`** (`jngl. SD kit 1`, Pad `4` at `OCTAVE -1`) — gives the ghost snare its own dark `CUTOFF`, tight `DECAY` and `LEVEL` knobs without dulling the rest of the kit!
- **2 Patterns** (`8` bars each):
  - **`U13`:** full rolling liquid DnB drop.
  - **`U14`:** copied from `U13`, kick and snares stripped out — weightless floating hats, Rhodes, `saw in saw` swirl and sub for goosebump live drops!

---

## Phase 1: Claim Two Empty Patterns

1. Press **`[STOP]`**, then **`[PLAY MODE]`** until **`PATTERN`** is lit.
2. Turn **`[PTN SET]`**, **`[RPS SET]`**, **`[ARPEGGIO ON]`**, **`[TRANSPOSE]`** and **`[FUNC]`** **dark** if lit/blinking.
3. Press **`SELECT [<] / [>]`** until **`PTN/SONG`** is lit.
4. Turn **`[VALUE]`** to **`u13`** and **`u14`**. Lowercase `u` = empty. *(Leaves `U01`–`U02`, `U11`–`U12`, `U31`–`U37` and `U41`–`U45` untouched. Pick any two spare `u` slots if occupied.)*
5. Set Pad Velocity **once** for the whole jam:
   - Hold **`[SHIFT]`**, press Pad **`[16]`**, press **`SELECT [>]` seven times** (`PuL`).
   - Note your old value, turn **`[VALUE]`** to **`100`**, then press **`[EXIT]`**.

---

## Phase 2: Load the Liquid Sound Kit & Space Effects into `U13`

We set up **`U13`** once, then copy it to `U14` later.

6. Make sure **`u13`** is selected (`PTN/SONG` lit).
   - **`SELECT [<]` still broken? Steal a factory liquid BPM right now (before Step 7):** select Preset Pattern **`B-43`** (*Jungle Pattern 1*, **`175.0` BPM** — classic liquid roller speed) or **`C-04`** (*Jungle Pattern 12*, **`168.0` BPM** — laid-back liquid) → hold **`[SHIFT] + [FUNC]`** + Pad **`[1]`** (Pattern Copy) → turn `[VALUE]` to **`SETUP`** → **`[ENTER]`** → turn `[VALUE]` to **`U13`** → **`[ENTER]`** (`SUrE`) → **`[ENTER]`**. Then select **`U13`** (`[VALUE]` to `U13`). `U13` now holds that exact BPM with zero notes, and you can skip Step 11! *(Steps 7–10 replace the Tones and knobs.)*
7. Press **`[PART SELECT]`** (lit steadily). Load these five sounds (`PART` → `SELECT` to **`TONE`** → **`[VALUE]`**):
   - **`PART [R]`** → **`d06`** (`Jungle Set`)
   - **`PART [1]`** → **`t10-03`** (`e.piano 1`)
   - **`PART [2]`** → **`t08-02`** (`saw in saw`) *(or spin live to `t14-03` `jazz guitar` / `t11-03` `organ 2`!)*
   - **`PART [3]`** → **`t02-09`** (`101 bass 2`)
   - **`PART [4]`** → **`t16-22`** (`shakuhachi`)
8. **Shape the warm stereo liquid balance** (hold **`[SHIFT] + [FUNC]`** while turning a knob to read its exact number):
   - **`PART [R]` (Drums):** `[FUNC]` blinking → **`LEVEL`** to **`100`**. `[FUNC]` dark → **`CUTOFF`** to **`0`** (crisp, natural rolling break).
   - **`PART [1]` (Rhodes):** `[FUNC]` blinking → **`LEVEL`** to **`85`**, **`PANPOT`** to **`L25`** (slightly left for stereo width). `[FUNC]` dark → **`CUTOFF`** to **`-5`** (silky warm keys).
   - **`PART [2]` (`saw in saw` Counter-Groove):** `[FUNC]` blinking → **`LEVEL`** to **`85`**, **`PANPOT`** to **`R25`** (answers the Rhodes on the right!). `[FUNC]` dark → **`CUTOFF`** to **`-20`** (velvet dark warmth), **`RESONANCE`** to **`+10`**.
   - **`PART [3]` (Gliding Sub):** `[FUNC]` blinking → **`LEVEL`** to **`115`**, press **`[PORTAMENTO]`** so its LED **lights** (Mono + glide!), turn **`PORTA TIME`** to **`28`** (silky liquid slide between notes). `[FUNC]` dark → **`CUTOFF`** to **`-20`** (deep, warm sub-heavy bottom end).
   - **`PART [4]` (Freestyle Flute):** `[FUNC]` blinking → **`LEVEL`** to **`95`**. Return **`[FUNC]` dark**.
9. **Wire the `LFO` knob on `Part 2` and Rhodes (`Part 1`):**
   - Select **`PART [2]`** (`saw in saw`):
     - Hold **`[SHIFT]` + Pad `[9]`** (`LFO WAVE`) → **`SINE`** → `[EXIT]`.
     - Hold **`[SHIFT]` + Pad `[11]`** (`LFO FILTER`) → **`0`** *(or try `55` later if you want filter sweeps!)* → `[EXIT]`.
     - Hold **`[SHIFT]` + Pad `[12]`** (`LFO AMP`) → **`50`** (warm pulsing tremolo) → `[EXIT]`.
     - Press **`[LFO]`** (lit = `MOD`), turn `LFO` knob to **`35`**.
   - Select **`PART [1]`** (`e.piano 1`):
     - Hold **`[SHIFT]` + Pad `[9]`** (`LFO WAVE`) → **`SINE`** → `[EXIT]`.
     - Hold **`[SHIFT]` + Pad `[12]`** (`LFO AMP`) → **`45`** (warm Rhodes tremolo) → `[EXIT]`.
     - With **`[LFO]` lit** (`MOD`), turn `LFO` knob to **`20`**.
10. **Dial in Big Bukem Hall Reverb & Chorus/Flanger** (manual pp. 30–35):
    - **Reverb Type:** hold **`[SHIFT]` + Pad `[5]`** → **`Hall 2`** *(big, lush 2–3 second liquid wash)* → `[EXIT]`.
    - **Reverb Time & Overall Level:** press **`[EFFECT]`** until its LED is **dark** (Delay/Reverb). `[FUNC]` dark → `TIME/RATE` to **`~90`** (spacious tail). `[FUNC]` blinking → `EFX LEVEL` to **`~75`**. Return **`[FUNC]` dark**.
    - **Reverb Per Part:** hold **`[SHIFT]` + Pad `[6]`**:
      - **`PART [R]`**: **`0`** *(keep breaks tight & punchy)*
      - **`PART [1]`**: **`55`** *(floating Rhodes)*
      - **`PART [2]`**: **`60`** *(warm, intimate room haze that keeps the groove tight)*
      - **`PART [3]`**: **`0`** *(sub bass stays bone dry)*
      - **`PART [4]`**: **`90`** *(dreamy flute/vocal solos!)*
      - Press **`[EXIT]`**.
    - **Chorus Type & Width:** hold **`[SHIFT]` + Pad `[7]`** → **`Chorus 2`** *(or try **`Flanger`** live in Round 1!)* → `[EXIT]`. Press **`[EFFECT]`** so it **lights** (Flanger/Chorus). `[FUNC]` dark → `TIME/RATE` to **`~30`**. `[FUNC]` blinking → `EFX LEVEL` to **`~70`**. Return **`[FUNC]` dark**.
    - **Chorus Per Part:** hold **`[SHIFT]` + Pad `[8]`**:
      - **`PART [1]`**: **`55`** *(wide stereo Rhodes)*
      - **`PART [2]`**: **`70`** *(thick, lush stereo width!)*
      - **`PART [R]`**, **`[3]`**, **`[4]`**: **`0`** (or **`45`** on Part 4). Press **`[EXIT]`**.
11. **Set Tempo to `172.0` BPM:** `SELECT` → **`TEMPO`** → hold `[SHIFT]` + `[VALUE]` to **`172.0`**. *(Do not change patterns yet.)*
    - **`SELECT [<]` broken?** If you stole `175.0`/`168.0` from `B-43`/`C-04` in Step 6, **skip this step**—it's already set. Otherwise use **Tap Tempo**: set a phone metronome to **`172` BPM** and press **`[TAP / LOOP REST]`** **4 times** in time (works even when `TEMPO` isn't lit; manual p. 15). **Tap full `172` beats, not `86` half-time**—otherwise the MC-303 sets itself to 86 BPM! Step 13 locks it in.
12. **Set Metronome & Recording Grid (one-time):**
    - Metronome: hold **`[SHIFT]` + Pad `[16]`** → `SELECT [>]` **five times** → **`rEC`** → `[EXIT]`. *(`[FUNC] + [SCALE/MEASURE]` toggles click anytime.)*
    - Grid resolution: hold **`[SHIFT]` + Pad `[2]`** → **`16`** → `[EXIT]`.
    - With **`[FUNC]` dark**, turn **`TIMING`** fully clockwise (**100%**).
    - Aim Quantize at **Parts R, 1 and 3** *(leave Parts 2 and 4 natural)*: hold **`[SHIFT]`** + **`[PART SELECT / QUANTIZE SELECT]`** → light **`R`**, **`1`** and **`3`** only → press **`[PART SELECT]`** *(if still blinking, press `[EXIT]` — unconfirmed)*.

---

## Phase 3: Two Easy Recording Routines (Only 8 Bars!)

### 3A. Drum Grid Routine (`PART [R]` — Keyboard Pads + `PART` Volume Buttons)
Used for **all drums in Phase 4** — dead-tight at 172 BPM with zero live-tapping stress, and you mix each drum's volume right on the `PART` buttons as you place it:

1. **Enter TR Drum Grid (`Step Rec 2`):** stopped on `U13`, press **`[REC]`** (check `bEt 4-4`, `LGH 8`), press **`PART [R]`**, then press **`[REC]` a second time** (**`STEP REC`** lights) → press **`[PLAY]`**. *(The beat loops continuously while you program!)*
2. **Set 16-step grid:** press **`[SCALE / MEASURE]`** until the **16th-note** indicator lights (Pads `1–16` are now the 16 steps of the current bar).
3. **Pick a drum sound:** hold **`[SHIFT]`** (check **`OCTAVE -2`**, or `-1` for ride), tap that drum's pad to hear & select it, then **release `[SHIFT]`**.
4. **Set that drum's volume with `PART [R]–[3]`** *(changes velocity for hits you place next; hold any of the four buttons + turn `[VALUE]` to customize its exact number)*:
   - **`PART [R]`** = **`20`** *(whisper-soft — or hold + dial `45–55` for subtle ghosts)*
   - **`PART [1]`** = **`64`** *(sweet spot for hats, jungle tamb, ride, crash & ghost snare)*
   - **`PART [2]`** = **`100`** *(main snare)*
   - **`PART [3]`** = **`127`** *(punchy kick)*
5. **Place the steps:** tap **Keyboard Pads `1–16`** to light (add) or unlight (remove) hits in the current bar.
6. **Step across all 8 bars:** press **`[FWD]`** to move to bar 2, repeat through bar `8` (`[BWD]` steps back).
7. **Switch drums anytime without stopping:** repeat steps 3–6 for the next drum, then press **`[STOP]`** when done! *(Want to tweak one drum's volume later? Select it, unlight its pads, pick a new `PART [R]–[3]` volume button, and re-light them.)*

### 3B. Quick Realtime Routine (Melodic Parts `1`, `2`, `3`)
Used for Rhodes, sub bass and pad in **Phase 5** (half-time chords — effortless in 11 seconds!):

1. **Select Part:** **`[PART SELECT]`** (steady) → the card's **`PART`**. (`[PTN SET]`, `[RPS SET]`, `[ARPEGGIO ON]`, `[FUNC]` dark.)
2. **Set Octave:** press **`OCTAVE [-] / [+]`** to the card's octave. Tap pads once to check the sound.
3. **Arm:** press **`[REC]`** once (blinks). Check **`bEt 4-4`**, **`LGH 8`**, **`Cnt 1`**, **`LoP on`** with `SELECT` and `[VALUE]`. Press the card's **`PART`** button again.
4. **Quantize:** press **`[QUANTIZE]`** until **GRID** is lit *(for Rhodes & bass)* — or **all dark** for the floating pad.
5. **Tempo comfort (optional):** want more time to place a chord? Tap **`[TAP / LOOP REST]`** 3–4 times at a slower tempo before pressing `[PLAY]` *(works only after Step 13 has saved your fast BPM)*. **Never run Setup Write while slowed!** Stop and flip one click away from `U13` and back to reload your saved fast BPM.
6. **Play & Stop:** press **`[PLAY]`**, wait 4 clicks, play **bars 1–8**, then press **`[STOP]`** in the blank 9th Loop Rest bar. *(Hands off the knobs!)*

---

## Phase 4: Lay Down the Rolling Break on the Keyboard Grid (`U13` · Part `R`)

Use **Routine 3A (`Step Rec 2`)** so every hit locks to the 16-step grid and every drum sits at the right volume via **`PART [R]–[3]`**.

Every core drum in **`d06` (`Jungle Set`)** sits right at **`OCTAVE -2`** (Owner's Manual pp. 90–91):

- **`02`** = `Jungle BD 1` (tight kick) · **`01`** = `Jungle 808 BD` (extra boom)
- **`04`** = `Jungle SD 2` (main snare) · **`06`** = `Jungle SD 1` (ghost snare)
- **`08`** = `Real CH 1` (rolling hat) · **`10`** = `Jungle Tamb` (break tamb)
- **`12`** = `Room OH` (open hat) · **`15`** = `909 Crash 1` (crash)

### Pass 1 · `U13` · Part `R` · `OCTAVE -2` · Kick, Main Snare & Crash
The iconic **liquid two-step** (`boom ··· ka ··· ··boom · ka`):

- **`[SHIFT]` + Pad `15`** (Crash) → **`PART [1]` (`64`)** → light **Pad `1`** on **bar 1 only**.
- **`[SHIFT]` + Pad `02`** (Kick) → **`PART [3]` (`127`)** → light **Pads `1` and `11`** on bars `1–8`.
- **`[SHIFT]` + Pad `04`** (Main Snare) → **`PART [2]` (`100`)** → light **Pads `5` and `13`** on bars `1–8`.

```text
U13 · R · OCT -2 (Grid)
Bar 1 (with crash)
Pad  1e&a 2e&a 3e&a 4e&a
15   X... .... .... ....
02   X... .... ..X. ....
04   .... X... .... X...

Bars 2-8 (repeat)
Pad  1e&a 2e&a 3e&a 4e&a
02   X... .... ..X. ....
04   .... X... .... X...
```

13. **Press `[STOP]` and save your `U13` Setup now** (locks in `d06`, Tones `1–4`, LFO, Portamento, Reverb/Chorus sends and your fast BPM — hands off knobs!): hold **`[SHIFT] + [FUNC]`**, press Pad **`[15]`** (`SUrE`), press **`[ENTER]`**.

### Pass 2 · `U13` · Rolling Hats & Jungle Tamb (`OCTAVE -2`)
Re-enter **`Step Rec 2`** (`[REC]` → `PART [R]` → `[REC]` → `[PLAY]`):

- **`[SHIFT]` + Pad `08`** (`Real CH 1`) → light downbeats **`1, 5, 9, 13`** at **`PART [1]` (`64`)**, then hold **`PART [R]`** + dial **`35–40`** and light off-beats **`3, 7, 11, 15`** *(loud–soft ch-ts-ch-ts keeps the hi-hat natural instead of snippy! Prefer velvet texture? Use `OCTAVE 0` Pads `11`/`12` `Cabasa`, or move hats onto spare `PART [6]` with `t23-04` `room CH` + `ATTACK +10`!)*.
- **`[SHIFT]` + Pad `10`** (`Jungle Tamb`) → **`PART [1]` (`64`)** *(or hold `PART [R]` + dial `50`)* → light **Pads `3, 7, 11, 15`** on bars `1–8`. *(Optional: swap step `15` on bar 8 to **`[SHIFT]` + Pad `12`** `Room OH`!)*

```text
U13 · R · OCT -2 (Grid)
Bars 1-8 (repeat)
Pad  1e&a 2e&a 3e&a 4e&a
08   X.X. X.X. X.X. X.X.
10   ..X. ..X. ..X. ..X.
```

### Pass 3 *(Optional Bukem Shimmer)* · Acoustic Ride (`OCTAVE -1`)
Still in **`Step Rec 2`**: **`[SHIFT]` + `OCTAVE [+]`** (to `-1`) + **Pad `13`** (`Ride Cymbal`, note 59) → **`PART [1]` (`64`)** → light **Pads `1, 3, 5, 7, 9, 11, 13, 15`** on bars `1–8` → press **`[STOP]`**. *(Skip if you want a cleaner Calibre pocket or if `OCTAVE [+]` is faulty!)*

```text
U13 · R · OCT -1 (Grid)
Bars 1-8 (repeat)
Pad  1e&a 2e&a 3e&a 4e&a
13   X.X. X.X. X.X. X.X.
```

### Pass 4 · The Ghost-Snare Shuffle *(Two Routes)*
Steps **`8`** and **`10`** give the break that rolling Amen/Think bounce:

```text
Ghost Snare · Bars 1-8
Step 1e&a 2e&a 3e&a 4e&a
Hit  .... ...X .X.. ....
```

- **Route A (Quick, inside `PART [R]`):** in `Step Rec 2`, **`[SHIFT]` + Pad `06`** (`Jungle SD 1`, `OCTAVE -2`) → **`PART [1]` (`64`)** (or `PART [R]` held + dial `50`) → light **Pads `8` and `10`** on bars `1–8` → `[STOP]`.
- **Route B (Grimy & Muted Upgrade on `PART [5]` — tested & recommended!):** `Jungle SD 1` on `PART [R]` can sound bright and tonal. Putting the same jungle snare on spare **`PART [5]`** gives it its own dark filter, tight decay and mix knob:
  1. **`[PART SELECT]`** → **`PART [5]`** → `SELECT [>]` to **`TONE`** → **`t27-02`** (`jngl. SD kit 1`). Set **`OCTAVE -1`** and tap **Pad `4`** to audition.
  2. **Shape the grime (`PART [5]` selected):** **`[FUNC]` dark** → **`CUTOFF`** **`-20` to `-35`**, **`[ENVELOPE]` lit (`DECAY`)** **`-15` to `-25`**; **`[FUNC]` blinking** → **`LEVEL`** **`70–85`**, **`PANPOT`** **`0`**; return **`[FUNC]` dark**. *(Ensure Reverb/Chorus sends on `PART [5]` are `0`: `[SHIFT]` + Pad `[6]` and Pad `[8]`.)*
  3. **Save `PART [5]`'s setup:** hands off knobs, **`[SHIFT] + [FUNC]` + Pad `[15]`** → **`[ENTER]`**.
  4. **Enter steps `8` & `10` with Step Rec 1** (since `PART [5]` is a melodic Part, press `[REC]` twice for step-by-step entry): stopped on `U13`, `OCTAVE -1`, press **`[REC]`** → **`PART [5]`** → **`[REC]` again** (`STEP REC` lights, `1-1 00`) → **`[PLAY]`** → **`[SCALE/MEASURE]`** to **16th** → pick **`PART [1]` (`64`)** or **`PART [2]` (`100`)**. For each bar (`1–8`):
     - **`[FWD / REST]` × 7** → **Pad `4`** *(step 8)* → **`[FWD / REST]` × 1** → **Pad `4`** *(step 10)* → **`[FWD / REST]` × 6** *(advances to next bar!)*
     - *(Slip? **`[SHIFT] + [BWD / TIE]`** undoes the last step.)* Press **`[STOP]`** after bar `8`.

---

## Phase 5: Soulful Rhodes, Melodic Sub & Counter-Groove (`U13`)

Everything melodic moves at **half-time** (1 chord every 2 bars!) — effortless to play and immediately lush.

### Pass 5 · `U13` · Part `1` (Rhodes) · `OCTAVE 0` · Velocity `100`
**Four silky liquid chords** — only **one finger moves** per change, and Bars 3–6 use the exact same right-hand shape!

- **Bars 1–2 (`Fmaj9`):** Pads **`6 · 9 · 11`** *(E4 · G4 · A4)*
- **Bars 3–4 (`G6`):** Pads **`6 · 9 · 13`** *(move `11` → `13`)*
- **Bars 5–6 (`Am9`):** Pads **`6 · 9 · 13`** *(same shape — bass moves!)*
- **Bars 7–8 (`Em7`):** Pads **`4 · 9 · 13`** *(move `6` → `4`)*

Hold each chord across its 2 bars, with one gentle syncopated re-hit on bar 2's beat 4 (`step 13`) to keep it breathing:

```text
U13 · Part 1 · OCT 0
Bars 1,3,5,7 (odd)
Hit  1e&a 2e&a 3e&a 4e&a
Chd  X~~~ ~~~~ ~~~~ ~~~~

Bars 2,4,6,8 (even)
Hit  1e&a 2e&a 3e&a 4e&a
Chd  ~~~~ ~~~~ .... X~~~
```

### Pass 6 · `U13` · Part `3` (Gliding Sub) · `OCTAVE -2` · Velocity `100`
Remember BeatKey's golden liquid rule: *keep the sub melodic, not static!* Hold each note long (`~`) so it sings under the break, and let Portamento glide smoothly into the pickups.

- **Bars 1–2 (`Fmaj9`):** hold Pad **`7`** *(F2)*, glide up to **`9`** *(G2)* at the end of bar 2.
- **Bars 3–4 (`G6`):** hold Pad **`9`** *(G2)*, dip to **`7`** *(F2)* or jump to **`11`** *(A2)*.
- **Bars 5–6 (`Am9`):** hold Pad **`11`** *(A2)*, sing up to **`14`** *(C3)* on bar 6!
- **Bars 7–8 (`Em7`):** hold Pad **`6`** *(E2)*, glide up to **`7`** *(F2)* or **`9`** *(G2)* back into bar 1.

```text
U13 · Part 3 · OCT -2
Bar 1 (F2)
Pad  1e&a 2e&a 3e&a 4e&a
07   X~~~ ~~~~ ~~X~ ~~~~

Bar 2 (F2 -> G2)
Pad  1e&a 2e&a 3e&a 4e&a
07   ~~~~ ~~~~ .... ....
09   .... .... ..X~ ~~~~

Bar 3 (G2)
Pad  1e&a 2e&a 3e&a 4e&a
09   X~~~ ~~~~ ~~X~ ~~~~

Bar 4 (G2 -> A2)
Pad  1e&a 2e&a 3e&a 4e&a
09   ~~~~ ~~~~ .... ....
11   .... .... ..X~ ~~~~

Bar 5 (A2)
Pad  1e&a 2e&a 3e&a 4e&a
11   X~~~ ~~~~ ~~X~ ~~~~

Bar 6 (A2 -> C3)
Pad  1e&a 2e&a 3e&a 4e&a
11   ~~~~ ~~~~ .... ....
14   .... .... ..X~ ~~~~

Bar 7 (E2)
Pad  1e&a 2e&a 3e&a 4e&a
06   X~~~ ~~~~ ~~X~ ~~~~

Bar 8 (E2 -> G2)
Pad  1e&a 2e&a 3e&a 4e&a
06   ~~~~ ~~~~ .... ....
09   .... .... ..X~ ~~~~
```

*(Want it ultra-minimal like Calibre? Just hold ONE note for 2 whole bars: `07` · `09` · `11` · `06`!)*

### Pass 7 · `U13` · Part `2` (`saw in saw` Counter-Groove) · `OCTAVE 0` · Velocity `100`
Leave **`[QUANTIZE]` OFF** (all dark) so the off-beat hits lean slightly relaxed behind the beat — **that's the pocket!**

- **Odd bars (`1, 3, 5, 7`):** skip beat `1` (let the Rhodes bloom), then drop a **2-finger warm stab on steps `7` and `11`** (step `11` locks right onto the second kick!).
- **Even bars (`2, 4, 6, 8`):** answer with a **silky 2-note turn on steps `5` and `7`** (right off the snare!).

```text
U13 · Part 2 · OCT 0
Bar 1 (Fmaj9)
Pad  1e&a 2e&a 3e&a 4e&a
11   .... ..X~ ..X~ ....
14   .... ..X~ ..X~ ....

Bar 2 (soul answer)
Pad  1e&a 2e&a 3e&a 4e&a
09   .... X~.. .... ....
11   .... ..X~ ~... ....

Bar 3 (G6)
Pad  1e&a 2e&a 3e&a 4e&a
13   .... ..X~ ..X~ ....
16   .... ..X~ ..X~ ....

Bar 4 (soul answer)
Pad  1e&a 2e&a 3e&a 4e&a
11   .... X~.. .... ....
13   .... ..X~ ~... ....

Bar 5 (Am9)
Pad  1e&a 2e&a 3e&a 4e&a
11   .... ..X~ ..X~ ....
14   .... ..X~ ..X~ ....

Bar 6 (smoky drop)
Pad  1e&a 2e&a 3e&a 4e&a
14   .... X~.. .... ....
13   .... ..X~ ~... ....

Bar 7 (Em7)
Pad  1e&a 2e&a 3e&a 4e&a
09   .... ..X~ ..X~ ....
13   .... ..X~ ..X~ ....

Bar 8 (turnaround)
Pad  1e&a 2e&a 3e&a 4e&a
11   .... X~.. .... ....
09   .... ..X~ ~... ....
```

*(Tap `[TAP]` 4 times at ~125 BPM to lay this down effortlessly, then flip one click off `U13` and back to snap back to full speed! Want a smoother flavour mid-jam? Spin `PART [2]` live to **`t14-03`** `jazz guitar`, **`t11-03`** `organ 2`, **`t14-11`** `wah guitar` or **`t05-27`** `OB soft pad`.)*

---

## Phase 6: Make Pattern 2 (`U14` — The Sky Break) in 30 Seconds

Copy `U13` → `U14` and erase the kick and snares so you can float in atmospheric hats, pads and Rhodes, then slam back into `U13` for the drop!

14. **Copy `U13` → `U14`:** stopped, `U13` selected, hold **`[SHIFT] + [FUNC]`** + Pad **`[1]`** (Pattern Copy) → `[VALUE]` to **`ALL`** → **`[ENTER]`** → `[VALUE]` to **`U14`** → **`[ENTER]`** (`SUrE`) → **`[ENTER]`**.
15. **Select `U14`:** turn **`[VALUE]`** to **`U14`** and confirm `CURRENT` reads `U14`.
16. **Strip kick & snares from `U14` (Realtime Erase):**
    - **`[PART SELECT]`** → **`PART [R]`** → **`OCTAVE -2`**.
    - Press **`[REC]`** (`LGH 8`, `Cnt 1`, `LoP on`), confirm **`PART [R]`**, press **`[PLAY]`**.
    - Hold **`[SHIFT]` + `[TRANSPOSE/ERASE]`** until `CURRENT` shows **`ErS`**.
    - **Hold Pad `2` (kick), Pad `4` (main snare) and Pad `6` (ghost snare)** across all 8 bars *(or hold `2` and `6` together — holding two pads erases everything between them, clearing `2, 3, 4, 5, 6` in one sweep while keeping hats `8`, tamb `10`, open hat `12` and ride untouched!)*.
    - Release pads, press **`[EXIT]`**, then **`[STOP]`** in the blank Loop Rest bar.
    - *(Used Route B for the grimy ghost snare on `PART [5]`? Either wipe `PART [5]` on `U14` with `[SHIFT] + [FUNC]` + Pad `[3]` → only `PART [5]` → bar `1` → `ALL` → `[ENTER]` ×2, or leave it in and mute `PART [5]` live!)*
17. **Mix `U14 ↔ U13` in Real Time with One Click of `[VALUE]`** *(no Pattern Set needed!)*:
    - Keep **`PTN/SONG`** lit and **`[PTN SET]` dark** so your 16 pads stay free for melodies the entire jam.
    - Because `U13` and `U14` sit right next to each other, turning **`[VALUE]` one click left** while `U14` plays queues **`U13`** in `NEXT` and drops seamlessly on bar 1!
    - Turn **`[VALUE]` one click right** anytime to queue **`U14`** back in for the breakdown. *(If you ever want Pattern Set pads instead, see [next_steps.md](./next_steps.md) §5.)*

---

## Phase 7: Five Rounds of Live Tweaking & Freestyle

Start on **`U14`** (*The Sky Break*) with **`PTN/SONG`** lit and **`[PTN SET]` dark**, then hit **`[PLAY]`**. Let the pads wash over you for 8 bars, then turn **`[VALUE]` one click left** to drop **`U13`** (*The Roller*)!

### Round 1 — The Bukem Underwater Drop *(Filter + Hall + Flanger)*
*Classic Good Looking live drama: pull the whole horizon underwater, then burst back into sunlight on bar 1.*

- Select **`PART [2]`** (`saw in saw`), **`[FUNC]` dark**:
  - Roll **`CUTOFF`** way down (`-30` to `-40`) while raising **`RESONANCE`** (`+25` to `+35`) — the interlocking saw melts into a warm, syrupy underwater pulse!
  - Flip **`[FUNC]` blinking** and open **`RELEASE`** clockwise so its modulation tail floats right across **`U14`** (*The Sky Break*). Return **`[FUNC]` dark**.
  - Flip the Chorus unit into a classic '90s liquid **jet-sweep**: hold **`[SHIFT]` + Pad `[7]`** → turn `[VALUE]` to **`Flanger`** → `[EXIT]`. Press **`[EFFECT]`** (lit = Flanger/Chorus), `[FUNC]` dark, and slowly sweep **`TIME/RATE`** while `U14` floats! *(Switch back to `Chorus 2` anytime.)*
  - On bar 7 of `U14`, turn **`[VALUE]` one click left** to queue **`U13`** and sweep **`CUTOFF`** wide open (`+25`) right into the crash on bar 1!
- Try the same filter drop on **`PART [R]`** (Drums!): roll `CUTOFF` down to `-35` for 2 bars at the end of `U13` like a DJ low-pass filter, then snap it right back to `0` on bar 1!

### Round 2 — The Calibre Sub Glide & Stereo Groove *(Portamento + LFO + Envelope)*
*Calibre's tracks feel alive for six minutes with only four elements because the sub sings and the keys breathe.*

- Select **`PART [3]`** (`101 bass 2`):
  - **`[FUNC]` dark**: nudge **`CUTOFF`** up from `-20` to `+10` — watch the smooth sub bloom into a warm, throaty Reese/SH-101 mid-bass! Roll it back down to `-25` when the Rhodes comes back in.
  - **`[FUNC]` blinking**: turn **`LFO/PORTA TIME`** from `28` up to `65` for huge liquid glides between F2, G2, A2 and C3! Return `[FUNC]` dark.
- Select **`PART [2]`** (`saw in saw`), **`[FUNC]` dark**:
  - Press **`[LFO]`** (lit = `MOD`) → push `LFO` knob clockwise (`40` → `85`) for hypnotic pulsing tremolo waves.
  - Press **`[LFO]`** (dark = `RATE`) → dial it ultra-slow (`-35`) for massive 4-bar swells, or faster (`+15`) for fluttering ripples!
- Select **`PART [1]`** (Rhodes):
  - **`[FUNC]` blinking**: open **`ENVELOPE/RELEASE`** clockwise so chords melt into the `Hall 2` reverb like a Fender Rhodes sustain pedal. Return `[FUNC]` dark.

### Round 3 — Breakbeat Surgery & Key Lifts *(Mutes + Shuffle + Realtime Transpose)*
*In Drum & Bass, taking drums away hits harder than adding more drums.*

- **Drum Mutes (`[RHYTHM MUTE]`):** press **`[RHYTHM MUTE]`** (lit). Dark button = muted:
  - Mute **`PART [R]`** (**BD**) + **`PART [1]`** (**SD**) → ONLY rolling hats, jungle tambourine (`HH`) and ride (`CYM`) shimmer over the chords and sub! Slam `BD` + `SD` back in on bar 1!
  - Mute **`PART [2]`** (**HH**) → heavy, stripped Calibre kick-and-snare dub pocket.
  - Mute **`PART [R]`** (**BD**) alone for 2 bars before bar 1 for instant jungle build-up tension.
- **Instrument Mutes (`[PART MUTE]`):** press **`[PART MUTE]`** (lit):
  - Mute **`PART [1]`** (Rhodes) and **`PART [2]`** (`saw in saw`) → raw, rolling **drums + sub-bass** dark-roller section!
  - Mute **`PART [R]`** (drums) → instant liquid breakdown anywhere, even inside `U13`.
  - Press **`[PART SELECT]`** when done.
- **Human Breakbeat Swing (`SHUFFLE`):** hold **`[SHIFT]` + Pad `[4]`** → **`3.16`** → `[EXIT]`. Press **`[QUANTIZE]`** until **`SHUFFLE`** lights (`[FUNC]` dark) and nudge **`TIMING`** from `50%` to **`~56%`** — feel the ghost snares and hats breathe like a live drummer!
- **Live Key Lift (`[TRANSPOSE]`):** hold **`[TRANSPOSE]`** + turn `[VALUE]` to **`+2`** (or `+3`). Tap **`[TRANSPOSE]`** on bar 1 of a drop for a euphoric London Elektricity / High Contrast key lift — tap it off to return home! *(Note: `[TRANSPOSE]` affects melodic Parts 1–7, not Part R drums!)*

### Round 4 — Freestyle Playground *(Part `4` · Zero Wrong Notes)*
Turn **`[PTN SET]` dark**, press **`[PART SELECT]`** → **`PART [4]`**, set **`OCTAVE 0`**. Heavy `Hall 2` reverb (`90`) makes every single note float across the break.

**Your A Minor Safe Map (`OCTAVE 0` — zero wrong notes!):**

```text
Core (A min pentatonic)
Pad  02 04 06 09 11 14
Note C4 D4 E4 G4 A4 C5

Extra high + silky 9th
16 (D5) · 13 (B4)
```

**Three starter ideas — play one, then make it yours:**

- **Idea A (Bukem Flute Call):** hold `11` (A4) for 1 bar, flutter `13 → 11 → 09` (B4 · A4 · G4), then rest 2 bars and let `Hall 2` hang in the air.
- **Idea B (Half-Time Soul Hook):** tap `14` (C5) on beat `1`, `13` (B4) on beat `3`, slide down to `09` (G4) → `06` (E4) on the next bar.
- **Idea C (Arpeggio Harp Cascade!):** swap Part `4` to **`t05-17`** (`crystal`) or **`t12-02`** (`vibraphone`), press **`[ARPEGGIO ON]`** (lit), hold **`[ARPEGGIO ON]`** + turn `[VALUE]` to **`HARP`** or **`ECHO`** (manual p. 98). Hold Pads **`06 · 09 · 11`** (or `06 · 09 · 13`) during **`U14`** (*The Sky Break*) — instant shimmering liquid arpeggios! Turn `[ARPEGGIO ON]` off when done.

**Live Tone Swap Menu for Part `4`** (`SELECT` → `TONE` → `[VALUE]` while rolling!):

- **`t16-22`** (`shakuhachi`) — iconic 1990s Good Looking bamboo flute.
- **`t16-17`** (`flute`) — smooth jazz-flute soloing (classic LTJ Bukem).
- **`t16-14`** (`alto sax`) — warm soulful liquid jazz horn.
- **`t07-09`** (`sky vox`) — airy, floating vocal sighs over the chords!
- **`t12-02`** (`vibraphone`) — shimmery jazzy chords & melodies.
- **`t01-15`** (`tri lead 1`) — silky synth lead with `PORTAMENTO` ON!

**Bonus Tone Swap for Part `2` (Counter-Groove):** try spinning Part `2` live between **`t08-02`** (`saw in saw` — dark interlocking hypnosis), **`t14-03`** (`jazz guitar` — silky neo-soul), **`t11-03`** (`organ 2` — warm jazz Hammond), **`t14-11`** (`wah guitar` — funky bounce), **`t05-27`** (`OB soft pad`) and **`t06-07`** (`syn.strings 3`).

**Want a fresh bassline mid-jam?** Erase Part `3` (`[SHIFT]+[FUNC]` + Pad `[3]` → only `PART [3]` → bar `1` → `ALL` → `[ENTER]` ×2) and improvise a new 8-bar sub on **`OCTAVE -2`** using Pads **`07`** (F2), **`09`** (G2), **`11`** (A2), **`06`** (E2), **`14`** (C3):

- *Alternate Sub 1 (Roller Pulse):* hit the root on steps **`1`**, **`7`** and **`11`** (locking right onto the second kick!) for pure dancefloor drive.
- *Alternate Sub 2 (808 Drop):* leave bar 1 beat 1 silent, drop a huge sustained note on step **`3`** or **`5`** — pure Calibre / Lenzman tension!

### Round 5 — Bake Your Best Tweaks Permanently *(Optional)*
Want to lock in a favourite filter sweep, `saw in saw` resonance ride or bassline `CUTOFF` growl permanently? Use the 3-pass `Loop Rest` routine from [record_cheat.md](./record_cheat.md) Section 5:

1. Press **`[STOP]`**, select **`U13`** (or **`U14`**), select the Part to automate (e.g. **`PART [2]`** `saw in saw` or **`PART [3]`** sub).
2. Press **`[REC]`** (`LGH 8`, `Cnt 1`, `LoP on`), confirm your **`PART`**, press **`[PLAY]`**.
3. **Pass 1 (`[FUNC]` dark):** sweep **`CUTOFF`** and **`RESONANCE`** over bars 1–8.
4. **Pass 2 (`[FUNC]` dark, wait through blank bar 9):** ride **`LFO MOD` / `RATE`** or **`ENVELOPE`**.
5. **Pass 3 (tap `[FUNC]` blinking in blank bar 9):** ride **`LEVEL`**, **`RELEASE`** or **`PORTA TIME`**.
6. Press **`[STOP]`** in blank bar 9, return **`[FUNC]` dark**.
7. *(Optional memory tidy-up: **`[SHIFT] + [FUNC]` + Pad `[10]`** `Data Thin` → your Part → `[VALUE]` `15` → `[ENTER]` ×2.)*

> **Remember:** knob sweeps save automatically as you record them — **never run Pattern Setup Write right after a knob pass**, or your ending knob position overwrites your starting sound! *(Wipe knob tweaks only while keeping notes: record → `[SHIFT] + [TRANSPOSE/ERASE]` [`ErS`] → hold **`[TAP]`** for 8 bars.)*

---

## Phase 8: Record a Song (`S-5`) & Capture Your Live Tweaks

> **Good to know about MC-303 Songs (manual pp. 68–69):** `SONG` mode stores **only the order of patterns** plus your master tempo and overall Reverb + Chorus/Flanger settings. **The MC-303 cannot record live knob tweaks, mutes or pad solos inside `SONG` mode.** Instead, chaining `U14` & `U13` into **`S-5`** automatically handles every intro, drop and breakdown for you (and permanently locks in your `Hall 2` + `Chorus 2` settings!), freeing both hands to tweak filters, mutes, Flanger sweeps, `[TRANSPOSE]` and solos live into an external recorder.

### Part A — Chain `U14` & `U13` into Song `S-5` (~2:36)
*(Leaves `S-1`–`S-4` untouched. Check `S-5` shows `NEXT = ---` before recording; if it holds a song you want to keep, pick any empty `S-6`–`S-10` instead.)*

18. **Pre-load your exact BPM & effects:** stopped in **`PATTERN`** mode, select **`U13`** (loads your saved `172.0` / `175.0` / `168.0` BPM) and confirm your `Hall 2` Reverb and `Chorus 2` settings from Step 10 sound right.
19. **Switch to `SONG` mode:** press **`[PLAY MODE]`** until **`SONG`** is lit, make sure **`PTN/SONG`** is lit, and turn **`[VALUE]`** to **`S-5`**. Check `NEXT` shows **`---`** (empty).
20. **Arm Song Recording:** press **`[REC]`** (`STEP REC` lights). *(If **`SnG / CLr`** appears, `S-5` already has steps: press **`[EXIT]`** to cancel and pick another empty Song, or **`[ENTER]`** only if those steps are disposable.)*
21. **Start entering steps:** press **`[PLAY]`**. `CURRENT` shows step **`1`**.
22. **Enter your pattern chain** (turn **`[VALUE]`** to the pattern → press **`[ENTER]`** for each step; slip up? **`[SHIFT] + [BWD]`** steps back):

```text
S-5 · 14 steps · 112 bars
01 U14  Sky Break intro
02 U14  Build (sweep!)
03 U13  Drop 1 (roller)
04 U13  Drop 1 (groove)
05 U13  Drop 1 (tweak)
06 U13  Drop 1 (ride)
07 U14  Mid Sky Break
08 U14  Float & build
09 U13  Drop 2 (roller)
10 U13  Drop 2 (solo!)
11 U13  Drop 2 (lift!)
12 U13  Drop 2 (peak)
13 U14  Sky outro
14 U14  Fade out
```

*(Make it shorter or longer — up to 999 steps! Every 8-bar step adds **11 seconds** at `172.0` BPM.)*

23. **Finish:** press **`[STOP]`** after your last **`[ENTER]`**.
24. **Lock in BPM + Reverb & Chorus (`Song Setup Write`):** with **`S-5`** selected and stopped (and your `Hall 2` + `Chorus 2` set how you want them), hold **`[SHIFT] + [FUNC]`**, press Pad **`[15]`** (`SUrE`), then press **`[ENTER]`**. *(Do not touch `[TAP]` before this if `SELECT [<]` is broken — `S-5` inherits the exact BPM loaded in Step 18!)*
25. **Play it back:** press **`[SHIFT] + [BWD]`** (jumps to step 1), then **`[PLAY]`**.

### Part B — Record Your Live Tweaks & Swaps
- **Best route (capture a full live performance):** plug MC-303 **OUTPUT L/R** (or **PHONES**) into your phone, laptop or audio interface, hit record on your recorder, and press **`[PLAY]`** on **`S-5`** (for automatic `U14 ↔ U13` drops while both hands work `CUTOFF`, `RESONANCE`, `Flanger`, `PORTA TIME`, `[RHYTHM MUTE]`, `[PART MUTE]`, `[TRANSPOSE]` and `PART [4]` solos!) — **or** stay in `PATTERN` mode and flip `U14 ↔ U13` live with one click of **`[VALUE]`** whenever the moment hits.
- **Want mute-only sections built right into `S-5` (hands-free)?** Save **Variation Patterns (`L01`, `L02`…)** of `U13` or `U14` with Parts/drums muted (`[SHIFT] + [FUNC]` + Pad `[13]` → pick `L01` → `[ENTER]` ×2; see [next_steps.md](./next_steps.md) §5), then chain `L01`/`L02` right alongside `U13`/`U14` in Step 22!

---

## When You're Done (Quick Cleanup)

- **Reset `OCTAVE` to `0`**, turn **`[TRANSPOSE]`**, **`[ARPEGGIO ON]`** and **`[QUANTIZE]`** off.
- **Restore Pad Velocity** to the number you noted in Step 5 (`[SHIFT]` + Pad `[16]` → `SELECT [>]` ×7 → `[VALUE]` → `[EXIT]`).
- **Un-mute all Parts & Rhythm groups** (`[PART MUTE]` and `[RHYTHM MUTE]`, then back to `[PART SELECT]`).
- **Keep your jam safe:** `U13`, `U14` and Song `S-5` stay saved in memory, and Step 24's Song Setup Write permanently stored your tempo plus overall Reverb and Chorus settings inside `S-5`. Do not delete `U13` or `U14`: `S-5` plays those patterns rather than separate copies.
