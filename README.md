# Notularia releases

Installers for [Notularia](https://notularia.com), a notes app for studying on macOS and Windows, and the signed
feed its in-app updater reads.

- **Download:** [notularia.com/download](https://notularia.com/download). The first public version, 1.0.0, comes out
  in January 2027.
- **Install help:** [notularia.com/help/install](https://notularia.com/help/install).
- **Known limitations:** [notularia.com/limitations](https://notularia.com/limitations).

## What is here

| Release | What it is |
|---|---|
| `v<version>` | Public releases. The newest one is marked Latest; there is none yet. |
| `mac-test`, `windows-test` | Beta builds for invited testers, who get the link by email. |
| `mac-local`, `android-test` | Internal test channels. Not for download. |
| `v0.1.0`, `v0.1.1` | Early Windows test builds from before the app was called Notularia. Kept for reference; please don't install them. |

## Updates

The app checks `releases/latest/download/latest.json` of this repository (beta builds check their own release).
Every update file is signed, and the app installs only an update whose signature matches the key built into it.
The private signing key is not in this repository.

Questions: [support@notularia.com](mailto:support@notularia.com).
