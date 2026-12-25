# Device Discovery on a Local Network

DeepOwn uses multiple network discovery mechanisms to help devices find each other on a local network.

Device discovery is an important part of peer-to-peer synchronization. Before two devices can exchange data, they need to identify other available devices and obtain the network information required to establish a connection.

Instead of relying on a central discovery server, DeepOwn uses local network protocols to discover devices directly.

## Discovery Mechanisms

DeepOwn combines three discovery mechanisms:

- Multicast DNS (mDNS)
- UDP multicast
- UDP broadcast

These mechanisms serve a similar purpose, but they work differently and have different network dependencies.

### 1. Multicast DNS (mDNS)

mDNS allows devices to discover services on a local network without requiring a conventional DNS server.

DeepOwn uses mDNS service discovery to advertise and discover devices running the application.

Each device can publish its service information, allowing other devices to find the service and obtain the information needed to connect.

mDNS is based on multicast DNS queries and responses. It is not the same as UDP broadcast.

### 2. UDP Multicast

DeepOwn also uses UDP multicast as an additional discovery mechanism.

A device can send discovery messages to a multicast group, while other devices listening to that group can receive the announcements.

This provides another way for devices to identify peers on the local network.

Multicast behavior depends on network configuration. Some routers and access points filter multicast traffic, so discovery may not work consistently across every network.

### 3. UDP Broadcast

UDP broadcast provides another discovery path.

A device can send a discovery message to the local network's broadcast address. Other devices listening for these messages can receive the announcement and respond with their own device information.

Broadcast is useful in environments where multicast-based discovery may not behave as expected.

However, broadcast traffic is also affected by network boundaries and router configurations. It generally does not cross subnet boundaries.

## Why Use Multiple Discovery Mechanisms?

Different networks handle mDNS, multicast, and broadcast traffic differently.

For example:

- Some networks restrict multicast traffic.
- Guest Wi-Fi networks may enable client isolation.
- Firewalls may block incoming UDP packets.
- Devices connected through different network segments may not be able to communicate directly.

Combining multiple discovery mechanisms improves the chances of finding devices in different local network environments.

However, using multiple mechanisms does not guarantee discovery in every network configuration.

## Identifying Devices

The same device may be discovered through more than one mechanism.

For example, a computer might be found through both mDNS and UDP discovery.

To avoid displaying duplicate devices, DeepOwn uses a stable Device ID to identify each installation.

The Device ID is independent of the device's current IP address.

This distinction matters because IP addresses can change when a device reconnects to a network or receives a new DHCP lease.

A stable identifier allows the application to recognize the same device even when its network address changes.

## Discovery Is Not the Same as Connectivity

Finding a device does not necessarily mean that a connection can be established.

Discovery provides information about a peer, but a successful connection also depends on network reachability.

For example, a guest Wi-Fi network may allow devices to access the internet while preventing them from communicating with one another.

Similarly, firewall rules may allow UDP discovery messages but block the TCP connection needed for WebSocket communication.

DeepOwn uses WebSocket connections for communication between discovered devices.

Each device runs a WebSocket server and can also act as a WebSocket client. Either device can initiate a connection, depending on the situation.

Therefore, device discovery and connection establishment are treated as separate stages.

## Platform and Network Considerations

Cross-platform network discovery requires attention to operating system restrictions.

### Android

Android may restrict access to multicast traffic under certain conditions.

Applications that need to receive multicast packets may need to acquire a Wi-Fi multicast lock while performing discovery.

The lock should be managed carefully to avoid unnecessary resource usage. Its lifecycle should match the period when multicast reception is required.

### iOS

Local network communication on iOS requires appropriate privacy configuration.

Applications using Bonjour need to provide the relevant local network usage description and declare the Bonjour service types they use.

Applications using raw IP multicast may also require Apple's multicast networking entitlement.

These requirements are different, so Bonjour discovery and raw UDP multicast should not be treated as interchangeable configuration paths.

### Desktop Platforms

Desktop operating systems may impose restrictions through firewall rules and network interface configurations.

For example, a firewall may block incoming UDP discovery packets or prevent a WebSocket server from accepting connections.

Network interface selection can also matter when a device has multiple active interfaces, such as Wi-Fi, Ethernet, or VPN connections.

## Practical Lessons

Building device discovery across multiple platforms has highlighted several important points:

1. **No single discovery mechanism works everywhere.** mDNS, multicast, and broadcast have different network dependencies.
2. **Device identity should not depend on IP addresses.** Network addresses can change, while a stable Device ID provides continuity.
3. **Discovery and connectivity are separate problems.** A discovered device may still be unreachable.
4. **Operating system restrictions matter.** Android, iOS, and desktop platforms have different networking requirements.
5. **Network configuration can be the limiting factor.** Client isolation, firewall rules, and subnet boundaries can prevent direct communication.

## Conclusion

Local network device discovery is not simply a matter of sending a UDP packet and waiting for a response.

A cross-platform implementation needs to account for different discovery protocols, network configurations, device identity, and operating system restrictions.

By combining mDNS, UDP multicast, and UDP broadcast, DeepOwn provides multiple ways for devices to discover each other before establishing direct WebSocket connections.

This approach allows devices on the same reachable local network to communicate without depending on a centralized discovery server.
