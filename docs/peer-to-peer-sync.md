# Peer-to-Peer Data Synchronization

DeepOwn uses a peer-to-peer architecture to synchronize data directly between devices on the same reachable local network.

Unlike cloud-based synchronization systems, this approach does not require a central server to store user data or coordinate every synchronization operation.

Each device maintains its own local data and communicates directly with other devices when a connection is available.

This document explains how DeepOwn establishes peer connections, exchanges data information, and transfers updates between devices.

## 1. Peer-to-Peer Architecture

Every DeepOwn device operates as an independent node.

Each device runs a WebSocket server and can also act as a WebSocket client.

This means there is no permanently designated server or client in the synchronization architecture.

The roles are determined by individual connections:

- A device can accept incoming WebSocket connections.
- A device can initiate connections to other discovered devices.
- Either device can participate in synchronization.

For example, a phone may initiate a connection to a computer's WebSocket server. In another situation, the computer may initiate a connection to the phone.

This architecture allows devices to communicate directly without depending on a centralized synchronization server.

## 2. Establishing a Connection

Before synchronization can begin, devices need to discover each other on the local network.

DeepOwn uses mDNS, UDP multicast, and UDP broadcast for device discovery.

Once a peer has been discovered, the application obtains the network information required to establish a WebSocket connection.

The connection process can be summarized as follows:

1. A device discovers another device on the local network.
2. It obtains the peer's connection information.
3. A WebSocket connection is initiated.
4. The devices establish a communication channel.
5. They begin exchanging synchronization information.

Device discovery and connection establishment are separate operations.

A device may be discovered successfully but still be unreachable because of firewall rules, client isolation, or other network restrictions.

DeepOwn currently supports direct synchronization between devices on the same reachable local network. It does not currently provide synchronization between different networks over the internet.

## 3. Exchanging Data Information

After establishing a WebSocket connection, the devices exchange information about their local data.

Rather than immediately transferring all records and files, they first exchange identifiers and revision information.

This includes information such as:

- Vault IDs
- Card IDs
- Attachment IDs
- Revision information

These identifiers help each device understand what data exists on the other peer.

The devices can then compare their local states and determine which records or attachments need to be transferred.

This approach avoids transferring data that is already available on both devices.

## 4. Determining What Needs to Be Synchronized

The synchronization process is based on comparing the information available on both devices.

For example:

- If a card exists on one device but not the other, the missing card may need to be transferred.
- If both devices have the same card but different revisions, the devices need to exchange the revisions that are missing locally.
- If a referenced attachment is not available on one device, that attachment may need to be transferred.

The goal is to exchange missing data rather than repeatedly copying everything between devices.

This also allows synchronization to work incrementally as devices reconnect and exchange updates.

## 5. Transferring Attachments Separately

Records and attachments can have very different sizes.

A card containing a small amount of text requires little bandwidth, while an attachment may contain a much larger file.

DeepOwn separates attachment transfer from the initial exchange of synchronization information.

When an attachment needs to be downloaded, a separate WebSocket connection is established for the file transfer.

This keeps the main synchronization connection focused on exchanging synchronization information and record data.

It also separates the responsibilities of synchronization and large-file transfer.

## 6. Synchronization Across Different Device Types
