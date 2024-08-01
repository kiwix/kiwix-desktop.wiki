Kiwix needs to write a few files on the filesystem to be able to work properly. Here are they!

|          File name(s)           | Description                 |  Path (Windows)  |        Path (Linux Standard)         |             Path (Linux Flatpak)              | Customizable |
| :---------------------: |  :----------------------------------------: | :--------------: | :----------------------------------: | :-------------------------------------------: | ------------ |
| `kiwix-desktop.session` |   Qt related configuration (tabs, directories, ...) | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:         |
|     `kiwix.session`     |  Aria2 downloads           | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :x:          |
|         `*.zim`         |     ZIM download location  | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:           |
|      `library.xml`      | Local ZIM library  | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:         |
| `library.bookmarks.xml` | Bookmarks  | `$APPDATA\kiwix` |      `$HOME/.local/share/kiwix`      | `$HOME/.var/app/org.kiwix.desktop/data/kiwix` | :+1:         |
|  `kiwix-desktop.conf`   |  User settings and configuration  | `$APPDATA\kiwix` | `~/.config/Kiwix/Kiwix-desktop.conf` |     `~/.config/Kiwix/kiwix-desktop.conf`      | :+1:         |

`$APPDATA` is usually `C:\Users\username\AppData`