# fresco

Describe the wallpaper you want in plain English. This command shows you free, openly licensed images that match and sets the ones you pick as your Mac's desktop picture. Every image is at least the resolution of the screen it goes on, so it stays sharp, Retina screens included. With several screens, each can have its own wallpaper or all can share one.

```bash
fresco "misty mountains at sunrise"
```

With more than one screen, it first asks whether you want the **same wallpaper on all** screens or a **different one for each**. Then a picker window shows up to 8 previews. Click one to select it, then click **Set as Wallpaper** (or press Return). **Show different ones…** loads the next batch, and **Cancel** (or Esc) stops. For "different for each", the picker opens once per screen, showing only images big enough for that screen. A small window with a spinner shows progress while it searches and downloads. When you're done, it prints the credits:

```
DELL S2240L: File:Boathouse on a mountain lake (Unsplash).jpg  (4513×3009)
  By: Luca Bravo lucabravo  ·  License: CC0 1.0
  Source: https://commons.wikimedia.org/w/index.php?curid=61911519
  File: /Users/you/Pictures/Wallpapers/d8fc343a-8464-40d4-87eb-11788743e49f.jpg
```

## Random and daily wallpapers

Skip the preview and let it choose for you:

```bash
fresco --random "ocean waves"     # set random matches right away
fresco --daily "ocean waves"      # set them now, then new ones every day at 9:00
fresco --daily off                # stop the daily change
```

- Each screen gets its own random image. Add `--same` to use one image on all screens.
- The daily change is a standard macOS background job (a launchd agent in `~/Library/LaunchAgents`). If your Mac is asleep at 9:00, it runs when the Mac wakes up.
- Random picks come from the top 5 pages of matches and avoid recent daily picks.
- Daily images go to `~/Pictures/Wallpapers/Daily/`. Only the newest 7 per screen are kept, so they don't fill your disk. Images you pick yourself, or keep with `--keep`, are never deleted.
- Running `--daily` again with a new description replaces the old schedule.
- If a daily change doesn't happen (for example, you were offline), see `~/Library/Logs/fresco.log`.
- The schedule runs the copy of `fresco` you started it from. If you move or reinstall it somewhere else, run `--daily` again.

## Everyday controls

```bash
fresco --next    # new random wallpapers now, with the same settings as your last --random or --daily
fresco --back    # go back to the previous wallpaper on each screen (up to 20 steps)
fresco --keep    # add the wallpapers now showing to your favorites (~/Pictures/Wallpapers/Favorites)
fresco --favorite  # pick from your favorites, in the same picker window
fresco --info    # what's on each screen, with title, photographer, license and link, and the daily schedule
```

- `--back` also returns to a wallpaper you had before using this tool, or one you set in System Settings.
- Favorites are never deleted. `--favorite` works like picking from a search: same or different per screen, only showing images big enough for each screen, and it accepts `--same` and `--min`.
- You can also drop your own images into the Favorites folder; they show up by file name.

## Resolution and screens

- The tool checks which screens are connected every time it runs and how many pixels each one really has. It only uses images at least that big, so plugging in a new monitor just works.
- Among images that are big enough, it prefers ones shaped like the screen, so they aren't heavily cropped.
- With one image on all screens (`--same`), the image must be big enough for the largest screen.
- `--min WIDTHxHEIGHT` raises the minimum for everything, for example `--min 3840x2160` for 4K and up. It works with picking, `--random` and `--daily`.
- If nothing big enough matches, it says so instead of using a blurry image. Try a broader description or a smaller `--min`.

## How it works

- It drops filler words ("I want a wallpaper of…") and searches [Openverse](https://openverse.org) with what's left. If nothing matches, it retries with fewer words.
- It only uses Wikimedia Commons and the WordPress Photo Directory, because those serve full-resolution originals. Every image there is Creative Commons licensed or public domain.
- Mature content is off. Previews are small copies; the full-resolution image is downloaded only for the ones you pick.
- Your picks are saved to `~/Pictures/Wallpapers/`. What's on each screen is recorded in `~/Library/Application Support/fresco/state.json`, for `--back`, `--keep` and `--info`.

## Install

It's a single file that runs on macOS's built-in `osascript` (JavaScript for Automation), so there are no dependencies.

```bash
sudo mkdir -p /usr/local/bin && sudo curl -fsSL https://raw.githubusercontent.com/maithiljanardan/fresco/main/fresco -o /usr/local/bin/fresco && sudo chmod +x /usr/local/bin/fresco
```

Run the same command again to update. Or clone the repo and run `./fresco "…"`.

**Used this tool when it was called `wallpaper`?** Install `fresco` as above and run any `fresco` command once: it carries over your daily schedule, history and favorites' credits automatically. Then remove the old command with `sudo rm /usr/local/bin/wallpaper`.

## Tips and limits

- The search matches keywords, not meaning. Concrete nouns work best: "red autumn forest" beats "something cozy".
- On recent macOS versions with several Spaces, only the Space showing on each screen changes.
- An API key isn't needed. Openverse allows 100 searches a minute and 1,000 a day without one, which is plenty for personal use.

## License

The code is under the [MIT License](LICENSE). Each image keeps its own license, which the command prints when it sets the wallpaper.
