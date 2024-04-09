# Welcome to the YakumoDash wiki!

How to wiki
- Aaaaa

## What Is This

YakumoDash is a web UI dashboard for managing the containerized [Yukkuricraft backend](https://github.com/Yukkuricraft/Yukkuricraft) minecraft servers.

### Current Features
Primary features consist of:
- Environment or "Cluster" management
  - The ability to create, clone, or delete entire servers and all associated infrastructure and configs with just a few clicks of the button
- Filesystem management for things like mods, plugins, and configs
  - We use [Filebrowser](https://github.com/filebrowser/filebrowser) for the file management UI.
- Integrated Backups
  - Automatic backups for a cluster simply by enabling a single flag.
  - Manually create backups on the fly as needed.
  - "One click" backup restores.


### WIP Features
- Cluster/Server State Dashboard
  - Visualization of server/cluster metrics
  - Hey you should fix that prometheus server or find a replacement :)))) @remiscarlet
- Fleshed out "cluster/container sync"
  - Functionality for "one click" syncing of plugins/configs/world data between different clusters and containers.
- Fully interactive web console
  - Probably gonna have to build a custom websockets + web pty based rcon terminal with some backend proxy for connecting rcon server <-> proxy <-> web client
