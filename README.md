# mesh-geojson-ios

Show the positions of friends in a closed [Meshtastic](https://meshtastic.org) group on
[Guru Maps](https://gurumaps.app) on an iPhone, with no internet and no Wi-Fi.

Status: idea and plan. No code yet.

## Why

We ride and walk with LilyGo T-Echo nodes that share positions over LoRa in a private
channel. The official Meshtastic app shows them on its own map, but I navigate in Guru
Maps, often through wireless CarPlay.

Guru Maps can show a live GeoJSON overlay from a URL. An ESP32 that reads the node and
serves GeoJSON over its own Wi-Fi access point works on foot, but not in the car:
wireless CarPlay keeps the phone's Wi-Fi busy. So the data has to reach Guru Maps
without Wi-Fi, from the phone itself.

## Idea

A small iOS app that takes the official app's place on the node's Bluetooth link:

```
T-Echo ──BLE──▶ this app ──http://127.0.0.1──▶ Guru Maps overlay
```

1. Set up channels, keys and the group in the official Meshtastic app, as usual.
   These settings live on the node, not in the app.
2. Disconnect the official app from the node (closing it is not enough: it stays
   connected in the background).
3. Open this app. It connects over BLE, keeps the last position of each friend's node
   in memory and serves them as one GeoJSON `FeatureCollection` on `127.0.0.1`.
4. Guru Maps reads that URL as an overlay.

This app does nothing else: no chat, no settings, no persistence.

## Plan

Each step is small and has to work before the next one starts.

1. **Background spike, no Meshtastic.** An empty app with an `NWListener` on
   `127.0.0.1`, a static GeoJSON with one point, and background location to keep the
   process alive. Check that Guru Maps keeps refreshing the point with this app in the
   background, the screen off and wireless CarPlay on. If this fails, the rest makes
   no sense.
2. **BLE.** Connect to the node, pair (PIN), send `want_config`, read the node database
   dump and log the positions.
3. **GeoJSON.** Keep the last position per node ID, filter by a list of friends'
   node IDs, serve the result.

## Reusing the official app

[Meshtastic-Apple](https://github.com/meshtastic/Meshtastic-Apple) is large (over 1,000
Swift files), so this is a new app rather than a stripped copy. Useful parts:

- `MeshtasticProtobufs`: a Swift package with all protobuf types.
- `Meshtastic TV/Client/MeshClient.swift`: a thin in-memory client (handshake and node
  database only). It talks TCP; the BLE side has to be added.
- `Meshtastic/Accessory/Transports/Bluetooth Low Energy/`: the BLE transport, as a
  reference.

Meshtastic-Apple is GPL-3.0. Any code taken from it keeps that license.

## Known limits

- **Background.** iOS may suspend the app and its server while Guru Maps is in front.
  The official app stays alive with the `bluetooth-central` and `location` background
  modes; whether that is enough for a local HTTP server is what step 1 checks.
  Continuous location costs battery.
- **One client per node.** The node serves one app at a time. This app and the
  official app cannot both be connected.
- **Strangers.** The node hears every node in range, including public channels.
  Positions are filtered by a list of node IDs.
- **Freshness and precision.** How often friends' positions arrive, and how precise
  they are, is set on their nodes (position broadcast interval, channel position
  precision).
- **Guru Maps in the background.** Guru Maps may stop refreshing overlays when it is
  not in front.
- **Signing.** A build signed with a free Apple ID expires after 7 days; a paid
  developer account gives a year.

## Requirements

- A Mac with Xcode, an iPhone on a cable.
- A Meshtastic node with Bluetooth (tested target: LilyGo T-Echo, firmware 2.x).
