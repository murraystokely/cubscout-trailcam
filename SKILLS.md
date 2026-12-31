# Skills: the workflows we repeat

Step-by-step recipes for the jobs that come round every time a camera comes
home. Each one was worked out by hand at least once, and the details here
came from mistakes, so follow them in order. Written for a person or an
agent picking the job up after months away.

| When | Skill |
| --- | --- |
| A card comes back from the field | [1. Card intake](#1-card-intake-copy-verify-wipe) |
| ...and it ran on a battery | [2. Battery runtime](#2-battery-runtime) |
| ...and you know where it was | [3. Tag the deployment](#3-tag-the-deployment-site-and-boots) |
| ...then | [4. MegaDetector and a summary](#4-megadetector-and-a-summary) |
| Before it goes back out | [5. Refresh the card's software](#5-refresh-the-cards-software) |
| Anywhere | [Ground rules](#ground-rules) |

The field version of these, for a campsite with no NAS or internet, is
[`camping-cheatsheet.md`](camping-cheatsheet.md). Claude Code loads this
file through the `trailcam-card-intake` skill in `.claude/skills/`.

## Ground rules

- **This repo is public.** Children's names, which family owns which camera,
  and the coordinates of private sites never go in it: not in files, commit
  messages or the gallery. They live in the private analysis repo
  (`~/git/wildlife-camera-analysis`): `camera-owners.csv`,
  `site-hosts.csv`, `battery-runtimes.md`.
- **Wipe only our own cards.** Check `camera-owners.csv` for the camera's
  `wipe_after_copy`. If it says `no`, or the camera isn't listed, copy without
  `--wipe` and ask.
- **The archive** is the NAS at `/mnt/datasets/trailcam/photos/<camera>/<day>/`
  (CIFS). If `ls /mnt/datasets/trailcam` fails, `sudo mount /mnt/datasets`.
- **Clocks lie.** A Pi without network keeps a stale clock, so day folders
  can be wrong. Sidecars from step 8 onward carry `boot` (changes every
  power-up) and `uptime_s` (can't be wrong); trust those over `time`.
- **A GPS camera writes its position into every photo** (EXIF) and sidecar
  (`gps`), and logs it in `gps-*.csv`. From a private site, strip the EXIF
  from any copy that leaves the archive.
- **No passwordless sudo on the ThinkPad.** One `pkexec` prompt for a whole
  job is fine; loops of `udisksctl`/`sudo` prompts are not.

## 1. Card intake: copy, verify, wipe

The card reader mounts a camera card as `/media/murray/rootfs` (photos and
software) and `/media/murray/bootfs`.

```bash
cat /media/murray/rootfs/etc/hostname          # which camera? Don't trust the label on the case
sync/sync_sdcard.py --list                     # files and size
ls /media/murray/rootfs/var/www/html/photos/   # day folders: do the dates make sense?
```

**Profile the boots before anything is deleted**, because skills 2 and 3 need
them and the card is the only place the journal lives:

```bash
cd /media/murray/rootfs/var/www/html/photos
python3 - <<'EOF'
import json, glob, collections
boots = collections.defaultdict(list)
for f in glob.glob('*/*.json'):
    d = json.load(open(f))
    boots[d.get('boot')].append((d.get('uptime_s') or 0, d.get('time'), d.get('code')))
for boot, rows in boots.items():
    rows.sort()
    print(boot, len(rows), 'photos, code', {r[2] for r in rows},
          'first', rows[0][1], 'last', rows[-1][1], 'max uptime', rows[-1][0])
EOF
ls */measurements-*.csv     # boots that saved no photos still have a log
```

**Dry-run for overwrites.** `rsync -a` will replace a NAS file that has the
same name, and old builds named their log `measurements-<camera>.csv` with no
boot id. A 0-byte CSV once nearly replaced a full one this way.

```bash
CAM=$(cat /media/murray/rootfs/etc/hostname)
rsync -a --checksum --dry-run --itemize-changes \
    /media/murray/rootfs/var/www/html/photos/ /mnt/datasets/trailcam/photos/$CAM/ \
  | grep -v -e '^>f+++++++++' -e '^cd+++++++++'
```

Only `.d..t......` lines are fine. A `>f.st` line is a clash: rename the
card's copy, e.g. `measurements-<camera>-<site>.csv`, before going on.

**Copy, verify, wipe**, all in one command:

```bash
sync/sync_sdcard.py --dest /mnt/datasets/trailcam/photos --wipe --checksum --yes
```

`--checksum` is what byte-verifies the copy: every file's sha256 on the NAS is
compared with the card's before that file is deleted, and only files inside
the photos folder are ever deleted. A copy made *without* `--wipe` was never
sha256-checked. If even one file fails, nothing is deleted. For another
family's card, drop `--wipe --yes`.

Afterwards, confirm the card is empty and the NAS has the counts you profiled:

```bash
find /media/murray/rootfs/var/www/html/photos -type f | wc -l     # 0
for d in /mnt/datasets/trailcam/photos/$CAM/<day>; do ls $d | grep -c 'jpg$'; done
```

Eject before pulling it out. Don't use `power-off`: the reader then stays
dead until it is replugged.

```bash
udisksctl unmount -b /dev/sda2 && udisksctl unmount -b /dev/sda1
```

## 2. Battery runtime

The record is `battery-runtimes.md` in the private analysis repo: one row
per pack deployment, measured from the card and never estimated. Its header
explains the method. In short:

- **Power-on:** from the card's journal, the `Initial clock synchronization
  to <time>` line minus its time-since-boot:
  ```bash
  J=$(ls -dt /media/murray/rootfs/var/log/journal/*/ | head -1)   # newest: a card can hold several
  journalctl --directory=$J --list-boots
  journalctl --directory=$J -b 0 -o short-monotonic | grep 'Initial clock'
  ```
  With no network there is no sync line; then use the first measurements-CSV
  row's `time - uptime_s`, or note the clock is stale.
- **End:** the last write anywhere on the card, *not* the last photo. A
  camera that goes flat overnight stops photographing hours before it stops:
  ```bash
  find /media/murray/rootfs/var /media/murray/rootfs/home -xdev -type f -printf '%T+ %p\n' | sort | tail -3
  ```
- **How it ended:** the journal tail. No shutdown entries plus a
  half-written (NUL-padded) CSV means abrupt, which is usually a flat pack.
  If the camera was still running when it was collected, the figure is a
  lower bound, so write `>`.
- **Name the pack individually** (e.g. `Zolo 20K #5`). Packs age
  differently. Also name the board, sensor and build (`code`), because rows
  only compare within the same hardware.

Commit on a branch in the private repo and open a PR there.

## 3. Tag the deployment: site and boots

Places are in `ai/sites.csv`; which camera was where is in
`ai/deployments.csv`, one row per `(camera, boot)`. See
`ai/sites-design.md` for why.

- **New site:** add a row to `sites.csv` with a short slug. If it is private
  land, leave latitude/longitude blank and set geoprivacy `obscured`. Real
  coordinates go only in the untracked `ai/data/sites.private.csv`.
- **Each boot** gets a row: `code`, first and last sidecar `time`, photo
  count, and an `evidence` note saying what proves it was at the site and
  what the view is. Look at a few frames to check.
  If the clock was stale, set `true_start`. Pre-deployment bench or test
  boots (a few minutes at home) get **no** row.
- **A boot can start with setup frames** (wildlifecam14's first 423 at
  `monterey-ranch` were a porch roof and a hand). The row covers the whole
  boot, so say in `evidence` which frame is the first real one, and leave
  the earlier ones out of the handoff's `frames.csv`.
- `camera_model` is e.g. `"Raspberry Pi Zero 2 W, Camera Module 3"`. Mark
  `baited` 1 if food was put out.

```bash
cd ai && .venv/bin/python -m trailcam deployments load && .venv/bin/python -m trailcam deployments show
```

Commit on a branch named for the site and open a PR.

## 4. MegaDetector and a summary

MegaDetector v5a (`MDV5A`) is the reference model. The fast MDv6 variants
are wrong in both directions, so never quote their output as a result.

```bash
cd ai
export WILDLIFE_PHOTOS=/mnt/datasets/trailcam/photos
.venv/bin/python -m trailcam scan --kind photo --camera $CAM
.venv/bin/python -m trailcam detect --kind photo --camera $CAM --day <day> --limit 20   # speed check
.venv/bin/python -m trailcam detect --kind photo --camera $CAM --day <day>              # each day folder
.venv/bin/python -m trailcam runs
.venv/bin/python -m trailcam shortlist --kind photo --run <id> --top 40 --out ~/shortlist-<site>
.venv/bin/python -m trailcam deployments load      # so frames carry their site
```

- **Always give `--camera` and `--day`.** Otherwise detect queues every
  frame in the manifest.
- **Speed:** the ThinkPad does 1.6–5 s a photo (about 1–1.5 h per 1,000).
  Run it in the background, or hand big jobs to the Mac Studio with a
  `HANDOFF-*.md` and `run-megadetector.sh` under
  `/mnt/datasets/trailcam/derived/<site>/`, as for lah-garden.
- **Ctrl-C is safe**; rerunning carries on where it stopped.

**The summary** goes in `ai/results/<date>-<slug>.md` (see
`ai/results/README.md`). Say: photos per boot and per day, how many
MegaDetector called animal / person / vehicle at ≥ 0.2, the best animal
frames from the shortlist with species *by eye* (no species classifier yet,
so say so), and what wasted the frames (sun, wind, people). Put only frames
from public-safe sites in the gallery.

## 5. Refresh the card's software

Every card gets the current code before it goes back out (the field version
is cheatsheet §4):

```bash
C=/media/murray/rootfs/home/webelos
for f in step*.py final_motion_capture.py wildlife_gps.py photo_gps.py README.md; do
  cmp -s $f $C/$f || { echo "updating $f"; cp $f $C/$f; }
done
rm -rf $C/__pycache__
```

Write the pack's name on the card before deploying, so skill 2 doesn't
depend on memory.
