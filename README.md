# strigoi

Live-coded music for [Blood](https://github.com/anomalyco/blood). Edit the song, save, and the beat changes while it plays.

**[Play it in your browser](https://strigoi.grove.wtf)** · [Docs](https://strigoi.grove.wtf/docs) · [Changelog](.github/CHANGELOG.md)

```js
setcpm(124/4)

drums: s("bd*4, [~ cp]*2, hh*8").gain(.8)
bass:  note("<c2 eb2>(3,8)").s("sawtooth").lpf(sine.range(200, 2000).slow(4))
```

## Run it

You need [Blood 0.0.26](https://github.com/anomalyco/blood#get-started) with `blood` on your `PATH`, and `ffmpeg` to hear it. On a Mac: Apple Silicon, macOS 15 or newer, and the Xcode Command Line Tools. On Linux: Clang 16 or newer.

```sh
git clone https://github.com/dylangroos/strigoi
cd strigoi
blood run -- songs/first.strigoi
```

Now change `songs/first.strigoi` and save.

## Use it from Blood

```sh
blood pkg add github:dylangroos/strigoi@v0.3.0
```

See the [library docs](https://strigoi.grove.wtf/docs/library) for a complete example.

## Credits

The patterns follow [Strudel](https://strudel.cc) and [TidalCycles](https://tidalcycles.org). This is an independent implementation and contains no Strudel code.

MIT license.
