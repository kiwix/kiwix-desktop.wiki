# The principle

`kiwix-desktop` use a small xml file (`library.xml`) to list the zim files part of the library.
By default, it will store all the content (zim files and `library.xml`) in the "user directory". This directory depends of the platform :
- On Windows, it is `C:\Users\<your_user_name>\AppData\Roaming`
- On Linux, it is `/home/users/<your_user_name>/.local/share/kiwix
- On Linux using flatpak, it is `/home/users/<your_user_name>/.var/app/org.kiwix.desktop/data/kiwix`

But if a `library.xml` exists in the same directory than `kiwix-desktop` executable. This library will be opened read only instead of the default one.

# Create the `library.xml`

## Using kiwix-manage.

The `kiwix-tools` project provides the `kiwix-manage` tool. It allow you to create and update a `library.xml` from a set a local zim files.

- Copy the `kiwix-desktop` executable on the usb drive (you can use the appimage on linux. On windows, you will have to copy the entire directory)
- Copy your zim files on the usb drive (in the same directory or in a different one)
- Open a terminal and go inside the directory of the executable.
- Run `kiwix-manage library.xml add <the zim files>`
- You will have a `library.xml` in the same directory than the executable, pointing to the zim files in the usb drive. Your are good :)

## Using kiwix-desktop itself.

As kiwix-desktop can download and update the `library.xml` for you. It may be easier to use it.
If your local library correspond to the files you want to put on your usb drive. You can simply copy the `library.xml` and all zim files in the user directory in the same directory than `kiwix-desktop`.

Else, you can temporary force `kiwix-desktop` to use a different "user directory" with an environment variable. `kiwix-desktop` will use a new library. You can download the zim files you want and copy the files in the usb drive.

- On linux : `KIWIX_DATA_DIR=<a_directory> kiwix-desktop`
- On windows : `set APPDATA=<a_directory> && kiwix-desktop.exe` 