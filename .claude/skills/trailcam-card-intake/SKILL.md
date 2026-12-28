---
name: trailcam-card-intake
description: Process a wildlife-camera SD card that has come back from the field. Copy its photos to the NAS, verify, wipe and prep the card, record the battery runtime, tag the site and deployment, and run MegaDetector with a summary. Use whenever a trailcam/wildlifecam card is in the reader, or the user asks to copy, offload, wipe or redeploy a card, log battery life, or run MegaDetector on new photos.
---

# Trailcam card intake

The procedure lives in [`SKILLS.md`](../../../SKILLS.md) at the repo root,
so people and agents read the same steps. Read it in full now and follow
it in order. Don't improvise from memory.

Before you start, settle these with the user if they're unknown:

- **Which camera:** read `/etc/hostname` on the card, not the label on the case.
- **May it be wiped?** Check `camera-owners.csv` in `~/git/wildlife-camera-analysis`.
  If the camera isn't listed or says `no`, copy only.
- **Which site** it was at, and **which battery pack**, by its individual
  number (e.g. `Zolo 20K #5`).

Do all the boot profiling and battery reconstruction (SKILLS.md §1–2) **before**
the wipe. The card's journal is gone afterwards.

If a step turns out wrong or a new problem shows up, fix `SKILLS.md`, not
this file.
