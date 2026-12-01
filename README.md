# Subspace

Short messages between people nearby, with no mobile network, no internet and no mains power.
Messages hop between phones and wait in mailboxes until their owner collects them.

This is a **test build**. Do not rely on it. Only the built apps are here; the source is not public.

| For | File | What you need |
| --- | --- | --- |
| **Android phone** | [**subspace-android.apk**](https://github.com/laindonlad/subspace-downloads/raw/main/subspace-android.apk) | Android 7 or newer, with Google Play services |
| **Windows PC** | [**subspace-windows.zip**](https://github.com/laindonlad/subspace-downloads/raw/main/subspace-windows.zip) | 64-bit Windows 10 version 2004 or newer, and Java 17 or newer. Carries the Android app inside it |
| **Windows PC, no Java** | [**subspace-windows-exe.zip**](https://github.com/laindonlad/subspace-downloads/raw/main/subspace-windows-exe.zip) | 64-bit Windows 10 version 2004 or newer, and nothing else: Java is inside it, which is why it is twice the size. Carries the Android app too |

## On a phone

1. Open the APK on the phone and allow the install when Android asks.
2. Accept the permissions prompt, and turn Bluetooth and Wi-Fi on (and location, on Android 12 and older).
   The app never asks where the phone is.
3. Choose **Me tab → Battery settings → unrestricted**, or the phone will stop it in the background.
   Samsung and Xiaomi have their own battery screens as well; see [dontkillmyapp.com](https://dontkillmyapp.com).

There is nothing to pair. Do not uninstall the app to fix a problem: that deletes your keys and messages.

## On a PC

Unzip it and double-click `subspace\bin\subspace.bat`. Phones need **Me tab → Answer a PC hub** on, which it
is to start with.

If the PC has no Java, take **subspace-windows-exe.zip** instead, unzip it and double-click
`Subspace\Subspace.exe`. It is the same node with a cut-down Java inside it, so there is nothing to
install first, and `Subspace-console.exe` beside it opens the same node with the console in a
terminal window. It is the one download that cannot replace itself, so see **Updating** below.

A PC hub also hands out the Android app over its own network, so nobody needs this page to
get it: type `status` for the address to give people, or send them to `/app` on the hub's
noticeboard page. That matters when there is no internet, which is what the whole thing is for.

## Updating

Press **About** on the picture at the top, then press **Check for updates**. Nothing checks by itself.

The exe download is the exception. It will say a newer version is out, but it cannot replace
itself, so download it from this page again and unzip it over the old folder. Your keys, settings
and messages are kept elsewhere and are not touched.

With no internet, the app passes itself on instead: **About → Pass the app on** sends it to a
phone beside you over Bluetooth, and a hub's noticeboard page has it for anyone on that hub's Wi-Fi.
