# Labfilter architecture

## Management plane

The system hostname `labfilter` and its independent management connection are
managed by Ansible. The management Ethernet interface uses DHCP, Wi-Fi is a
separate DHCP station, and SSH remains reachable through that path. Guarded
applies verify the configured management address before and after changes.

## Transparent bridge

`br0` is an unnumbered Layer-2 bridge composed of `eth0` and `eth1`:

```text
untrusted side ── eth0 ── br0 ── eth1 ── other side
```

The bridge has no management address, route, gateway, or DHCP profile.

After the DNS and BitTorrent checks, management and Tailscale sources
bypass destination deny sets. The same exception applies to IPv4 packets
whose source and destination both belong to the configured wired LAN.
Requiring both addresses keeps public egress subject to the VPN policy.
The torrent host at `192.168.2.9` is deliberately narrower: ICMP, the
WireGuard UDP/51820 outer flow, and local/Tailscale destinations are allowed,
while direct public IPv4 egress is dropped. This keeps torrent traffic inside
the VPN without attempting to inspect the encrypted tunnel payload.
Independently, common BitTorrent ports `6881-6889` and `51413` are dropped in
both TCP and UDP directions for all bridge sources before management
exceptions. This port policy cannot identify torrent sessions using arbitrary
ports or encrypted VPN payloads.

## Native Pi-hole service

Pi-hole is installed natively on Labfilter through guarded Ansible and uses
only the wired management interface `eth2` and its reserved DHCP address. It
does not use Wi-Fi, add an address to `br0`, or install a Docker runtime on the
inline bridge appliance. DNS and the web interface are restricted to the
management address. The external Docker Compose Pi-hole deployment is retired.

## Packet filtering

Ansible owns the `bridge`-family nftables table `labfilter` and its `forward`
hook. The policy drops the controller-resolved fixed test destinations and the
persistent IPv4/IPv6 sets learned by the hourly GeoIP job, then accepts all
other transparent bridge traffic. The source-based management exceptions are
evaluated first so destination filtering cannot cut off local or Tailscale
administration. Each deny chain logs a
rate-limited `LABFILTER_BLOCKED` prefix, then drops unconditionally; log
rate-limiting can never turn a deny into an allow. The apply validates nftables
syntax before replacing only this dedicated table, so unrelated firewall tables
are not flushed.
DNS is explicitly allowlisted to the native Pi-hole address on the wired
management interface. UDP and TCP queries addressed to Pi-hole, matching
responses from Pi-hole, and Pi-hole's own upstream queries and responses are
accepted. All other UDP/TCP port-53 traffic crossing the transparent bridge is
logged and dropped. The upstream exceptions are required because the observed
Pi-hole resolver traffic can cross the bridge forward hook with the configured
management source address and an ephemeral source port.
DHCP client requests and server replies (`UDP/68→67` and `UDP/67→68`) are also
explicitly accepted before destination filtering so broadcast address
assignment can cross the transparent bridge.

The repository includes `scripts/validate-torrent-block.sh` for a client-side
check. It sends probes to the common BitTorrent ports and verifies the live
`block_torrent` counter through Ansible; it is not a complete detector for
arbitrary-port, encrypted, or VPN-encapsulated torrent traffic.

The GeoIP job queries only aggregations of `destination.ip` and
`destination.geo.country_iso_code` from the preceding 12 hours. Destinations in
`192.168.0.0/16`, the US, or Canada are excluded. Other and unknown locations
are retained in a root-owned JSON inventory and a generated nftables include,
grouped by location. The job compares that inventory with the live sets and
adds only missing unique elements. This keeps first-added dates stable and
restores policy after a reload without replacing the static table hourly.

## External blocked-traffic monitoring

The monitoring stack runs on a separate Docker server, not on Labfilter:

```text
br0 blocked packet
        │ nftables kernel log: LABFILTER_BLOCKED
        ▼
Labfilter rsyslog ── management path/UDP ──> remote Logstash
                                             │
                                      private Compose network
                                             │
                                  Elasticsearch ──> Kibana
```

Labfilter Ansible installs only rsyslog and a filter that forwards matching
kernel messages to the configured remote Logstash host. It does not install,
start, or configure Docker or Compose. The stack definition, Logstash pipeline,
and ILM bootstrap are in the independent `/workspace/monitoring` project and are
operated on the Docker server. The reusable project retains the `monitoring`
Compose identity and persistent named volumes for Labfilter while allowing
additional pipelines and dashboards.
The Docker server's firewall must restrict UDP/5514 to Labfilter. Elasticsearch
must be reachable over the independent management path for the scheduled
query, but TCP/9200 must be restricted to Labfilter and trusted administrators.
Kibana binds to its configured management address. ELK traffic does not
traverse Labfilter's `br0` hook.

The external stack uses persistent named Docker volumes and rolls the
blocked-event write alias every seven days without deleting older data. Elastic
security is disabled for this initial trusted-home-network deployment. Add
authentication and encrypted transport before exposing it more broadly.

## Safety and rebuild rules

- All Labfilter target changes go through guarded `ansible/playbooks/apply.yml`.
- Protected applies require explicit confirmation, local-access permission, and
  network-change permission.
- The playbook validates the rendered nftables policy before reload and checks
  management reachability, bridge membership, and the loaded policy afterward.
- No real forwarding test is inferred from controller SSH; test both bridge
  sides separately.
