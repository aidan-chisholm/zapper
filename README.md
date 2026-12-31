# Zapper

A player for live TV, movies and series on Amazon Fire TV, Android TV, and Android phones and tablets. It also plays the films on your own NAS.

Zapper contains no channels, no films and no services. You add your own service: the server address, username and password
that your provider gave you.

**Download:** https://github.com/aidan-chisholm/zapper/releases/latest/download/zapper.apk

It needs Fire OS 6 or later, or Android 7.1 or later.

## Install on a Fire TV Stick

1. Install the app **Downloader** from the Amazon Appstore.
2. Open Downloader one time, then close it.
3. Open **Settings > My Fire TV > Developer options > Install unknown apps**, and turn on Downloader.
   If you do not see "Developer options": open **Settings > My Fire TV > About**, and press OK on the name of your device
   seven times.
4. Open Downloader, enter the download address above, and select **Go**.
5. Select **Install**, then **Open**.

The names of the menus can be different on some models. Android can show a warning, because Zapper does not come from an app store.

## Install on an Android phone or tablet

1. Open the download address above in the browser of the phone.
2. Open the downloaded file. If Android asks, allow the browser to install apps.
3. Select **Install**, then **Open**.

## Add your service

1. Select **Add a service**, then **TV service**.
2. Enter a name of your choice, the server address, the username and the password.
3. Select **Check and save**.

For a NAS, turn on WebDAV on the NAS. Then select **NAS (WebDAV)** and enter its address.

## Good to know

- Hold OK on a channel, movie or series to add it to Favourites. On a phone or tablet, hold your finger on it.
- **Parental controls** asks you to choose a PIN the first time. With it you can hide categories.
- Your services, favourites and history stay on your device.

## Update

Install the new version in the same way, over the old one. Do not uninstall the old one first: that deletes your services.
If the Zapper icon on the Fire TV home screen is blank after an update, open Zapper from **Your Apps & Channels**.

## Libraries

Zapper uses AndroidX, Jetpack Compose, Media3, Kotlin, OkHttp and Coil, under the
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
