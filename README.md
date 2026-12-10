# NWJ.sh

This is the code for my personal site, hosted at [nwj.sh](https://nwj.sh)

### Development

#### On MacOS

```
brew install zola
zola serve --extra-watch-path data
```

`zola serve` doesn't watch `data/` on its own, hence `--extra-watch-path`.

### Deployment

CircleCI builds on every push, and deploys pushes to `main` to my server (see
`.circleci/config.yml`). Note that CI pins the Zola version, while Homebrew
typically installs the latest version locally, which can lead to errors where
the site builds locally but fails in CI.
