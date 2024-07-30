Kiwix needs to write a few files on the filesystem to be able to work properly. Here are they!

|          File name(s)           |               Purpose               |                 Modifiers                  |  Path (Windows)  |        Path (Linux Standard)         |             Path (Linux Flatpak)              | Customizable |
| :---------------------: | :---------------------------------: | :----------------------------------------: | :--------------: | :----------------------------------: | :-------------------------------------------: | ------------ |
| `kiwix-desktop.session` |   Application session information   | URL, tab, ZIM import directory adjustments | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:         |
|     `kiwix.session`     |  Aria2 incomplete download states   |            Updates on downloads            | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :x:          |
|         `*.zim`         |     Kiwix downloaded ZIM files      |     Application library modifications      | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :x:          |
|      `library.xml`      | Internal library ZIM files metadata |   Updates of the internal library files    | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:         |
| `library.bookmarks.xml` |     Application saved bookmarks     |         Modifications of bookmarks         | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:         |
|  `kiwix-desktop.conf`   |  User settings and configurations   |        Application settings changes        | `$APPDATA\kiwix` | `~/.config/Kiwix/kiwix-desktop.conf` |     `~/.config/Kiwix/kiwix-desktop.conf`      | :+1:         |

`$APPDATA` is usually `C:\Users\usename\AppData`