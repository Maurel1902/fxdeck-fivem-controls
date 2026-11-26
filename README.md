<div align="center">

# 🎮 FxDeck FiveM Controls: Streamlined for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Maurel1902.github.io/fxdeck-fivem-controls/)

[![pulls](https://img.shields.io/badge/PULLS-5.1K-06b6d4?style=for-the-badge&labelColor=0d1117)]() [![release](https://img.shields.io/badge/RELEASE-PRODUCTION-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B_%2F_7%2B-22d3ee?style=for-the-badge&labelColor=0d1117)]()

</div>

---

FxDeck FiveM Controls is a single Windows executable that boots quietly into your tray, links up with the console socket of the FiveM or RedM client on the same machine, and serves a tactile grid of buttons straight to your phone's browser over your home network. Tap a key and its stored command — a simple emote, a chained macro with timed pauses, a hold-and-release pair — travels to the game console as if you'd typed it yourself. The deck is openly accessible to any modder who wants to wire up their own workflows, with full editing done from the desktop and changes appearing live on every connected phone.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Your phone becomes the deck** — a clean grid of big, square keys (3×2, 5×3, 8×4, or whatever you dial in), portrait or landscape, swipe sideways to flip between profiles. Install it to your home screen and it launches fullscreen like a native app.

- **Every icon you could want** — Material Design Icons, Font Awesome, plain Unicode emoji, or drop in your own PNG / JPEG / WebP / GIF and FxDeck trims it to a crisp 256×256.

- **Macros that breathe** — chain commands with `cmd1; cmd2`, slip in `{500ms}` pauses, or use `;;` as a quick half-second breather. Dangerous keys like `quit` can be set to "hold to run" so a stray thumb never ends your session.

- **Press, release, and stages** — a key can fire one command on touch and another on lift (hold to `e sit`, release to `e c`), or step through up to five stages, each with its own icon, colour, and command — perfect for a sit/stand toggle that keeps its place.

- **Number input on the fly** — write `map {{keypad:4}}` and the key opens a numpad on your phone; type the digits, tap OK, and the command ships with your number slotted in. `{{keypad:,8}}` even shows thousands separators as you type.

- **Live console in your pocket** — the game's console output streams straight to a drawer on the deck, so you can watch what your taps are doing without alt-tabbing.

- **Edit on the PC, watch it land on the phone** — the admin UI lives in your desktop browser, autosaves every change, and pushes it to connected phones instantly. "Test send" fires a command while you're still editing.

- **Command suggestions straight from your server** — while in-game, one click reads the permission-filtered command list your chat already knows; the editor then autocompletes command names as you type and offers a searchable picker, with argument hints included.

- **Pair with a QR code** — no app store, no pairing dance. The QR code carries an access token, the deck is token-protected, and the admin UI only answers on `localhost`.

- **Works when Wi-Fi doesn't** — optional Cloudflare Tunnel support (TryCloudflare with no account, or a fixed URL through your own Zero Trust tunnel) for phones on a different network.

- **Import / export** — profiles or your whole configuration as `.fxdeck` files, images and all, ready to share with a friend or carry to another rig.

- **The little things** — dark and light themes, Japanese and English UI, start with Windows, and a Windows Firewall helper that walks you through the one rule you actually need.

## Installation

Getting FxDeck onto your machine is a short trip — no package managers, no dependency wrangling, no script-kiddie rituals. Just the executable, your FiveM or RedM client, and a phone that trusts your Wi‑Fi.

**Step one — grab the build.** Snag the latest FxDeck release from the official project page and unzip it somewhere sensible, like a folder you'll actually remember. The archive ships password-protected, so keep the passphrase from the release notes handy when you extract.

**Step two — wake the deck.** Right-click `FxDeck.exe` and choose *Run as Administrator*. It needs that elevation to slide past Windows Firewall and talk to the game client's console socket. The app tucks itself into the system tray — look for the little FxDeck glyph near the clock if the window doesn't spring up on its own.

**Step three — point it at the game.** Fire up FiveM or RedM first, then launch FxDeck. It expects the client's console socket on the loopback default; if your setup lives on a different neighborhood, nudge the host and port fields on the Connect page until the status light turns friendly.

**Step four — pair the phone.** Open the Connect page in your desktop browser, and a QR code will be waiting. Scan it with your phone's camera and the deck blooms open in the browser — landscape, portrait, your call. Add it to your home screen and it behaves like a proper app, full-screen and all.

**Step five — build your board.** Hit the admin UI from your PC, drag keys around, chain commands, slap on icons, dial in hold-to-run and stage-cycling keys. Every change is saved the moment you make it and beamed straight to any phone that's already connected. Tap *Test send* to watch a command land in the console while you edit.

**A couple of parting notes from the workshop floor:**

- **Network matters.** Phone and PC need to share the same home network — mobile data, guest Wi‑Fi, and access-point isolation will all stonewall you. If the deck won't open, the Connect page has a firewall helper that usually clears the fog.
- **Keep the QR private.** That code carries the deck's access token, and anyone holding it can push console commands into your game. Don't screenshot it for the group chat; if it ever slips, *Settings → Security → Reissue the deck token* boots every phone at once.
- **When you're offline from the LAN**, the optional Cloudflare Tunnel has your back — TryCloudflare needs no account, or wire up your own fixed tunnel if you like your URLs tidy.
- **Tucked away in `%LOCALAPPDATA%\FxDeck`** you'll find your config, token, image assets, and logs — the tray menu's *Open data folder* drops you right there.

That's the whole ritual. Extract, elevate, connect, scan, and start slinging commands from your pocket. The rest is just building the deck you always wanted.

## Compatibility

FxDeck is happiest in the cozy overlap between your gaming rig and your pocket — one Windows machine for the game, one phone or tablet on the same home network, and a browser to meet in the middle. Sending commands from phone to console travels over FiveM / RedM's own loopback console socket, so keep the client running on the PC where FxDeck lives.

Like any good game-room buddy, it's flexible about the crowd. Profiles, key layouts and macros are yours to mix and match, so a deck that suits one server can be swapped for another in seconds — import and export keep everything tidy and portable. If Wi-Fi refuses to cooperate across rooms or networks, the optional tunnel route keeps phones connected from farther afield.

One friendly heads-up: the console behind FiveM / RedM belongs to the game, and some servers set their own house rules about what gets invoked through chat and console. FxDeck simply relays what you hand it — the judgement call on what's welcome on a given server stays with you. Treat your deck token like a spare key to the game room: anyone holding it can press the buttons, so avoid sharing screenshots of the QR code and reissue the token if a phone wanders off.

## Credits

FxDeck exists because a handful of stubborn ideas refused to stay in the notebook: that a phone already in your pocket makes a perfectly good, that a modder's tool should feel like an extension of the game rather than a separate app, and that tapping a big satisfying button is simply more fun than typing into a console.

The build rests on the shoulders of the open-source world. Material Design Icons and Font Awesome carried the glyphs; the.NET runtime gave a single tidy executable a place to live; Cloudflare's tunneling groundwork offered a way out when the home network said no. To every maintainer who ever answered an issue at 2 a.m. — this deck's keys are yours too.

To the FiveM and RedM server owners and tinkerers who kicked the tires, broke the macros, crashed the tray icon, and came back with a log file and a smile: you shaped the profiles, the hold keys, the stages, and the keypad more than any design doc did. Every rough edge you reported became a smoother press.

And to the players who just wanted to wave without alt-tabbing — this one's for you. May your commands land on the first tap, your tokens stay private, and your deck never miss a beat.

## License

FxDeck is yours to tinker with, share, and build on.

You're welcome to take it apart, remix it, fold it into your own server tooling, or pass it along to a friend who's been eyeing your setup — all we ask is that you keep the credit where the credit is due. Send the whole thing along, modifications and all, with this same notice attached, and don't slap a price tag on the wrapper.

**In plain deck-speak:** this one's *open-handed* — meant to travel, not to be locked behind a paywall. It's an *enhancement-friendly* build: no anti-tamper tricks, no planted obstacles, nothing stopping you from opening the tin and learning how the buttons talk to the console. Want to route a key to your own command chain or wire the whole deck into a bigger script? Go for it. That's the spirit of the thing.

What we can't promise is that it'll behave on every rig, every server, every odd network. The software ships *as-is*, with no warranties of any kind — express or implied — and no guarantee it'll fit a particular purpose. The folks who built it aren't on the hook for lost sessions, odd errors, or anything that goes sideways when you fire it up. Use it at your own risk, back up your data folder, and please don't point it at servers whose house rules you haven't read.

It's a modder's toy, made by modders, for the kind of people who like their tools a little bit hackable — in the *tinker-friendly* sense of the word. Run wild.