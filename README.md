# mac-wallpaper

Describe the wallpaper you want in plain English. This command shows you up to 8 free, openly licensed images that match, and sets the one you pick as your Mac's desktop picture.

```bash
wallpaper "misty mountains at sunrise"
```

Previews open in a Quick Look window (use the arrow keys to flip through them). A list asks which one you want: pick one and click **Set as Wallpaper**, choose **Show different ones…** for the next batch, or **Cancel** to leave your wallpaper alone. After you pick one, it prints:

```
Set wallpaper: A calm twilight landscape with misty distant mountains…
By: tejassuthar2547  ·  License: CC0 1.0
Source: https://wordpress.org/photos/photo/28469d739a/
Saved to: /Users/you/Pictures/Wallpapers/44123b0c-….jpg
```

## Random and daily wallpapers

Skip the preview and let it choose for you:

```bash
wallpaper --random "ocean waves"     # set a random match right away
wallpaper --daily "ocean waves"      # set one now, then a new one every day at 9:00
wallpaper --daily off                # stop the daily change
```

- The daily change is a standard macOS background job (a launchd agent in `~/Library/LaunchAgents`). If your Mac is asleep at 9:00, it runs when the Mac wakes up.
- Random picks come from the top 5 pages of matches and avoid recent daily picks.
- Daily images go to `~/Pictures/Wallpapers/Daily/`. Only the newest 7 are kept, so they don't fill your disk. Images you pick yourself are never deleted.
- Running `--daily` again with a new description replaces the old schedule.
- If a daily change doesn't happen (for example, you were offline), see `~/Library/Logs/mac-wallpaper.log`.
- The schedule runs the copy of `wallpaper` you started it from. If you move or reinstall it somewhere else, run `--daily` again.

## How it works

- It drops filler words ("I want a wallpaper of…") and searches [Openverse](https://openverse.org) with what's left. If nothing matches, it retries with fewer words.
- It only uses Wikimedia Commons and the WordPress Photo Directory, because those serve full-resolution originals. Every image there is Creative Commons licensed or public domain.
- It keeps landscape images at least 1920 px wide, with mature content off, and shows the best 8 matches. Previews are small copies; the full-resolution image is downloaded only for the one you pick.
- It saves your pick to `~/Pictures/Wallpapers/`, sets it on every screen, and prints the creator, license and source so you can credit the photographer.

## Install

It's a single file that runs on macOS's built-in `osascript` (JavaScript for Automation), so there are no dependencies.

```bash
sudo mkdir -p /usr/local/bin && sudo curl -fsSL https://raw.githubusercontent.com/maithiljanardan/mac-wallpaper/main/wallpaper -o /usr/local/bin/wallpaper && sudo chmod +x /usr/local/bin/wallpaper
```

Or clone the repo and run `./wallpaper "…"`.

## Tips and limits

- The search matches keywords, not meaning. Concrete nouns work best: "red autumn forest" beats "something cozy".
- On recent macOS versions with several Spaces, only the current Space changes.
- An API key isn't needed. Openverse rate-limits anonymous use, which is plenty for personal use.

## License

The code is under the [MIT License](LICENSE). Each image keeps its own license, which the command prints when it sets the wallpaper.
