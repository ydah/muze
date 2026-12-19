<div align="center">

# Muze

<p align="center">
  <a href="https://rubygems.org/gems/muze"><img src="https://img.shields.io/gem/v/muze?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/muze"><img src="https://img.shields.io/gem/dt/muze?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="muze.gemspec"><img src="https://img.shields.io/badge/Ruby-3.1%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.1.0"></a>
  <a href="https://github.com/ydah/muze/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/muze/ci.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/muze/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/muze/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/muze/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/muze/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/muze/issues"><img src="https://img.shields.io/github/issues/ydah/muze?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#installation">Installation</a> · <a href="#quick-start">Quick Start</a> · <a href="#development">Development</a> · <a href="#license">License</a>
</p>

</div>

Muze is a Ruby audio feature extraction library that provides a full pipeline from audio loading to spectral analysis, feature extraction, rhythm analysis, effects, and lightweight visualization.

![Image](https://github.com/user-attachments/assets/1e88395b-c715-4c9a-b458-d1cb9fceb848)

## Installation

Add this line to your application's Gemfile:

```ruby
gem "muze"
```

Then execute:

```bash
bundle install
```

Or install directly:

```bash
gem install muze
```

## Quick Start

```ruby
require "muze"

y, sr = RAF.load("sample.wav", sr: 22_050)
mel = RAF.melspectrogram(y:, sr:)
mfcc = RAF.mfcc(y:, sr:, n_mfcc: 13)
tempo, beats = RAF.beat_track(y:, sr:)
RAF.specshow(Muze.power_to_db(mel), output: "mel.svg")
```

## Main Features

| Area | APIs |
| --- | --- |
| Audio I/O | `RAF.load` (`wav`, `flac`, `mp3`, `ogg`) |
| STFT stack | `RAF.stft`, `RAF.istft`, `RAF.magphase` |
| Scale helpers | `RAF.power_to_db`, `RAF.amplitude_to_db` |
| Filters | `RAF.mel`, `RAF.chroma` |
| Features | `RAF.melspectrogram`, `RAF.mfcc`, `RAF.delta` |
| Spectral descriptors | centroid, bandwidth, rolloff, flatness, contrast, zcr, rms |
| Rhythm | `RAF.onset_strength`, `RAF.onset_detect`, `RAF.beat_track`, `RAF.tempogram` |
| Effects | `RAF.hpss`, `RAF.time_stretch`, `RAF.pitch_shift`, `RAF.trim` |
| Visualization | `RAF.specshow`, `RAF.waveshow` |

`wav` is loaded with `wavify`, and `flac/mp3/ogg` requires `ffmpeg` + `ffprobe`
available on `PATH`.

## Development

```bash
bundle install
bundle exec rspec
```

Benchmark and regression check:

```bash
bundle exec rake bench
```

This writes a JSON report to `benchmarks/reports/latest.json` and compares metrics
against `benchmarks/baseline.json`. To refresh the baseline:

```bash
MUZE_BENCH_UPDATE_BASELINE=1 bundle exec rake bench
```

Quality regression thresholds for effects are documented in
`benchmarks/quality_thresholds.md`.

Optional native extension:

```bash
bundle exec rake compile
```

Generate API docs:

```bash
bundle exec yard doc
```

## License

Muze is available under the [MIT License](./LICENSE.txt).
