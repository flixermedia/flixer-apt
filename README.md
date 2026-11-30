<div align="center">

<img src="https://raw.githubusercontent.com/flixermedia/flixer/main/resources/logo/flixer-logo.png" alt="Flixer logo" width="112" />

# Flixer APT

**Debian and Ubuntu package repository for Flixer (`apt.flixer.dev`).**

[Flixer](https://github.com/flixermedia/flixer) · [Documentation](https://docs.flixer.dev) · [Report an issue](https://github.com/flixermedia/flixer-apt/issues)

</div>

---

> [!NOTE]
> **Role in Flixer:** Hosts signed `.deb` packages for Debian and Ubuntu via GitHub Pages. For an end-to-end installation, see [Flixer](https://github.com/flixermedia/flixer).

## Install packages

```bash
curl -fsSL https://apt.flixer.dev/flixer-archive-keyring.gpg | sudo tee /usr/share/keyrings/flixer-archive-keyring.gpg >/dev/null
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/flixer-archive-keyring.gpg] https://apt.flixer.dev stable main" | sudo tee /etc/apt/sources.list.d/flixer.list
sudo apt-get update
sudo apt-get install flixer
```

## Maintainer setup

1. **GitHub Pages:** Enable **Settings > Pages > Source: GitHub Actions** and set custom domain `apt.flixer.dev`.
2. **GPG Signing Key:** Add `APT_GPG_PRIVATE_KEY` (ASCII-armored) and `APT_GPG_PASSPHRASE` as repository secrets in `flixer-apt`.
3. **Dispatch Token:** Create a fine-grained PAT with `Contents: Read and write` on `flixermedia/flixer-apt` and add it as `APT_DISPATCH_TOKEN` in the service repositories (`flixer`, `flixer-web`, `flixer-streamer`, `flixer-indexer`, `flixer-logger`, `flixer-updater`, `flixer-ai`). Override target repo with `APT_REPO` if needed.

## Ecosystem

Part of the [Flixer](https://github.com/flixermedia/flixer) platform. See the [ecosystem guide](https://docs.flixer.dev/ecosystem) for all services.

## Licence

Check the applicable licence for this component before redistributing it.

---

<div align="center">

**Your media. Your server. Your rules.**

</div>
