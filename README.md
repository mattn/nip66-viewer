# nip66-viewer

A single-file, dependency-free web viewer for
[NIP-66](https://github.com/nostr-protocol/nips/blob/master/66.md) relay
discovery events (`kind 30166`).

Point it at any relay (default `wss://yabu.me`) and it queries `30166` events
over a raw WebSocket — no build step, no libraries — and shows the reported
relays in a sortable, filterable table. It is the **consumer** side of NIP-66;
see [nip66-reporter](https://github.com/mattn/nip66-reporter) for the monitor
that publishes those events.

## Usage

Just open `index.html` in a browser:

```sh
xdg-open index.html
```

It auto-connects to the default relay on load. Change the relay URL in the top
bar to view reports stored on a different relay.

## Features

- **Per-relay aggregation** — one row per relay even when many monitors report
  it; each value comes from the latest report that has it, and the number of
  reporting monitors is counted.
- **Sort & filter** — sort by latency (`rtt-open`/`rtt-read`), supported NIP
  count, monitor count, country, etc.; filter by text and toggle
  *clearnet only* / *no-auth only* / *free only*.
- **Row details** — click a row for the full NIP list, requirements, ISP,
  geohash, and the relay's complete NIP-11 document.
- **Honest country column** — prefers the NIP-11 self-declared
  `relay_countries`, falls back to the monitor's geo-IP observation, and flags
  relays behind an anycast CDN (Cloudflare/Fastly/Akamai) as unknown location
  rather than showing the CDN edge's country.

## License

MIT

## Author

Yasuhiro Matsumoto (a.k.a. mattn)
