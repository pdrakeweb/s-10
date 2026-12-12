# s-10

ESPHome configs for GL-S10 Bluetooth proxies. `s10.yaml` holds the shared
device config (dual ethernet/Wi-Fi transport, Bluetooth proxy, LEDs, buttons). Each device target
is a small `<name>-s10.yaml` file that sets substitutions (`name`,
`ip_address`, `gateway`, `subnet`) and includes `s10.yaml`.

## Device targets live in `sites/`

Real targets are deployment-specific (names, addresses), so they're kept out of
this repo: `sites/` is gitignored. Put your targets there — either a plain
folder, or a junction/symlink to wherever you keep them (e.g. a private repo).

```powershell
mkdir sites
Copy-Item examples\example-s10.yaml sites\garage-s10.yaml   # then edit the values
```

Targets include `../s10.yaml`, so they must sit one folder below the repo root
(`sites/` or `examples/`). `sites/` needs a `secrets.yaml` with `wifi_ssid` and `wifi_password` —
ESPHome reads it from the target's folder.

## Dual transport (ethernet preferred, Wi-Fi fallback)

One build serves wired and wireless placements. `network: priority:` puts
ethernet first; Wi-Fi is configured with `enable_on_boot: false` and stays
dormant while ethernet is connected, so the radio is BLE-only when wired.
If ethernet drops (or was never plugged in at boot), Wi-Fi enables after a
short delay and the proxy keeps working over Wi-Fi; plugging ethernet back
in disables Wi-Fi again. Same device name and MAC identity either way, so
Home Assistant/Bermuda see one scanner.

Requires an ESPHome release with multi-interface support
(`network: priority:`); validated and compiled with ESPHome 2026.11.3.
BLE scan parameters are 320ms/300ms (~94% listen) instead of the
ethernet-only 1100ms/1100ms, which starves Wi-Fi coexistence.

Wi-Fi uses DHCP (reserve the address in your router if you want it stable);
ethernet keeps the static `ip_address` substitution.

## Prerequisites

- Python with the `esphome` CLI installed (`pip install esphome`).
- Targets must already be flashed and reachable on the network — deploys go
  out over OTA (`esphome update-all` uploads with `--device OTA`), not USB.

## Everyday workflow

Run these from the repo root. Three steps: update the tool, pull the config
source, then build and push it to the devices.

### 1. Update to the latest bins

This updates the `esphome` command-line tool itself (the compiler/uploader),
not this repo's config:

```powershell
pip install --upgrade esphome
```

### 2. Pull the latest source

```powershell
git pull
```

If `sites/` is a link into another git repo, pull that repo too
(`git -C sites pull` — git follows the link to the real repo).
`deploy-all.ps1` does both.

`s10.yaml` also pulls in `github://blakadder/bluetooth-proxies/gl-s10.yaml@main`
via `dashboard_import` — that's a second, separate "source" ESPHome fetches
on its own. ESPHome may cache it (and other remote/external components)
under `.esphome/` next to the targets; if you need to force a fresh pull
instead of relying on the cache, wipe it first:

```powershell
esphome clean-all sites/garage-s10.yaml
```

Optionally validate/compile without pushing anything, to sanity-check what
you just pulled:

```powershell
esphome config sites/garage-s10.yaml    # just check the config is valid
esphome compile sites/garage-s10.yaml   # compile without uploading
```

### 3. Build and push

```powershell
# compile + OTA upload, one target
esphome update-all sites/garage-s10.yaml

# compile + OTA upload + tail logs, one target
esphome run sites/garage-s10.yaml

# compile + OTA upload, several targets at once
esphome update-all sites/garage-s10.yaml sites/shed-s10.yaml
```

Or run all three steps in one go with the wrapper script, which discovers
every `sites/*-s10.yaml` target automatically:

```powershell
.\deploy-all.ps1
```

Options:

```powershell
.\deploy-all.ps1 -SkipUpgrade               # skip step 1 (pip install --upgrade esphome)
.\deploy-all.ps1 -SkipPull                  # skip step 2 (git pull)
.\deploy-all.ps1 -Targets garage-s10.yaml   # deploy to just one target (looked up in sites/)
```

If a build fails on Windows with `PermissionError: [WinError 5] Access is
denied` under `.esphome\build\<node>`, the build dir has picked up the
ReadOnly attribute and ESPHome can't delete it. `deploy-all.ps1` detects this,
clears the attribute, deletes that (disposable) build dir, and retries just
the failed targets once. To fix it by hand:
`attrib -R ".esphome\build\<node>" /S /D`, `attrib -R ".esphome\build\<node>\*" /S /D`,
then delete the folder.

> Don't point `update-all` at a whole directory (`esphome update-all .`) —
> it globs every `*.yaml` file it finds, including the shared `s10.yaml`
> base file, which isn't a standalone device config and will just fail.
> Pass the target files explicitly (or use `deploy-all.ps1`, which does this
> for you).

## Adding a new target

1. Copy `examples/example-s10.yaml` to `sites/<name>-s10.yaml` and set the
   substitutions.
2. `deploy-all.ps1` will pick it up automatically since it globs
   `sites/*-s10.yaml`.
