# KoveDash JP

[日本語](README.md) · [Setup](#setup) · [How it works](#how-it-works) · [Building](#building) · [Apache 2.0](LICENSE)

KoveDash JP is an unofficial Android app for the stock TFT dash on a Kove 450 Rally. See turn directions on the dash’s native screen or switch to a full-screen map or rally trip meter. The phone interface is in Japanese.

**Only SiQi / ThinkerRide dashes are supported.** The original project was tested on a 2022 unit running `SV=3.0.4`. [Check compatibility](#compatibility) before setting up the app.

> **Before using Mapbox**
>
> The phone also renders a map when projection is off. Check the [vehicle licensing requirements](#building) before development or testing.

![Rally display with distance and heading above speed, average speed, elapsed time, altitude and weather](docs/images/rally.png)

*Rally screen mockup with simulated readings.*

## What it does

- **Native display.** The app reads Google Maps navigation notifications and sends the direction, road name and distance over Bluetooth Low Energy (BLE). It also sends local weather and elevation and synchronizes the clock.
- **Full-screen map.** Search for a destination, compare up to three routes and start guidance. You can also load and follow a GPX track. Turn advancement at speed and GPX progress while moving still need road testing.
- **Rally trip meter.** The phone uses GPS to calculate total distance (ODO), section distance (PART) and heading (CAP).

The app does not read vehicle speed, odometer, fuel or range from the bike. Tire pressure, music, calls and general notification mirroring are unsupported.

## Setup

Set up the app while parked. No manufacturer app or manufacturer cloud account is required.

1. Power on the dash. Allow Bluetooth, location and notifications on the phone.
2. Tap **接続** (Connect) and enter the dash Wi-Fi password.
3. Look for **接続済み** (Connected). Bluetooth connected with Wi-Fi on standby is normal. If the panel says **表示は未有効**, turn on phone Wi-Fi and wait near the dash for activation.

<img src="docs/images/connection.png" width="358" alt="Connection panel mockup with Wi-Fi on standby and Bluetooth connected" />

### Relay Google Maps directions

Tap the prompt below the search bar and grant KoveDash notification access in Android settings. Start navigation in Google Maps and open the dash’s navigation page. Google Maps calculates the route.

### Show the map or rally screen

1. Under **メーターに出す画面**, select **地図** (Map) or **ラリーメーター** (Rally).
2. Tap **メーターに表示** (Show on dash), then **hold UP on the bike for about two seconds**.
3. Pinch the phone map to change the dash zoom. Tap **表示をやめる** to return to the native display.

## How it works

![Phone and dash use Wi-Fi to activate the display, BLE for native updates and Wi-Fi for optional full-screen video](docs/images/connection-flow.svg)

1. **Display activation.** Once per dash power cycle, a Wi-Fi control connection on TCP 17818 enables the native display. BLE can connect first if phone Wi-Fi is off.
2. **Native display.** The phone leaves the dash Wi-Fi network and sends updates over BLE alone. The dash renders the information.
3. **Optional video.** The phone rejoins Wi-Fi and encodes a virtual display as H.264 on TCP 15456. TCP 15457 carries the heartbeat. Video uses more power.

The dash hosts the Wi-Fi access point and connects to the TCP servers on the phone. The app reconnects automatically after an ignition cycle. BLE recovery may take a few minutes. [Protocol details](proto-poc/PROTOCOL.md)

## Changes in the Japanese edition

- Metric distances, Japanese map labels and Japanese search for queries containing kana or kanji. Other queries use the phone locale.
- Route comparison with travel time, distance, arrival time and major roads. Avoidance settings for motorways, toll roads and ferries persist across reroutes.
- A collapsible connection panel with separate Wi-Fi and Bluetooth status. Landscape mode puts the controls on the left. The dash map keeps the red position marker below center to show more of the road ahead.
- When notification text lacks a direction, the app estimates it from the maneuver icon. English notifications work best. Long Japanese road names may be truncated.

## Compatibility

Check the first eight characters of the BLE service UUID.

- `0000e0ff` — SiQi / ThinkerRide, supported.
- `0000aaa0` — Eryanet, a different protocol that is currently unsupported.

## Building

This app projects maps to a motorcycle instrument cluster and also renders a map on the phone. The vehicle provisions in the [Mapbox Terms of Service](https://www.mapbox.com/legal/tos) likely apply. They require a separate development license for non-production use and a commercial license for production use. Confirm your agreement covers the intended use before accessing Mapbox services, including for testing. [Contact Mapbox](https://www.mapbox.com/contact) if unsure.

Use JDK 17, Android Studio or the command-line tools, and your own app-specific Mapbox public token. Both debug and release APKs embed it. Keep those APKs private because usage counts against your account. Use a secret token only for Gradle download authentication if required.

See the [MapLibre migration notes](docs/maplibre.md) (Japanese) for dependencies on Mapbox maps, search and directions.

1. Create your own tokens in your [Mapbox account](https://account.mapbox.com/).
2. From the repository root, copy the template if you do not have a local configuration yet.

   ```sh
   cp -n app/local.properties.template app/local.properties
   ```

3. Set `sdk.dir` and `MAPBOX_PUBLIC_TOKEN` (`pk.`) in `app/local.properties`. Only set `MAPBOX_DOWNLOADS_TOKEN` (`sk.`, `DOWNLOADS:READ`) if SDK downloads require authentication. Keep this file out of Git.
4. Connect a phone with USB debugging enabled for installation. Unit tests run without a phone.

   ```sh
   cd app
   ./gradlew :app:installDebug
   ./gradlew :app:testDebugUnitTest
   ```

## Further reading

- [Android app](app/) · [Architecture](docs/ARCHITECTURE.md) · [Roadmap](docs/ROADMAP.md)
- [Protocol](proto-poc/PROTOCOL.md) · [Python bench tools](proto-poc/) · [Research notes](docs/re/)
- [Contributing](CONTRIBUTING.md) · [Hardware report template](.github/ISSUE_TEMPLATE/hardware_report.md)

## Safety and license

Set up the display while parked and keep your eyes on the road. The display may freeze or provide incorrect directions. Do not rely on it as your only navigation aid. Interacting with embedded firmware can cause unexpected behavior. Use at your own risk. No warranty is provided.

This independent project is unaffiliated with and not endorsed by Kove, SiQi, BlueStar or Eryanet. The protocol was documented by observing traffic and analyzing publicly distributed apps. No proprietary or decompiled OEM code is bundled.

Based on the public release of `ttarlov/kove-dash` (Copyright 2026 Taras Tarlov). The app and this README were modified by k-tetsuhiro for kove-dash-jp in 2026. The [original author](https://tarastarlov.com/) reports that the upstream repository went private to commercialize KoveDash.

[Upstream revision incorporated here](https://github.com/k-tetsuhiro/kove-dash-jp/commit/794e0489f8f75280c84513a8ebf61d0264f59346) · [Apache License 2.0](LICENSE) · [Notices and bundled fonts](NOTICE)
