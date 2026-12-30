# strigoi

Live-coded music for [Blood](https://github.com/anomalyco/blood). Write a pattern, save the file, and the beat changes while it plays.

```js
setcpm(124/4)

drums: s("bd*4, [~ cp]*2, hh*8").gain(.8)
bass:  note("<c2 eb2>(3,8)").s("sawtooth").lpf(sine.range(200, 2000).slow(4))
```

The patterns follow [Strudel](https://strudel.cc) and [TidalCycles](https://tidalcycles.org), so many simple Strudel songs run unchanged. This is an independent implementation in Blood and contains no Strudel code.

## Play

You need a Mac with Apple Silicon and macOS 15 or newer, or Linux. strigoi is not tested on Windows. Then install three things:

- **A C toolchain**, which Blood builds with. On a Mac, run `xcode-select --install`. On Linux, install Clang 16 or newer.
- **Blood 0.0.26.** Its [installer](https://github.com/anomalyco/blood#get-started) does not add `blood` to your `PATH`, so run the second line too, and put it in your shell profile to keep it:

  ```sh
  curl -fsSL https://blood-lang.org/install.sh | sh
  export PATH="$HOME/.blood/bin:$HOME/.local/bin:$PATH"
  ```

- **An audio player.** `ffplay` comes with ffmpeg (`brew install ffmpeg` on a Mac, `sudo apt install ffmpeg` on Debian or Ubuntu). `play` from sox works too, and so do `pw-cat` and `aplay` on Linux.

Then play a song:

```sh
git clone https://github.com/dylangroos/strigoi
cd strigoi
blood run -- songs/first.strigoi
```

Edit `songs/first.strigoi` and save. If the new version has a mistake, strigoi shows the line and column, and the last good version plays on. In a terminal, the steps you hear light up in the text.

To have `strigoi` as a command everywhere, build it into a folder on your `PATH`:

```sh
mkdir -p ~/.local/bin
blood build -o ~/.local/bin/strigoi
strigoi songs/first.strigoi
strigoi render songs/acid.strigoi acid.wav --cycles 32
strigoi events songs/acid.strigoi
```

A song is any text file, so `strigoi my-song.strigoi` works from any folder.

## Patterns

| Write | Hear |
|---|---|
| `bd sd hh` | three equal steps in one cycle |
| `bd [hh hh]` | a group inside one step |
| `<c2 eb2>` | one step per cycle, in turn |
| `hh*4`, `hh/2` | faster, slower |
| `bd(3,8)`, `bd(3,8,2)` | 3 hits spread over 8 steps, starting 2 late |
| `~` | rest |
| `a!3`, `a@3`, `a _` | repeat, longer, hold |
| `bd, hh*8` | both at once |
| `bd \| sd` | pick one each cycle |
| `hh?`, `hh?0.2` | drop at random |
| `{a b c}%4` | four steps per cycle from three |
| `0 .. 7` | count, inside one step |
| `sd:2`, `sd:2:.5` | variation 2, at gain .5 |

Numbers in most functions can be patterns too: `.fast("<1 2>")`.

**Sounds:** `bd sd cp hh oh rim lt mt ht cr rd cb sh`, `sine sawtooth square triangle supersaw white pluck`. `piano` plays `pluck`.

**Controls**

| For | Names |
|---|---|
| Notes | `s n note gain velocity postgain pan clip speed detune` |
| Volume over time | `attack decay sustain release adsr tremolo tremolosync tremolodepth` |
| Filters | `lpf lpq hpf hpq bpf bpq` |
| Filter over time | `lpenv lpattack lpdecay lpsustain lprelease` |
| Pitch over time | `vib vibmod penv pattack pdecay` |
| FM | `fm fmh fmattack fmdecay fmsustain` |
| Dirt | `distort crush coarse noise` |
| Space | `room size delay delaytime delayfeedback` |
| Sidechain | `orbit duckorbit duckattack duckdepth` |

`s("bd*4").duckorbit(2)` turns down every sound with `.orbit(2)` on each kick.

**Functions**

| For | Names |
|---|---|
| Speed and time | `fast slow early late hurry cpm swing swingBy ply segment inside outside` |
| Order | `rev palindrome iter iterBack brak press pressBy` |
| Pieces of a cycle | `zoom compress linger fastGap ribbon repeatCycles` |
| Now and then | `every firstOf lastOf when chunk chunkBack fastChunk` |
| By chance | `sometimes often rarely almostNever almostAlways sometimesBy someCycles someCyclesBy degrade degradeBy` |
| Layers | `off echo stut superimpose layer jux juxBy` |
| Rhythm | `struct mask euclid euclidRot reset restart` |
| Choosing | `pick pickmod pickRestart pickReset inhabit pickF arp` |
| Numbers and notes | `add sub mul div range scale transpose` |
| Building | `stack cat seq stepcat arrange run chooseCycles` |

**Signals:** `sine cosine saw isaw tri square rand perlin irand(n) brand brandBy(p)`. Add a `2`, as in `sine2`, to run from -1 to 1.

`setcpm(30)` sets cycles per minute. `name:` starts a part, `_name:` mutes it, and `let` names a value.

## Different from Strudel

- No sample packs, chord `voicing` or `vowel` yet. `bank` is accepted and ignored.
- Reverb and delay settings are shared by the whole song, not kept per orbit, and ducking does not turn down their tails.
- FM, vibrato and the pitch envelope do not change drums or `pluck`.
- `pick` and its relatives take a list, not named patterns.
- A rhythm with more hits than steps, such as `bd(8,5)`, fills every step.
- Random choices differ from Strudel's, but repeat the same way every time.
- `.add("7")` on notes adds semitones; Strudel asks for `.add(note("7"))`, which works here too.

## Use it from Blood

```sh
blood pkg add github:dylangroos/strigoi@v0.2.1
```

There is nothing to approve: the library has no access to files, the network or anything else on the computer. A complete `main.blood` for an app made with `blood new app`:

```blood
namespace app

pub fn main() needs { std.sys.Stdio } fails { strigoi.Problem, std.sys.IoError } {
    let song = strigoi.eval("s(\"bd*4, hh*8\")")?
    let made = strigoi.record(move song, 4)
    std.sys.Stdio.write_out("${made.samples.len() / 2} frames of music\n")?
}
```

`strigoi.record` makes a finished recording, `strigoi.to_wav` turns its samples into a WAV file, and `strigoi.Engine` makes sound a block at a time. `Song.query` lists the events in a span of time.

## License

MIT
