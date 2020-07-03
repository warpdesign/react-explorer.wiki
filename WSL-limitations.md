## Forbidden characters
Every OS has limitations in the characters that can be used in a file name that are enforced by the OS itself, or by the filesystem.

- Unix/Linux will accept everything but `/`
- Windows [forbids](https://docs.microsoft.com/en-us/windows/win32/fileio/naming-a-file) a lot more characters: `<>:"/\|?*` (plus some filenames like `AUX`, etc)

## How Windows handles the problem?

So what happens when Windows Explorer browses a directory with file names containing valid Linux characters that are forbidden on Windows?

Well, Windows simply shows some broken `` character (note that the same happens when browsing a WSL folder from the terminal):

![image](https://user-images.githubusercontent.com/199648/86216562-85021100-bb7e-11ea-8d14-800151740fb2.png)

Also, this is what happens when attempting to use a Linux-valid character when renaming a folder in WSL from Windows Explorer:

![image](https://user-images.githubusercontent.com/199648/86215691-30aa6180-bb7d-11ea-9539-36e152de62d2.png)

## React-Explorer's limitations

Unlike Windows Explorer, React-Explorer will correctly display Linux files containing characters forbidden on Windows:

<photo>

Unfortunately, there's no easy way to fix accessing files containing a character forbidden on Windows.

But when attempting to do so, React-Explorer will at least warn the user about it:

List of actions that will show such a warning:

- renaming a Linux file/folder with a bad character
- deleting a Linux file/folder with a bad character

## The copy/paste case

Copying files containing bad characters from WSL to Windows will produce an error. Unfortunately, there is no way to properly fix it without running some Linux command which would replace bad characters on the fly. And we don't want to go that road.