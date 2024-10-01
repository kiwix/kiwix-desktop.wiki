Kiwix needs to write a few files on the filesystem to be able to work properly. Here they are!

|          File name(s)           | Description                 |  Path (Windows)  |        Path (Linux Standard)         |             Path (Linux Flatpak)              | Customizable |
| :---------------------: |  :----------------------------------------: | :--------------: | :----------------------------------: | :-------------------------------------------: | ------------ |
| `kiwix-desktop.session` |   Qt related configuration (tabs, directories, ...) | `$APPDATA\kiwix-desktop\` |      `~/.local/share/Kiwix/`      | `~/.var/app/org.kiwix.desktop/data/Kiwix/` | :+1:         |
|     `kiwix.session`     |  Aria2 downloads           | `$APPDATA\kiwix-desktop\` |      `~/.local/share/Kiwix/`      | `~/.var/app/org.kiwix.desktop/data/Kiwix/` | :x:          |
|         `*.zim`         |     ZIM download location  | `$APPDATA\kiwix-desktop\` |      `~/.local/share/Kiwix/`      | `~/.var/app/org.kiwix.desktop/data/Kiwix/` | :+1:           |
|      `library.xml`      | Local ZIM library  | `$APPDATA\kiwix-desktop\` |      `~/.local/share/Kiwix/`      | `~/.var/app/org.kiwix.desktop/data/Kiwix/` | :+1:         |
| `library.bookmarks.xml` | Bookmarks  | `$APPDATA\kiwix-desktop\` |      `~/.local/share/Kiwix/`      | `~/.var/app/org.kiwix.desktop/data/Kiwix/` | :+1:         |
|  `Kiwix-desktop.conf`   |  User settings and configuration  | `$APPDATA\kiwix\` | `~/.config/kiwix-desktop/` |     `~/.config/Kiwix/`      | :+1:         |

`$APPDATA` is usually `C:\Users\<username>\AppData\Roaming`

<ins>Note:</ins> In portable mode, all files above are written to the `data` folder, located next to the executable.