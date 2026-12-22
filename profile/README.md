<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getstreamiso/.github/master/branding/logo-dark.svg">
    <img alt="StreamISO" src="https://raw.githubusercontent.com/getstreamiso/.github/master/branding/logo-light.svg" width="480">
  </picture>
</p>

<p align="center">
  <b>Your DVD, Blu-ray and audio CD collection, as a self-hosted streaming library.<br>
  The real disc menus, in any browser or on your TV.</b>
</p>

[StreamISO](https://github.com/getstreamiso/streamiso) keeps each disc as it is, one `.iso` or BIN/CUE image, and gives
it a modern front door: a poster library with covers and synopses, and a player that resumes where you stopped. The
disc plays on your own server with its menus, extras, audio tracks and subtitles, through libVLC and libdvdnav. The
picture and sound are streamed live over WebRTC, so a TV or a phone only needs a browser to play it.

The [server](https://github.com/getstreamiso/streamiso) is written in Go and the
[player](https://github.com/getstreamiso/streamiso-player) in C# on .NET. Both run in Docker on Linux, Windows or
macOS, need no GPU, and are installed together with [Docker Compose](https://github.com/getstreamiso/streamiso-packaging).
You watch through the [web interface](https://github.com/getstreamiso/streamiso-web) in any modern browser, or in
the apps for [Samsung TVs](https://github.com/getstreamiso/streamiso-tizen),
[LG TVs](https://github.com/getstreamiso/streamiso-webos) and [Android TV](https://github.com/getstreamiso/streamiso-android).

<p align="center">
  <img src="https://raw.githubusercontent.com/getstreamiso/.github/master/profile/screenshots/catalog.jpg" alt="The library" width="420">
  <img src="https://raw.githubusercontent.com/getstreamiso/.github/master/profile/screenshots/dvd-menu.gif" alt="A DVD's own menu, played in the browser" width="420">
</p>

StreamISO is free software under the Apache 2.0 license, with no accounts, no premium features and no central
server: everything runs at home. It is an early prototype, written with an AI assistant and tested on its author's
home server. See [About this project](https://github.com/getstreamiso/streamiso#about-this-project-read-this-first)
before you rely on it. Bug reports, fixes and tests are welcome.

Helpful links:

* [Install StreamISO](https://github.com/getstreamiso/streamiso-packaging#install)
* [Features and how it works](https://github.com/getstreamiso/streamiso#features)
* [Settings](https://github.com/getstreamiso/streamiso#configuration-env)
* [Troubleshooting](https://github.com/getstreamiso/streamiso#troubleshooting)
* [The HTTP API](https://github.com/getstreamiso/streamiso/blob/master/docs/API.md)
* [How to contribute](https://github.com/getstreamiso/.github/blob/master/CONTRIBUTING.md) and
  [where to get help](https://github.com/getstreamiso/.github/blob/master/SUPPORT.md)
