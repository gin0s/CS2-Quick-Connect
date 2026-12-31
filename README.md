# CS2 Quick Connect (CS2QC)

CS2 Quick Connect is a small Windows app for getting into Counter-Strike 2 community servers, including full ones. Keep your favorite servers in one list, see who is playing, and press **Join**. If the server is full, the app keeps trying until you have a slot, then plays a sound to tell you you're in.

## Download

> [!IMPORTANT]
> **You need a personal code to use this app.** Contact KV to get one. Each code only works on one PC.

1. Download `CS2QC.exe` from the [latest release](https://github.com/gin0s/CS2-Quick-Connect/releases/latest).
2. Put it in its own folder and open it. There is nothing to install.
3. Enter your personal code and click **Unlock**. You only need to do this once.
4. Enter a server IP and press Enter, or click the globe to find servers.

Windows may warn about an unknown publisher the first time, because the app has no paid certificate.

## What it does

**Joins full servers**
- Tries again as soon as CS2 reports that a connection failed or was refused.
- Keeps going if only reserved (VIP) slots are left, or if you get kicked for one.
- Keeps CS2 minimized while it tries, so you can do something else.
- Plays a sound the moment you're in, whether you pick a team or the server puts you in one.

**Shows your servers live**
- Name, map, map picture, player count and ping.
- Click a server to see who is playing, with score and time played.
- Star your favorites, drag servers into your own order, or sort by players or ping.

**Finds Zombie Escape servers**
- Lists CS2 Zombie Escape servers by region, with the map they are on now.
- Add one to your list with a single click.

**Handles Workshop add-ons**
- Downloads the add-ons a server needs in the background, then joins again by itself.
- This is on by default. Turn it off in Settings if you'd rather have CS2 ask you first, because some add-ons are several GB.

**Stays light and up to date**
- Stops checking your list while minimized. Joining still goes on.
- Finds new versions by itself. Press OK and it restarts updated, with your servers and settings kept.

## Good to know

- The app needs CS2 to write its console to a file. If you opened CS2 yourself, the app offers to restart it. To avoid that, add `-condebug` to CS2's launch options in Steam.
- If a server blocks you for connecting too often, turn on **Wait for a free slot** in Settings.
- For servers with a password, type `password YOURPASSWORD` in the CS2 console first, then press Join.
- Your servers and settings are kept in the `data` folder next to the app. To move the app, move the whole folder.

## Safety

- The app never asks for your Steam login or any password, and opens no ports.
- While it's open, the app checks your code online every 2 minutes. This lets KV see whether you're online. It sends only your code and a scrambled ID of your PC, not your servers or anything about Steam.
- Updates are installed only if they carry the maker's signature.

## Credits

Created by KV

Discord: **`kekv.`**
