# Setup .NET in Wine

**[Note] These instructions are provided by a user with no implied warranty or support**

This will setup **.NET** in a new `wine` prefix, separate from your current `wine` prefix. (If you don't have `wine`, you'll need to install it.) You'll need `winetricks` as well. This is probably available as a package for your distro. Otherwise you can find info regarding installing it here: [https://github.com/Winetricks/winetricks](https://github.com/Winetricks/winetricks)

You will need to do most of this from the command line, so open your terminal and copy and paste these commands:

```
env WINEPREFIX=$HOME/winedotnet wineboot --init
```
```
env WINEPREFIX=$HOME/winedotnet winetricks dotnet40 corefonts
```
```
env WINEPREFIX=$HOME/winedotnet winetricks win7
```
```
env WINEPREFIX=$HOME/winedotnet winecfg
```

The `winecfg` GUI will open, click on the "**Drives**" tab and click on "**Autodetect**". Check the list of drives, but most of what you want should be there. Then click "**Okay**"

You will need to download the necessary version of **.NET** and install it

```
wget -c 'https://download.microsoft.com/download/F/9/4/F942F07D-F26F-4F30-B4E3-EBD54FABA377/NDP462-KB3151800-x86-x64-AllOS-ENU.exe' -O ~/Downloads/NDP462-KB3151800-x86-x64-AllOS-ENU.exe
```
```
env WINEPREFIX=$HOME/winedotnet wine ~/Downloads/NDP462-KB3151800-x86-x64-AllOS-ENU.exe /q
```

Now download the latest release of **JWLMerge**, either from the website or by modifying the following command

```
wget -c 'https://github.com/AntonyCorbett/JWLMerge/releases/download/1.0.0.33/' -O ~/Downloads/JWLMergeSetup.exe
```

Install **JWLMerge**.

```
env WINEPREFIX=$HOME/winedotnet wine ~/Downloads/JWLMergeSetup.exe
```

Most distros should just add a shortcut to the program to your menu. You can run it from there.
