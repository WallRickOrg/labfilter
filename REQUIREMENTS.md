# Labfilter requirements

## Baseline

- **Management and bridge** — Keep independent DHCP management and an
  unnumbered two-port transparent bridge. The guarded [apply playbook](ansible/playbooks/apply.yml)
  checks wired access, bridge membership and the loaded forward hook.
- **DNS and DHCP** — Run Pi-hole on wired management. Permit DHCP and
  both legs of Pi-hole DNS over TCP and UDP. Drop other port-53 traffic
  crossing the bridge. See [architecture](ARCHITECTURE.md).
- **Bridge restrictions** — Block common torrent ports before management
  exceptions. Preserve the VPN client's local and tunnel exceptions and
  public egress restrictions. Apply fixed and learned destination blocks
  to ordinary external traffic. See the [policy template](ansible/templates/nftables.conf.j2).
- **Monitoring** — Rate-limit allowed and blocked logs independently and
  forward to external monitoring. Persist learned GeoIP sets across reloads.
  See [GeoIP tests](tests/test_geo_blocker.py) and [operations](README.md).
- **Rebuild** — Use guarded Ansible with private inputs in the ignored
  environment file. Keep secrets and deployment addresses out of new examples.

## Local access change

The existing management source range includes the gateway. The requested LAN
exception accepts IPv4 traffic between two members of the wired /24 before
destination blocks, after DNS and torrent checks. Deployed through guarded
Ansible. Live verification confirmed both address matches, rule order, accepted
packets, management access, bridge forwarding and UDP/TCP Pi-hole resolution.
An individual client session still requires endpoint verification.
