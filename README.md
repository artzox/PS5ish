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
| [DKG Theme Modifier](https://github.com/davidkgriggs/DKG-Theme-Modifier) by David Griggs | Theme options, such as trailer backgrounds |

Playnite Achievements works with the theme as it is. You don't need to run its theme migration.

## More Playnite add-ons by Artzox

These work with any theme and go well with this one:

- **[Splash Addon](https://github.com/artzox/Playnite-Splash-Addon)** shows a full-screen splash with the game's background and logo while it loads, then switches to the game.
- **[AutoCloseManager](https://github.com/artzox/Playnite-AutoCloseManager)** closes the game that is still running when you start another one.

## Installation

You need Playnite 10.30 or newer.

1. On this page, select **Code > Download ZIP** and extract it.
2. In Playnite's data folder, open `Themes\Fullscreen`. The data folder is `%AppData%\Playnite`, or Playnite's own folder if you use the portable version.
3. Create a folder there named `PS5ish_676e10ec-adfe-48d8-a1bd-4d5771b5a2ca`. If you already have the original PS5ish, back up that folder and empty it.
4. Copy everything inside the ZIP's `source` folder into it.
5. Install **Extra Metadata Fullscreen Mode Helper**. It points the theme to your Playnite data folder, which profile pictures, background videos and trailers need. To do it by hand instead, open `Constants.xaml` and change `D:\Playnite` in the `ExtraMetadataPath` line to your own data folder.
6. Restart Playnite and choose **PS5ish** as the theme in the fullscreen settings.

This version uses the same theme ID as the original, so it replaces PS5ish instead of appearing next to it.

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
