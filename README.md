# AIcam

Voice control for ARRI ALEXA cameras. Say it the way you would on set:

```
A camera go to 5600 kelvin
5600 on a                       # the short way, when everyone knows the context
camera B white balance thirty two hundred
C camera EI sixteen hundred
all cameras forty three hundred kelvin
ok go back to the look
```

Speech becomes a validated change and goes to the camera over its Web
Remote CGI API — the same one ARRI's browser remote uses.

Headed for a handheld: an Orange Pi Zero 3W with a 240x240 screen and
buttons, running Whisper locally so nothing leaves the set.

## The Mac app

A Swift menu-bar app, in `mac/`:

```bash
mac/build.sh                # xcodegen, then build and sign mac/AIcam.app
mac/Scripts/release.sh      # notarise, staple, publish to AIcam-releases
```

Hold the trigger key (F1 unless you change it), the space bar or the talk
button, and talk; let go and it goes. It is the same grammar as the
command line — same phrases, same refusals, same undo — and a test holds
the two to identical answers on every phrase in `tests/fixtures/`.

Notarising needs a credential, once per Mac:

```bash
xcrun notarytool store-credentials aicam-notary --apple-id you@example.com --team-id 77F3B9355E
```

The entitlements come from `mac/project.yml`. Without audio-input the
microphone is silently dead, so `mac/build.sh` checks what xcodegen wrote
before building anything from it.

Cameras are set in the app — **edit**, above the camera list — and kept in
`~/Library/Application Support/AIcam/cameras.json`. The subnet and which
letter starts it are enough for most jobs; a camera somewhere else entirely
gets an address of its own, and the grey text shows what the subnet would
have given it. `--camera A=host` still works from a terminal and wins for
that run without overwriting what was saved.

## Try it without a camera

Three fake ALEXAs, and a page showing what each one would look like — the
colour of the white balance, the shutter disc at its angle, the picture the
right way up or not, and what is going out of SDI:

```bash
python3 tools/fake_cameras.py
```

```bash
open http://127.0.0.1:8800
```

```bash
python3 -m aicam --cameras A,B,C --camera A=127.0.0.1:9001 --camera B=127.0.0.1:9002 --camera C=127.0.0.1:9003
```

Say "B camera go to low mode" and the picture turns over with a low mode
badge on it; "show me log" washes the frame out. It is a stand-in for the
picture, not for a camera: nothing there proves a variable name is right on
a real ALEXA.

Kelvin's `tools/mock_camera.py` also works, and prints a line per change.

Type phrases the way you would say them. Typing a line stands in for the
microphone; pressing Return to confirm stands in for the button on the HAT.

```bash
python3 -m unittest discover -s tests -t .
```

## What each camera model has

`tools/scrape_simulator.py` reads a model's whole parameter list out of
ARRI's menu simulator — every variable, its type, its range and the values
it takes — into `data/models/`. The app ships those, so a camera model it
has never met can still be described:

```bash
python3 tools/scrape_simulator.py a35 mini-lf
```

| model | `SystemCameraType` | published settings |
| --- | --- | --- |
| ALEXA 35 | 4 | 579 |
| ALEXA Mini LF | 3 | 469 |
| ALEXA Mini | 2 | 610 |
| AMIRA | 1 | 610 |

Each simulator reports its own `SystemCameraType`, so the model numbers are
the cameras' own word rather than a guess. The ALEXA LF, the SXTs and the
older cameras have a different kind of simulator with no parameter model in
it, and are not covered.

A camera that is actually on the network beats this, and its catalogue is
kept per model in `~/.config/aicam/camera-models.json`. The simulator
mimics one SUP; a camera in the room is the SUP you have.

**What the simulator gives is structure, not always encoding.** It lists
`ExposureIndex` as `EI_160`, `EI_200`, … while a real camera takes an
integer index — which is how Kelvin has been setting EI for a year. Treat
the variable names and the shape of a setting as sound, and the exact value
a write should carry as something a camera has to confirm.

## The language is data

Everything this understands — the phrases, the settings and their ranges,
the outcomes and the variable each one writes — is in
[data/language.json](data/language.json). The Python engine reads it, the
Swift app reads it, and `tools/make_phrases.py` turns it into the sentences
the recogniser is taught to expect. Add a phrase once and all three have
it; there is a test that edits the file in a temporary copy and checks the
new phrase is understood without touching any code.

**What a phrase may write is NOT data.** That list is
[aicam/writable.py](aicam/writable.py), in code, alone in a file that
imports nothing. Anything the language names that is not on it is dropped
when the language loads, and reported. Editing data is meant to be easy —
which is exactly why it cannot reach a card or a take.

## How it is put together

| | |
| --- | --- |
| `grammar.py` | heard phrase in, a Command, Outcome, Restore or Rejection out |
| `numbers.py` | "fifty six hundred" and "5600" are the same number |
| `intents.py` | phrases that carry their own value: "show me log" |
| `commands.py` | what a valid change is, in camera-neutral terms |
| `context.py` | who you were just talking to, for a couple of minutes |
| `history.py` | what each camera held before we touched it |
| `catalog.py` | what a camera says it has, read from `/all.cgi` |
| `docs/simulator-names.md` | where the variable names came from, and how to find more |
| `listening.py` | audio in, text out — whisper.cpp, vosk, or the keyboard |
| `vocabulary.py` | every word the deck needs to hear, built from the grammar |
| `arri.py` | the only file that knows ALEXA's API |

Everything above `arri.py` is camera-neutral, so a second brand is another
backend beside it rather than a rewrite.

## The rules it works by

**It cannot format a card, stop a take, or reboot a camera.** Seven
variables are writable — white balance, tint, ASA, shutter, the two SDI
processing paths and the sensor flip — and the check sits in `arri.py` at
the last point before the wire, underneath the grammar, the outcomes and
anything taught on the day. None of them can widen it; a new variable has
to be added there on purpose. Recording, media and power are absent by
design: a voice command mishears, and a formatted card does not come back.

**Nothing sends without a confirmation.** Every change hits the live
picture, and in ProRes white balance is baked into the image. Hear it,
show it, confirm it, then send.

**Anything uncertain is refused out loud.** Two numbers in one breath is
two commands run together, not an eight-thousand-kelvin one. A number on
its own is read the way a crew means it — a colour temperature inside the
white balance range, an EI below it — and refused when it is neither.
Values outside a camera's range, and enum options the camera would refuse,
never leave the deck.

**The viewfinder is the operator's picture.** Every overlay exists on each
output under a different name, so an outcome has a target: "show me log"
is the monitors, "log in the evf" is the finder, "center dot everywhere"
is both. The finder is never touched unless it is named — and the sensor
flip, which is the recorded image, refuses an output rather than pretending
to have one.

**"Go back to the look" is undo, not a value.** A look can be a LUT or
something the DP built that morning, so the only safe way back is what the
camera actually held — read before every write, kept in `history.py`.

**The camera describes itself.** `/all.cgi` publishes every variable with
its type, range and selectable options, so the vocabulary comes from the
camera rather than a hand-written table:

```bash
python3 -m aicam --learn 10.2.2.200 --save snapshots/alexa35.json
```

What the camera does *not* publish is what people call each setting. That
is the alias table in `catalog.py` and the phrases in `intents.py`, and it
is tuned by ear.

## Lenses and sensor modes

Each changes only what it names:

```
A camera two x anamorphic        → squeeze 2x, desqueeze on (monitors and EVF)
A camera spherical               → squeeze off, desqueeze off
A camera sensor 3.4K             → 3.4K S35 3:2
A camera open gate               → 4.5K LF 3:2 Open Gate
A camera frameline 2.39          → the 2.39 made for the squeeze that is set
```

A sensor mode is said in the words of the camera's own menu label and
matched against the labels on the camera; words that fit two modes are
refused with both. A resolution alone ("3.2K") is never a sensor mode —
it is also a colour temperature — so it takes "sensor", or S35, LF or
"open gate". Before a sensor mode changes, the camera is asked what else
would change; if anything would (a firmware reload, the project rate), it
is not changed, and that is said.

Say "setup" and a lens does all of it: `A camera 2.39 two x anamorphic
setup` sets the sensor mode the job shoots that lens in, the squeeze and
desqueeze, and the frameline. Which sensor mode goes with which squeeze is
`~/.config/aicam/lenses.json`:
`{"sensor": {"1": "OPENGATE_LF", "1.5": "OPEN_GATE", "2": "OPEN_GATE"}}`.

## Setups: your own list of steps, by name

In the app: **Setups → + Setup**. A name you would say and the steps in
order, each said the way it would be said to a camera without the camera:

```
coral lens setup:   sensor 3.4K S35 · two x anamorphic · frameline 2.39 · look coral · EI 800
spherical setup:    open gate · spherical · frameline 1.78 · magnification 115
A camera coral lens setup        → every step, in order, on A
undo that                        → all of it back
```

Magnification is the camera's master magnification, 100–200 %: "A camera
magnification 115", "mag one fifteen" or "115 percent". On a Mini LF a
switch between S35 and LF Open Gate puts it back to 100 %, so in a setup
it goes after the sensor mode.

Every step is understood before anything is sent. A step the camera
refuses stops the setup there, and says which. They live in
`~/.config/aicam/setups.json`, which the Python engine reads too.

Where it is too loud to be heard, or to try one out, each setup in the
list has a **Play** button: with more than one camera on the job it asks
which (or all of them). Pressing it is exactly saying "A camera" and the
name — the same checks, the same console line, the same undo.

## Playback

Reviewing a take without reaching for the camera:

```
A camera play                 → into playback, playing the last clip
A camera scrub forward        → 2x forward; say it again for 4x, 8x … 512x
A camera scrub reverse        → 1x reverse; again for 2x, 4x …
A camera fast forward 8x      → straight to a speed (rewind 16x, too)
A camera pause / play
A camera next clip / previous clip
A camera back to live         → out of playback ("stop playback" too)
```

"Rewind", "scrub back", "fast forward" and "stop" (which pauses) work too,
and "a go …" is A camera here as everywhere. Each camera card in the
console has the same controls as buttons, for when it is too loud to be
heard.

It is the camera's own playback, driven the way its Web Remote's playback
controls drive it. Playback only starts from standby: never while the
camera is recording. Nothing in it changes a setting, and none of it goes
into the undo history. Not yet tried on a real camera.

## Presets: a setup worth a name

Switching between anamorphic and spherical is three or four settings on
every camera, twice a day. What those settings ARE depends on the job — one
job it was squeeze factor, framelines and master magnification; the next it
might be the sensor mode — so a preset is captured from a camera somebody
has already set up right, rather than described in code:

```
save "spherical" from A          ← A is set up spherical now
                                 ← set A up anamorphic, in the menu, by hand
save "anamorphic" from A
B camera go anamorphic           → B: ok — 10 settings
```

`presets` lists them, `forget preset "…"` removes one. They live in
`~/.config/aicam/presets.json`, and a `"capture"` list in that file narrows
what a preset takes — a job that never touches the sensor mode should not
have a preset quietly carrying one. It can only narrow: what may be
captured at all is fixed in `presets.CAPTURABLE`, because that list is also
what the program may write.

Applied one setting at a time, in order, because the camera cares — a
squeeze factor is chosen against a sensor mode — and because a refusal
halfway through should name the setting that was refused. What each camera
held is read first, so "undo that" still works on all of it.

## Teaching it a phrase on the day

Something gets said, it gets refused, and nobody is stopping the shoot for
a code change:

```
A camera give me the log
  ignored: no value heard
  teach it:  learn like "show me log"
learn like "show me log"
  “A camera give me the log” now means “show me log” → A → SDI 1+2 → LogC
B camera give me the log
  B → SDI 1+2 → LogC
```

A taught phrase is stored as text in `~/.config/aicam/phrases.json`,
outside the repo, and works by rewriting what was heard into a phrase that
already parses — so it covers settings, outcomes and undo alike, and can
never reach anything the grammar could not already do. The camera name is
stripped when teaching, so a phrase taught to A works for B.

`taught` lists them, `forget "…"` removes one.

It refuses to learn a phrase that already means something, or one shorter
than two words. Teaching is typed, never spoken, so a phrase said to a
camera cannot redefine the language.

**With vosk, a taught phrase only works if its words are in the
recognizer's vocabulary** — vosk already reported that it has never heard
"ei" or "logc". whisper has no such limit. That tradeoff is unresolved.

## Addressing

One crew's convention is the default, not a rule: the camera letter is the
address, A at `10.2.2.200`, B at `.201`, C at `.202`. Change it with
`--subnet` and `--first`, or point one camera anywhere with
`--camera A=host`.

## Push to talk

```bash
VOSK_MODEL=models/vosk-model-small-en-us-0.15 .venv/bin/python -m aicam --listen \
  --cameras A,B,C --camera A=127.0.0.1:9001 --camera B=127.0.0.1:9002 --camera C=127.0.0.1:9003
```

**Hold space, talk, let go.** A terminal delivers characters and never says
a key was released, so the release is inferred: a held key auto-repeats, and
when the repeats stop, it was let go. The first repeat is delayed by up to
half a second, so a press that never repeats falls back to a toggle — press
to start, press again to stop — and `--toggle` forces that. Either way the
deck's real button, which does report press and release, changes nothing
else. It says what it heard and what it would
do; **return** sends it, **any other key** drops it, **q** quits. Add
`--dry-run` to talk to nothing, or `--keep-clips` to keep the recordings and
grow the test set from real use.

`--no-confirm` sends the moment it understands, which is two keystrokes
shorter and the way it will actually get used. The safety then rests on the
undo: every write reads the old value first, so "undo that" is a sentence
away, and a misheard command costs the seconds it takes to say it. Worth
keeping the confirm for anything baked into the recording — white balance
in ProRes especially — and dropping it for the rest.

A terminal cannot see a key being released, so the same key starts and
stops. The deck's button will press and release; everything either side of
that is the same code.

Use vosk here. whisper.cpp through its command line binary reloads its model
on every clip — 24 seconds, the first time we measured it — so it belongs in
the benchmark until it runs as a resident server.

## Which speech engine — measured, on 59 clips of one voice

| | commands right | per clip |
| --- | --- | --- |
| Apple, taught our phrases | **56/59** | 0.13s |
| vosk, held to our grammar | 52/59 | 0.03s |
| Apple, untaught | 49/59 | 0.15s |

Apple's recogniser is better **once it has been told what gets said here**.
Untaught it writes "essay" for ASA, "Hey camera" for A camera and "tent"
for tint, and lands behind a 40MB vosk model. `SFSpeechLanguageModel` takes
the 1,412 sentences `tools/make_phrases.py` generates from the same tables
the grammar parses — so what it expects to hear and what this can
understand cannot drift apart — and that is worth seven commands.

Run it again after changing anything:

```bash
python3 tools/make_phrases.py > /tmp/phrases.txt
open tools/swift/CustomLM.app --args /tmp/heard.tsv /tmp/phrases.txt "$PWD"/clips*/*.wav
python3 tools/score_transcripts.py /tmp/heard.tsv clips clips-2 clips-asa
```

## Which speech engine

Undecided on purpose. `listening.py` gives whisper.cpp and vosk the same
shape, so the board picks the winner with a stopwatch rather than an
argument:

```bash
python3 tools/record_phrases.py clips/        # say them, in a real room
python3 tools/bench_listen.py clips/ -v       # race whatever is installed
```

Engines are found through the environment and skipped when absent:

```
WHISPER_BIN=/usr/local/bin/whisper-cli WHISPER_MODEL=models/ggml-tiny.en.bin
VOSK_MODEL=models/vosk-model-small-en-us-0.15
```

The benchmark scores **commands, not words**. "Five thousand six hundred"
and "5600" are different transcripts and the same command; a word error
rate would rank them apart and tell you nothing useful.

On a Mac, against 38 fresh clips of real speech (`clips-2/`), whisper.cpp
gets 33/38 and vosk 34/38, at 0.23s and 0.03s a clip. The nine clips in
`clips/` are a regression test, not a score — the parser was fixed until
they passed.

The remaining misses are the engines losing words, not the parser: "800 asa
on a" came back as "A hundred A's A on A."

**A camera that is not on the job is refused.** vosk heard "A camera" as "e
camera" and would have sent 5600 K to a camera nobody named — the worst
thing this can do. `--cameras A,B,C` refuses anything outside the job, and
a camera name that was said but lost ("tungsten on **i**") is refused rather
than falling back to whoever was addressed last.

Getting there took five parser fixes, all of them driven by what the
engines actually wrote (`tests/test_grammar.py`, WhatTheEnginesActuallySaid):
whisper punctuates ("EI-1600", where the hyphen must not read as a minus),
both engines hear "tint" as "ten", vosk spells letters as words ("camera
be", "see camera e i"), reads 709 as "seven oh nine", and writes "go back
two the look".

The whole language is about a hundred words, listed by
`vocabulary.words()` and built from the grammar itself, so it cannot drift.
An engine that accepts a grammar is held to exactly that list — it cannot
invent a "thousand" in the middle of a white balance.

## Known to be wrong

**"Show me log" writes the wrong variable.** `SDI1Processing` is the kind of
feed a connector carries (clean, processed, clone); the log-versus-look
choice is `SDI1Gamma`, and 709 is `SDI1ColorSpace`. Found by scraping
ARRI's simulators properly rather than grepping them by hand.

[docs/processing.md](docs/processing.md) has the whole table, what is still
unknown (how the CGI encodes those values, and which variable an ALEXA 35
honours), and the two-dump diff that settles it on a real camera.

## Untested, and known to be

**A sequence is not confirmed.** A preset sends several writes in a row and
moves on as soon as the camera answers — and `{"result": 1}` means accepted,
not applied. The fake cameras answer instantly, so the code looks right and
proves nothing. Sensor mode is the one to be suspicious of: it is slow, and
it changes which squeeze factors and framelines are even valid.

[docs/sequences.md](docs/sequences.md) has what to measure on a real camera
and what to build depending on the numbers.

## Deliberately not built

**Shutter as a time.** The camera can take an exposure time instead of an
angle (`ExposurePreferenceIsAngle`), and "one forty-eighth" could be
converted — but only using the camera's current frame rate, since 1/48 is
180° at 24fps and 172.8° at 25fps. Shutter is called out in degrees on this
crew's sets, essentially always, so the conversion would be a real chance
of being wrong in exchange for a phrase nobody says.

**Monitor-only flip.** `MonitorFlipMode` exists, but "flip it" has to mean
exactly one thing, and low mode settled that it means the recorded image.

## Not done yet

- The winner of that race is not wired into the CLI yet: it is still typed,
  not spoken
- `show me log` and `back to the look` write `SDI1Processing` /
  `SDI2Processing`, from ARRI's menu simulator (see
  [docs/simulator-names.md](docs/simulator-names.md)) — right namespace,
  but unconfirmed on a real camera until someone dumps one
- false colour, ND, shutter and frame rate have names but no phrases yet
- Enum settings need spoken names for their options (ND, frame rate,
  shutter angle)
- Guarded settings — record and format — are flagged but the policy is
  undecided
- `B camera match A`: read one camera, write another

## The clip sets

| | what it is |
| --- | --- |
| `clips/` | the first nine. A regression test, not a score: the parser was fixed until they passed |
| `clips-2/` | 38 fresh phrases, the honest number — whisper 33/38, vosk 34/38 |
| `clips-asa/` | ASA vs ISO vs EI, four ways each |

`clips-asa/` answered a question worth writing down: **the word makes no
difference** — all three came through on both engines. What failed was the
number, and only when it came first ("800 iso on a" → "e hundred iso on
a"). Every clip with the number at the end passed on both engines.

So the short form is fine for a colour temperature, where the number is
distinctive, and shakier for an ASA, where it is small and common.

```bash
WHISPER_BIN=$(which whisper-cli) WHISPER_MODEL=models/ggml-tiny.en.bin \
VOSK_MODEL=models/vosk-model-small-en-us-0.15 \
.venv/bin/python tools/bench_listen.py clips-2/ --cameras A,B,C
```

---

## Changelog

### 0.9.0

#### Playback

"A camera play" puts the camera into playback and plays the last clip.
From there:

- **Scrub forward**, said again to go faster: 2x, 4x, 8x … 512x.
  "Fast forward" means the same.
- **Scrub reverse**, the same backwards from 1x. "Rewind" and "scrub
  back" mean the same.
- A speed straight away: "fast forward 8x", "rewind 16 times".
- **Pause** and **play**. "Stop" pauses.
- **Next clip** and **previous clip**.
- **Back to live** (or "stop playback") leaves playback.

Each camera card in the console has the same controls as buttons, for
when it is too loud to be heard.

It is the camera's own playback, driven the way its Web Remote's
playback controls drive it. Playback only starts from standby, never
while the camera is recording, and nothing in it changes a setting or
goes into the undo history. Not yet tried on a real camera.

### 0.8.16

#### A play button for each setup

For a set too loud for the microphone, and for trying a setup out while
you work on it: each setup in **Setups** now has a **Play** button. With
one camera on the job it plays on that camera; with more, it asks which
camera, or all of them. Pressing it does exactly what saying "A camera"
and the setup's name does: the same steps in the same order, the same
refusals, the same line in the console (marked as the play button) and
the same one undo. What happened shows under the list. One setup plays
at a time.

#### "e go" to "h go" too

"e go", "f go", "g go" and "h go" now name cameras E to H, the way "a go"
to "d go" do.

### 0.8.15

#### "b go", "c go" and "d go" too

The same as "a go" in 0.8.14: "b go" is B camera, "c go" is C and "d go"
is D. A camera that isn't on the job is still refused rather than sent
somewhere else.

### 0.8.14

#### "a go" is A camera

The recogniser often writes "A camera" down as "a go" — "a go two times
anamorphic". With no "camera" in it, that went to whichever camera was
spoken to last, marked as assumed. Now "a go" names camera A, wherever
it is said: on its own, in your taught phrases, and alongside another
camera in one breath ("a go n 6 and B camera n 12").

### 0.8.13

#### A taught squeeze phrase is the whole lens

A phrase you taught AIcam for a lens — "A camera two times anamorphic"
meaning squeeze factor 2.0 — used to set only the squeeze in the project,
and left the desqueeze on the SDI outputs and the viewfinder as it was.
Now any taught phrase that sets only the squeeze does the whole lens
change: the squeeze in the project, and the desqueeze on SDI and the
viewfinder switched to match (on for anamorphic, off for spherical), in
the order the camera needs. The confirmation reads "2x anamorphic lens"
or "spherical lens" rather than "Squeeze factor: 2_0". One undo puts all
of it back.

### 0.8.12

#### A lens step in a setup is the whole lens

If you had taught AIcam your own phrase for a lens — "spherical" meaning
just the squeeze factor — a setup step "spherical" used your phrase, and
so changed the squeeze but left the desqueeze as it was. A setup's steps
are written in AIcam's own words, so a lens step there now always does
the whole lens change: squeeze and desqueeze, in the order the camera
needs. Said out loud, your taught phrase still means what you taught it.

### 0.8.11

#### A setup said without all of its name

"A camera go to Tamashi up" — the recogniser losing the "set" of "setup" —
was ignored. Now a phrase that would otherwise be refused, but names one
of your setups by its own words ("Tamashi", "Coral", "Cook"), runs that
setup. A phrase that already means something else is left alone: "load
the coral look" is still a look. If two setups share the words ("Tamashi
Day" and "Tamashi Night", and you only say "Tamashi"), nothing runs.

### 0.8.10

#### Magnification in the setup editor

Setups → Add step now has a Magnification section (100, 115, 120 and 150 %),
alongside sensor mode, lens and frameline. Any other value can be typed,
"magnification 117" say. Put it after the sensor mode: switching between
S35 and LF Open Gate puts magnification back to 100 %.

### 0.8.9

#### Magnification

"A camera magnification 115" sets the camera's master magnification
(100–200 %). "mag one fifteen" and "115 percent" work too, and it can be a
step in a setup: "open gate · spherical · frameline 1.78 · magnification
115". On a Mini LF, switching between S35 and LF Open Gate puts
magnification back to 100 %, so put it after the sensor mode in a setup.

### 0.8.8

#### Fixed: a setup's frameline still failed after a sensor reload

Going from S35 to LF Open Gate, a named setup reloaded the camera, set
the squeeze, and then stopped at the frameline: the camera had come back
but wasn't settled yet. It was still listing the S35 framelines, and it
briefly stopped answering while it caught up. AIcam now treats a reload
as finished only once the camera's frameline list has moved to the new
sensor mode, and it tries again if the camera doesn't answer just after.

A frameline that can't be put up is now named the way the camera's menu
names it, with the file in brackets: "ARRI 1.78 (ARRI S35OG 1.78.xml)".

### 0.8.7

#### Fixed: a setup's frameline failed straight after a sensor reload

A named setup that switched an ALEXA Mini LF from LF Open Gate to S35
reloaded the camera, set the squeeze, and then stopped at the frameline
with "could not finish FramelineLoad (-1030)". For a little while after
it comes back, the camera still lists the framelines for the sensor mode
it left, so AIcam picked one that no longer fit. Now, when the camera
refuses a frameline as not fitting, AIcam reads the list again and picks
again until it settles (up to 20 seconds), and right after a reload it
waits for the list to catch up. A failure now names the frameline file it
tried.

### 0.8.6

#### Setups can switch between S35 and LF Open Gate

On an ALEXA Mini LF, going between 3.4K S35 and 4.5K LF Open Gate makes
the camera reload its software — the same thing its own menu warns you
about. AIcam used to refuse any sensor change like that. Now a **named
setup** may make it: AIcam confirms the reload, waits for the camera to
come back on the new sensor mode, and carries on with the rest of the
setup. Undoing that setup may reload going back, too.

Said on its own — "A camera open gate" — a sensor change that needs a
reload is still refused, so a misheard phrase can't restart the camera.
Any other side effect, like a project rate or gamma change, is still
refused everywhere.

### 0.8.5

#### Fixed: anamorphic setups stopped at the desqueeze

On a real camera, a lens or setup going to an anamorphic squeeze changed
the squeeze but left the viewfinder desqueeze off, and stopped there. The
camera only lets desqueeze be switched on once the squeeze is already
anamorphic, and AIcam was sending both at once. Now the squeeze goes first
and the desqueeze after it (and the other way round going spherical), and
undo does the same.

### 0.8.4

#### Setups: your own list of changes, said by one name

Press **Setups** in the toolbar, then **+ Setup**. Give it a name you'd say
— "coral lens setup" — and add the steps, in the order you want them:

    1. sensor 3.4K S35
    2. two x anamorphic
    3. frameline 2.39
    4. look coral
    5. EI 800

Each step is written the way you'd say it to a camera, just without the
camera, and AIcam shows what each one does as you type it. Move steps up
and down, add or remove them, edit the setup later.

Then say **"A camera coral lens setup"** (or "coral lens setup on B", or
"all cameras coral lens setup"). The steps run in order on that camera.
If one doesn't work, AIcam stops there and says which, rather than
carrying on. One **"undo"** puts back everything the setup changed.

Setups are kept in `~/.config/aicam/setups.json`.

#### Lenses and sensor modes by voice — separately, or as one setup

Each of these changes only what it says:

- **The lens**: "A camera spherical", "A camera two x anamorphic", "A camera
  1.5x anamorphic" — the squeeze, and desqueeze on or off for the monitors
  and viewfinder to match. Nothing else.
- **The sensor mode**: "A camera sensor 3.4K", "A camera 3.4K S35", "A
  camera open gate", "A camera sensor UHD" — in the words the camera's own
  menu uses. If what you said fits more than one mode ("sensor 4.5K"),
  AIcam lists them and asks you to say which. A resolution on its own isn't
  enough ("3.2K" could be a colour temperature), so say "sensor" or S35, LF
  or open gate with it.
- **The frameline**: "A camera frameline 2.39", as before.

Say **"setup"** and a lens does all three: "A camera 2.39 two x anamorphic
setup", "A camera 1.78 spherical setup". That sets the sensor mode your
job shoots that lens in, the squeeze and desqueeze, and the frameline for
that lens — at the ratio you said, or the one already up. Which sensor
mode goes with which lens is written in `~/.config/aicam/lenses.json`, by
squeeze:

    {"sensor": {"1": "OPENGATE_LF", "1.5": "OPEN_GATE", "2": "OPEN_GATE"}}

(`OPENGATE_LF` is 4.5K LF 3:2 Open Gate, `OPEN_GATE` is 3.4K S35 3:2.)

One "undo" puts back whatever the last command changed, setup or not. If
the camera says a sensor mode change would do anything more — reload its
firmware, change the project rate — AIcam doesn't make it, and tells you
what it would have done.

#### Anamorphic framelines

"A camera frameline 2.39" now picks the frameline for the lens on the
camera — the 2x file on a 2x lens — and only from the ones the camera can
use in the sensor mode it's in. Before, most anamorphic framelines couldn't
be asked for by ratio at all. Framelines are reported by the name the
camera's menu shows: "ARRI 2.39 Ana 2.0x".

### 0.8.3

#### Tested on a real ALEXA, and fixed where it was wrong

Until now AIcam had only ever talked to fake cameras built from ARRI's menu
simulators. On a real ALEXA Mini LF, one assumption turned out to be wrong:
a real camera publishes the choices in a list setting — EI, ND, gamma,
centre mark — as numbered positions, never by name. And when it is sent a
name, it doesn't refuse it: it picks the first option and says it worked.

What that meant for 0.8.2 on a real camera:

- **"n 6" took the ND out**, and "flip it" set no flip — both reported as done.
- Show me log, 709 and the look, the centre mark, shading and frame rate
  were refused, as if the camera didn't have them.
- Loading a look switched the camera to a look slot that doesn't exist, and
  reported success.
- Framelines could not be loaded at all.

Now AIcam reads each camera's own names for its options from the camera,
and sends what the camera's own Web Remote sends. **Every change is read
back**, so a change the camera accepted but didn't make is reported, never
claimed. Framelines and looks load the way the Web Remote loads them, and
undo puts them back. Asking for a frameline by ratio picks the one for the
sensor format you're in. Presets remember names, so a preset saved on one
model means the same thing on another. A camera now says which letter it
is when AIcam finds it.

If a camera is set to copy SDI 1 onto SDI 2, AIcam sets SDI 1 and lets
SDI 2 follow.

All of the above was checked on the Mini LF, with real phrases, and undone
again. White balance, tint and shutter already worked, and still do.

Frame rate goes the same tested way as EI, but changing a camera's project
rate hasn't itself been tried on a real one yet.

### 0.8.2

#### When the Mac can't recognise speech, it says so

AIcam listens on the Mac itself, so nothing said on set leaves it. That
needs Apple's on-device English speech model, and a Mac that hasn't got
it used to fail without a word: you held the button, spoke, and were
told it "heard sound but nothing it knows", as if the sentence were the
problem. Now it says at startup that the model is missing and that
turning on Dictation in System Settings → Keyboard downloads it. If the
recogniser gives up partway, it says that too, instead of blaming the
words.

#### The camera descriptions are in the download

Camera Controls can describe an ALEXA 35, Mini LF, ALEXA Mini or AMIRA
you have never connected to, from ARRI's own menu simulators. Every
release until now shipped without those descriptions, so with no camera
connected there was nothing to describe. They're in the app now, with
the corrected ranges from 0.7.1, and the build refuses to make an app
that hasn't got them.

### 0.8.1

#### "3200 K" works again

0.8.0 stopped understanding a colour temperature with anything unfamiliar
beside it. That included **"3200 K"**, which is how Apple's recogniser
writes "thirty-two hundred kelvin", so "A camera 3200 kelvin" was heard
perfectly well and then refused. Ordinary talk around the number was
refused too: "can we get 3200 on all of them", "a camera 5600 now". All
of it worked in 0.7.1, and all of it works again.

"K" is now a word for kelvin in its own right, in every spelling the
recogniser uses: 3200 K, 3200K, 5,600 K.

The protection 0.8.0 added is kept, narrowed to where the problem was. A
number in white balance range is white balance, whatever is said around
it. Below that range, where the app has to choose between shutter and
ASA, an unfamiliar word straight after the number is still refused, so
"A camera 125 anamorphic" doesn't quietly set the shutter. Name the
setting and it goes: "shutter 180 now".

Every phrase the recogniser is trained on, and every phrase in the
recorded test clips, is now checked on every change: none of them may be
refused for a word the app didn't know. That check would have stopped
0.8.0.

#### Check for updates

There's a **Check for Updates…** item in the menu. It asks whether a
newer AIcam has been published and, if there is one, lists what changed
and offers the download. It only asks when you choose it: nothing checks
on its own, so the app stays quiet on a camera network with no internet.

### 0.8.0

#### Asking for a frame rate set the shutter

"A camera twenty four frames" set the **shutter to 24°** — nearly three
stops under, strobing, and reported as done. Same for "24 fps" and
"frame rate twenty four".

Nothing knew the word *frames*, so it was dropped. The bare 24 then fell
to the rule that works a setting out from the number alone, and shutter
was the only setting with 24 in its range. It resolved cleanly to exactly
the wrong thing, and the confirmation gave no hint the shutter had moved.

Two fixes, because the second one is the real one:

**Frame rate is a setting now.** "A camera twenty four frames", "48 fps",
"frame rate twenty five". It writes the project rate, resolved against
the list the camera publishes for it — so an ALEXA 35 takes 47.952 and an
AMIRA is told it has not got it, with its own rates listed back. A Mini
LF publishes no project rate at all and is refused outright rather than
guessed at. "Fifty frames" means 50, never 50i.

Off-speed (sensor) rate is deliberately not included: no camera
catalogue publishes a range for it, so there would be nothing to check a
spoken number against.

This is worked out from ARRI's own menu simulators and has not yet been
tried on a camera. If the menu doesn't move to the rate you asked for,
that is worth reporting.

**A word it does not know is no longer ignored.** When the setting had to
be worked out from the number, a leftover word now refuses the phrase —
"A camera 125 anamorphic" answers *do not know anamorphic* instead of
quietly setting the shutter. A phrase that names its setting is
unaffected: "125 degrees anamorphic" still sets the shutter, because
nothing was guessed. The grammar could always spot the discarded word;
it just had no say in whether to act.

#### An icon

AIcam has one. It lives in the menu bar, so the Dock never shows it, but
Finder, the Applications folder and the microphone prompt do.

### 0.7.1

Withdraws 0.7.0, which should not have gone out. Nothing in it changed
how the app behaved, and 0.7.1 is 0.6.0's behaviour with the fixes below.

#### The shipped camera catalogues had 22 wrong ranges

`data/models/*.json` is scraped from ARRI's public menu simulators, which
write 11000 as `11E3`. The scraper's number pattern stopped at the
digits, so it read that as **11** — and every white balance range in the
files said 2 to 11 kelvin. Also caught: the user rectangle bounds, which
said 0 to 1 rather than 0 to 1000.

Nothing read those numbers, so nothing behaved wrongly. They were still
wrong in files that exist to be believed, and the next thing to trust
them would have been the one to find out.

#### A camera can say which letter it is

An ALEXA 35, an ALEXA Mini and a Mini LF publish `CameraIndex` — the
A/B/C set in the camera's own menu — and a discovery sweep now reads it.
Everywhere else the letter is worked out from the address, A at .200 and
B at .201, which is one crew's convention rather than a fact: a job that
numbers its cameras differently got every name wrong while looking
entirely normal.

An AMIRA does not publish it, so this is an improvement where it is
available rather than a replacement for the convention. A letter that is
not a single letter is ignored, because a wrong one would put a command
on the wrong camera.

### 0.6.0

The theme of this one is values the app decided instead of asked for.
Three of them were wrong, one of them on every camera, and the reason
none had been caught is the same reason "show me log" survived three
releases: the fake cameras held the same beliefs the app did.

#### The exposure index was wrong on every model

The camera takes an EI as a position in its own list. AIcam carried one
hardcoded list of sixteen and sent a position in that. The lists are not
the same — an AMIRA and an ALEXA Mini have no EI 1000, a Mini LF starts
at 200 rather than 160, an ALEXA 35 has four low-noise entries after
4800 — so:

| | wrong |
| --- | --- |
| Mini LF | **16 of 16** — say 800, get 1000 |
| AMIRA, ALEXA Mini | 8 of 16 — say 1000, get 1280 |
| ALEXA 35 | 1 of 16 — 6400 reached into the low-noise entries |

A third of a stop to a stop out, accepted by the camera, reported as
done. Enhanced sensitivity was out by one on the 35 for the same reason.

The list is read off the camera now and the spoken number matched against
it. A camera that has not got that EI refuses and lists what it has. A
camera that publishes no list falls back to the shipped table and says in
the result that it did, because the shipped table is the thing that was
wrong.

#### A preset is not sent unless the camera has all of it

Presets are saved from one body and spoken at another, and the models do
not carry the same values: a 2x anamorphic desqueeze is `1_33`, which an
ALEXA 35, an AMIRA and an ALEXA Mini have and a Mini LF has not. It used
to be posted anyway and left to the camera to refuse — but an ARRI camera
answers `{"result": 1}` for ACCEPTED, not applied, so a preset made for
another body could report as done having changed nothing.

Now the camera is asked first, and a preset it cannot take is refused
whole, naming the setting: *"this camera has not got LensSqueezeFactor
1_33 — nothing was sent"*. Same rule as two instructions in one breath.

ND and the recorded-image flip were checked for the same fault and are
clean: they are written by name rather than by position, and every value
the language writes exists on all four models.

#### Looks and framelines can be asked for by name

- **A look can be loaded by name.** "A camera load the commercial look",
  "A camera look vibrant", "A camera look lcc 709". The camera is asked
  what it has and the words are matched against the installed list. A
  look is written by its POSITION, though, so a wrong one is accepted
  rather than refused — the write is read back, and what gets reported is
  the name the camera says is loaded afterwards.
- **"The look" still means the look.** "Show me the look" and "go back to
  the look" are unchanged. The rule is what is left in the sentence:
  nothing, and it is that command; a word, and the word names a file.
  Vosk writes "to" as "two", so the leftover is judged in the same
  spelling the intent was matched in, or "go back two the look" would
  have loaded a look called two.
- **A frameline can be asked for by name.** A file holding several
  rectangles — a 16:9, a 9:16 and a 1:1 for one delivery — has no single
  ratio, and a ratio was the only way to ask. Say a distinctive word from
  the file name instead: "A camera frameline spherical". A word that
  matches nothing is dropped rather than refused, and two files answering
  equally well is a refusal listing both — never a silent pick.
- **A file name holding several ratios no longer invents one.**
  `Spherical_16-9_9-16_1-1.xml` had the "9" and the "9" out of the middle
  of it read as 9.90 and was offered in refusals as a ratio that camera
  had. A name carries a ratio only when it carries exactly one.
- **Framelines and looks share one matcher.** The row is scanned for the
  file name rather than indexed into, which turned out to be necessary
  rather than careful: there are THREE row shapes across the four
  cameras, and the 35 calls its looks `.ALF4` rather than `.aml`.

#### The test doubles can disagree with the app now

- **The fake cameras no longer import the app's EI table.** It opened
  `EI_TABLE = SELECTABLE_EI + ES_EI` — the stand-in and the thing it
  stood in for holding one belief between them. Each fake now publishes
  its own model's list, from the catalogue.
- **The fixture generator writes both copies.** The Swift tests read the
  shared fixture from their own bundle and it was kept in step by hand,
  so a fixture written to one copy left the Swift side held to the last
  one — exactly the drift the fixture exists to catch.

#### Also

- **A voice coverage sheet**, generated by `tools/reference_sheet.py`
  from the language file and the model catalogues: every menu item that
  can be spoken to, the ten reachable only inside a saved preset, and
  seven menu areas on all four cameras that nothing can be said to yet.

#### What is still not right

- **Accepted is not applied.** `{"result": 1}` means the camera took the
  write, not that it did anything. Only the look path reads back. Whether
  a read-back is reliable enough to do everywhere needs a camera.
- **The AMIRA's frameline gate.** `SDICenterMark` has no OFF, so "no
  centre mark" there has no value to write.
- **Discovery and the frameline tables are still unconfirmed.** ARRI's
  simulators mark the file tables as local, so nothing has yet proved a
  real camera publishes them over the CGI.

### 0.5.0

- **“Show me log” and “show me 709” work.** They wrote
  `SDI1Processing`, which is the kind of feed a connector carries, not
  the log-versus-look choice — so every ALEXA would have refused them.
  The right variable depends on the camera, and there is no way to know
  it without asking, so the camera is now asked: `/all.cgi` is read
  before the write, and what goes out is the first name that camera has
  carrying the first value that name takes. An AMIRA gets
  `SDI1PathProcessing`, a Mini LF `SDI1Gamma`, an ALEXA 35
  `SDI1GammaPIA` with LogC4, and the 35's finder
  `EVFMonitorPathProcessingPia`, which has no plain LOOK.
- **709 is two writes**, because it is not a processing mode on any
  ALEXA: the look, and the colour space to REC709.
- **The centre mark, the level and the outside shading were wrong on the
  older cameras** for the same reason — an AMIRA spells it
  `SDICenterMark`, not `SDI1CenterMark` — and are fixed by the same
  change.
- **A camera that cannot do something says so.** An ALEXA Mini has no
  centre mark on its SDI outputs under any spelling; “centre dot” there
  now answers “this camera has nothing that does that” rather than
  failing on the wire and looking like a network fault.

#### What is still not right

Most of what this list held is now fixed. What is left needs a camera,
not a decision.

- **Whether the CGI takes an enum by name or by index.** Everything
  writes the option name, which is what `/all.cgi` publishes. The reason
  to doubt it is `ExposureIndex`: the simulator lists `EI_160`, and a
  real camera takes an integer index instead. If these are indices too,
  the shape of the fix is unchanged and the values move.
  `tools/check_camera.py --write` settles it in one run.
- **Which of two variables an ALEXA 35 honours.** It has both
  `SDI1Gamma` and `SDI1GammaPIA`. This writes the Pia one, because LogC4
  is what a 35 records; only a camera can say whether that is the one
  that moves the picture.
- **The AMIRA gates its centre mark behind framelines being on**, and
  its `SDICenterMark` publishes no `OFF`. So “no centre mark” there has
  no value to write and needs another mechanism — which no amount of
  choosing the right variable name fixes. See `docs/surfaces.md`.
- **A sequence is not confirmed.** A preset sends its writes one after
  another and moves on when the camera answers, and that answer means
  accepted rather than applied. See `docs/sequences.md`.
- **Discovery has never met a real camera.** The 1.2 second timeout is
  taste rather than measurement. See `docs/discovery.md`.

### 0.4.0

- **A drawn menu bar icon** — a camera with a waveform through it — in
  place of the system waveform glyph. It is a template image, which means
  the artwork is black and macOS paints it: light on a dark menu bar,
  dark on a light one, inverted while the menu is open. Listening is the
  same shape knocked out of a filled slab rather than a tint, because a
  tint is what the system already uses for everything else and this has
  to be readable from across a cart.
- **A phrase is no longer “already taken” because a word was thrown
  away.** Teaching “a camera go 125 anamorphic” for a 1.25× squeeze was
  refused as already meaning shutter 125 — which it only does because the
  grammar discards words it does not know, so the anamorphic went on the
  floor and the 125 read as an angle. A phrase carrying a word it does
  not understand is free to be given one. A phrase it understands
  completely is still protected.
- **A taught phrase that writes something the camera will not take says
  so**, under the phrase, in red, with the nearest value the camera does
  offer as a button. Pressing it repoints the phrase; the wording was
  never the problem. Nothing can be taught a value the setting does not
  list any more either. This is not hypothetical: four phrases on the
  machine this was built on wrote squeeze factors of 1_3 and 1_5, which
  no ALEXA has ever offered, because they were taught against a stand-in
  whose list was wrong.
- **For anyone with a camera to hand**: `tools/check_camera.py` reads
  `/all.cgi`, keeps the dump, and holds what ARRI's simulators say
  against what the camera actually publishes — every variable this app
  may write, whether it is there, and what it takes. With `--write` it
  tries each one, reads it back, times it and puts it back. See
  `docs/on-a-camera.md`.

#### What is still not right

The shape of this got clearer, and worse, since 0.3.0. The variable names
in the language are an ALEXA 35's, and about half the overlays are wrong
on at least one other camera — the AMIRA and the ALEXA Mini do not
number their SDI settings at all. `docs/surfaces.md` has the table;
`tests/test_against_the_models.py` holds six failing cases as the score.

- **“Show me log” and “show me 709” write the wrong variable**, on every
  model. `SDI1Processing` is the kind of feed a connector carries; the
  log-versus-look choice is `SDI1PathProcessing`, `SDI1Gamma` or
  `SDI1GammaPIA` depending on the camera. 709 is not a processing mode at
  all — it lives in `SDI1ColorSpace`. See `docs/processing.md`.
- **The viewfinder is wrong on an ALEXA 35 too.** 0.3.0 said the finder
  side was fine; that is true of the AMIRA, the Mini and the Mini LF. On
  a 35 the live variable is `EVFMonitorPathProcessingPia`, and it has no
  plain `LOOK`.
- **The centre mark, the level and the outside shading are wrong on the
  older cameras**, which spell them `SDICenterMark` rather than
  `SDI1CenterMark`. An ALEXA Mini appears to have no SDI centre mark at
  all, and the AMIRA gates its centre mark behind framelines being on,
  which no amount of choosing the right variable name fixes.
- **A sequence is not confirmed.** A preset sends its writes one after
  another and moves on when the camera answers, and that answer means
  accepted rather than applied. See `docs/sequences.md`.
- **Discovery has never met a real camera.** The 1.2 second timeout is
  taste rather than measurement. See `docs/discovery.md`.

### 0.3.0

- **Find cameras.** Instead of typing an address, a sweep of the network
  this Mac is actually on, keeping whatever answers the way an ALEXA
  does — with its model and serial, added to the next free letter at the
  address it answered on. It does not use the app's default addresses to
  look: those are one crew's convention, and the machine is usually
  somewhere else entirely, so the networks searched are read from the
  Mac's own interfaces and named on screen. What counts as a camera is
  the shape of the answer rather than the status code, because plenty of
  things on a network return 200 and a printer in the camera list would
  be worse than an empty one. Nothing is written during a sweep; it reads
  `/all.cgi` and nothing else.
- **A sweep macOS has not allowed says so.** The first time, macOS asks
  whether AIcam may find devices on the local network — and until it is
  allowed, every request fails instantly and the result looks exactly
  like a network with no cameras on it. The difference is the clock: 254
  addresses take about seven seconds when the requests really go out and
  under two when they do not. A result that came back too fast points at
  System Settings, and says to quit from the menu bar icon rather than
  just closing the window, because the permission only reaches a new
  process.

  **macOS asks again after every update**, this one included. If Find
  cameras comes back instantly having found nothing, that is what
  happened.

#### What is still not right

- **Discovery has never met a real camera.** The mechanism is tested —
  against stand-ins answering over HTTP, and against a real router, which
  is correctly not listed — but no ALEXA has answered a sweep. The
  timeout of 1.2 seconds is taste rather than measurement, and a camera
  slower than that is missed silently, which looks identical to an empty
  network. `docs/discovery.md` lists what a camera has to settle.
- **“Show me log” and “show me 709” write the wrong variable.**
  `SDI1Processing` is the kind of feed a connector carries; the
  log-versus-look choice is `SDI1Gamma` — and it is spelled differently
  on every camera generation. Everything else on the SDI side works; this
  one needs a real camera to confirm how the values are encoded before it
  is changed. See `docs/processing.md`.
- **A sequence is not confirmed.** A preset sends its writes one after
  another and moves on when the camera answers, and that answer means
  accepted rather than applied. See `docs/sequences.md`.

### 0.2.0

- **Two instructions in one breath.** “A camera n 6 and B camera n 12”
  is two instructions, and each camera gets what was said to it. It used
  to collect every camera named into one list and apply the first
  instruction to all of them: both cameras got N6, and the app reported
  success — a wrong write nobody was told about. Naming two cameras for
  one change still means what it reads (“A camera and B camera 5600
  kelvin”), because what tells the two apart is whether anything was
  said between the two names. If any part of the sentence is refused,
  none of it is sent.
- **“A camera and B camera 5600 kelvin” works.** It was refused as
  “no value heard”: “and” is a number word, for “one hundred and
  eighty”, and a stray one made a junk number that failed the whole
  phrase.
- **A walkthrough, on two cameras that are not there.** Nineteen pages
  that dim the window and point at the control each one is about, run
  against two practice cameras living inside the Mac. They are not on the
  network, and for the length of it the real ones are neither written nor
  read — so a page can ask you to hold the key and say “A camera 5600
  kelvin”, and the card moves with nothing at stake. Every phrase it
  asks for is the real grammar, through the real recogniser. It opens
  once, on the first launch, and stays in the menu; skipping, finishing
  or simply closing the console all end it and put the job's cameras
  back.
- **No cameras until you add them.** A new copy used to invent A, B and C
  and show all three reporting “not answering”, which is the app making
  up a rig nobody told it about. The console now says there are none and
  offers the button, and a command with nowhere to go is refused with
  what to do about it rather than failing on the wire.
- **“What it can be told” is now Camera Controls**, which is what it is.
- **Teaching it your words** was two unexplained boxes, the second of
  which had to be a phrase you already knew by heart. It is two numbered
  steps now: the phrase you say, and the one it already knows — with a
  list to pick that one from, and a line under it saying what it actually
  does, checked as you type by the same rule that decides whether the
  button works. Presets moved to their own tab, since they were never the
  same idea.
- **Open AIcam when this Mac logs in.** A cart Mac gets power-cycled, and
  a menu bar app nobody remembers to launch is a hotkey that does nothing
  at the worst moment. The switch is in Settings and the login item is
  the operator's: macOS lists it in General › Login Items, and turning
  it off there turns the switch off here.
- **Buy Me a Beer**, in the menu and in Settings. A QR code, deliberately
  not a link — the app does not send anybody to a payment page.
- **A settings file written by an older copy survives an update.** It was
  being thrown away whole, cameras and all, if it was missing any key
  that had been added since.

#### What is still not right

Both carried over from 0.1.0, both waiting on a real camera rather than a
guess.

- **“Show me log” and “show me 709” write the wrong variable.**
  `SDI1Processing` is the kind of feed a connector carries; the
  log-versus-look choice is `SDI1Gamma` — and it is spelled differently
  on every camera generation. Everything else on the SDI side works; this
  one needs a real camera to confirm how the values are encoded before it
  is changed. See `docs/processing.md`.
- **A sequence is not confirmed.** A preset sends its writes one after
  another and moves on when the camera answers, and that answer means
  accepted rather than applied. See `docs/sequences.md`.

### 0.1.0

First release of the cart tool.

- **It lives in the menu bar.** On set the app is never the thing you are
  looking at, so there is no window in the way: a hotkey a Stream Deck can
  send starts it listening from inside any application, and `aicam://listen`
  does the same for anything that can open a URL.
- **It answers on top of everything.** What it heard and what it did appear
  in the top right of the main display, over whatever is in front —
  including a full-screen app, which is where the monitoring software
  lives. A refusal stays longer than a success, because a refusal is
  something to read.
- **Voice.** White balance, tint, ASA and ES, shutter angle, ND, the
  monitoring path, the centre mark, the level, outside shading, framelines
  by ratio, and the flip and flop for Steadicam low mode — said the way a
  set says them. "5600 on a", "n twelve", "three twenty ASA", "A camera go
  to low mode".
- **The monitors and the viewfinder are separate.** "Show me log" is the
  monitors; the finder is only ever included when it is named, because it
  is the operator's own picture.
- **Undo.** Every write reads what was there first, so "undo that" puts it
  back — including a preset, and including a look that was a LUT.
- **Presets** captured from a camera somebody has already set up by hand:
  what "anamorphic" means is the job's business, not the program's.
- **Teaching.** A phrase can be taught to mean one that already works, and
  a setting nothing says yet can be given words — with the values read from
  the camera rather than typed and hoped for.
- **Camera Controls**: every setting the app may write, with the
  phrases that reach it and a mark against the ones nothing says.
- **Camera models it has never met.** The settings of an ALEXA 35, a Mini
  LF, an ALEXA Mini and an AMIRA ship with the app, read from ARRI's own
  menu simulators, so the training screen works at home with nothing
  plugged in. A camera actually on the network beats them, and is
  remembered.
- **It cannot format a card, stop a take, or reboot a camera.** Thirty-one
  variables are writable, checked at the last point before the wire, under
  the grammar and under anything taught on the day.

#### What is not right yet

- **"Show me log" and "show me 709" write the wrong variable.**
  `SDI1Processing` is the kind of feed a connector carries; the
  log-versus-look choice is `SDI1Gamma` — and it is spelled differently on
  every camera generation. Everything else on the SDI side works; this one
  needs a real camera to confirm how the values are encoded before it is
  changed. See `docs/processing.md`.
- **A sequence is not confirmed.** A preset sends its writes one after
  another and moves on when the camera answers, and that answer means
  accepted rather than applied. See `docs/sequences.md`.
