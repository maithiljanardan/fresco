# mac-wallpaper

Describe the wallpaper you want in plain English. This command finds a free, openly licensed image and sets it as your Mac's desktop picture.

```bash
wallpaper "misty mountains at sunrise"
```

```
Set wallpaper: A calm twilight landscape with misty distant mountains…
By: tejassuthar2547  ·  License: CC0 1.0
Source: https://wordpress.org/photos/photo/28469d739a/
Saved to: /Users/you/Pictures/Wallpapers/44123b0c-….jpg
```

## How it works

- It drops filler words ("I want a wallpaper of…") and searches [Openverse](https://openverse.org) with what's left. If nothing matches, it retries with fewer words.
- It only uses Wikimedia Commons and the WordPress Photo Directory, because those serve full-resolution originals. Every image there is Creative Commons licensed or public domain.
- It keeps landscape images at least 1920 px wide, with mature content off, and picks one of the top 10 at random. Running it again gives you a different picture.
- It saves the image to `~/Pictures/Wallpapers/`, sets it on every screen, and prints the creator, license and source so you can credit the photographer.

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
