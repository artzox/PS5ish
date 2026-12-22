# PS5ish Forever

A fullscreen theme for [Playnite](https://playnite.link) that recreates the PS5 home screen. It is a modified version of [PS5ish](https://github.com/davidkgriggs/PS5ish) 5.0.3 by David Griggs, maintained by [Artzox](https://github.com/artzox).

[![Support Artzox on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/artzox)

![Main screen of PS5ish Forever, with the game row, Now Playing button and trophy card](Media/forever_main.jpg)

## What's different from PS5ish

- **Circle / B goes back.** It returns from the all-games view to the main row. Esc and Backspace do the same.
- **Trophy card and list.** The card on the main screen counts gold, silver and bronze trophies by rarity. Select it to open a trophy list you can scroll with the controller.
- **Works with two achievement add-ons.** Trophies come from SuccessStory or Playnite Achievements.
- **Now Playing button.** While a game is running, a button with its icon and name appears next to Play.
- **Fewer screens in between.** The game details and "game is running" screens are removed, so you stay on the main screen.
- **No PlayStation Store icon** at the start of the game row.

## Add-ons it works with

All of these are optional.

| Add-on | What it adds to the theme |
|---|---|
| [SuccessStory](https://github.com/Lacro59/playnite-successstory-plugin) by Lacro59 | Trophy card and trophy list |
| [Playnite Achievements](https://github.com/justin-delano/PlayniteAchievements) by Justin Delano | Trophy card and trophy list, used when SuccessStory has no data for the game |
| [Now Playing](https://github.com/jonosellier/NowPlaying) by Jono | Button on the main screen that opens the running game's menu |
| [Extra Metadata Loader](https://github.com/darklinkpower/PlayniteExtensionsCollection) by darklinkpower | Game logos and trailers |
| [Extra Metadata Fullscreen Mode Helper](https://github.com/darklinkpower/PlayniteExtensionsCollection) by darklinkpower | Your own profile picture and background video |

Playnite Achievements works with the theme as it is. You don't need to run its theme migration.

## More Playnite add-ons by Artzox

These work with any theme and go well with this one:

- **[Splash Addon](https://github.com/artzox/Playnite-Splash-Addon)** shows a full-screen splash with the game's background and logo while it loads, then switches to the game.
- **[AutoCloseManager](https://github.com/artzox/Playnite-AutoCloseManager)** closes the game that is still running when you start another one.

## Installation

You need Playnite 10.30 or newer.

1. Download the `.pthm` file from the [latest release](https://github.com/artzox/PS5ish-Forever/releases/latest).
2. Open the file. If Windows doesn't know the file type, drag it onto Playnite's desktop window instead.
3. Confirm the installation and let Playnite restart. It selects PS5ish Forever as the fullscreen theme.
4. For your own profile picture and background video, install **Extra Metadata Fullscreen Mode Helper**. The first time you open fullscreen mode, it points the theme to your Playnite folder and shows a message. Restart fullscreen mode once after that.

PS5ish Forever has its own theme ID, so it installs next to the original PS5ish and doesn't change it. If you copied an earlier version of PS5ish Forever into the original's folder by hand, you can uninstall that copy.

### Theme options

DKG Theme Modifier only changes the original PS5ish, not PS5ish Forever. To change an option, close Playnite and edit `Constants.xaml` in `Themes\Fullscreen\PS5ish_Forever_64c25ed5-3b33-4478-b4f3-baa0b0eb8cca`. That folder is inside Playnite's data folder: `%AppData%\Playnite`, or Playnite's own folder if you use the portable version.

| Option | What it does |
|---|---|
| `SingleRowMode` | Shows one row of games only |
| `ScaleSmall`, `ScaleMedium`, `ScaleLarge` | Interface size. Set one to `true` and the others to `false` |
| `MicroVideoBackgrounds` | Plays short trailers as the background |
| `TrailerVideoBackgrounds` | Plays full trailers as the background |
| `Intro`, `IntroVideo` | Intro when fullscreen mode starts, and whether it is a video |

Installing a new version replaces this file, so note your changes before you update.

### Recommended fullscreen settings

In fullscreen mode, open **Settings > Layout** and set:

- Horizontal Scrolling: off
- Smooth scrolling: on
- Columns: 10
- Rows: 2
- Item spacing: 50

![Playnite's fullscreen Layout settings with these values](Media/forever_layout_settings.jpg)

## Contributions

- **[David Griggs](https://github.com/davidkgriggs)** created [PS5ish](https://github.com/davidkgriggs/PS5ish), which this theme is built on. If you enjoy the design, you can [support David on PayPal](https://www.paypal.me/davidkgriggs).
- **[Artzox](https://github.com/artzox)** maintains this version and made the changes listed above. You can [support Artzox on Ko-fi](https://ko-fi.com/artzox).
- **KersalMassive** contributed the button and selection animations in PS5ish 4.1.0.

More about the original theme: [video showcase](https://www.youtube.com/watch?v=hspE081K_jo) and [Playnite forum thread](https://playnite.link/forum/thread-492.html).

Playnite itself is made by Josef Nemec. You can [support Playnite on Patreon](https://www.patreon.com/playnite).

## License

[MIT](LICENSE), the same license as the original PS5ish.
