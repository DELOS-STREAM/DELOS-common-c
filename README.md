<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DELOS-STREAM/DELOS-android/main/docs/readme/logo-dark.png">
  <img src="https://raw.githubusercontent.com/DELOS-STREAM/DELOS-android/main/docs/readme/logo-light.png" alt="DELOS" width="320">
</picture>

**DELOS-common-c: the streaming core of DELOS**

[![License: GPL v3](https://img.shields.io/badge/license-GPL--3.0-fbbd44?labelColor=151b2b)](LICENSE.txt)
[![Discord](https://img.shields.io/badge/Discord-join-5865f2?logo=discord&logoColor=white&labelColor=151b2b)](https://discord.gg/XabhKyw4w6)
[![Website](https://img.shields.io/badge/website-delos--stream.com-fbbd44?logo=googlechrome&logoColor=white&labelColor=151b2b)](https://delos-stream.com)

</div>

The C library that does the streaming in every DELOS app: connection, control stream, video and audio packets, input and
encryption. It is the [Moonlight](https://moonlight-stream.org) streaming core ([moonlight-common-c](https://github.com/moonlight-stream/moonlight-common-c))
with the additions DELOS needs, and it goes its own way as a standalone repository.

## 📦 Used by

| App | Where |
|---|---|
| [DELOS for Android](https://github.com/DELOS-STREAM/DELOS-android) | `app/src/main/jni/moonlight-core/moonlight-common-c` |
| [DELOS for Apple](https://github.com/DELOS-STREAM/DELOS-apple) | `ThirdParty/delos-common-c` |
| [DELOS for Linux](https://github.com/DELOS-STREAM/DELOS-linux) | `app/src/main/jni/moonlight-core/moonlight-common-c` |

Each app pins a commit of this repository as a git submodule; a change lands here first, then the apps move their pin.

## ✨ What it adds to moonlight-common-c

| Addition | From |
|---|---|
| Server commands over the control stream | [ClassicOldSong's Apollo fork](https://github.com/ClassicOldSong/moonlight-common-c) |
| Clipboard: sending an empty payload | ClassicOldSong's Apollo fork |
| Waveform haptics from [Vibepollo](https://github.com/Nonary/Vibepollo) (control message `0x5601`) | DELOS |

Everything else is upstream moonlight-common-c, merged regularly.

## 🔄 Following upstream

This repository is no longer a GitHub fork, but it keeps following the projects it comes from. Their changes are
fetched and merged by hand:

```sh
git remote add upstream https://github.com/moonlight-stream/moonlight-common-c.git   # Moonlight
git remote add artemis  https://github.com/ClassicOldSong/moonlight-common-c.git     # Apollo / Artemis
git remote add nonary   https://github.com/Nonary/moonlight-common-c.git             # Vibepollo
git fetch --all
git merge upstream/master                                                             # then build and test the apps
```

## 🛠️ Note to developers

DELOS-common-c requires the _specific_ version of ENet bundled as a submodule (`enet`, from
[cgutman/enet](https://github.com/cgutman/enet)). It has changes for IPv6 compatibility and retransmission reliability,
among others, that break the API/ABI, so other versions of the ENet library do not work with it. Clone with
`--recursive` or run `git submodule update --init --recursive`.

## 📜 License and credits

GPL-3.0, like moonlight-common-c ([LICENSE.txt](LICENSE.txt)). Built on the work of the
[Moonlight](https://github.com/moonlight-stream) developers and [ClassicOldSong](https://github.com/ClassicOldSong);
DELOS is made by the DELOS team, led by [@Meitoncz](https://github.com/Meitoncz).
