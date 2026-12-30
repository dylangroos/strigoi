# Changelog

## 0.3.0

**Samples**

- `samples('./drums')` plays the WAV files in a folder, and `samples({ amen: 'amen.wav' }, './loops')` names them one by one. A name can have several files, or one for each of several notes. Paths start at the song's own folder. Files on the web can't be fetched yet.
- `chop`, `striate`, `slice`, `splice`, `fit` and `loopAt` cut and stretch samples as in Strudel. `slice` and `splice` also take a list of places to cut, and a slice number past the last piece starts again at the first.
- `begin`, `end`, `loop`, `loopBegin`, `loopEnd` and `unit` choose what part of a sample plays, and a negative `speed` plays it backwards.
- `cut` makes sounds stop each other, samples or not, such as an open and a closed hi-hat.
- `await` before `samples(...)` is allowed and does nothing.
- `songs/chop.strigoi` cuts up a drum loop made with strigoi.

**Library**

- The library still opens no files. `Song.needed` lists the ones a song plays, `Clip.from_wav` reads the bytes of one, and `Engine.clips` and `record_with` take them.

## 0.2.2

**Playing**

- If an audio player does not start, strigoi now tries the next one. On Ubuntu 24.04 it used to stop with "Broken pipe".
- Long messages are no longer cut off in windows at least 72 columns wide, and `strigoi --version` prints the version.
- A misspelled sound, note or scale is reported with its line when you save, and the last good version plays on. It used to replace the music with silence.
- `events` warns about words that cannot be played, and `render` refuses them, as well as songs that are too dense.
- Tabs keep their width in the live view.
- Recordings last until the final notes and echoes have died away.

**Song language**

- `room(".5:4")`, `lpf("800:10")`, `delay(".5:.125:.8")`, `fm("4:2")` and `vib("4:.2")` set the controls that belong together, as in Strudel.
- `hh:<0 1>` takes its number from a pattern. It used to be able to play a different drum.
- Note names can be added to, as in `"c3 e3".add("<0 7>")`.
- `scale` works on `note`, moves note names to the nearest step, and rounds fractions up, as in Strudel.
- `swingBy` with a pattern of amounts changes once per cycle, as in Strudel.
- `_pianoroll({...})` and other display calls accept any options.
- Curly quotes, `samples(...)`, amounts that would play nothing, and chains of calls that are too long now get a clear message.

**Sound**

- A held note is no longer cut off when more than 64 notes ring at once. The quietest note makes room instead, and fades out.
- `supersaw` stays wide when it is filtered.
- Echoes keep their bass, so `delay` sounds fuller than before.
- `bpf` stays at the same level as `bpq` makes it narrower.
- The cowbell follows `note`, and `cb:1`, `cb:2` and so on are tuned higher, like the other drums.

**Safety**

- Control characters in a song are never printed to the terminal.
- A song that would need an extreme amount of memory is refused with a message.

**Library**

- `strigoi.load` runs a song text and refuses one that names a sound, note or scale that does not exist. `Song.check` does only that check.
- A tempo of zero plays at the usual tempo, and a control slot out of range is ignored. Both used to stop the program.

## 0.2.1

- Songs nested too deeply are refused with a message and no longer run out of stack.

## 0.2.0

- FM, vibrato, pitch and filter envelopes, band-pass filters, tremolo, sidechain ducking and more effects.
- Swing, `pick`, `arp`, `zoom`, `stepcat` and many more pattern functions.

## 0.1.0

- First version: mini-notation, the song language, the synth, and the `strigoi` command.
