# Orrery - a live solar system Home screen for rooted LG webOS TVs

Orrery replaces LG's Home screen with a live solar system. The planets sit where
they really are today, over a sky of about 21,000 real stars, with big cards for your
HDMI inputs so you can get to what you actually watch in one click.

Built for a rooted LG G3 (webOS 10.3.1) running [Glasshouse](https://github.com/rorygallagher2024/glasshouse),
but it should work on any rooted webOS TV that can host a custom Glasshouse launcher.

This README has two halves:
1. **The theme** - what it does and how to install it (just below).
2. **The full writeup** - how I rooted the TV, killed the ads and tracking, and got to
   the point where this theme could run. Skip to it [here](#the-full-writeup-rooting-debloating-and-a-custom-home-screen) if you're starting from a stock TV.

---

## What the theme shows

- **The real solar system.** Planet positions are calculated live from the TV's own
  date and time, using JPL's approximate orbital elements solved with Kepler's
  equation, plus the Moon. They refresh every 5 minutes, so the planets slowly move
  along their real orbits.
- **Real planet surfaces.** NASA Blue Marble Earth with clouds, ocean glint and
  night-side city lights; Jupiter from Cassini; the Moon from LRO; the other planets
  from Solar System Scope. Saturn's rings use a real brightness profile and cast
  shadows.
- **Real stars.** About 21,000 of them from the AT-HYG catalogue, with the camera
  facing Orion. They twinkle (artistic licence, real stars don't).
- **Time-of-day corner glow:** dawn, day, dusk and night colours.
- **Inputs first:** large cards for the HDMI inputs and the Apple TV, with a strip of
  readouts underneath (time and uptime, OLED panel usage and pixel care, picture mode
  and signal, remote battery, sound).
- **Easy on an OLED:** true black everywhere. It stops drawing and frees memory as
  soon as an input or app covers it.

It draws in WebGL 1 and is written in ES5, so it runs on the TV's browser.

## Install the theme

You need a rooted TV with the Homebrew Channel and Glasshouse already set up. If you
don't have that yet, start with the full writeup below.

1. Download the upload-ready zip (`orrery-theme-share.zip`) from the
   [latest release](../../releases/latest). (The green **Code** button's **Download ZIP**
   also works, but it wraps everything in a folder; Glasshouse wants `index.html` at the
   top of the zip, so the release asset is the easy choice.)
2. Open the Glasshouse dashboard in a browser (`http://<your-tv-ip>:8080`) and sign in.
3. In the **Home** section, upload the zip as a custom launcher.
4. Enable the Home takeover, then press **Home** on the remote.

To go back to LG's Home at any time, disable the takeover. (Holding **Home** also
opens LG's Home.)

### Using the remote

- **Left / Right** move between the input cards.
- **OK** opens the highlighted input or app.
- **Back** returns to Orrery.

### Good to know

- It draws a 1920x1080 canvas on purpose. webOS draws all apps at 1080p and scales
  them to the panel, so a larger canvas just gets shrunk back. This is as sharp as the
  TV allows for a web page, not a limit of the theme. (More on this at the end.)
- Sizes, distances and spin speeds are for show, not to scale. Saturn's axis is turned
  so its rings stay visible from the camera angle.

### What's in here

- `index.html` - the launcher
- `stars.bin` - the star catalogue data it loads
- `tex/` - the planet and ring images
- `CREDITS.txt` - image and star-data sources and their licences

---

# The full writeup: rooting, debloating and a custom Home screen

Start-to-finish guide, written for people who have never done this. You run all of it
from a computer on the same network as the TV. No USB stick. If you can copy and paste
into a terminal, you can do this.

By the end you'll have: root, the TV's ads and telemetry turned off, LG's pushed apps
gone, a fast power-on, and (if you want) this Home screen in place of LG's.

**My TV:** LG OLED77G3PUA (2023 G3), updated to webOS 10.3.1 (software 10.3.1-3006,
firmware 33.31.68). I only use the HDMI inputs and an Apple TV, which shaped a lot of
the choices below.

### The honest warnings

- Only do this on a TV you own.
- Rooting may void your warranty.
- Never touch the TV's system partitions. Stick to Homebrew Channel apps and you
  cannot brick it.
- LG patched this exploit on their newest firmware (around October 2026). If your TV is
  already on a patched build, it won't work, and you can't downgrade. So check
  compatibility first (Step 1) and don't update firmware hoping it will help.

### What you need

- The LG TV, on a rootable firmware (you confirm this in Step 1).
- A computer (Mac, Windows or Linux) with Python 3.8 or newer.
- The computer and TV on the same network, no VPN or firewall blocking them.
- The TV's local IP address (Settings, then Connection or Network).
- Someone at the TV to accept one on-screen prompt.

Throughout, swap in your own values for these placeholders:

- `<TV_IP>` = your TV's IP address
- `<PC_IP>` = your computer's IP address (the tool prints this for you)

**Mac vs Windows:** I did all of this on a Mac, so the commands below are what you type
in the Mac Terminal (they're the same on Linux). They also work on Windows, but Windows
doesn't ship with these tools in its normal Command Prompt or PowerShell. The simplest
fix on Windows is to install **Git for Windows** and use the "Git Bash" terminal it
gives you, then type the exact same commands. Two spots differ on Windows, and I flag
them inline: `python3` is usually just `python`, and `ssh-copy-id` doesn't exist (I give
the alternative there). Your home folder `~` is `C:\Users\<you>` on Windows, so
`~/.ssh/config` means `C:\Users\<you>\.ssh\config`.

## Part 1: Root the TV with SlopBro

### Step 1. Check that your TV can be rooted

Go to https://cani.rootmy.tv and enter your model and firmware, for example
`OLED77G3PUA 33.31.68`. It tells you which exploits work for your exact TV. Look for
**SlopBro** to show a thumbs-up. (You may also see ManifestBro and DangBro. DangBro is
only for TVs with an over-the-air tuner, so it doesn't apply to US models.)

If the page says your TV is already patched, stop here. You can't root it, and updating
or downgrading won't help.

### Step 2. Download SlopBro onto your computer

```sh
git clone https://github.com/throwaway96/slopbro.git
```

```sh
cd slopbro
```

To see all the options any time:

```sh
python3 slopbro.py --help
```

(On Windows, if `python3` isn't found, use `python` instead for every `python3 ...`
command in this guide.)

### Step 3. Get the TV ready

- If LG's **Developer Mode** app is installed, uninstall it. It interferes with the
  part that keeps root working after a reboot. Leave it uninstalled while rooted.
- Turn **Quick Start+ off** (in the TV's energy or eco settings) for a clean reboot
  later. You can turn it back on afterward.
- Find the TV's IP: Settings, then Connection or Network.

### Step 4. Test that the computer and TV can talk

This serves a harmless test page, no exploit, just to prove the connection works both
ways:

```sh
python3 slopbro.py --test-server simple <TV_IP>
```

It prints an address like `http://<PC_IP>:8080/`. Open the TV's built-in web browser
and go to it. Back in your terminal you should see lines ending in `200`, which means
it worked:

```
request from <TV_IP>: "GET / HTTP/1.1" 200 -
```

Press Ctrl+C to stop. If you see nothing, your network is blocking the two sides. Fix
that (turn off VPNs, check the firewall, same network) before going on.

### Step 5. Run it for real

```sh
python3 slopbro.py <TV_IP>
```

The first time, it asks to pair. **A pairing prompt appears on the TV screen. Accept
it.** It then saves the pairing, so you won't be asked again. A good run ends with all
files requested and a happy face. If your network hiccups partway, just run the same
command again.

### Step 6. Reboot and check for Homebrew Channel

Rooting finishes on the TV after Step 5. Watch for a "rooting complete" message (it can
hide behind other pop-ups). Then do a full reboot, with Quick Start+ still off. When
the TV returns, look for the **Homebrew Channel** app, open it, and confirm Root Status
says "ok".

### Step 7. Log in to the TV over the network

Inside Homebrew Channel, turn the **SSH server on** first. Then from your computer:

```sh
ssh root@<TV_IP>
```

Username `root`, password `alpine` (the well-known default). You'll see a warning about
the default password. The next step fixes that.

### Step 8. Lock it down with a key (do not skip)

Right now anyone on your network could log in with that default password. Replace it
with a key only your computer has.

Make a key:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/lgtv -C "lgtv"
```

Copy it to the TV (type `alpine` one last time):

```sh
ssh-copy-id -i ~/.ssh/lgtv.pub root@<TV_IP>
```

Windows doesn't have `ssh-copy-id`. Instead, in Git Bash, push the key with this one
line (also type `alpine` once):

```sh
cat ~/.ssh/lgtv.pub | ssh root@<TV_IP> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

Test it:

```sh
ssh -i ~/.ssh/lgtv root@<TV_IP>
```

Optional, so you can just type `ssh lgtv`: add this to `~/.ssh/config` on your computer:

```
Host lgtv
    HostName <TV_IP>
    User root
    IdentityFile ~/.ssh/lgtv
```

Reboot the TV once to clear the warning. After a key is in place, password login stops
working, which is what you want.

### Step 9. Rules to keep root

- In Homebrew Channel settings, turn **"block OS updates" on**, so LG can't patch root
  back out.
- Don't reinstall LG's Developer Mode app while rooted.
- Never touch system partitions.
- Keep the SSH server on, set to start on boot.

A couple of things worth knowing for the rest of this guide:

- The system partitions are read-only. Everything below is a bind mount or a setting.
  Nothing gets flashed.
- Startup scripts live in `/var/lib/webosbrew/init.d`.
- `luna-send` over SSH prints nothing unless you connect with `ssh -tt`.

## Part 2: Kill the ads, tracking and bloat (Glasshouse)

Glasshouse ([rorygallagher2024/glasshouse](https://github.com/rorygallagher2024/glasshouse))
is a small server that runs on the TV, with a web dashboard you open from your
computer. It does the cleanup, and later hosts your custom Home screen.

### Step 10. Install Glasshouse

Clone the repo on your computer and go into it:

```sh
git clone https://github.com/rorygallagher2024/glasshouse.git
```

```sh
cd glasshouse
```

Glasshouse reads its settings from `server/config.json`. Start from the example file:

```sh
cp config.example.json server/config.json
```

(On Windows Git Bash this same `cp` works. In plain PowerShell it would be
`Copy-Item config.example.json server\config.json`.)

Now set a token, which is the password for the dashboard. Make a random one. On Mac
(and Linux, and Windows Git Bash):

```sh
openssl rand -hex 24
```

That prints a 48-character string. Open `server/config.json` in a text editor and paste
it between the quotes of the `"token"` line, so it reads `"token": "your-string-here"`.
Keep it private. While you're in that file, I also set `"mqtt": { "enabled": false }`
(leave it off unless you use Home Assistant) and `"update": { "check": false }` (so it
won't auto-update, which matters for Step 17).

Then install it onto the TV. From the `server/` folder, run the deploy script with your
TV's IP:

```sh
cd server
```

```sh
bash deploy.sh <TV_IP>
```

It copies the files over your SSH key login (the one you set up in Step 8), installs to
`/var/lib/tvweb` on the TV, and adds a boot hook so it starts with the TV. On Windows,
run this from Git Bash too (it needs bash, not PowerShell).

Note: deploy.sh logs in as `root@<TV_IP>`. If you set up the `lgtv` SSH alias in Step 8,
make sure that `~/.ssh/config` entry points `HostName` at this same IP, so your key is
used automatically. If deploy asks for a password, your key isn't being picked up yet;
fix Step 8 first.

### Step 11. Open the dashboard

Go to `http://<TV_IP>:8080` from a computer on the same network and sign in with your
token.

### Step 12. Privacy

Run the one-click privacy option. It turned off 12 data and telemetry settings for me.
Turn voice recordings off too. Reboot and confirm they stayed off. Mine did.

### Step 13. Ads

Turn the ad blocker on, at the "Ads & telemetry" level.

### Step 14. Background services

Switch off every background service and app preload it offers. I had 9.

### Step 15. Remove LG-pushed apps

I removed 5. Heads-up: the dashboard's Uninstall and Reboot buttons did nothing for me,
even after a reload. Calling the same API directly (the uninstall endpoint, with the
token) worked.

### Step 16. Fast power-on

In the TV's own settings:

- Turn **Quick Start+ on** (yes, back on now that rooting is done).
- Make sure **Home auto launch** is off.
- Note: the "Today's" power-on option only affects Live TV.

### Step 17. Patch a standby bug (issue #2018)

In Active Standby, a periodic LG Home preload call never gets an answer and leaks a
socket each time, until the TV reboots itself. There's an open fix, PR #2019: a one-line
guard in `server/lib/home.js` that skips the call while the screen is off. I applied it
and redeployed. **Don't use Glasshouse's self-update after that**, or it overwrites the
patch.

## Part 3: Replace LG Home with your own page

Glasshouse can put your own web page in place of LG Home (it bind-mounts over
`com.webos.app.home`). Holding Home still opens LG's. Confirmed working on G3 /
webOS 10.3.1. This part is optional, but it's the fun bit.

**Want to use mine?** Orrery is the theme in this repo. Skip the build step below and go
straight to Step 19, uploading `orrery-theme-share.zip` from the
[latest release](../../releases/latest).

### Step 18. Build your own page (optional)

The launcher guide in the Glasshouse docs explains the `window.Glasshouse` API: the app
list, opening an app or input, and storage. Two rules:

- The code must be **ES5**. Glasshouse ships a checker, `scripts/check-es5.py`.
- Design for 1920x1080 (see Part 4 for why).

To preview on a computer, use a 1920x1080 window at pixel ratio 2. That's what the TV
reports.

### Step 19. Upload and turn it on

- Upload the page (a single HTML file, or a zip with images) in the dashboard's Home
  section. For Orrery, upload the whole zip.
- Enable the Home takeover.
- Press Home.

To undo, disable the takeover and LG Home comes back.

### Step 20. Confirm it on the TV

Orrery saves a small diagnostics record through Glasshouse storage: frame rate, GPU, any
WebGL errors, textures loaded. I read it over SSH to confirm it ran on the real
hardware, not just in the preview. See the top of this README for what Orrery shows.

## Part 4: Why the Home screen can't be true 4K (save yourself the time)

LG draws **every app and menu, its own Home included, on a 1920x1080 layer** and scales
it 2x. Only video (HDMI, streaming) reaches the panel at real 3840x2160. Details:

- The compositor runs at 1920x1080. LG's own config gives 3840x2160 only to some 8K
  device names.
- The browser reports devicePixelRatio 2, so you can make a 3840x2160 canvas. It gets
  shrunk back to 1080p before it hits the screen.
- LG's developer docs say it directly: web apps don't get UHD.
- People who forced the layer to 4K on this chip family got corrupted stripes and
  flicker. **Don't.**

So draw exactly 1920x1080, one pixel per layer pixel, with good anti-aliasing. From the
couch it looks great.

---

## Credits and licences

The images and star data are **not mine** and keep their own licences. Please keep
`CREDITS.txt` with the theme, and keep the attribution if you share or modify it.

- Planet, Moon and Sun maps: NASA (Blue Marble, Black Marble, LRO, Cassini; public
  domain, credit requested) and [Solar System Scope](https://www.solarsystemscope.com/textures/)
  (CC BY 4.0).
- Star data: the [AT-HYG catalogue](https://codeberg.org/astronexus/athyg) by David Nash
  (CC BY-SA 4.0).

See `CREDITS.txt` for the full, file-by-file list.

Thanks to SlopBro ([throwaway96](https://github.com/throwaway96/slopbro)), the
[Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) / webOS Brew
folks, and [Glasshouse](https://github.com/rorygallagher2024/glasshouse)
(rorygallagher2024).

The launcher code (`index.html`) is my own work and is released under the
[MIT License](LICENSE). That licence covers the code only. The bundled images and star
data keep their own licences, listed above and in `CREDITS.txt`. No warranty. Use on a
TV you own.

## Made with Claude Code

Full disclosure: this project, from the rooting and debloating through the theme and
this writeup, was done with [Claude Code](https://claude.com/claude-code) (Anthropic's
AI coding assistant) from start to finish. I drove it and tested everything on my own
TV, but the research, the code and the words were produced with its help.
