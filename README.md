# Subspace

Short messages between people nearby, with no mobile network, no internet and no mains power.
Messages hop between phones and wait in mailboxes until their owner collects them.

This is a **test build**. Do not rely on it. Only the built apps are here; the source is not public.

| For | File | What you need |
| --- | --- | --- |
| **Android phone** | [**subspace-android.apk**](https://github.com/laindonlad/subspace-downloads/raw/main/subspace-android.apk) | Android 7 or newer, with Google Play services |
| **Windows PC** | [**subspace-windows.zip**](https://github.com/laindonlad/subspace-downloads/raw/main/subspace-windows.zip) | 64-bit Windows 10 version 2004 or newer, and Java 17 or newer. Carries the Android app inside it |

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

A PC hub also hands out the Android app over its own network, so nobody needs this page to
get it: type `status` for the address to give people, or send them to `/app` on the hub's
noticeboard page. That matters when there is no internet, which is what the whole thing is for.

## Updating

Double-click the logo in the app, then press **Check for updates**. Nothing checks by itself.

With no internet, the app passes itself on instead: **About → Pass the app on** sends it to a
phone beside you over Bluetooth, and a hub's noticeboard page has it for anyone on that hub's Wi-Fi.
