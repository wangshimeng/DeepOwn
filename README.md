# DeepOwn

**A Local-First Data Vault**

Your data. Your devices. Your control.

[DeepOwn](https://deepown.app) is a cross-platform application for managing personal and work data directly on your own devices.

It provides encrypted local data storage and direct device-to-device synchronization over a local network — without requiring cloud storage or a third-party server.

![DeepOwn](assets/deepown-vaults.png)

## Why DeepOwn?

Many applications rely on cloud services to store and synchronize data. DeepOwn takes a different approach: your data stays on your devices, and your devices communicate directly when they are connected to the same reachable local network.

- **Local-First Storage** – Keep your data on your own devices.
- **Device-to-Device Sync** – Synchronize data directly over a local network.
- **No Cloud Required** – No cloud storage account or subscription is needed.
- **Encrypted Data** – Protect locally stored data.
- **Revision History** – Keep previous versions of your cards and restore them when needed.
- **Cross-Platform** – Available on iOS, Android, macOS, Windows, and Linux.

## How It Works

DeepOwn uses a peer-to-peer architecture in which each device can act as both a WebSocket server and a client.

Devices discover each other through local network discovery mechanisms, including:

- mDNS
- UDP multicast
- UDP broadcast

After establishing a connection, devices exchange data identifiers and revision information to determine what needs to be synchronized.

Large attachments are transferred through separate WebSocket connections.

## Current Limitations

- Direct synchronization currently requires devices to be on the same reachable local network.
- Synchronization over different networks through the internet is not currently supported.
- Network configurations such as client isolation and firewall restrictions may prevent devices from connecting.
- Concurrent edits are preserved as separate revisions rather than automatically merged.

## Supported Platforms

- iOS
- Android
- macOS
- Windows
- Linux

## Documentation

Technical documentation about DeepOwn's architecture and implementation:

- [Device Discovery](docs/device-discovery.md) – How devices discover each other using mDNS, UDP multicast, and UDP broadcast.
- [Peer-to-Peer Synchronization](docs/peer-to-peer-sync.md) – How devices establish connections and synchronize data over a local network.
- [Revision History](docs/revision-history.md) – How revisions are created, synchronized, and restored, including concurrent edits.
  
## Learn More

- Website: https://deepown.app
- Device-to-Device Sync: https://deepown.app/knowledge-center/device-to-device-sync/
- Record Revision History: https://deepown.app/knowledge-center/record-revision-history/
- Privacy Policy: https://deepown.app/privacy.html

## About

DeepOwn is developed by Necta LLC.
