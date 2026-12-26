<div align="center">

  <img src="assets/logo.png" alt="Sfera Reuploader" width="720">

  <h1>Sfera Reuploader</h1>
  <p><b>Reuploads Roblox animations, sounds and images so you can use them in your own place.</b></p>

  <p>
    <a href="https://github.com/theintelligenceofpeanut-lab/Sfera-Reuploader/releases">
      <img src="https://img.shields.io/github/downloads/theintelligenceofpeanut-lab/Sfera-Reuploader/total?style=for-the-badge&logo=github&label=Downloads&color=2563eb">
    </a>
    <a href="https://github.com/theintelligenceofpeanut-lab/Sfera-Reuploader/releases/latest">
      <img src="https://img.shields.io/github/v/release/theintelligenceofpeanut-lab/Sfera-Reuploader?include_prereleases&sort=semver&style=for-the-badge&label=Releases&color=2563eb">
    </a>
    <a href="https://github.com/theintelligenceofpeanut-lab/Sfera-Reuploader/blob/main/LICENSE">
      <img src="https://img.shields.io/github/license/theintelligenceofpeanut-lab/Sfera-Reuploader?style=for-the-badge&color=2563eb">
    </a>
    <a href="https://discord.gg/mveja3MSsW">
      <img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white">
    </a>
  </p>

</div>


---

Finds assets in a place, uploads a copy to your account, and swaps the old ID for the new one. Local server plus a Studio plugin, nothing in between.

> **Beta.** Animations, sounds and images only. No meshes, gamepasses or filters. Settings are still moving around, so expect a breaking change or two before 1.0. Bug reports go to Discord, not to the issue tracker with no detail.

## What it does

- Scans the whole place or just your selection
- Three tabs: animations, sounds, images
- Uploads a copy of everything it finds, under your account or a group you pick
- Replaces the ID right after the upload lands, in properties and in script sources
- Skips assets you already own, so a second run doesn't duplicate
- Themes and accents in Settings

## Install

1. Run `SferaReuploader.exe`. From source: `node reuploader.js`.
2. Type `N`, give the profile a name, paste your `.ROBLOSECURITY` cookie. The Open Cloud key is optional but without it more uploads fall back to the slower legacy endpoint. Both fields are masked.
3. The app writes the plugin into your Plugins folder and starts Studio.
4. In Studio: **Game Settings → Security → Allow HTTP Requests**. Save, then restart Studio once so the plugin actually loads.
5. On first load, click **Allow** on the script injection prompt.

If the panel sits on `looking for server`, the app isn't running or the port is wrong. The port is printed in the app console.

## Using it

Pick a tab, then `reupload selected` or `reupload all` in the panel or on the toolbar. Progress goes to the panel and to the dashboard at `http://localhost:38073/ui`.

Sounds need a place you own so download URLs resolve.

## Speed

24 workers, uploads capped at 1800/min, reads at 3000/min. Roughly 500 assets in two or three minutes on a good connection. (still beta)

## Credits

Based on [Asset-Reuploader](https://github.com/kartFr/Asset-Reuploader) by [kartFr](https://github.com/kartFr) and [bacfr](https://github.com/bacfr). The creator-place trick, the batch delivery format and the upload flow are theirs. This is a single-file rewrite with a different UI, so it doesn't share their plugin protocol.
