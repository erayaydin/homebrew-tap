# erayaydin/tap

Homebrew packages for [Homekeeper](https://github.com/erayaydin/homekeeper).

```sh
brew tap erayaydin/tap
brew install --cask homekeeper-app   # the tray app (macOS)
brew install homekeeper              # the command line tool (macOS, Linux)
```

| Package | What it installs |
| --- | --- |
| `homekeeper-app` (cask) | Homekeeper.app, the tray app |
| `homekeeper` (formula) | `homekeeper`, the command line tool and background service |

Update them with `brew upgrade`. The app's own updater stays off for copies
installed this way.

The app is not signed yet, so the cask clears macOS's quarantine flag after
installing it.

The files are kept in step with
[`packaging/homebrew`](https://github.com/erayaydin/homekeeper/tree/main/packaging/homebrew)
in the Homekeeper repository.
