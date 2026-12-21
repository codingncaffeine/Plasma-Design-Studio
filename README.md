# Plasma Design Studio

A theming app for the KDE Plasma desktop. One theme file sets the colors, window frames, panel, widget style,
icons, cursor, fonts, wallpapers, terminal and editor colors together, and every change can be undone.

> **Early development.** There is no release yet and nothing to install. This page describes what is being built.

## What is planned

- **One theme for the whole desktop.** The app shows which parts of your system follow a theme fully, which take
  its colors only, and which it cannot reach.
- **Themes are data.** A theme holds colors, fonts, shapes, names and images. It cannot contain scripts or plugins,
  and the app installs none.
- **Applied through Plasma's own tools, per user.** The first release changes nothing outside your home folder and
  runs nothing as root.
- **Preview before you apply.** Tabs for the desktop, windows and apps, other apps, terminal and editor, icons and
  cursor, lock screen and splash, with a before and after view.
- **Every apply is a trial.** A "Keep this look?" countdown follows each apply. If it is not confirmed, or the
  desktop does not come up healthy at the next login, the previous look returns by itself. A text-console command
  and a plain restore script do the same if the app is gone.
- **A check after system updates.** The app confirms that the parts of Plasma a theme relies on still behave the
  same, and returns any that do not to the stock look.
- **Bundled looks.** The first release ships one: a late-2000s glass style. More looks in the style of earlier
  desktop eras follow. All artwork is drawn for this project.

It targets KDE Plasma 6. The oldest supported version is not decided yet.

## Not a KDE project

Plasma Design Studio is an independent project. It is not affiliated with or endorsed by KDE. KDE and Plasma are
trademarks of KDE e.V.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE).
