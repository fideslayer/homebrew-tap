# homebrew-tap

Homebrew tap for the FidesLayer command line.

## Install

```sh
brew install fideslayer/tap/fideslayer
```

Then run the installer:

```sh
fideslayer hook install
```

The formula installs the release binary from
[fideslayer/cli](https://github.com/fideslayer/cli/releases). It supports macOS
(Apple silicon and Intel) and Linux (x86_64).

## Updates

The workflow `Update formula` runs every six hours. It can also run by hand from
the Actions tab. It reads the latest release of `fideslayer/cli`, checks each
asset's SHA-256 value, and runs `gh attestation verify` on each asset. It then
rewrites `Formula/fideslayer.rb` and pushes the change to `main`.

`scripts/render-formula.sh` writes the formula. Do not edit `Formula/fideslayer.rb`
by hand.

## Checks

The workflow `CI` runs `brew audit`, `brew install` and `brew test` on macOS and
Linux.

## License

Functional Source License, Version 1.1, ALv2 Future License. See `LICENSE`.
