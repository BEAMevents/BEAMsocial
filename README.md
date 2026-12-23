# BEAMsocial

A social media wall for live events. BEAMsocial pulls posts by hashtag or user, you approve the ones you want (or let it approve them), and they show as cards of different sizes that flip to reveal new posts. By [BEAM Events](https://beamevents.com).

- **Sources**: Facebook, Instagram, YouTube, TikTok, Flickr, X and Reddit. Flickr hashtags, YouTube channels and TikTok video links work straight away. Facebook Pages, Instagram, YouTube hashtags, X and Reddit work with your own key.
- **Approve or auto approve**, blocked words, and a time frame for the posts (the last hour, today, between two times…).
- **QR card** showing what to post and where. It opens a page where guests can send a photo straight to the wall, from the venue network or from any phone with internet.
- **Event info**: your logo, schedule, map and notes as cards on the wall.
- **Outputs**: a display, NDI® and a Blackmagic DeckLink / UltraStudio, together if you like, at the resolution you pick (portrait and LED wall sizes too).
- **Report**: a PDF of everything received, who it was from and what happened to it.

This repository only holds the **installers and updates**.

## Download
Get the latest version from **[Releases](https://github.com/BEAMevents/BEAMsocial/releases/latest)**:

- **BEAMsocial-x.y.z-mac-arm64.dmg** (Mac, Apple Silicon).
- **BEAMsocial-Setup-x.y.z.exe** (Windows) installs BEAMsocial. **BEAMsocial-Portable-x.y.z.exe** runs without installing.

The Mac app is signed and notarized by Apple, so it opens with a normal double-click. The Windows app is signed by BEAM event engineering. SmartScreen may still warn on first launch while the signature is new: click **More info → Run anyway**.

The first time, the Mac asks whether BEAMsocial may find devices on your local network: click **Allow** (NDI and the phone page need it). On Windows, allow it through the firewall when asked. Blackmagic output needs Blackmagic Desktop Video installed.

## Updates
Click the version number at the top of the window. Installed copies download new versions in the background and show **Update x.y.z ready**: click it, then **Install & restart**. Updates never install while an output is on.

## Problems?
Use **Help → Send Diagnostics to BEAM…** (or the version number at the top). It sends BEAMsocial's log and a short status report to BEAM, never your keys.

NDI® is a registered trademark of Vizrt NDI AB.
