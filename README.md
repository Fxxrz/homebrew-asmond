# Homebrew Tap for Asmond

Install Asmond:

```bash
brew tap Fxxrz/asmond
brew install asmond
```

Run:

```bash
asmond
```

Asmond supports Apple Silicon and native Intel Macs. Optional power, thermal and USB readings depend on the counters each model/macOS exposes; see the main project's hardware validation table.

## Nightly channel preparation

Stable stays available as `asmond`. Asmond 1.2.0 includes Nightly channel
support in its installer/package builder. This tap does not yet contain a
downloadable Nightly formula because no Nightly package has been published.
After the first tested
Nightly and its pinned formula are published:

```sh
brew install Fxxrz/asmond/asmond-nightly
asmond-nightly
brew upgrade asmond-nightly
man asmond-nightly
```

The Nightly command and manual have distinct names and default settings live in
`~/Library/Application Support/Asmond Nightly/settings.json`. Explicit
`ASMOND_SETTINGS_DIR` overrides remain supported. Stable can remain installed;
run `asmond` to return to it. Both formulas use the existing `python@3.14`
dependency, with no third-party Python runtime packages.

For maintainers: Asmond's `tools/build-release-archive.py --nightly ...
--formula-output .../asmond-nightly.rb` generates an exact version/asset URL/SHA
formula from the actual Nightly package. Follow the main project's
[packaging guide](https://github.com/Fxxrz/asmond/blob/main/docs/direct-install.md).
Publish and verify the immutable prerelease/archive/checksum first, then place
that generated file in `Formula/asmond-nightly.rb`, run formula/style checks and
commit it. Never add a placeholder digest, overwrite the Stable formula or use
a moving HEAD checkout as the Nightly package. No nightly publisher or schedule
is enabled by this preparation.
