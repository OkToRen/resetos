# ResetOS

> A clean-by-default learning OS for students. Boot fresh every time. Keep your code. Pick your subject. Works offline.

ResetOS is a VM-first, read-only Linux distribution built for students learning to code. The operating system is immutable — every reboot wipes broken installs, sketchy `curl | bash` damage, and misconfigurations. But your actual work persists, organized per subject, so you can switch from "Web Dev" to "Data Science" without one polluting the other.

It ships with everything bundled offline — docs, package mirrors, lesson content — because student internet isn't always reliable.

---

## Why This Exists

Students wreck their dev environments. They follow tutorials, mix Python versions, install conflicting Node toolchains, break their `PATH`, and three weeks into a course they're afraid to touch anything. Teachers and TAs spend more time fixing setups than teaching.

ResetOS makes "turn it off and on again" actually work as a fix — but your homework is still there.

## Core Properties

- **Immutable base OS** — system files are read-only. Anything you break is gone on reboot.
- **Persistent per-subject home directories** — your code, notes, and git repos survive across reboots, isolated by subject.
- **Subject profiles at boot** — pick "Web Dev" or "Data Science" from a boot menu; the OS configures itself for that subject.
- **Lessons system** — teachers ship `.lesson` files; students drop them in and they appear in the boot menu with starter code pre-loaded.
- **Fully offline** — Python/Node/Ruby package mirrors, MDN, Python docs, cppreference, and man pages all bundled into the image.
- **VM-first** — distributed as an `.ova` file. Double-click to import into VirtualBox or VMware. No bare-metal install required.
- **In-OS updater** — `resetos update` swaps in a new base image on next boot. No re-downloading the whole VM.

---

## How It Works (Architecture)

ResetOS is built on **OverlayFS**, a Linux kernel filesystem that merges multiple directories into a single unified view. Reads fall through layers top-down; writes only ever land on the topmost writable layer.

### The Filesystem Stack

```
┌──────────────────────────────────────────┐
│  What the student sees (one root /)       │
├──────────────────────────────────────────┤
│  tmpfs (RAM)                              │  ← ephemeral writes
│  Wiped on reboot                          │     /etc tweaks, /var, /tmp
├──────────────────────────────────────────┤
│  Subject overlay (read-only squashfs)     │  ← optional, swappable per subject
│  e.g. webdev.squashfs (Node, web tools)   │
├──────────────────────────────────────────┤
│  Base OS squashfs (read-only)             │  ← shared across all subjects
│  Debian + common tools                    │
└──────────────────────────────────────────┘
            +
┌──────────────────────────────────────────┐
│  Persistent ext4 partition                │
│  /home/student/<subject>/                 │  ← bind-mounted to /home/student
│  Survives reboots                         │
└──────────────────────────────────────────┘
```

When the student picks a subject at the boot menu, the initramfs:

1. Mounts the base squashfs read-only.
2. Optionally stacks a subject-specific squashfs on top (also read-only).
3. Creates a tmpfs as the writable upper layer.
4. Combines all three with OverlayFS into the root filesystem.
5. Mounts the persistent partition.
6. Bind-mounts `/home/student/<subject>` over `/home/student`.
7. Hands off to systemd. The student lands in their subject home with the right tools active.

### What Persists vs What Doesn't

The rule: **anything inside a project directory persists; anything that affects the system globally doesn't.**

| Action | Persists? |
|---|---|
| Files in `/home/student/<subject>/projects/` | Yes |
| `pip install` inside a project venv | Yes |
| `~/.gitconfig`, `~/.ssh/`, project-local `node_modules` | Yes |
| `sudo apt install` something | No — gone on reboot |
| Edits to `/etc/hosts`, `/etc/resolv.conf` | No |
| Browser cache, `/tmp`, `/var/log` | No |
| Globally installed npm/pip packages outside a venv | No |

### Subject Isolation

Each subject has its own home directory and its own toolchain pins via [mise](https://mise.jdx.dev/) (an asdf-style version manager). A `.tool-versions` file in each subject's home pins Python, Node, Ruby, etc. to the version that subject needs.

```
/home/student/
├── webdev/
│   ├── .tool-versions        # node 20.11.0
│   ├── .bashrc               # subject-specific shell config
│   ├── projects/             # student's actual work
│   ├── .vscode/              # subject-specific extensions
│   └── docs/                 # offline references
├── datasci/
│   ├── .tool-versions        # python 3.11.7
│   ├── projects/
│   └── notebooks/
└── systems/
    ├── .tool-versions        # gcc 13, make
    └── projects/
```

A web dev project breaking your Python environment becomes structurally impossible — they're literally different directories with different active toolchains.

---

## What is live-build?

`live-build` is the official Debian toolchain for assembling live/installable Linux images. It's a set of shell scripts that automates the painful parts of building a custom distro:

- Bootstrapping a minimal Debian root filesystem with `debootstrap`.
- Installing the packages you specify.
- Adding your own files, configs, and hooks.
- Setting up the initramfs with overlay/live boot support.
- Producing a final ISO (or other image format) that boots correctly.

You configure it with a directory structure of config files. You run `lb config` to set options, then `lb build` to produce the ISO. It handles the kernel, the initramfs, GRUB, squashfs creation, and overlay setup — work that would otherwise take weeks of careful initramfs scripting.

For ResetOS, live-build does the heavy lifting of the base image. We add custom hooks for our overlay logic, subject system, and offline mirrors.

**Alternatives**: `archiso` (Arch's equivalent), `mkosi` (systemd's tool, modern), or rolling your own initramfs from scratch. Live-build is the most documented and the path of least resistance for a Debian base.

---

## Build Pipeline (Step by Step)

### Prerequisites

A Debian or Ubuntu host machine (or VM) with:

```bash
sudo apt install live-build debootstrap squashfs-tools xorriso \
                 isolinux syslinux-common grub-pc-bin grub-efi-amd64-bin \
                 mtools dosfstools virtualbox
```

You'll need ~20 GB of free disk space and a decent amount of patience for the first build.

### Step 1: Scaffold the Build Directory

```bash
mkdir resetos-build && cd resetos-build
lb config \
  --distribution bookworm \
  --architectures amd64 \
  --binary-images iso-hybrid \
  --debian-installer false \
  --bootloaders grub-efi,grub-pc \
  --linux-flavours amd64 \
  --memtest none \
  --apt-indices false
```

This creates a `config/` directory with all the knobs. `bookworm` is Debian 12 (current stable).

### Step 2: Specify Packages

Create `config/package-lists/resetos.list.chroot` listing what goes in the base image:

```
# Core
sudo systemd-sysv network-manager openssh-client
ca-certificates curl wget git vim nano

# Dev tools (common to all subjects)
build-essential gcc make pkg-config
python3 python3-pip python3-venv
nodejs npm
code  # VS Code, via custom apt source

# Desktop (lightweight)
xfce4 xfce4-terminal lightdm firefox-esr

# Our tools
mise  # via custom apt source or manual install hook
```

Subject-specific packages live in their own squashfs layers, built separately (see Step 6).

### Step 3: Add Custom Hooks

Hooks are shell scripts that run at specific points in the build. Create `config/hooks/normal/0010-resetos-setup.hook.chroot`:

```bash
#!/bin/sh
set -e

# Create the student user
useradd -m -s /bin/bash -G sudo student
echo "student:student" | chpasswd

# Install mise globally
curl https://mise.run | sh -s -- --install-dir /usr/local

# Set up the subject directory skeleton
mkdir -p /etc/resetos/subjects
mkdir -p /etc/resetos/lessons
mkdir -p /opt/resetos/offline-mirrors

# Install the resetos CLI
cp /resetos-cli/resetos /usr/local/bin/resetos
chmod +x /usr/local/bin/resetos
```

### Step 4: Custom Initramfs for Overlay + Subject Selection

This is the critical piece. Create `config/includes.chroot/usr/share/initramfs-tools/scripts/init-bottom/00-resetos-overlay`:

```bash
#!/bin/sh
# Runs during early boot before pivoting to the real root.
# Sets up the OverlayFS stack and bind-mounts the per-subject home.

PREREQ=""
prereqs() { echo "$PREREQ"; }
case $1 in prereqs) prereqs; exit 0 ;; esac

SUBJECT=$(cat /proc/cmdline | grep -oP 'resetos.subject=\K\S+' || echo "default")

# Mount points
mkdir -p /overlay/lower/base /overlay/lower/subject /overlay/upper /overlay/work /overlay/merged

# Mount base squashfs (already loop-mounted by live-boot)
mount --bind /lib/live/mount/rootfs/filesystem.squashfs /overlay/lower/base

# Mount subject squashfs if it exists
if [ -f "/lib/live/mount/medium/subjects/${SUBJECT}.squashfs" ]; then
    mount -o loop "/lib/live/mount/medium/subjects/${SUBJECT}.squashfs" /overlay/lower/subject
    LOWERS="/overlay/lower/subject:/overlay/lower/base"
else
    LOWERS="/overlay/lower/base"
fi

# tmpfs upper layer
mount -t tmpfs tmpfs /overlay/upper

# Mount the OverlayFS
mount -t overlay overlay \
    -o "lowerdir=${LOWERS},upperdir=/overlay/upper,workdir=/overlay/work" \
    /overlay/merged

# Mount persistent home partition (label: RESETOS_HOME)
mkdir -p /overlay/merged/mnt/persistent
mount -L RESETOS_HOME /overlay/merged/mnt/persistent

# Bind-mount the subject's home over /home/student
mkdir -p "/overlay/merged/mnt/persistent/${SUBJECT}"
mount --bind "/overlay/merged/mnt/persistent/${SUBJECT}" /overlay/merged/home/student

# Tell live-boot to use our merged dir as the new root
echo "/overlay/merged" > /conf/conf.d/root
```

### Step 5: GRUB Boot Menu with Subject Choices

Create `config/bootloaders/grub-pc/live.cfg.in`:

```
menuentry "ResetOS — Web Dev" {
    linux /live/vmlinuz boot=live components quiet resetos.subject=webdev
    initrd /live/initrd.img
}
menuentry "ResetOS — Data Science" {
    linux /live/vmlinuz boot=live components quiet resetos.subject=datasci
    initrd /live/initrd.img
}
menuentry "ResetOS — Systems Programming" {
    linux /live/vmlinuz boot=live components quiet resetos.subject=systems
    initrd /live/initrd.img
}
menuentry "ResetOS — Default (no subject)" {
    linux /live/vmlinuz boot=live components quiet
    initrd /live/initrd.img
}
```

### Step 6: Build the Subject Squashfs Layers

Each subject gets its own squashfs with its specialized tools. Build them separately:

```bash
# scripts/build-subject.sh
SUBJECT=$1
WORKDIR=$(mktemp -d)
debootstrap --variant=minbase bookworm "$WORKDIR"
chroot "$WORKDIR" apt install -y $(cat subjects/${SUBJECT}/packages.list)
mksquashfs "$WORKDIR" "output/subjects/${SUBJECT}.squashfs" -comp zstd
rm -rf "$WORKDIR"
```

Run for each subject and copy outputs into `config/includes.binary/subjects/`.

### Step 7: Bundle Offline Mirrors

To work offline, bundle local mirrors of pip, npm, and apt:

```bash
# Mirror pip packages
pip download -r common-requirements.txt -d /opt/resetos/offline-mirrors/pypi/

# Mirror npm packages
npm pack <each-package> --pack-destination=/opt/resetos/offline-mirrors/npm/

# Apt cache snapshot
apt-get --download-only install <packages>
cp -r /var/cache/apt/archives /opt/resetos/offline-mirrors/apt/
```

Configure pip and npm in the image to use these as primary sources, falling back to internet if available:

```
# /etc/pip.conf
[global]
index-url = file:///opt/resetos/offline-mirrors/pypi/simple/
extra-index-url = https://pypi.org/simple/
```

Bundle docs:

```bash
# Docs go to /opt/resetos/docs/<topic>/
wget --mirror https://devdocs.io/offline ...  # or use devdocs-cli
```

### Step 8: Build the ISO

```bash
sudo lb build
```

First build takes 30–60 minutes. You'll get `live-image-amd64.hybrid.iso` at the end.

### Step 9: Convert ISO to OVA (VM Distribution)

```bash
# Create a VirtualBox VM
VBoxManage createvm --name "ResetOS" --ostype Debian_64 --register
VBoxManage modifyvm "ResetOS" --memory 4096 --cpus 2 --vram 64
VBoxManage createhd --filename ResetOS.vdi --size 20480
VBoxManage storagectl "ResetOS" --name "SATA" --add sata
VBoxManage storageattach "ResetOS" --storagectl "SATA" \
    --port 0 --device 0 --type hdd --medium ResetOS.vdi
VBoxManage storageattach "ResetOS" --storagectl "SATA" \
    --port 1 --device 0 --type dvddrive --medium live-image-amd64.hybrid.iso

# Boot, run an install script that creates the RESETOS_HOME partition
# and copies the squashfs files to disk. Then:

VBoxManage export "ResetOS" --output ResetOS.ova \
    --manifest --vsys 0 --product "ResetOS" --version "0.1.0"
```

Ship `ResetOS.ova`. Students double-click to import.

---

## The `resetos` CLI

A small tool installed in the base image. Manages updates, lessons, and subjects.

### Commands

```
resetos update              Check for and apply OS updates
resetos lesson list         List available lessons
resetos lesson install <f>  Install a .lesson file
resetos lesson new          Scaffold a new lesson (teacher mode)
resetos subject list        List available subjects
resetos snapshot save <n>   Save current overlay state as a snapshot
resetos snapshot share <n>  Export snapshot as a file to share with TAs
resetos doctor              Diagnose the install
resetos version             Show OS and component versions
```

### CLI Sketch (Python, single-file)

```python
#!/usr/bin/env python3
"""resetos — clean dev environment manager"""
import argparse, json, os, shutil, subprocess, sys, tarfile, urllib.request
from pathlib import Path

CONFIG_DIR = Path("/etc/resetos")
STATE_DIR = Path("/var/lib/resetos")
LESSONS_DIR = CONFIG_DIR / "lessons"
SUBJECTS_DIR = CONFIG_DIR / "subjects"
UPDATE_URL = "https://updates.resetos.example/manifest.json"

def cmd_update(args):
    """Download a new base squashfs and stage it for next boot."""
    print("Checking for updates...")
    with urllib.request.urlopen(UPDATE_URL) as r:
        manifest = json.load(r)
    current = (STATE_DIR / "version").read_text().strip()
    if manifest["version"] == current:
        print(f"Already up to date ({current})"); return
    print(f"Update available: {current} -> {manifest['version']}")
    target = STATE_DIR / "staged" / "base.squashfs.new"
    target.parent.mkdir(parents=True, exist_ok=True)
    urllib.request.urlretrieve(manifest["base_url"], target)
    # Verify checksum
    # ... sha256 check against manifest["sha256"] ...
    print("Update staged. Reboot to apply.")
    (STATE_DIR / "staged" / "ready").touch()

def cmd_lesson_install(args):
    """Install a .lesson file (a tarball with manifest.yaml + starter/)."""
    src = Path(args.file)
    with tarfile.open(src) as t:
        t.extractall(LESSONS_DIR)
    print(f"Installed lesson from {src.name}")

def cmd_lesson_new(args):
    """Teacher mode: scaffold a new lesson directory."""
    name = args.name
    target = Path.cwd() / name
    target.mkdir()
    (target / "manifest.yaml").write_text(f"""\
subject: {args.subject}
lesson_id: {name}
title: "TODO: lesson title"
required_tools: []
welcome_message: |
  TODO: write a welcome message for students.
""")
    (target / "starter").mkdir()
    print(f"Lesson scaffolded at {target}")
    print(f"Edit manifest.yaml, drop starter files in starter/, then:")
    print(f"  tar czf {name}.lesson -C {target.parent} {name}")

def cmd_snapshot_save(args):
    """Snapshot the current overlay upper layer to a file."""
    snap_dir = Path.home() / ".resetos" / "snapshots"
    snap_dir.mkdir(parents=True, exist_ok=True)
    out = snap_dir / f"{args.name}.tar.zst"
    subprocess.run(["tar", "-c", "--zstd", "-f", str(out), "-C", "/overlay/upper", "."])
    print(f"Saved snapshot: {out}")

def cmd_doctor(args):
    """Sanity-check the install."""
    checks = [
        ("/overlay/merged is mounted",
            os.path.ismount("/overlay/merged")),
        ("Persistent home is mounted",
            os.path.ismount("/mnt/persistent")),
        ("mise is installed",
            shutil.which("mise") is not None),
    ]
    for label, ok in checks:
        print(f"  [{'OK' if ok else 'FAIL'}] {label}")

def main():
    p = argparse.ArgumentParser(prog="resetos")
    sub = p.add_subparsers(dest="cmd", required=True)
    sub.add_parser("update").set_defaults(func=cmd_update)
    sl = sub.add_parser("lesson").add_subparsers(dest="lcmd", required=True)
    li = sl.add_parser("install"); li.add_argument("file"); li.set_defaults(func=cmd_lesson_install)
    ln = sl.add_parser("new"); ln.add_argument("name"); ln.add_argument("--subject", required=True); ln.set_defaults(func=cmd_lesson_new)
    ss = sub.add_parser("snapshot").add_subparsers(dest="scmd", required=True)
    sv = ss.add_parser("save"); sv.add_argument("name"); sv.set_defaults(func=cmd_snapshot_save)
    sub.add_parser("doctor").set_defaults(func=cmd_doctor)
    args = p.parse_args()
    args.func(args)

if __name__ == "__main__":
    main()
```

This is the skeleton — flesh out error handling, progress bars, and the YAML parsing as you go.

---

## The OS Updater

Updating the base OS without re-downloading the entire VM is the killer feature for ongoing maintenance.

### Update Flow

```
1. resetos update
       │
       ▼
2. Fetch manifest.json from update server
   {
     "version": "0.2.0",
     "base_url": "https://.../base-0.2.0.squashfs",
     "sha256": "abc123...",
     "subjects": {
       "webdev": {"version": "0.2.0", "url": "...", "sha256": "..."}
     }
   }
       │
       ▼
3. If newer than current, download base squashfs
   to /var/lib/resetos/staged/base.squashfs.new
       │
       ▼
4. Verify checksum. If mismatch, abort, delete.
       │
       ▼
5. Touch /var/lib/resetos/staged/ready
       │
       ▼
6. On next boot, initramfs swap script:
   - If staged/ready exists:
     - Move /boot/base.squashfs → /boot/base.squashfs.old
     - Move staged/base.squashfs.new → /boot/base.squashfs
     - Remove staged/ready
   - Boot normally with new base
       │
       ▼
7. If boot succeeds, the old squashfs can be deleted next update.
   If boot fails, GRUB fallback entry boots .squashfs.old.
```

### Atomicity & Safety

- **Checksums**: every download verified against signed manifest before staging.
- **A/B slots**: keep the previous base squashfs as fallback. GRUB has a "Previous version" entry.
- **No mid-flight breakage**: the swap happens at boot time, not while the OS is running. If power dies mid-download, the staged file is just incomplete and discarded next try.
- **Subject layers update independently**: a Web Dev tool update doesn't require re-downloading the whole base.

This is the same pattern Android, ChromeOS, and Fedora Silverblue use.

---

## Lesson Manifest Format

A `.lesson` file is a tarball containing:

```
my-lesson/
├── manifest.yaml
├── starter/        ← copied to student's projects/ on first boot
│   ├── app.py
│   └── README.md
└── docs/           ← optional, additional offline docs for this lesson
```

`manifest.yaml`:

```yaml
subject: webdev
lesson_id: lesson-03-flask-basics
title: "Building Your First Flask App"
version: 1.0.0
author: "Prof. Example"

required_tools:
  - python: "3.11"
  - pip
  - flask: ">=3.0"

starter_dir: starter/
welcome_message: |
  Welcome to Lesson 3!
  Open VS Code and check out app.py.
  Run ./start.sh to launch the dev server at localhost:5000.

assessment:
  type: pytest
  command: pytest tests/
```

When the student boots into the lesson, ResetOS:

1. Copies `starter/` to `~/projects/<lesson_id>/` (only if it doesn't exist — preserves student progress).
2. Pins toolchain via a generated `.tool-versions`.
3. Shows the welcome message in a terminal.
4. Optionally launches VS Code in the project directory.

---

## Offline-First Bundle

ResetOS ships everything students might need with no internet:

| What | Where | Approx Size |
|---|---|---|
| Debian apt cache (common packages) | `/opt/resetos/offline-mirrors/apt/` | ~1.5 GB |
| PyPI mirror (top 500 + course-specific) | `/opt/resetos/offline-mirrors/pypi/` | ~2 GB |
| npm registry mirror (course-specific) | `/opt/resetos/offline-mirrors/npm/` | ~1 GB |
| MDN, Python docs, cppreference, devdocs | `/opt/resetos/docs/` | ~500 MB |
| man pages, info docs | (in base) | included |

`pip` and `npm` are configured to hit local mirrors first, internet second. Total OVA target: **under 6 GB compressed**.

---

## Project Roadmap

### MVP (4–6 weeks)

- [ ] Bootable VM image with read-only root + tmpfs overlay + persistent `/home`.
- [ ] One hardcoded subject working end-to-end.
- [ ] Reboot demonstrates: system changes wiped, home directory preserved.
- [ ] Distributable as `.ova`.

### v0.2

- [ ] Boot menu with 3+ subjects.
- [ ] Per-subject home directory bind-mounting.
- [ ] `mise`-based per-subject toolchain pinning.
- [ ] Basic `resetos` CLI (`subject list`, `version`, `doctor`).

### v0.3

- [ ] Lesson manifest system + `.lesson` file installation.
- [ ] Welcome screen on lesson boot.
- [ ] `resetos lesson new` for teachers.

### v0.4

- [ ] In-OS updater (`resetos update`) with A/B base squashfs swap.
- [ ] Signed update manifests.

### v0.5

- [ ] Full offline bundle: apt, pip, npm mirrors + docs.
- [ ] Snapshot & share functionality for debugging.
- [ ] Polished VS Code preconfiguration per subject.

### Future

- [ ] Web-based lesson authoring tool for teachers.
- [ ] Telemetry-free progress tracking (local only) — student can see their lesson completion.
- [ ] Optional cloud sync for `/home/student` (encrypted, opt-in).

---

## Repository Layout

```
resetos/
├── README.md                 ← you are here
├── LICENSE
├── build/                    ← live-build config
│   ├── config/
│   │   ├── package-lists/
│   │   ├── hooks/
│   │   ├── includes.chroot/
│   │   └── bootloaders/
│   └── auto/
├── subjects/                 ← per-subject squashfs definitions
│   ├── webdev/
│   │   └── packages.list
│   ├── datasci/
│   └── systems/
├── cli/                      ← the resetos CLI source
│   └── resetos
├── lessons/                  ← example lessons
│   └── webdev-flask-basics/
├── docs/                     ← project documentation
│   ├── architecture.md
│   ├── building.md
│   ├── teacher-guide.md
│   └── student-guide.md
├── scripts/
│   ├── build-iso.sh
│   ├── build-subject.sh
│   ├── build-mirrors.sh
│   └── iso-to-ova.sh
└── updater/                  ← update server (manifest + signed squashfs hosting)
    └── server.py
```

---

## Contributing

This is a solo learning project right now, but PRs welcome once the MVP is up. Particularly need help with:

- Lesson content (any subject, any level).
- Testing on different VirtualBox/VMware versions.
- Translation of student-facing strings.

---

## License

TBD (probably MIT or Apache 2.0).

---

## Acknowledgments

Built on the shoulders of giants: Debian, live-build, OverlayFS, mise, and every live-distro that came before.