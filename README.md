# Archeion desktop releases

Public installers and the signed in-app updater feed for [Archeion](https://github.com/ppmarkek/Archeion).

- Windows: download the NSIS installer from [Releases](https://github.com/ppmarkek/Archeion-releases/releases/latest), then later updates install from Settings → Обновления.
- Mac: in-app apply stays off until a notarized Developer ID build exists. Ad-hoc builds are recovery only.

The updater reads:

`https://github.com/ppmarkek/Archeion-releases/releases/latest/download/latest.json`

Artifacts are minisign-signed. The private signing key is not in this repository.

Source and packaging live in [ppmarkek/Archeion](https://github.com/ppmarkek/Archeion). Publish from that repo with `npm run desktop:package:windows` and `npm run desktop:publish:release`, or the **Publish Windows updater** workflow.
