# Installing and running eScriptorium on macOS (DMG)

**Update 2026-10-21: The current DMG is unfinished experimental work. Use the manual installation.**

User guide for the self-contained `eScriptorium.app` (Apple Silicon, macOS 14+).
The bundle includes everything it needs — a CPython 3.12 runtime with all
Python dependencies, PostgreSQL, Redis, and a JRE — so no prerequisites,
virtual environments, or Homebrew installation are required on the target
machine.

The app is currently **unsigned** (ad-hoc signed only: no Developer ID
certificate, no notarization). macOS Gatekeeper therefore blocks a downloaded
copy on its first launch. That is expected, not a broken build; see
[Running the unsigned app](#running-the-unsigned-app).

## Size

The DMG (currently [eScriptorium-26.07-UBMA-20260910.dmg](https://ocr-bw.bib.uni-mannheim.de/experimental/eScriptorium-26.07-UBMA-20260910.dmg))
is about **1.3 GB**, and the installed app takes about **2.5 GB**.
Allow a few minutes for the download and for the copy into *Applications*.
The size also means that even a *successful* start takes some time: the
launcher first starts PostgreSQL, Redis, a Celery worker and the web server,
and only opens your browser once the web server actually answers. The
**first** start is the longest, because it additionally initializes the local
database, runs the migrations, and imports the bundled recognition model and
transcription fonts.

There is no window and no progress bar while this happens (the app runs in
the background), so just wait — and do not double-click the app a second time
while the first start is still running. A book icon appears in the macOS menu
bar as soon as eScriptorium is up; see [The system menu](#the-system-menu).

## Install the DMG

1. Download `eScriptorium-<VERSION_DATE>.dmg` from the release (for example
   from the *Build macOS installer* GitHub workflow, which attaches the DMG
   to a release).
2. Double-click the DMG. The *eScriptorium* volume opens and shows the
   eScriptorium app icon and an *Applications* folder icon.
3. Drag **eScriptorium** onto the **Applications** icon. This copies 2.5 GB
   and takes a while.
4. Eject the *eScriptorium* volume (or just close the Finder window).

## Running the unsigned app

macOS tags everything that arrived over the network with a *quarantine*
attribute, and Gatekeeper refuses the first launch of an unsigned app.
Unblock the app once, either of these ways:

1. **System Settings**: double-click *eScriptorium* in *Applications* —
   macOS refuses with an alert. Then open *System Settings → Privacy &
   Security*, scroll to the bottom, and in the *Security* section click
   **Open Anyway** next to "eScriptorium was blocked …". Double-click
   *eScriptorium* again; it now asks for confirmation one last time.
2. **Terminal**: remove the quarantine attribute:

   ```bash
   xattr -dr com.apple.quarantine /Applications/eScriptorium.app
   ```

After that, running the app is simply **double-clicking it in
/Applications** (or `open -a eScriptorium` in a terminal). The launcher:

1. creates `~/Library/Application Support/eScriptorium/` (all user data),
2. on first start only: initializes the PostgreSQL data directory, runs the
   migrations (the first migration creates the initial `admin` account:
   username `admin`, password `admin` — change it in the user settings once
   logged in), and imports the bundled recognition model *german_print* and
   the bundled transcription fonts,
3. starts Redis, PostgreSQL, a Celery worker and the web server,
4. opens `http://127.0.0.1:8000/` in the default browser once the web server
   answers (port 8000, falling back to 8001–8010 if busy), and
5. adds a book icon to the macOS menu bar (see below).

Because of the app's size, the browser window does not appear immediately —
wait until the launcher has finished (a few seconds for a warm start,
considerably longer for the very first start).

## The system menu

Once eScriptorium has started, a **book icon** appears in the macOS system
menu bar (top right, next to the clock). Clicking it opens a menu with:

- the current state — *eScriptorium is running* or *eScriptorium is
  stopped*,
- *Open eScriptorium* (only shown while running) — opens the web interface
  in the default browser,
- *Stop eScriptorium* / *Start eScriptorium* — stops or starts all local
  services,
- *Show logs* — opens the log folder in Finder
  (`~/Library/Application Support/eScriptorium/logs/`),
- *Quit eScriptorium* — removes the menu bar item. The services keep
  running; launch the app again (or use the terminal commands below) to get
  the menu item back.

The menu bar item survives *Stop eScriptorium* (so it can start the services
again) and removes itself when the data directory is deleted (e.g. by the
`reset` command).

## Terminal commands

The launcher is scriptable; most users will use the menu bar item instead.
The executable lives at `/Applications/eScriptorium.app/Contents/MacOS/eScriptorium`:

```bash
open -a eScriptorium                     # start (if needed) + open browser
/Applications/eScriptorium.app/Contents/MacOS/eScriptorium start
/Applications/eScriptorium.app/Contents/MacOS/eScriptorium stop
/Applications/eScriptorium.app/Contents/MacOS/eScriptorium status
/Applications/eScriptorium.app/Contents/MacOS/eScriptorium logs
/Applications/eScriptorium.app/Contents/MacOS/eScriptorium reset
```

`reset` deletes the entire data directory (database, uploads, models) and
asks for confirmation.

# Installation on macOS

## Preconditions

The installation on macOS needs some additional tools which are provided by [Homebrew](https://brew.sh/) for example.
Get Homebrew using this command:

    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

Then install the additional tools:

    brew install node openssl postgresql redis vips

Check the status of the `postgresql` and `redis` services:

    brew services

Both services should have the status "started", otherwise start them now:

    brew services start postgresql
    brew services start redis

and check the status again.

## Get the source code

Get the latest source code from GitLab and install it in your `HOME` directory:

    git clone https://gitlab.com/scripta/escriptorium.git $HOME/escriptorium

## Install Python and Python modules

macOS already provides Python 3.9 which can be used for eScriptorium as part of the Command Line Developer Tools.
If those tools are not already installed (`/usr/bin/python3 --version` shows error message), those tools should be installed first:

    xcode-select --install

If Python 3.9 still does not work, running this command should help:

    sudo xcode-select --switch /Library/Developer/CommandLineTools

Then create a virtual Python environment and activate it:

    /usr/bin/python3 -m venv $HOME/venv3.9
    source $HOME/venv3.9/bin/activate

Update / install some basic Python packages:

    pip install -U pip setuptools wheel

Install the required Python packages:

    pip install -r $HOME/escriptorium/app/requirements.txt

Unless the development mode is disabled later in the local settings, some additional packages are required:

    pip install -r $HOME/escriptorium/app/requirements-dev.txt

## Install Node packages

Get the Node modules and build the local code using these commands:

    cd $HOME/escriptorium/front
    npm install
    # Optionally run the following command to fix security issues.
    npm audit fix
    npm run build

## Final installation steps
```
createdb escriptorium
cd $HOME/escriptorium/app

# Create the expected database user. Set the password to "postgres" when you are asked.
createuser -P -s -e postgres

# Copy the local settings. Optionally edit them for example to disable the development mode.
cp escriptorium/local_settings.py{.example,}

python manage.py check --settings escriptorium.local_settings
python manage.py migrate --settings escriptorium.local_settings
```

## Run eScriptorium

Activate the virtual Python environment if it is not still active:

    source $HOME/venv3.9/bin/activate

Run the worker process and the web application:

    export DJANGO_SETTINGS_MODULE=escriptorium.local_settings
    export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES
    export OMP_NUM_THREADS=1
    cd $HOME/escriptorium/app
    celery -A escriptorium worker --concurrency 4 --loglevel DEBUG &
    python manage.py runserver --settings escriptorium.local_settings

Now connect your web browser to http://localhost:8000/ and login with username and password `admin`.

## Using GPU

Latest pytorch supports accelerated training (see [pytorch documentation](https://pytorch.org/blog/introducing-accelerated-pytorch-training-on-mac/)), but does not implement all operators which are used by kraken. At least the implementation of `aten::_ctc_loss` is still missing (see [related issue](https://github.com/mittagessen/kraken/issues/358)). Mixing the GPU and and the CPU is possible, but much slower than using only the CPU. Therefore segmentation, recognition and training only run on the CPU with macOS.

# Alternate installation on macOS with podman

Run Debian with podman:
```
podman run -ti --name escriptorium docker.io/debian:bookworm-slim
```

Upgrade installed packages and install package `sudo`:
```
apt update
apt upgrade
apt install sudo
```

Continue the installation by following the [instructions for Linux](https://ub-mannheim.github.io/eScriptorium_Dokumentation/Lokale_Installation_eScriptorium.html).