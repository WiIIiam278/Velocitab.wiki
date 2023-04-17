This page will walk you through installing Velocitab on a Velocity proxy server.

## Requirements
* A Velocity proxy server
* Backend Minecraft servers running Minecraft version 1.16.5 or newer&dagger;
* [Protocolize] version 2.2.5+ installed on your Velocity proxy (optional)

&dagger;_Servers that support clients with versions older than 1.16 are not supported, as Velocitab relies on dispatching protocol-compatible packets and modern 1.16 RGB chat color formatting. Users attempting to connect on earlier versions will cause errors to display in your proxy server console._

## Installation
1. Download the latest version of [Velocitab](https://modrinth.com/plugin/velocitab)
2. Download the latest version of [Protocolize](https://www.spigotmc.org/resources/protocolize-protocollib-for-bungeecord-waterfall-velocity.63778/). Note this is technically optional but strongly recommended as it is needed for player role sorting.
3. Drag both into the `/plugins/` folder on your Velocity proxy server
4. Download and install additional optional dependencies on your proxy and backend servers as needed:
   1. If you'd like Velocitab to display user roles from [LuckPerms](https://luckperms.net/), ensure LuckPerms is installed on your proxy as well, and configured to synchronise role information via MySQL and Plugin Messages or Redis.
   2. If you'd like to use [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) placeholders, install [PAPIProxyBridge](https://modrinth.com/plugin/papiproxybridge) on both your Velocity server and Spigot-based Minecraft servers. Also ensure PlaceholderAPI is installed on your spigot servers.
5. Restart your proxy to let Velocitab generate its configuration file
6. Stop your proxy server, modify the `config.yml` file to your liking, and start your server.

Velocitab should now be successfully installed on your proxy.