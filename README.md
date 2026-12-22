# shadowrocket-config

Kevin's personal Shadowrocket config: ACL4SSR rule sets + personal fixes, tuned for a single self-hosted node and China Unicom home broadband.

## Use

Shadowrocket → Config → + → paste:

```
https://cdn.jsdelivr.net/gh/XMarswalker/shadowrocket-config@main/shadowrocket-kevin.conf
```

The config auto-updates from this repo (`update-url`, via the jsDelivr mirror because raw.githubusercontent.com is unreliable from China; mirror cache can lag up to ~12 hours). It contains **no node and no subscription** — add your own proxy separately, then use Global Routing = Config.

## What is different from stock ACL4SSR

- **Tailscale coexistence**: `100.64.0.0/10` goes DIRECT and is *not* in `tun-excluded-routes`. Putting it in `tun-excluded-routes` installs a physical-interface route that hijacks Tailscale's utun and breaks SSH to tailnet machines.
- **Domestic CDN direct rules written inline** (Bilibili/Baidu CDN domains). Rule sets are downloaded from `raw.githubusercontent.com`, which is unreliable from China; a failed rule-set download silently disables its rules and domestic traffic leaks into the proxy. Inline rules + `GEOIP,CN,DIRECT` (no `no-resolve`, so domain connections are resolved and matched) are the safety net.
- **Rule sets via jsDelivr mirror** for the same download-reliability reason.
- **DNS**: foreign DNS (1.1.1.1 / 8.8.8.8) for proxy traffic, system DNS for direct traffic (`dns-direct-system = true`) so domestic CDNs return mainland nodes; `FINAL,PROXY,force-remote-dns` prevents DNS leaks for unmatched domains; `hijack-dns` catches hardcoded 8.8.8.8 queries.
- Personal direct entries for my own servers/domains — delete or replace them if you fork this.

## Notes

- IPv6 is off (`ipv6 = false`) to avoid IPv6 leaks on mainland networks.
- If domestic sites ever feel slow, first check in Shadowrocket whether the rule sets actually downloaded (Config → rule set refresh), then check the server's outbound destinations for China IPs.
