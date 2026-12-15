# fresco

Describe the wallpaper you want in plain English. fresco shows you free, openly licensed images that match and sets the ones you pick as your Mac's desktop picture. Every image is at least the resolution of the screen it goes on, so it stays sharp, Retina screens included. With several screens, each can have its own wallpaper or all can share one.

```bash
fresco "misty mountains at sunrise"
```

## Install

**You need:** macOS 12 Monterey or later (tested on macOS 27) and an internet connection. There's nothing else to install: fresco is a single script that runs on tools built into macOS.

Open the **Terminal** app and paste this:

```bash
sudo mkdir -p /usr/local/bin && sudo curl -fsSL https://raw.githubusercontent.com/maithiljanardan/fresco/main/fresco -o /usr/local/bin/fresco && sudo chmod +x /usr/local/bin/fresco
```

- `sudo` asks for **your Mac password**. Nothing appears on screen as you type it, not even dots. That's normal: type it and press Return.
- This installs a script with admin rights, so you may want to read it first. It's one readable file: [fresco](fresco).
- To update later, run the same command again.

## Quick start

```bash
fresco "snowy pine forest"            # pick from previews
fresco --daily "alpine lake"          # a new random wallpaper every day at 9:00
fresco                                # list every command and option
```

**Picking:** with more than one screen, fresco first asks whether you want the **same wallpaper on all** screens or a **different one for each**. Then a picker window shows up to 8 previews. Click one, then click **Set as Wallpaper** (or press Return). **Show different ones…** loads the next batch, and **Cancel** (or Esc) stops. For "different for each", the picker opens once per screen, showing only images big enough for that screen. When you're done, it prints the credits:

```
DELL S2240L: File:Boathouse on a mountain lake (Unsplash).jpg  (4513×3009)
  By: Luca Bravo lucabravo  ·  License: CC0 1.0
  Source: https://commons.wikimedia.org/w/index.php?curid=61911519
  File: /Users/you/Pictures/Wallpapers/d8fc343a-8464-40d4-87eb-11788743e49f.jpg
```

## Random and daily wallpapers

Skip the preview and let fresco choose:

```bash
fresco --random "ocean waves"     # set random matches right away
fresco --daily "ocean waves"      # set them now, then new ones every day at 9:00
fresco --daily off                # stop the daily change
```

- Each screen gets its own random image. Add `--same` to use one image on all screens.
- The daily change is a standard macOS background job (a launchd agent in `~/Library/LaunchAgents`). If your Mac is asleep at 9:00, it runs when the Mac wakes up.
- Random picks come from the top 10 pages of matches. They prefer images whose title clearly matches your words and that you don't have yet, and spread picks across photo series so one large series can't take over.
- Daily images go to `~/Pictures/Wallpapers/Daily/`. Only the newest 7 per screen are kept, so they don't fill your disk. Images you pick yourself, or keep with `--keep`, are never deleted.
- Running `--daily` again with a new description replaces the old schedule.
- The schedule runs the copy of `fresco` you started it from. If you move or reinstall it somewhere else, run `--daily` again.

## Everyday controls

```bash
fresco --next      # new random wallpapers now, with the same settings as your last --random or --daily
fresco --back      # go back to the previous wallpaper on each screen (up to 20 steps)
fresco --keep      # add the wallpapers now showing to your favorites (~/Pictures/Wallpapers/Favorites)
fresco --favorite  # pick from your favorites, in the same picker window
fresco --info      # what's on each screen, with title, photographer, license and link, and the daily schedule
```

- `--back` also returns to a wallpaper you had before using fresco, or one you set in System Settings.
- Favorites are never deleted. `--favorite` works like picking from a search: same or different per screen, only showing images big enough for each screen, and it accepts `--same` and `--min`.
- You can also drop your own images into the Favorites folder; they show up by file name.

## Resolution and screens

- fresco checks which screens are connected every time it runs and how many pixels each one really has. It only uses images at least that big, so plugging in a new monitor just works.
- Among images that are big enough, it prefers ones shaped like the screen, so they aren't heavily cropped.
- With one image on all screens (`--same`), the image must be big enough for the largest screen.
- `--min WIDTHxHEIGHT` raises the minimum for everything, for example `--min 3840x2160` for 4K and up. It works with picking, `--favorite`, `--random` and `--daily`.

## Tips and limits

- The search matches keywords, not meaning. Concrete nouns work best: "red autumn forest" beats "something cozy". Place names can mislead: "mountain lake" also finds the Mountain Lake resort in Virginia.
- On recent macOS versions with several Spaces, only the Space showing on each screen changes.
- An API key isn't needed. Openverse allows 100 searches a minute and 1,000 a day without one, which is plenty for personal use.

## Troubleshooting

- **`command not found: fresco`:** the install didn't finish. Run the install command again and enter your password when asked. If it did finish, open a new Terminal window.
- **"Could not reach Openverse":** check your internet connection and try again. The image search service is occasionally slow or down.
- **"No images of at least … found":** nothing big enough matched. Try a broader description, a smaller `--min`, or "different for each" instead of "same on all".
- **A window doesn't appear:** look behind your other windows, or switch to it with Mission Control.
- **The daily change didn't happen:** run `fresco --info` to check the schedule is on, and see `~/Library/Logs/fresco.log` for errors. If your Mac was shut down (not asleep) at 9:00, that day is skipped; run `fresco --next` for a new one.

## Uninstall

Run these in order. The first stops the daily change while fresco is still installed:

```bash
fresco --daily off
sudo rm /usr/local/bin/fresco
rm -rf ~/Library/Application\ Support/fresco ~/Library/Logs/fresco.log
```

Your downloaded images stay in `~/Pictures/Wallpapers`. Delete that folder too if you don't want them, but check first: your Favorites folder may contain images you added yourself.

## How it works

- It drops filler words ("I want a wallpaper of…") and searches [Openverse](https://openverse.org) with what's left. If nothing matches, it retries with fewer words.
- It only uses Wikimedia Commons and the WordPress Photo Directory, because those serve full-resolution originals. Every image there is Creative Commons licensed or public domain.
- Mature content is off. Previews are small copies; the full-resolution image is downloaded only for the ones you pick.
- Your picks are saved to `~/Pictures/Wallpapers/`. What's on each screen is recorded in `~/Library/Application Support/fresco/state.json`, for `--back`, `--keep` and `--info`.

## Upgrading from `wallpaper`

fresco used to be called `wallpaper`. If you installed it under that name, install `fresco` as above and run any `fresco` command once: it carries over your daily schedule, history and favorites' credits automatically. Then remove the old command with `sudo rm /usr/local/bin/wallpaper`.

## License

The code is under the [MIT License](LICENSE). Each image keeps its own license, which fresco prints when it sets the wallpaper.
