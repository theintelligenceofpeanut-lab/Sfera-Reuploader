 <div align="center">

  <img src="assets/logo.png" alt="Sfera Reuploader" width="720">

  <h1>Sfera Reuploader</h1>
  <p><b>Roblox Animation Reuploading Tool</b></p>

  <p>     Automatically find, reupload and replace animation assets across your Roblox experience.   </p>

  <p>     <a href="https://github.com/theintelligenceofpeanut-lab/REPO/releases">       <img src="https://img.shields.io/github/downloads/theintelligenceofpeanut-lab/REPO/total?style=for-the-badge&logo=github&label=Downloads&color=2563eb">     </a>     <a href="https://github.com/theintelligenceofpeanut-lab/REPO/releases/latest">       <img src="https://img.shields.io/github/v/release/theintelligenceofpeanut-lab/REPO?style=for-the-badge&label=Latest%20Release&color=2563eb">     </a>     <a href="https://discord.gg/mveja3MSsW">       <img src="https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white">     </a>   </p>

  <br>

# Sfera-Reuploader

Finds every `Animation` in a place, reuploads it to your account, and swaps the old ID for the new one — in properties and in script sources. Runs as a local server; a Studio plugin does the reading and writing.

**v1.0-beta — animations only.** Gamepass icons, sounds, meshes, themes and filters are locked until they stop breaking.

## How it works

1. App starts a localhost server and drops a plugin into your Studio plugins folder.
2. Studio connects, you press Reupload.
3. Plugin collects animation IDs and hands them over.
4. App downloads each asset, uploads a copy under your account.
5. Plugin writes the new IDs back as the uploads land. One undo waypoint covers the whole run.

Nothing leaves your machine except the Roblox API calls made with your own credentials.


## Setup

1. Run `SferaReuploader.exe`, or `node reuploader.js` from source.
2. Press `4`, enter a profile name, paste your `.ROBLOSECURITY` cookie and your Open Cloud key. Both are masked.
3. The app installs the plugin and opens Studio.
4. In Studio: **Game Settings → Security → Allow HTTP Requests**, then restart Studio once so the plugin loads.
5. On first plugin load, click **Allow** on the script injection prompt.

