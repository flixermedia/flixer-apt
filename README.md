# flixer-apt

Debian/Ubuntu APT repository for Flixer (`apt.flixer.dev`), published via GitHub Pages.

## One-time Setup

1. **GitHub Pages:** Enable **Settings > Pages > Source: GitHub Actions** and set custom domain `apt.flixer.dev` (DNS CNAME pointing to `<org-or-user>.github.io`).
2. **GPG Signing Key:** Generate an RSA/Ed25519 keypair and add these repository secrets in `flixer-apt`:
   - `APT_GPG_PRIVATE_KEY`: ASCII-armored private key (`gpg --armor --export-secret-keys <KEY_ID>`)
   - `APT_GPG_PASSPHRASE`: Key passphrase (or empty if unprotected)
3. **Dispatch Token:** Create a fine-grained PAT with `Contents: Read and write` (or `repo` scope) on `flixer-apt` and add it as `APT_DISPATCH_TOKEN` in the 7 `flixermedia/*` service repositories (`flixer`, `flixer-web`, `flixer-streamer`, `flixer-indexer`, `flixer-logger`, `flixer-updater`, `flixer-ai`).
   - If you move `flixer-apt` to another org (e.g. `flixermedia/flixer-apt`), set the repository variable `APT_REPO=flixermedia/flixer-apt` (defaults to `realashleybailey/flixer-apt`).

## Usage

```bash
curl -fsSL https://apt.flixer.dev/flixer-archive-keyring.gpg | sudo tee /usr/share/keyrings/flixer-archive-keyring.gpg >/dev/null
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/flixer-archive-keyring.gpg] https://apt.flixer.dev stable main" | sudo tee /etc/apt/sources.list.d/flixer.list
sudo apt-get update
sudo apt-get install flixer
```
