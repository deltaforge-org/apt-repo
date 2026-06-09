# DeltaForge apt repository

GPG-signed Debian/Ubuntu packages, served at <https://apt.deltaforge.org>.

This branch (`gh-pages`) is published by the release pipeline
(`scripts/release/publish-apt.sh` in the DeltaForge monorepo) via `aptly`. The
`pool/` and `dists/` trees are generated; do not edit them by hand.

## Install

```sh
curl -fsSL https://deltaforge.org/pubkey.asc \
  | sudo gpg --dearmor -o /etc/apt/keyrings/deltaforge.gpg
echo "deb [signed-by=/etc/apt/keyrings/deltaforge.gpg] https://apt.deltaforge.org stable main" \
  | sudo tee /etc/apt/sources.list.d/deltaforge.list
sudo apt update && sudo apt install deltaforge-cli
```
