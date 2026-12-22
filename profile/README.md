# StreamISO

Watch your own DVD, Blu-ray and CD images from any browser or TV on your network, with their menus. StreamISO
keeps the disc as it is: one ISO file, played by libVLC on your server and streamed live.

| Repository | What it is |
|---|---|
| [streamiso](https://github.com/getstreamiso/streamiso) | The server: the catalog, its HTTP API and events (Go). Start here |
| [streamiso-web](https://github.com/getstreamiso/streamiso-web) | The web interface: the library and the player, for browsers and the TV apps (TypeScript, Preact) |
| [streamiso-player](https://github.com/getstreamiso/streamiso-player) | The player: libVLC with no window, streamed over WebRTC and HLS (C#, .NET) |
| [streamiso-packaging](https://github.com/getstreamiso/streamiso-packaging) | Install it: Docker Compose, the settings and the official images |
| [streamiso-tizen](https://github.com/getstreamiso/streamiso-tizen) | Samsung TV app |
| [streamiso-webos](https://github.com/getstreamiso/streamiso-webos) | LG TV app |
| [streamiso-android](https://github.com/getstreamiso/streamiso-android) | Android TV app |

Unprotected images work out of the box. The images include nothing that removes copy protection (such as libdvdcss
or AACS keys).
