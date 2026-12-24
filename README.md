# Mazicni

Mazicni plays and saves audio from YouTube. It is built for someone who cannot see the screen, and it works with a screen reader rather than against it.

One search field, one flat list. Each result reads as the title, the channel and the length, and each row carries its own actions: swipe up or down on it and your screen reader lists Play, Download, Share and Copy link. There is no feed, no grid and no shorts row.

Search, playback and downloads all run through yt-dlp, so nothing here goes through a YouTube page or an API key.

## Installing

Open the releases page:

https://github.com/ahmedouaddi/mazicni/releases

The newest release is at the top. Inside it, take the file named Mazicni- -arm64.apk.

It needs Android 7 or newer and a 64-bit phone.

Once it is installed the app updates itself: open Mazicni, choose Check for updates in the menu, and it downloads the new build, checks it and asks you to confirm the install.

## What is in this repository

Only the files the app downloads: the APK and the small manifest that tells the app what the current version is, at manifest.json. The app reads that manifest from the main branch.

The app's source code is not public.

## A note on yt-dlp

YouTube changes often. If a search works but a song will not play, open the menu and choose Update the engine; that refreshes yt-dlp inside the app without reinstalling anything.


## Licence

Mazicni is free software under the GNU General Public Licence, version 3. The full text is in LICENSE in this repository.

The source of the app is published with each release as mazicni-<version>-source.zip in the repository root: the Java sources, the resources, the Gradle files and the patch tools, with BUILD.md explaining how to build it. The signing key is not published, so a build from that source is unsigned unless you make your own key.

What it bundles: yt-dlp (Unlicense), youtubedl-android (GPL-3.0), LAME (LGPL-2.1) and TAndroidLame (Apache-2.0).
