# Public Lavalink Nodes

A community list of **free, publicly published Lavalink nodes** for Discord music bots.
All nodes below were copied from public lists/pages where the host itself published the
connection details for public use. No private or leaked nodes are included.

**Last checked:** 2026-12-31

> ⚠️ **Disclaimer:** Public nodes are shared by many bots. They can go offline, get
> rate-limited, change password, or stop supporting a source at any time, with no SLA.
> Always test a node before using it, add 2–3 fallback nodes in your bot, and use your
> own/managed node for a production bot people depend on. Respect each host's fair-use
> rules — don't flood or abuse public nodes.

## SSL nodes (`secure: true`)

| Host | Port | Password (public) | Secure | Version / Region | Source |
| --- | --- | --- | --- | --- | --- |
| `lavalinkv4.serenetia.com` | 443 | `https://seretia.link/discord` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `lavalink.jirayu.net` | 443 | `youshallnotpass` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `lava-v4.millohost.my.id` | 443 | `https://discord.gg/mjS5J2K3ep` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `lavalink-v4.triniumhost.com` | 443 | `free` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `nodelink.triniumhost.com` | 443 | `free` | true | Nodelink (version unknown) | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `nodelink-02.triniumhost.com` | 443 | `trinium` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `lavalink.nazha.online` | 443 | `nazhafreelava` | true | v4, US/Global | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `nodelink.gdjkhp.com` | 443 | `youshallnotpass` | true | Nodelink (version unknown) | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `freelavalinkvinster.in` | 443 | `youshallnotpass` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `lavalink.naig.me` | 443 | `naig1229` | true | v4 | [Lavalink List](https://lavalink.darrennathanael.com/) |
| `lavalink.nazha.bond` | 443 | `nazhamusic-freelava` | true | v4 | [knownasrazi/nazha-free-lavalink](https://github.com/knownasrazi/nazha-free-lavalink) |

## Non-SSL nodes (`secure: false`)

| Host | Port | Password (public) | Secure | Version / Region | Source |
| --- | --- | --- | --- | --- | --- |
| `lavalink.jirayu.net` | 13592 | `youshallnotpass` | false | v4.0.8 | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `lavalinkv4.serenetia.com` | 80 | `https://seretia.link/discord` | false | v4 | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `lavalink.triniumhost.com` | 4333 | `free` | false | v4 | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `lavalink.triniumhost.com` | 2333 | `kirito` | false | v4 | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `lava2.kasawa.pro` | 2334 | `youshallnotpass` | false | v4, Thailand | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `nodelink.gdjkhp.com` | 3000 | `youshallnotpass` | false | Nodelink v3-dev / Lavalink v4 compatible | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `freelavalinkvinster.in` | 9018 | `youshallnotpass` | false | v4.2.1 | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `de4.bot-hosting.cloud` | 26245 | `glaceyt` | false | v4.2.2, Germany (de4) | [Lavalink List](https://lavalink.darrennathanael.com/NoSSL/Lavalink-NonSSL/) |
| `free-lava.heavencloud.in` | 4000 | `heavencloud.in` | false | v4, Global (Germany/USA) | [HeavenCloud](https://heavencloud.in/service/public-lavalink-servers) |

## Legacy v3 / combined nodes

> Lavalink **v4 is not backwards compatible with v3** — only use these if your client
> library still speaks the v3 API. The combined node accepts v3 and v4 clients.

| Host | Port | Password (public) | Secure | Version | Source |
| --- | --- | --- | --- | --- | --- |
| `lavalinkv3.serenetia.com` | 443 | `https://dsc.gg/ajidevserver` | true | v3 | [AjieDev/Free-Lavalink](https://github.com/AjieDev/Free-Lavalink) |
| `lavalinkv3.serenetia.com` | 80 | `https://dsc.gg/ajidevserver` | false | v3 | [AjieDev/Free-Lavalink](https://github.com/AjieDev/Free-Lavalink) |
| `lavalink.serenetia.com` | 443 | `https://dsc.gg/ajidevserver` | true | v3 + v4 combined (beta) | [AjieDev/Free-Lavalink](https://github.com/AjieDev/Free-Lavalink) |
| `lavalink.serenetia.com` | 80 | `https://dsc.gg/ajidevserver` | false | v3 + v4 combined (beta) | [AjieDev/Free-Lavalink](https://github.com/AjieDev/Free-Lavalink) |

## Usage example

```js
// lavalink-client / Shoukaku style node config
const nodes = [
  {
    id: "public-1",
    host: "lavalinkv4.serenetia.com",
    port: 443,
    authorization: "https://seretia.link/discord", // password
    secure: true,
  },
  {
    id: "public-2",
    host: "free-lava.heavencloud.in",
    port: 4000,
    authorization: "heavencloud.in",
    secure: false,
  },
];
```

Field names differ per library (`password` / `auth` / `authorization`) — check your
client's docs. Add multiple nodes so your bot can fail over when one goes offline.

## Credits / Sources

All credit goes to the original hosts and list maintainers who publish these nodes:

- **Lavalink List** — https://lavalink.darrennathanael.com/ (list + REST API docs:
  https://lavalink.darrennathanael.com/rest-api-badges/ , API:
  https://lavalink-list.ajieblogs.eu.org/All)
- **AjieDev / Amane (Serenetia)** — https://github.com/AjieDev/Free-Lavalink
- **HeavenCloud** — https://heavencloud.in/service/public-lavalink-servers
- **Nazha** — https://github.com/knownasrazi/nazha-free-lavalink
- Individual node hosts credited on the Lavalink List pages: Jirayu, TriniumHost,
  Kasawa, GDjkhp, Vinster, Christian Rodríguez, MilloHost, Naig.

This repo only aggregates publicly published connection details with credit; it does
not host any node. If you run a node listed here and want it removed or updated,
open an issue/PR.

## Notes

- Passwords above are the **public** passwords published by the hosts themselves —
  treat everything played through a public node as public.
- Node availability changes fast; re-check the source lists for the live status.
- Last checked: **2026-12-31** (24 endpoints: 11 SSL, 9 non-SSL, 4 legacy v3/combined).
