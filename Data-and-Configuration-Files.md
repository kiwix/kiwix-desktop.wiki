Kiwix needs to write a few files on the filesystem to be able to work properly. Here are they!

|          Name           |                      Purpose                       |                        Modifiers                        |                Path (Windows)                |                                               Path (Linux)                                                | Customizable |
| :---------------------: | :------------------------------------------------: | :-----------------------------------------------------: | :------------------------------------------: | :-------------------------------------------------------------------------------------------------------: | :----------: |
| `kiwix-desktop.session` |                Session information                 |       URL, tab, ZIM import directory adjustments        |               `$APPDATA\kiwix`               |               `$HOME/.local/share/kiwix` <br> `$HOME/.var/app/org.kiwix.desktop/data/kiwix`               |     :+1:     |
|     `kiwix.session`     |      Aria2 pending/incomplete download states      |                  Updates on downloads                   |               `$APPDATA\kiwix`               |               `$HOME/.local/share/kiwix` <br> `$HOME/.var/app/org.kiwix.desktop/data/kiwix`               |     :x:      |
|         `*.zim`         |             Kiwix downloaded ZIM files             |            Application library modifications            |               `$APPDATA\kiwix`               |               `$HOME/.local/share/kiwix` <br> `$HOME/.var/app/org.kiwix.desktop/data/kiwix`               |     :x:      |
|      `library.xml`      | Metadata for the ZIM files of the internal library | Additions/Removals of ZIM files to the internal library | `executable directory` <br> `$APPDATA\kiwix` | `executable directory` <br> `$HOME/.local/share/kiwix` <br> `$HOME/.var/app/org.kiwix.desktop/data/kiwix` |     :x:      |
| `library.bookmarks.xml` |            Application saved bookmarks             |               Modifications of bookmarks                |               `$APPDATA\kiwix`               |               `$HOME/.local/share/kiwix` <br> `$HOME/.var/app/org.kiwix.desktop/data/kiwix`               |     :x:      |
|  `kiwix-desktop.conf`   |     User specific settings and configurations      |              Application settings changes               |               `$APPDATA\kiwix`               |                                   `~/.config/Kiwix/kiwix-desktop.conf`                                    |     :+1:     |

# BELOW TO BE DELETED!

# Files

## kiwix-desktop.session

Application session information. Consists of the list of open tabs and zim import directory.

**Modifiers:**

- URL changes
- Tab alterations (movement, removal)
- ZIM import directory modification

**Path:**
[dataDirectory](###dataDirectory)

**Customisable:**
yes

## kiwix.session

Aria2 pending/incomplete download states.

**Modifiers:**

- New or modified downloads

**Path:**
[dataDirectory](###dataDirectory)

**Customisable:**
no

## \*.zim

Various types of compressed files containing browsing data.

**Modifiers:**

- Application library modifications

**Path:**
[dataDirectory](###dataDirectory)

**Customisable:**
no

## library.xml

Metadata regarding the ZIM files that constitute the internal library.

**Modifiers:**

- Additions/Removals of ZIM files to the internal library

**Path:**
executable directory or else [dataDirectory](###dataDirectory)

**Customisable:**
no

## library.bookmarks.xml

Bookmarks saved within the application.

**Modifiers:**

- Modifications of bookmarks

**Path:**
[dataDirectory](###dataDirectory)

**Customisable:**
no

## kiwix-desktop.conf

User specific settings and configurations.

**Modifiers:**

- Changes in settings within the application

**Path:**
[configDirectory](###configDirectory)

**Customisable:**
yes

# Paths

### dataDirectory

Is platform dependent and can be overridden by setting `KIWIX_DATA_DIR`, otherwise the default path will be:

**Linux:**

- `/home/<user>/.local/share/kiwix`
- `/home/<user>/.var/app/org.kiwix.desktop/data/kiwix` (Flatpak)

**Windows:**

- `C:\Users\<user>\AppData\Roaming\kiwix`

More information regarding the resolution order can be found on [`kiwix::getDataDirectory()`](https://libkiwix.readthedocs.io/en/latest/api/function_tools_8h_1ab559be1bc8eca66c26901660949870c0.html#function-kiwix-getdatadirectory)

### configDirectory

Is platform dependent and cannot be overriden. Its path is:

**Linux:**

- `~/.config/Kiwix/kiwix-desktop.conf`

**Windows:**

- `C:\Users\<user>\AppData\Roaming\kiwix`
