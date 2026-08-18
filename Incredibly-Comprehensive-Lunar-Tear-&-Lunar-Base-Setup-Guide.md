# The Complete Guide for Non Tech-Savvy

**Setting up a private server and Lunar Base, from scratch, on Windows or Linux.**

Last updated: 17 August 2026 · Covers Lunar Tear v1.0.0 and Lunar Base v2.0.0

---

## Read this first

This guide assumes **no prior experience**. If you have never opened a terminal, never used Linux, and do not know what a "port" is, you are the person this was written for. Every command is explained. Every unfamiliar word gets defined the first time it appears.

It is long because it is complete, not because the process is hard. Read the part you need and skip the rest.

### What you will end up with

A fully playable copy of a discontinued mobile game, running on a server you control, with a web page that lets you edit your own save file.

Two separate programs do this:

| Program | What it is | What it does |
|---|---|---|
| **Lunar Tear** | The game server | Pretends to be the company's servers, so the game has something to talk to |
| **Lunar Base** | A save editor | A web page for backing up your save and granting yourself items |

Lunar Tear is required. Lunar Base is optional but nice to have — the game has three years of content, and grinding it all legitimately is a lot.

### How long this takes

| Step | Time | Notes |
|---|---|---|
| Downloading files | 30–90 min | One 14 GB download dominates this |
| Installing the server | 15 min | Genuinely quick now |
| Patching the game app | 20 min | Runs in your browser |
| Installing Lunar Base | 15 min | Mostly waiting |
| **Total** | **1.5–3 hours** | Most of it is downloads and waiting |

### What it costs

Nothing. Every tool here is free.

---

## Table of contents

1. [Words you need to know](#1-words-you-need-to-know)
2. [Choosing your setup](#2-choosing-your-setup)
3. [Terminal basics](#3-terminal-basics)
4. [What to download](#4-what-to-download)
5. [Installing Lunar Tear on Windows](#5-installing-lunar-tear-on-windows)
6. [Installing Lunar Tear on Linux](#6-installing-lunar-tear-on-linux)
7. [Patching the game app](#7-patching-the-game-app)
8. [Installing and launching the game](#8-installing-and-launching-the-game)
9. [Installing Lunar Base](#9-installing-lunar-base)
10. [Using Lunar Base](#10-using-lunar-base)
11. [Backups and restoring](#11-backups-and-restoring)
12. [Starting everything automatically](#12-starting-everything-automatically)
13. [Playing from anywhere](#13-playing-from-anywhere)
14. [Keeping it updated](#14-keeping-it-updated)
15. [Troubleshooting](#15-troubleshooting)
16. [Appendices](#16-appendices)

---

## 1. Words you need to know

Skim this now, come back when something confuses you.

**Terminal** (also *command line*, *shell*, *console*, *CMD*, *PowerShell*) — a window where you type commands instead of clicking. Looks intimidating, is just a text box.

**Command** — a line you type into the terminal, then press Enter.

**Directory** — the technical word for *folder*. Used interchangeably here.

**Path** — a folder's full address. `C:\lunar\lunar-tear` on Windows, `/home/you/lunar-tear` on Linux. Windows separates folders with backslashes `\`, Linux with forward slashes `/`.

**PATH** (capitals) — a different thing entirely, and a common source of confusion. It is a list of folders your computer searches when you type a program's name. If a program "is not on your PATH", the computer cannot find it even though it is installed.

**Server** — a program that waits for other programs to connect to it. Lunar Tear is a server. It does not need to be a separate machine; it can be a program on your own PC.

**Client** — the program that connects to a server. The game app is the client.

**Port** — a numbered door on a computer. One machine can run many servers, each on a different port, so `8003` and `8080` do not collide. Written after an address with a colon: `192.168.1.50:8003`.

**IP address** — a computer's address on a network. Two kinds matter here:
- **Local** (private): `192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`. Only reachable inside your home network.
- **Public**: everything else. Reachable from the internet.

**localhost** / **127.0.0.1** — "this same computer". A program on `127.0.0.1` can only be reached from the machine it runs on.

**0.0.0.0** — "every network I am connected to". Binding a server here makes it reachable by other machines.

**APK** — an Android app installer file, like `.exe` for Windows.

**Emulator** — software that runs Android on your PC. BlueStacks is one.

**Database** — a structured file holding data. Your save is a database file called `game.db`.

**Master data** — the game's rulebook: every item, weapon, costume, quest, and their properties. Ships as one encrypted file ending in `.bin.e`.

**Assets** — the game's art, sound, and text, ~48 GB unpacked.

**Patching** — editing a program to change its behaviour. Here it means editing the game app so it talks to your server instead of the shut-down official one.

**Repository** (*repo*) — a project's folder on a code-hosting site like GitHub.

**Shim** — a small connector program. Lunar Base uses one to write to your save safely.

**systemd** — the Linux component that starts programs at boot. Linux only.

**Service** / **unit** — a program managed by systemd, started automatically.

---

## 2. Choosing your setup

Three decisions. Pick before you download anything.

### Decision 1: Where does the server run?

| Option | Good for | Trade-off |
|---|---|---|
| **Your Windows PC** | Most people. Simplest. | Server only runs while your PC is on |
| **A Linux machine** | An old laptop, a mini PC, a Raspberry Pi–class box | Requires basic Linux comfort |
| **A Proxmox virtual machine** | People who already run a home server | Only if you already know Proxmox |

**If unsure, choose your Windows PC.** You can move it later.

### Decision 2: How will you play?

| Option | Good for | Trade-off |
|---|---|---|
| **Android emulator on the same PC** | Simplest. No networking to think about. | Needs a reasonably capable PC |
| **Your phone, same Wi‑Fi** | Playing on a real phone at home | A little network configuration |
| **Your phone, from anywhere** | Playing away from home | Needs Tailscale (§13) |

### Decision 3: Do you want Lunar Base?

If you want to skip grinding, yes. It adds about 15 minutes.

### Recommended for a first attempt

> Server on your Windows PC · game in BlueStacks on the same PC · Lunar Base on the same PC.

Everything is on one machine, no networking to debug. That is the path this guide follows most closely.

---

## 3. Terminal basics

You will type maybe fifteen commands total. Here is everything you need.

### Opening a terminal

**Windows** — press `Win + X`, choose **Terminal** or **Windows PowerShell**. Or press `Win + R`, type `powershell`, press Enter.

**Windows as administrator** (needed occasionally) — press `Win + X`, choose **Terminal (Admin)**. Click Yes on the prompt.

**Linux** — `Ctrl + Alt + T`, or search "Terminal". On a headless server you connect with SSH (§6).

### How to read a command block

```bash
cd C:\lunar
```

Type it, press Enter. The `bash` label is just syntax colouring; ignore it.

Lines beginning with `#` are comments — notes for you, not commands. Typing them does nothing.

### The five commands you actually need

**`cd`** — change directory. Moves you into a folder.

```bash
cd C:\lunar
```
> **What this does:** moves you into `C:\lunar`. Every command afterwards runs from there. Your prompt updates to show where you are.

```bash
cd ..
```
> **What this does:** moves you up one level, to the containing folder. `..` always means "the folder above this one". From `C:\lunar\lunar-tear` this puts you in `C:\lunar`.

```bash
cd lunar-tear
```
> **What this does:** moves *into* a folder inside the current one. No path needed when it is right there.

**`ls`** (Linux, and PowerShell) / **`dir`** (Windows CMD) — list contents.

```bash
ls
```
> **What this does:** shows what is in the current folder. Your main tool for "am I in the right place?"

```bash
ls -la
```
> **What this does:** Linux only. Shows *everything* including hidden files (names starting with a dot), plus sizes and permissions. `-la` is two options combined: `l` for the long detailed format, `a` for all files.

**`mkdir`** — make directory.

```bash
mkdir lunar-tear
```
> **What this does:** creates an empty folder called `lunar-tear` inside the current one.

```bash
mkdir -p assets/revisions/0/android
```
> **What this does:** Linux. Creates the whole nested chain at once, making any missing parent folders as it goes. Without `-p` it fails if `assets` does not already exist.

**`pwd`** — print working directory.

```bash
pwd
```
> **What this does:** prints where you currently are. Use it whenever you lose track.

**`cat`** — show a file's contents.

```bash
cat .wizard.json
```
> **What this does:** prints a text file to the screen. Good for peeking at small config files. On Windows PowerShell, `cat` works too.

### Things that trip people up

**Paths with spaces need quotes.**

```bash
cd "C:\My Games\lunar-tear"
```
> Without the quotes, the terminal reads `C:\My` and `Games\lunar-tear` as two separate things and fails. **Avoid spaces in folder names for this project.**

**Tab completes names.** Type `cd lun` then press Tab and it fills in `lunar-tear`. Fewer typos, faster.

**Up arrow recalls commands.** Press it to bring back what you typed before.

**Copy and paste.** In Windows Terminal, `Ctrl+C` / `Ctrl+V` work. In many Linux terminals, right-click pastes.

**Windows is not case sensitive; Linux is.** On Linux, `Lunar-Tear` and `lunar-tear` are different folders. Type carefully.

**Ctrl+C stops a running program.** If something is running and you want it to stop, press `Ctrl+C` in its window.

---

## 4. What to download

Get these before you start. The big one takes a while.

Everything comes from the project's Discord, in the `#resources` channel: **https://discord.com/invite/MZAf5aVkJG**

### The shopping list

| What | Size | Where |
|---|---|---|
| **The server** | 30 MB | https://github.com/Walter-Sparrow/lunar-tear/releases |
| **Game assets** | 14 GB (48 GB unpacked) | `#resources` — `resource_dump_android.7z` |
| **Master data** | 8 MB | `#resources` — a `.bin.e` file | 
| **The game app** | ~100 MB | `#resources` — version **3.7.1 global**. You must source this yourself. |
| **Lunar Base** | 20 MB | https://github.com/NMeliksah/lunar-base/releases |

### Getting the master data

The master data link in `#resources` points to **MEGA**, a file-sharing site.

1. Click the link — it opens in your browser
2. Click **Download** on the page
3. If MEGA offers both "Download through your browser" and "Download with MEGA app", the browser option is fine
4. You get a file named like `20240404193219.bin.e`, around 8 MB

> **MEGA links do not work inside Google Colab.** In §7 you upload this file to Google Drive and the patcher reads it from there. Download it to your PC now; upload it to Drive when you reach that step.

### Picking the right server download

The releases page lists several files. Pick by your operating system **and** processor:

| Your machine | Download |
|---|---|
| Windows PC | `...-windows-amd64.zip` |
| Normal Linux PC or server | `...-linux-amd64.tar.gz` |
| Raspberry Pi, ARM machine | `...-linux-arm64.tar.gz` |
| Mac, Intel | `...-darwin-amd64.tar.gz` |
| Mac, M1/M2/M3/M4 | `...-darwin-arm64.tar.gz` |

**`amd64` means a normal Intel or AMD processor** — despite the name, this includes Intel. `arm64` is for Raspberry Pi–style hardware and Apple Silicon.

Getting this wrong gives you `Exec format error` when you try to run it. Same choice applies to Lunar Base.

### Making a home for everything

Create one folder near the top of your drive and keep everything inside it.

**Windows:**
```powershell
mkdir C:\lunar
cd C:\lunar
```
> **What this does:** creates `C:\lunar` and moves you into it.

**Keep the path short.** The asset files are nested extremely deep, and Windows refuses paths longer than 260 characters. `C:\lunar` is safe; `C:\Users\YourName\Documents\Games\Private Servers\...` will fail partway through extraction with confusing errors.

**Linux:**
```bash
mkdir -p ~/lunar
cd ~/lunar
```
> **What this does:** `~` is shorthand for your home folder. Creates `~/lunar` and moves into it.

### Keep the originals

Make a folder called `OriginalFiles` and keep an untouched copy of every download in it. When something breaks and you need to start a step over, you will be glad you did not have to re-download 14 GB.

```bash
mkdir OriginalFiles
```

---

## 5. Installing Lunar Tear on Windows

### 5.1 Unpack the server

Right-click the server `.zip` → **Extract All**. Extract to `C:\lunar`.

You get a folder named something like `lunar-tear-server-v1.0.0-windows-amd64`. **Rename it to `lunar-tear`** — not strictly required by Lunar Base, which detects it either way, but it makes every path in this guide match what you see.

Inside you should find:

```
lunar-tear\
├── wizard.exe          ← the setup program you run
├── bin\                ← the actual server programs
├── README.md
└── LICENSE
```

### 5.2 Unpack the game assets

You need **7-Zip** for the `.7z` file: https://www.7-zip.org

Install it, then right-click `resource_dump_android.7z` → **7-Zip** → **Extract Here**.

**This takes 20–60 minutes** and produces about 48 GB. Make sure you have the space.

### What you get

A single folder called `revisions`, containing **818 numbered folders**, `0` through `817`.

They are not equal partners. **Folder `0` holds the entire game:**

```
revisions\0\
├── assetbundle\     art, sound, text -- essentially all 48 GB
├── resources\
├── list.bin         index of everything available
└── info.json
```

**Folders 1 through 817 contain only two small files each** — `info.json` and `list.bin`. They are revision manifests from the game's update history, a few kilobytes in total.

### 5.3 Arrange the assets

The server expects a specific layout, and the archive does **not** match it — you have to add one folder level.

Inside `C:\lunar\lunar-tear`, create this structure:

**Target layout:**

```
lunar-tear\
└── assets\
    ├── release\                  the .bin.e goes here
    └── revisions\
        ├── 0\
        │   └── android\          ← everything from the archive's revisions\0\
        │       ├── assetbundle\
        │       ├── resources\
        │       ├── list.bin
        │       └── info.json
        ├── 1\
        │   └── android\
        │       ├── list.bin
        │       └── info.json
        └── ... and so on to 817
```

Note that `info.json` and `list.bin` go **inside** `android` too, not beside it.

Open a terminal in `C:\lunar` and run:

```powershell
mkdir C:\lunar\lunar-tear\assets\release
Move-Item C:\lunar\revisions C:\lunar\lunar-tear\assets\revisions

Get-ChildItem C:\lunar\lunar-tear\assets\revisions -Directory | ForEach-Object {
    $android = Join-Path $_.FullName 'android'
    New-Item -ItemType Directory -Path $android -Force | Out-Null
    Get-ChildItem $_.FullName -Force |
        Where-Object { $_.Name -ne 'android' } |
        ForEach-Object { Move-Item $_.FullName $android }
}
```
> **What this does:** creates the `release` folder, moves the whole `revisions` tree into place, then walks every numbered folder. For each one it creates an `android` subfolder and moves that folder's existing contents inside — skipping `android` itself so it cannot be moved into itself.
>
> Folder `0` takes a moment because it is large. The other 817 are two files each and fly past.

### Check it worked

```powershell
dir C:\lunar\lunar-tear\assets\revisions\0\android
```
> **What this does:** lists the folder. You should see `assetbundle`, `resources`, `list.bin` and `info.json`.
>
> **If those are sitting at `revisions\0\` instead, the layout is wrong.** The server will start, but the game will not be able to download anything. This is the single most common setup mistake.

---

### 5.4 Put the master data in place

Copy your `.bin.e` file into `assets\release\`.

The filename looks like `20240404193219.bin.e`. Do not rename it.

> **Which .bin.e?** Use a **patched** one if you finished the patching process. If you only have an unpatched one right now, place that in and we'll replace it later. §7 covers patching it yourself in the same tool that patches the app.

### 5.5 Run the wizard

Open a terminal in the server folder:

```powershell
cd C:\lunar\lunar-tear
.\wizard.exe
```
> **What this does:** starts the setup program. The `.\` means "in this folder" — Windows PowerShell requires it for programs in the current directory.

Or just double-click `wizard.exe` in Explorer.

The wizard asks a few questions. Use arrow keys to move, Enter to choose.

**"Where is the game running?"**

| Your plan | Choose |
|---|---|
| Emulator on this same PC | *Android Emulator on this PC* |
| Phone or tablet | *Phone / Tablet on the same network* |

**Important for BlueStacks users: choose *Phone / Tablet on the same network*, not the emulator option.** The emulator option configures the special address `10.0.2.2`, which only exists in Android Studio's built-in emulator. BlueStacks uses ordinary networking and needs your PC's real local IP.

**"How is your phone connected?"** — if asked, choose *Same Wi-Fi network*, or *I'll type the IP* and enter your PC's local address.

To find your PC's local IP:

```powershell
ipconfig
```
> **What this does:** lists your network adapters. Look for **IPv4 Address** under your active Ethernet or Wi‑Fi adapter. It will look like `192.168.1.42`.
>
> **Use a private address** — one starting `192.168.`, `10.`, or `172.16`–`172.31`. If you also have Tailscale installed, ignore its `100.x.x.x` address here. Also ignore any BlueStacks virtual adapters.

**Ports** — press Enter to accept the defaults (8003, 8080, 3000) unless you know you need different ones.

The wizard then shows a summary and asks **"Launch the server?"** Choose **Yes, start**.

### 5.6 Confirm it worked

A healthy start looks like this:

```
[grpc] master data loaded (607 tables)
[grpc] costume catalog loaded: 17308 costumes, ...
[cdn] Octo CDN listening on [::]:8080
[grpc] gRPC server listening on [::]:8003
[auth] auth server listening on 0.0.0.0:3000
```

**Write down the three addresses the wizard printed.** You need them in §7. They look like:

```
Game server:   192.168.1.42:8003
CDN:           192.168.1.42:8080
Auth:          192.168.1.42:3000
```

**Leave this window open.** Closing it stops the server. To stop deliberately, press `Ctrl+C`.

**Windows Firewall will pop up.** Allow access on **private networks**. Without this, nothing can connect.

### 5.7 Starting it next time

```powershell
cd C:\lunar\lunar-tear
.\wizard.exe --prefer-saved
```
> **What this does:** `--prefer-saved` reuses your answers instead of asking again. This is your normal start command from now on.

---

## 6. Installing Lunar Tear on Linux

Skip to §7 if you are on Windows.

### 6.1 Connecting to the machine

If Linux is running on another machine, connect with SSH:

```bash
ssh root@192.168.1.50
```
> **What this does:** SSH gives you a terminal on a remote machine. Replace `root` with your username and the address with your server's. It asks for a password.

If you are sitting at the machine, just open a terminal.

### 6.2 Optional: a Proxmox container

Only relevant if you already run Proxmox. Others skip to 6.3.

Create an LXC container: **Ubuntu 24.04**, 4 GB RAM, 2 GB swap, 6 CPU cores, **75 GB disk**. Enable root SSH access.

> **Why 75 GB?** The assets are 48 GB unpacked, plus 14 GB for the archive while you extract, plus the system itself.

> **LXC memory is not pre-reserved.** Setting 4 GB is a ceiling, not an allocation — the container uses only what it needs, so being generous costs nothing.

Give the container a fixed IP so its address never changes. Easiest via a static DHCP lease in your router. Fixing the IP address won't be discussed here as it depends on your router - you can Google it by model of your own.

### 6.3 Download the server

```bash
mkdir -p ~/lunar/lunar-tear
cd ~/lunar/lunar-tear
```
> **What this does:** creates the folder chain and moves into it.

```bash
wget https://github.com/Walter-Sparrow/lunar-tear/releases/download/v1.0.0/lunar-tear-server-v1.0.0-linux-amd64.tar.gz
```
> **What this does:** `wget` downloads a file from a URL straight to the machine. Much faster than downloading on your PC and copying it over.
>
> Change `amd64` to `arm64` for a Raspberry Pi. Check the releases page for the current version number.

```bash
tar -xzf lunar-tear-server-v1.0.0-linux-amd64.tar.gz
```
> **What this does:** unpacks the archive. `-x` extract, `-z` it is gzip-compressed, `-f` from this file.

### 6.4 Download and unpack the assets

Use the asset archive link from the `#resources` Discord channel, then:

```bash
wget "https://archive.org/download/nier_reincarnation_assets/resource_dump_android.7z"
```
> **What this does:** `wget` downloads a file straight to this machine. Replace the placeholder with the real link, keeping the quotes.
>
> **Downloading here rather than on your PC is worth it.** Moving 14 GB from your PC to the server across the network is far slower than letting the server fetch it directly.

```bash
apt update && apt install -y p7zip-full
```
> **What this does:** `apt` is Ubuntu's software installer. `apt update` refreshes its catalogue; `apt install` installs. `-y` answers yes to prompts. `p7zip-full` unpacks `.7z` files. The `&&` runs the second command only if the first succeeded.
>
> If you are not root, put `sudo` in front of both.

```bash
7z x -mmt=2 resource_dump_android.7z
```
> **What this does:** unpacks the archive, keeping its folder structure.
>
> **`-mmt=2` limits it to 2 CPU threads, and this matters.** Unpacking with all threads uses a lot of memory at once; on a 4 GB machine the system kills the process partway with a bare `Killed` message. Two threads is slower but finishes.

Takes 20–60 minutes. `Everything is Ok` at the end means success.

**What you get:** a `revisions` folder holding 818 numbered folders, `0` through `817`. Folder `0` contains the entire game — `assetbundle/`, `resources/`, `list.bin`, `info.json`, essentially all 48 GB. Folders 1 to 817 contain only `info.json` and `list.bin`, a few kilobytes each.

---

### 6.5 Arrange the assets

The server expects each revision's contents inside a platform folder named `android`, which the archive does not provide.

```bash
cd ~/lunar/lunar-tear
mkdir -p assets/release
mv revisions assets/revisions

cd assets/revisions
for d in */; do
  n="${d%/}"
  mkdir -p "$n/android"
  find "$n" -mindepth 1 -maxdepth 1 ! -name android -exec mv {} "$n/android/" \;
done
cd ~/lunar/lunar-tear
```
> **What this does, line by line:**
> - `mkdir -p assets/release` — creates the master data folder (`-p` makes missing parents as needed)
> - `mv revisions assets/revisions` — moves the whole tree into place
> - `for d in */; do` — loops over every folder here; `*/` matches directories only
> - `n="${d%/}"` — strips the trailing slash, so `0/` becomes `0`
> - `mkdir -p "$n/android"` — creates that revision's platform folder
> - `find "$n" -mindepth 1 -maxdepth 1 ! -name android -exec mv {} "$n/android/" \;` — moves everything directly inside the revision folder into `android`, **excluding `android` itself** so it cannot be moved into itself. `-mindepth 1 -maxdepth 1` means "only the immediate contents, do not recurse".
>
> Folder `0` takes a moment; the other 817 hold two files each and finish instantly.

**Check it worked:**

```bash
ls assets/revisions/0/android/
```
> **What this does:** you should see `assetbundle`, `resources`, `list.bin`, `info.json`.
>
> **If those are at `assets/revisions/0/` instead, the layout is wrong** — the server will start, but the game will not be able to download anything.

You can also confirm one of the small revisions arranged correctly:

```bash
ls assets/revisions/5/android/
```
> Expect exactly `info.json` and `list.bin`. That is all folder 5 ever contained.

---

### 6.6 Master data

Copy your `.bin.e` into `assets/release/`. From your PC you can use WinSCP (a free graphical file transfer tool for Windows) or:

```bash
scp "C:\lunar\OriginalFiles\20240404193219.bin.e" root@192.168.1.50:~/lunar/lunar-tear/assets/release/
```
> **What this does:** `scp` copies a file over SSH. Run this **on your PC**, not on the server. The part after the colon is the destination path on the server.

### 6.7 Run the wizard

```bash
cd ~/lunar/lunar-tear
./wizard
```
> **What this does:** `./` means "the program in this folder". Without it, Linux searches your PATH instead and reports "command not found".

If you get `Permission denied`:

```bash
chmod +x wizard
./wizard
```
> **What this does:** `chmod +x` marks a file as executable. Downloaded files sometimes lose this flag.

If you get `cannot execute binary file: Exec format error`, you downloaded the wrong processor version. Check with:

```bash
uname -m
```
> **What this does:** prints your processor architecture. `x86_64` means download `amd64`. `aarch64` means `arm64`.

Answer the wizard's questions as in §5.5, using this machine's IP. Find it with:

```bash
ip a
```
> **What this does:** lists network interfaces. Look for `inet` followed by a `192.168.x.x`-style address, usually under `eth0`.

Note the three addresses it prints. You need them next.

`Ctrl+C` stops the server. §12 covers starting it automatically at boot.

---

## 7. Patching the game app

The game app still tries to contact servers that no longer exist. Patching rewrites those addresses to point at yours.

This happens in **Google Colab** — a free service that runs code in your browser. You do not install anything.

### 7.1 What you need

- A Google account
- The game APK, version **3.7.1 global**
- Your `.bin.e` master data file
- The three addresses from §5.6 or §6.7

### 7.2 Upload to Google Drive

1. Go to https://drive.google.com
2. Drag both the APK and the `.bin.e` into the main "My Drive" area
3. Wait for both to finish uploading

**Do not put them in a subfolder** unless you are comfortable adjusting paths. Files directly in My Drive are addressed as `MyDrive/filename`.

**Note the exact filenames**, including spaces and capitals. You will type them shortly and they must match precisely.

### 7.3 Open the patcher

The notebook lives in the scripts repository: **https://gitlab.com/walter-sparrow-group/lunar-scripts** → the `android` folder → `lunar_tear_patcher.ipynb`

Download that file, then:

1. Go to https://colab.research.google.com
2. **File → Upload notebook**
3. Select the `.ipynb` you downloaded

> **What a notebook is:** a document made of runnable code blocks called *cells*. You run them top to bottom by clicking the ▶ button beside each one.

**Save a copy for next time:** File → Save a copy in Drive. Then it is always in your Colab list and you skip the download step.

### 7.4 Fill in the Configuration cell

The first cell is a form. Fill it in:

| Field | What to enter |
|---|---|
| `use_gdrive` | Leave **ticked** |
| `apk_source` | `MyDrive/` then your exact APK filename |
| `masterdata_source` | `MyDrive/20240404193219.bin.e` |
| `grpc_addr` | Your address with port **8003** |
| `http_addr` | Your address with port **8080** |
| `auth_host` | Your address with port **3000** |
| `scripts_branch` | Leave as `main` |

Example, for a server at `192.168.1.42`:

```
apk_source        = MyDrive/game-3.7.1.apk
masterdata_source = MyDrive/20240404193219.bin.e
grpc_addr         = 192.168.1.42:8003
http_addr         = 192.168.1.42:8080
auth_host         = 192.168.1.42:3000
```

**Common mistakes here:**

- **Using a Drive *sharing link* instead of a path.** It must be `MyDrive/filename`, not `https://drive.google.com/...`
- **Getting the filename slightly wrong.** Spaces and capitals matter.
- **Using `127.0.0.1`.** That means "this machine" — to the game app, that would be the phone or emulator itself, not your server. Always use the real address the wizard printed.
- **Using a Tailscale `100.x.x.x` address when everything is on one PC.** Use the local `192.168.x.x` one.

### 7.5 Authorise Google Drive

Run the Configuration cell (▶ beside it).

Colab asks permission to access your Drive. Click **Connect to Google Drive**, pick your account, and click **Allow** through the prompts.

> **What you are agreeing to:** the notebook needs to read your two uploaded files. The permission lasts for this session only. This step feels alarming the first time; it is routine for Colab.

The cell then reports whether it found both files:

```
Google Drive mounted at /content/drive
  APK: /content/drive/MyDrive/game-3.7.1.apk — OK (251.4 MB)
  Master data: /content/drive/MyDrive/20240404193219.bin.e — OK (7.4 MB)
```

**`NOT FOUND` means the path is wrong.** Check the filename character by character.

### 7.6 Run the rest

**Runtime → Run all**, or click ▶ on each cell top to bottom.

| Cell | What it does | Time |
|---|---|---|
| Configuration | Connects Drive, checks files | seconds |
| Install dependencies | Downloads the patching tools | 1–2 min |
| Patch APK | Takes the app apart, rewrites addresses, reassembles, signs | 5–10 min |
| Patch Master Data | Extends expiry dates, disables maintenance screens | 1 min |

Each finished cell downloads a file to your computer:

- **`patched.apk`** — install this on your phone or emulator
- **`20240404193219.bin.e`** — the patched master data

Your browser may ask permission for multiple downloads. Allow it.

> **You need both.** The APK is only half the job — the patched master data must go on the server. If you skip it, the app may connect and then fail in confusing ways.

### 7.7 Install the patched master data

Copy the downloaded `.bin.e` into your server's `assets/release/`, replacing the one there.

**Windows:** drag and drop, choosing Replace.

**Linux:**
```bash
scp "C:\Users\You\Downloads\20240404193219.bin.e" root@192.168.1.50:~/lunar/lunar-tear/assets/release/
```

**Then restart the server** so it reads the new file. Stop it with `Ctrl+C` and start it again.

### 7.8 If you see an error about `schemas.json`

The master data cell may fail with:

```
FileNotFoundError: '/content/scripts/schemas.json'
```

This means the scripts repository did not download properly. Add a new cell (**+ Code**) above the failing one and run:

```python
!rm -rf /content/scripts
!git clone --depth 1 https://gitlab.com/walter-sparrow-group/lunar-scripts.git /content/scripts
!ls /content/scripts
```
> **What this does:** deletes the incomplete copy and downloads it again. The `!` tells Colab to run a system command rather than Python. The final `ls` should list `schemas.json` among the files.

Then re-run the Patch Master Data cell.

---

## 8. Installing and launching the game

### 8.1 On an Android emulator

**BlueStacks** (https://www.bluestacks.com) is what most people use here. Others work too.

> **One version caveat:** if your emulator lets you pick the Android version, choose **Android 15 (API level 35) or older**. Android 16 changed a memory setting the game's internal libraries were not built for, and it crashes on launch. BlueStacks defaults are well within range.

1. Install and launch BlueStacks
2. Drag `patched.apk` onto the BlueStacks window
3. Wait for it to install
4. **Make sure your server is running**
5. Launch the game

### 8.2 On a real phone

1. Copy `patched.apk` to your phone — USB cable, Google Drive, whatever
2. Open it on the phone
3. Android will warn about installing from an unknown source. Allow it in the prompt, or enable it in Settings → Security
4. Make sure the phone is on the **same Wi-Fi** as your server
5. Make sure the server is running
6. Launch the game

> **The official app must be uninstalled first** if you still have it. Android will not install two apps with the same identity.

### 8.3 First launch

The game downloads assets from your server, then reaches a title screen. Create an account and play.

**If it fails to connect, work through §15.2.** That section exists because this is where most people get stuck.

### 8.4 Where progress is saved

Everything lives in `game.db` on the server, inside `lunar-tear/db/`. Nothing meaningful is stored on the phone, which is why Lunar Base can edit your save.

---

## 9. Installing Lunar Base

Optional.

### 9.1 What Lunar Base needs

**Python 3.10 or newer.** That is all.

**Windows** — get it from https://www.python.org/downloads/ and **tick "Add python.exe to PATH"** on the first installer screen. Easy to miss and needed.

> **Do not use the Microsoft Store version.** Windows ships a fake `python.exe` that only opens the Store. If Lunar Base reports no Python found while Python appears installed, this is why. Fix: install from python.org, then go to **Settings → Apps → Advanced app settings → App execution aliases** and switch off `python.exe` and `python3.exe`.

**Linux** — the launcher offers to install what is missing.

### 9.2 Where Lunar Base goes

**Next to your server folder, not inside it.**

```
lunar\
├── lunar-tear\      ← the server
└── lunar-base\      ← this
```

Download the archive for your platform from https://github.com/NMeliksah/lunar-base/releases and unpack it there.

> **Naming does not matter.** Lunar Base identifies the server folder by what is inside it, so an unrenamed `lunar-tear-server-v1.0.0-windows-amd64` works fine. If it lives somewhere else entirely, you can point at it directly — see below.

### 9.3 Run it

**Windows** — double-click `start-lunar-base.bat`, or:

```powershell
cd C:\lunar\lunar-base
.\start-lunar-base.bat
```

**Linux:**

```bash
cd ~/lunar/lunar-base
chmod +x start-lunar-base.sh
./start-lunar-base.sh
```
> **What `chmod +x` does:** marks the launcher as runnable. Needed once.

### 9.4 What the first run does

It is installer and launcher in one. Expect:

1. **Checks Python.** On Linux, offers to install anything missing.
2. **Creates a virtual environment** — a private folder for its Python libraries, so it cannot disturb anything else on your system.
3. **Installs its libraries.**
4. **Finds your server folder.** It prints where, so you can check.
5. **Decodes the master data** into readable form. A few minutes.
6. **Extracts English names** from the game's text files. A few minutes. Without this the editors would show numeric IDs instead of item names.
7. **Finds the shim.** Release archives include it prebuilt.
8. **Offers to install itself as a startup service** (Linux only).
9. **Starts, and prints the address.**

Steps 5 and 6 only happen once. Later runs skip them.

Then open **http://127.0.0.1:8888** in your browser.

Press `Ctrl+C` in the terminal to stop it.

> **Windows: "Terminate batch job (Y/N)?"** appears after `Ctrl+C`. Harmless. Lunar Base has already shut down; that prompt is the batch file itself. Either answer is fine.

### 9.5 Starting it next time

```bash
./start-lunar-base.sh --prefer-saved
```
```powershell
.\start-lunar-base.bat --prefer-saved
```
> **What this does:** reuses your saved settings and skips straight to starting.

### 9.6 Useful options

| Option | What it does |
|---|---|
| `--prefer-saved` | Reuse saved settings |
| `--host 0.0.0.0` | Make it reachable from other machines (see warning in §13) |
| `--port 9999` | Use a different port |
| `--lunar-tear "C:\path\to\lunar-tear"` | Point at the server folder explicitly |
| `--yes` or `-y` | Accept every prompt automatically |
| `--no-service` | Skip the startup-service question |
| `--rebuild-shim` | Rebuild the shim (see §14) |
| `--text-revision N` | Read item names from a specific asset revision. Rarely needed, since only revision 0 contains text |

Combine them freely:

```bash
./start-lunar-base.sh --host 0.0.0.0 --prefer-saved
```

---

## 10. Using Lunar Base

Open http://127.0.0.1:8888 with the server running.

### 10.1 Two things to know first

**Every edit backs up your save automatically, before it writes anything.** The last 50 backups are kept, each labelled with which editor made it.

**Nothing is ever removed.** Every action only adds or increases. The way back from a mistake is restoring a backup, not an undo button.

### 10.2 Read this before pressing anything

> **Play through at least the first two chapters before using any bulk action.**
>
> The tutorials expect particular items in a particular state. A mass upgrade moves them past what the tutorial is looking for — the weapon it tells you to tap stops responding, and you cannot continue. Restoring a backup fixes it, but avoiding it is easier.

### 10.3 Status

The landing page. Shows whether your save file was found, whether the server is running, whether automatic server control is available, and the version.

### 10.4 Users

Lists the accounts in the save. Click one to see currencies and inventory counts. Read-only.

Most people have exactly one account, and the editors jump straight to it.

### 10.5 Save Data

Backups and restores. Covered in §11.

### 10.6 Item Editor

Gems, gold, materials, consumables.

| Action | Effect |
|---|---|
| Add gems | Grant premium currency |
| Add consumables | Grant a chosen consumable |
| Add materials | Grant a chosen upgrade material |
| Add important items | Grant special items |
| Max all consumables | Fill every consumable to a high amount |
| Max all materials | Fill every material to a high amount |

> **Avoid Important Items except "Remnants".** Most are story progression markers. Granting them out of order can confuse the game about where you are in the story.

### 10.7 Costume Editor

Grant costumes and manage their karma effects.

- **Add all or selected costumes** — everything, or pick individually
- **Fill all karma slots automatically** — rolls effects into every unlocked slot
- **Change each karma slot manually** — choose specific effects

> **"Fill all karma slots" overwrites what is already there**, including effects you rolled yourself in-game. If you have karma you like, set it manually instead.

### 10.8 Weapon Editor

- **Add all or selected weapons**

The editor resolves evolution chains — granting a weapon gives you the right form, with its skills and story unlocks.

> **Two warnings.**
>
> **The game caps you at 999 weapons.** Adding everything fills 500–600 slots. There is room, but not for duplicates.
>
> **Dark Memory weapons queue a forced cutscene each.** The game plays only one per launch, so after a bulk grant you can get stuck in a loop of restarting to watch them. **Fix it with "Skip all dark memory cutscenes" in the Upgrade Manager**, immediately after granting.

### 10.9 Upgrade Manager

The heavy lifting.

| Action | Effect |
|---|---|
| Exalt all available characters | Maximum exaltation |
| Fill mythic slab pages | Unlock slab pages for all characters |
| Add all missing companions | Every companion |
| Add all missing remnants | Every remnant |
| Add all missing debris | Every debris |
| Upgrade all companions | Max their levels |
| Upgrade all weapons | Max levels and limit breaks |
| Upgrade all costumes | Max levels and awakenings |
| Skip all dark memory cutscenes | Clears the forced cutscene queue |
| Fill all karma slots | Rolls karma across everything |

Pressing each of these once produces a save strong enough for endgame content comfortably. And by comfortably I mean easy X rank in subjugations.

### 10.10 Memoir Editor

- **Get a set of selected memoirs with selected substats** — sets built for attack, crit rate and crit damage are marked `[PRIORITY]`
- **Upgrade all memoirs** — everything to level 15, substats untouched
- **Fix slots on a memoir** — edit one memoir's individual stats

> Memoirs share the same **999 limit** as weapons.

### 10.11 When changes appear in-game

**The game refreshes when you navigate its menus, not on story progress.** After granting something, open and close the relevant screen — costumes, weapons, characters, memoirs, or the gift box — and it will be there.

If something seems not to have applied, do that menu round-trip before assuming a problem.

---

## 11. Backups and restoring

Your single most important safety net.

### 11.1 Automatic backups

Every editor snapshots the save before writing. Backups are named with a timestamp and a reason:

```
backup_2026-08-17T13-37-45_memoir-editor.db
backup_2026-08-17T13-40-02_pre-restore.db
```

The most recent 50 are kept; older ones are removed as new ones arrive.

They live in `lunar-base/data/backups/`.

### 11.2 Manual backups

Before trying something new, click **Create Backup** on the Save Data page. It gets tagged `manual`, which makes it easy to spot in a list of fifty.

### 11.3 Restoring

> **The server must not be running while the save file is replaced.** Swapping a database out from under a running server is how saves get corrupted. Lunar Base enforces this.

**The manual way** (Windows, and Linux without a service):

1. Stop the server — `Ctrl+C` in its window
2. In Lunar Base, go to **Save Data**
3. Find the backup you want
4. Type `RESTORE` in the box beside it — in capitals
5. Click **Restore**
6. Start the server again

**The automatic way** (Linux, when the server runs as a systemd service — §12):

1. Go to **Save Data**
2. Type `RESTORE`, click **Restore**
3. Lunar Base stops the server, waits for the save file to actually be released, swaps it, and starts the server again

The Status page tells you which mode you are in: `AUTOMATIC` or `MANUAL`.

**Close the game client before restoring either way.** It will be looking at a save that no longer exists.

### 11.4 Copying backups somewhere safe

The rolling 50 protect against mistakes, not against a dead disk. Occasionally copy `lunar-base/data/backups/` somewhere else. Each file is a couple of megabytes.

---

## 12. Starting everything automatically

Linux only. Windows has no direct equivalent; you start things by hand, or by putting shortcuts in your Startup folder (`Win + R`, type `shell:startup`).

> **What systemd is:** the part of Linux that starts programs at boot and restarts them if they fail. A program it manages is called a *service* or *unit*.

### 12.1 Lunar Base as a service

The launcher offers this at the end of a run — just say yes. Or install it separately:

```bash
cd ~/lunar/lunar-base
sudo ./install-service.sh
```
> **What this does:** writes a systemd unit file, enables it so it starts at boot, and starts it now. `sudo` runs the command with administrator rights, needed to write into system folders.

Managing it afterwards:

```bash
systemctl status lunar-base
```
> **What this does:** shows whether it is running, and the last few log lines.

```bash
systemctl restart lunar-base
systemctl stop lunar-base
systemctl start lunar-base
```
> **What these do:** exactly what they say.

```bash
journalctl -u lunar-base -f
```
> **What this does:** shows the live log. `-u` picks the unit; `-f` follows new lines as they arrive. `Ctrl+C` exits.

### 12.2 Lunar Tear as a service

Not required — many people just run `./wizard` in a terminal. But making it a service gets you two things: it starts at boot, and Lunar Base can then handle the stop/restore/start dance for you.

Create the unit file:

```bash
sudo nano /etc/systemd/system/lunar-tear.service
```
> **What this does:** opens a text editor called nano to create the file. Type your content, then `Ctrl+O` and Enter to save, `Ctrl+X` to exit.

Paste this, adjusting the two paths:

```ini
[Unit]
Description=Lunar Tear private server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/root/lunar/lunar-tear
ExecStart=/root/lunar/lunar-tear/wizard --prefer-saved
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

> **What each part means:**
> - `Description` — a human-readable label
> - `After` / `Wants` — wait for the network before starting
> - `WorkingDirectory` — where to run from, so the server finds its own files
> - `ExecStart` — the exact command to run. Must be a full absolute path.
> - `StandardOutput=journal` — send its output to the system log
> - `WantedBy=multi-user.target` — start at boot
>
> **There is deliberately no `Restart=` line.** Automatic restarts would hide a server that keeps failing to start, and you generally want to notice that rather than have it papered over.

Then:

```bash
sudo systemctl daemon-reload
```
> **What this does:** tells systemd to re-read its unit files. Needed after creating or editing one.

```bash
sudo systemctl enable --now lunar-tear
```
> **What this does:** `enable` makes it start at boot; `--now` also starts it immediately.

```bash
systemctl status lunar-tear
```
> **What this does:** confirms it started. Look for `active (running)`.

**Name it `lunar-tear`** and Lunar Base finds it automatically. If you use another name, add this to Lunar Base's own unit file (`/etc/systemd/system/lunar-base.service`) under `[Service]`:

```ini
Environment=LUNAR_TEAR_UNIT=your-unit-name
```

Then `sudo systemctl daemon-reload && sudo systemctl restart lunar-base`.

Now everything comes back on its own after a reboot, and restores are automatic.

---

## 13. Playing from anywhere

Skip this if you only play at home.

By default your server is only reachable on your own network. **Tailscale** extends that securely without exposing anything to the internet.

> **What Tailscale is:** a service that builds a private encrypted network between your own devices. No port forwarding, no static IP, no firewall configuration. Free for personal use.

### 13.1 Setting it up

**On the server machine:**

1. Install from https://tailscale.com
2. Sign in with Google or GitHub
3. It gets a permanent address starting `100.`

Find it with:

```bash
tailscale ip
```
> **What this does:** prints this machine's Tailscale address.

**On your phone:**

1. Install Tailscale from the Play Store
2. Sign in with **the same account**
3. Both devices are now on the same private network

### 13.2 Which address to patch into the app

**Two arrangements, and they behave differently.**

**Simple:** patch the app with the server's Tailscale address (`100.x.x.x`). Works anywhere Tailscale is running on both ends — including at home. This is the straightforward choice.

**Subnet routing:** if you run Tailscale on a router or a home server configured to advertise your home network, your remote devices can reach `192.168.x.x` addresses directly. Then you patch the app with the **local** address and it works both at home and away, with no separate configuration.

The second is nicer but needs Tailscale set up as a subnet router, which is beyond this guide. Start with the first.

### 13.3 Reaching Lunar Base remotely

By default it only listens on `127.0.0.1` — the machine it runs on. To reach it from elsewhere:

```bash
./start-lunar-base.sh --host 0.0.0.0
```

Then open `http://<server-address>:8888` from any device on your network or tailnet.

> **There is no login on Lunar Base.** Anyone who can reach that port has complete control of your save, including replacing it from a backup. Only do this on a network you trust. If you want remote access without broad exposure, bind to the Tailscale address specifically instead of `0.0.0.0`.

---

## 14. Keeping it updated

### 14.1 Updating Lunar Base

Download the new release, unpack over the old folder. Keep `data/` — that holds your backups and the decoded game data, and re-generating it wastes time.

### 14.2 Updating Lunar Tear

1. Download the new server release
2. Unpack it, keeping your `assets/` and `db/` folders
3. Run the wizard again
4. **Rebuild Lunar Base's shim** — see below

### 14.3 Rebuilding the shim

> **What the shim is:** a small program Lunar Base uses to write to your save. It is compiled against a specific server version's internal code.

If your server version differs from what the shim was built for, rebuild it:

```bash
./start-lunar-base.sh --rebuild-shim --lunar-tear-ref v1.2.0
```
> **What this does:** discards the current shim and builds a new one against the version you named. It downloads that version's source and a compiler if needed, into a temporary `.build` folder, and offers to delete it afterwards.
>
> Replace `v1.2.0` with your actual server version.

**Why this matters:** a mismatched shim can write data the running server does not expect. That fails quietly rather than loudly, so it is worth doing as routine after any server upgrade.

### 14.4 Refreshing game data

If you replace the master data or assets:

```bash
rm -rf data/masterdata data/names
./start-lunar-base.sh --prefer-saved
```
> **What this does:** `rm -rf` deletes folders and everything inside them, with no confirmation. Deleting the decoded copies makes the launcher regenerate them from the new files.
>
> **Be careful with `rm -rf`.** It does not ask. Check the path twice. Never point it at `data/backups`.

On Windows, delete those two folders in Explorer instead.

---

## 15. Troubleshooting

Organised by what you see.

### 15.1 The server will not start

**`cannot execute binary file: Exec format error`**

Wrong processor version. Check yours:

```bash
uname -m       # Linux
```
`x86_64` → download `amd64`. `aarch64` → `arm64`.

**`Permission denied`** (Linux)

```bash
chmod +x wizard
```

**`master data not found` or it exits immediately**

The `.bin.e` is missing from `assets/release/`. Check:

```bash
ls -la assets/release/
```
Exactly one file ending `.bin.e` should be there.

**Port already in use**

Something else is on 8003, 8080, or 3000 — most often an already-running copy of the server. Find it:

```bash
netstat -ano | findstr "8003"        # Windows
ss -tlnp | grep 8003                 # Linux
```
> **What these do:** list programs listening on that port.

### 15.2 The game will not connect

The most common problem. Work through in order.

**Step 1 — is the server actually running?** Its window should show the listening lines from §5.6.

**Step 2 — was the app patched with the right address?**

Check what the server advertises:

```bash
cat lunar-tear/.wizard.json
```
> **What this does:** shows the saved wizard settings, including the addresses baked into your patched app.

They must match what you entered in Colab. If not, re-patch (§7).

**Step 3 — is the address the right *kind*?**

- Should be a private address: `192.168.x.x`, `10.x.x.x`, or `172.16–31.x.x`
- **Not `127.0.0.1`** — to the phone or emulator, that means itself
- **Not `10.0.2.2`** unless you use Android Studio's built-in emulator. BlueStacks needs the real local IP.
- **Not a public address** unless you deliberately set that up

**Step 4 — can the client reach the server at all?**

In the phone or emulator's browser, open:

```
http://<your-server-address>:8080/
```

If something loads, networking is fine and the problem is the patched addresses or the master data. If it times out, it is firewall or a wrong address, and nothing else matters until that is fixed.

**Step 5 — firewall.**

Windows needs **inbound** rules. The prompt you saw when starting the server covers outbound only. In an **administrator** terminal:

```powershell
netsh advfirewall firewall add rule name="Lunar Tear" dir=in action=allow protocol=TCP localport=8003,8080,3000
```
> **What this does:** allows incoming connections on the three ports. `dir=in` means inbound.

**Step 6 — is it listening on all interfaces?**

```bash
netstat -ano | findstr "8003"        # Windows
ss -tlnp | grep 8003                 # Linux
```

You want `0.0.0.0:8003`. If it says `127.0.0.1:8003`, the server is only accepting local connections and no other device can reach it — re-run the wizard and choose the phone/tablet option.

**Step 7 — mismatched master data.**

If it connects and then fails oddly, the app and server master data may disagree. Re-run the Colab patcher, put the fresh `.bin.e` on the server, restart it.

**Step 8 — emulator Android version.**

Android 16 crashes the game on launch. Use Android 15 (API 35) or older.

### 15.3 The game crashes or gets stuck

**Stuck on a forced cutscene loop after granting Dark Memory weapons** — use **Skip all dark memory cutscenes** in the Upgrade Manager.

**Tutorial weapon will not respond** — a bulk upgrade ran during the tutorial. Restore a backup from before it (§11.3), finish the tutorials, then edit.

**Freezes after granting companions** — some companion IDs do not exist in the game and cause this. Lunar Base already excludes the known bad ones; if you hit it another way, restore a backup.

### 15.4 Lunar Base problems

**Windows: "No Python 3.10 or newer found" but Python is installed**

The Microsoft Store stub. Install from python.org with "Add python.exe to PATH" ticked, then **Settings → Apps → Advanced app settings → App execution aliases** and switch off `python.exe` and `python3.exe`. Open a new terminal and check:

```powershell
py -3 --version
```

**Linux: virtual environment fails, mentions `ensurepip`**

Ubuntu splits that out into a separate package. The launcher offers to install it — say yes. Manually:

```bash
sudo apt install python3.12-venv
```
> Match the number to your Python version, which `python3 --version` will tell you.

**Editors show empty lists**

Item names were not extracted. Delete the output and let the launcher rebuild it:

```bash
rm -rf data/names
./start-lunar-base.sh --prefer-saved
```

It reports which asset revision it used. In a correct setup that is always revision `0`, because it is the only one containing an `assetbundle` — the other 817 folders hold nothing but a manifest.

If it reports finding no text bundles at all, the assets are laid out wrong rather than missing. Check that this path exists and contains folders:

```bash
ls assets/revisions/0/android/assetbundle/text/en/
```

---

**"No English text bundles found under the revisions tree"**

Your assets are laid out wrong. You need either:

```
assets/revisions/0/assetbundle/text/en/
assets/revisions/0/android/assetbundle/text/en/
```

The second is what the current server wants. Re-check §5.3 or §6.5.

**Cannot find the server folder**

Point at it explicitly:

```bash
./start-lunar-base.sh --lunar-tear /path/to/lunar-tear
```

It looks for `db/`, `assets/`, or a `wizard` program inside a candidate folder.

**Windows: the editors report a missing `grant.exe`**

Antivirus may have quarantined it — an unsigned program that writes to a database is a plausible-looking heuristic hit. Restore it from quarantine and add an exclusion, or rebuild:

```powershell
.\start-lunar-base.bat --rebuild-shim
```

**Restore says the server is listening**

Expected without automatic server control. Stop the server, restore, start it again (§11.3).

**Windows: extraction fails with path-length errors**

The 260-character limit. Keep everything near the drive root — `C:\lunar\`, not buried under Documents.

### 15.5 Out of memory during extraction

The `Killed` message during 7z on a small Linux machine:

```bash
7z x -mmt=2 resource_dump_android.7z
```
Or `-mmt=1` for a single thread — slower still, but it will finish.

### 15.6 Getting help

The Discord is the place: **https://discord.com/invite/MZAf5aVkJG**

When asking, include:

- Your operating system
- Which step you are on
- **The exact error text**, copied rather than paraphrased
- What you have already tried

For Lunar Base specifically: https://github.com/NMeliksah/lunar-base/issues

---

## 16. Appendices

### Appendix A: Command reference

| Command | What it does |
|---|---|
| `cd folder` | Move into a folder |
| `cd ..` | Move up one level |
| `pwd` | Show where you are |
| `ls` / `dir` | List contents |
| `ls -la` | List everything, with detail (Linux) |
| `mkdir name` | Create a folder |
| `mkdir -p a/b/c` | Create a nested chain (Linux) |
| `cat file` | Show a file's contents |
| `cp a b` | Copy |
| `mv a b` | Move or rename |
| `rm file` | Delete a file |
| `rm -rf folder` | Delete a folder and contents — **no confirmation** |
| `chmod +x file` | Make executable (Linux) |
| `wget url` | Download a file (Linux) |
| `tar -xzf file.tar.gz` | Unpack a `.tar.gz` |
| `7z x file.7z` | Unpack a `.7z` |
| `scp local user@host:remote` | Copy over SSH |
| `ssh user@host` | Connect to a remote machine |
| `ip a` / `ipconfig` | Show network addresses |
| `uname -m` | Show processor type (Linux) |
| `systemctl status name` | Check a service |
| `journalctl -u name -f` | Watch a service's log |
| `Ctrl+C` | Stop the running program |

### Appendix B: Folder layout

```
lunar/
├── OriginalFiles/                    your untouched downloads
│   ├── resource_dump_android.7z
│   ├── 20240404193219.bin.e
│   ├── <the game>.apk
│   └── patched.apk
│
├── lunar-tear/                       the server
│   ├── wizard / wizard.exe           setup and launcher
│   ├── bin/                          the server programs
│   ├── assets/
│   │   ├── release/
│   │   │   └── 20240404193219.bin.e  master data
│   │   └── revisions/
│   │       └── 0/
│   │           └── android/          game assets
│   ├── db/
│   │   ├── game.db                   YOUR SAVE
│   │   └── auth.db                   accounts
│   └── .wizard.json                  saved settings
│
└── lunar-base/                       the save editor
    ├── start-lunar-base.sh / .bat    installer and launcher
    ├── web/                          the web app
    ├── tools/
    │   └── grant / grant.exe         the shim
    ├── data/
    │   ├── backups/                  YOUR BACKUPS
    │   ├── masterdata/               decoded game rules
    │   └── names/                    extracted item names
    └── .lunar-base.json              saved settings
```

**The two folders that matter most:** `lunar-tear/db/game.db` is your save. `lunar-base/data/backups/` is every copy of it. Everything else can be re-downloaded or regenerated.

### Appendix C: Ports

| Port | Program | Purpose |
|---|---|---|
| 8003 | Game server | Main game communication |
| 8080 | CDN | Serves assets to the client |
| 3000 | Auth server | Accounts and login |
| 8888 | Lunar Base | The web interface |

### Appendix D: Useful item IDs

Handy when granting specific things.

**Consumables:**

| ID | Item |
|---|---|
| 1 | Gold |
| 2003 | Skip Ticket |
| 1002 | Premium Summon Ticket |
| 1008 | Windblown Sand Summon Ticket |
| 1009 | Grains of Sand Summon Ticket |
| 126 | New Year's Celebration Medal |
| 8003 | Automata Crossover Shard |
| 8066 | Abyssal Girl Shard |
| 8069 | Monthly Multi Step Summons Medal |
| 8084 | Abyssal Monster Shard |
| 8091 | Abyssal Assassin Shard |
| 8109 | Abyssal Weapon/Prisoner Shard |
| 8122 | Abyssal Soldier Shard |
| 8132 | Black Friday Awakening Summons Medal |
| 8233 | Abyssal Songstress Shard |

**Materials:**

| ID | Item |
|---|---|
| 100001 | SM Character Enhancement |
| 100002 | M Character Enhancement |
| 100004 | XL Character Enhancement |
| 200001 | SM Weapon Enhancement |
| 200002 | M Weapon Enhancement |
| 200004 | XL Weapon Enhancement |
| 300001 | Nepheline |
| 300002 | Zeolite |

### Appendix E: Hard-won lessons

Things that cost real time to discover. Worth reading once.

**The assets need an `android` folder level.** The archive does not include it; the current server requires it. Single most common setup mistake.

**Limit 7z to two threads on small machines.** Otherwise it runs out of memory and dies with a bare `Killed`.

**Download the right processor build.** `amd64` for normal PCs, `arm64` for Raspberry Pi and Apple Silicon.

**Patch the master data, not just the app.** Both come out of the same Colab notebook and both are needed.

**Do not run bulk upgrades during the tutorials.** Finish two chapters first.

**Skip Dark Memory cutscenes right after granting those weapons**, or you get stuck restarting the game to clear them one at a time.

**Stop the server before restoring a save.** Replacing a database file while something has it open is how saves get corrupted.

**Rebuild the shim after upgrading the server.** A mismatch fails quietly.

**On Windows, avoid the Microsoft Store Python.** It is a stub that only opens the Store.

**Keep paths short on Windows.** The 260-character limit will bite during asset extraction.

**Lunar Base has no authentication.** Anything that can reach its port controls your save.

**The game refreshes on menu navigation.** Open and close a screen to see changes.

**Weapons and memoirs cap at 999 each.**

**Some companion IDs do not exist** and freeze the game. Lunar Base excludes the known ones.

### Appendix F: How it works, for the curious

Skip this. Nothing here is needed to play.

**Why a private server works at all.** The game is a thin client: it renders and sends requests, while the real logic and data live on the server. Lunar Tear reimplements those server responses. The game cannot tell the difference.

**Why the app has to be patched.** The official server addresses are compiled into the app. Patching swaps them for yours. Rebuilding an app invalidates its signature, which is why the notebook re-signs it with a generated key — and why you must uninstall the official version first, since Android will not accept two apps with the same identity but different signatures.

**Why master data is separate.** Every item, weapon, and quest definition lives in one encrypted file so the company could update content without shipping a new app. Both server and client read it, and they must agree — hence patching both.

**Why Lunar Base does not just write to the database.** Editing `game.db` directly is possible and dangerous: the game expects particular relationships between rows, and a plausible-looking edit can produce a save the server refuses to load. Instead, Lunar Base hands requests to a small compiled program — the shim — which calls the server's *own* internal functions for granting items. The game's code computes the values.

That is why the shim must be compiled against a specific server version, and why upgrading one means rebuilding the other.

**Why restores are careful.** Databases keep a separate write-ahead log alongside the main file. Replace the main file while a program still holds it open and the log can be replayed against the wrong data, corrupting both. So restores stop the server, wait for the port to actually close — which is *not* the same instant the stop command returns — write the new file to a temporary name, and only then rename it into place. Renaming is atomic: the file is either entirely the old save or entirely the new one, never half of each.

**Why item names need extracting.** Master data stores IDs, not names. The words live in separate encrypted text bundles among the assets, keyed by ID. Lunar Base decrypts those once and builds a lookup table. Without it, every editor would list numbers.

---

## Closing notes

If you got here and everything works: well done. You reimplemented a shut-down commercial service on your own hardware.

**Both projects are free and made by volunteers.** If you found this useful, the Discord is a good place to say so, and to help the next person who gets stuck where you did.

**Back up your save occasionally**, somewhere other than the machine it lives on.

**Credits:** Lunar Tear by Ilya Groshev and contributors. Lunar Base by Meliksah Canoglu. Both MIT licensed.

- Lunar Tear — https://github.com/Walter-Sparrow/lunar-tear
- Lunar Base — https://github.com/NMeliksah/lunar-base
- Scripts — https://gitlab.com/walter-sparrow-group/lunar-scripts
- Discord — https://discord.com/invite/MZAf5aVkJG
