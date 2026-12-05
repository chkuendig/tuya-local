# chkuendig/tuya-local fork

The `marketplace` branch is the latest
[make-all/tuya-local](https://github.com/make-all/tuya-local) release plus
the device configs below, which are waiting for upstream review (upstream
PRs are currently restricted to collaborators). Releases are named
`<upstream release>.<n>` and are rebuilt automatically by
`.github/workflows/sync-upstream-release.yml`.

Fork patches:

- `lnlspa_smartplug.yaml`: unbranded LN-LSP-A Wi-Fi plug (`as714t8jjohuixk8`, protocol 3.5)
- Device info reports `serial_number` (Tuya device id) and `model_id` (product id of the selected product)

When upstream has merged every device config here, switch back to the
upstream repository in the Marketplace.
