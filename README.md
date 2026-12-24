# PickleSnap

Restores your CPU-Z and GPU-Z windows, takes the screenshot, and names the file with your bench and score.

**[Download the latest version](../../releases/latest)**

![PickleSnap main window](screenshot.png)

## What it does

* Restores your CPU-Z and GPU-Z windows, tabs and exact pixel positions with one click
* **One-Click Snap:** opens the windows, takes the screenshot and automatically names the file with your bench and score
* **Valid mode** is stripped down and loads one window at a time for unstable overclocks. **Fast mode** launches everything in parallel with all features enabled
* **Built-in OCR** (Fast mode only) reads scores from nearly all HWBot supported benches, on a single low-priority thread using SSE only, so there's no AVX load on an unstable CPU. No background polling or services
* Unlimited layout profiles, with four 1080p ones included
* Automatic emergency screenshots before OCR in case of a crash (see config file for options)
* 30 themes, each in dark and light (Fast mode only)
* One 3.5 MB portable exe with no install, made for Windows 7, 10 and 11, including stripped installs with very few dependencies

## Found a bug?

[Open an issue](../../issues/new/choose) with your PickleSnap, Windows, CPU-Z and GPU-Z versions.

---

PickleSnap is an independent project. It is not affiliated with CPUID (CPU-Z), TechPowerUp (GPU-Z) or HWBOT.
