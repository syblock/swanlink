# Changelog

## 1.8.2 — 2026-12-15

- Fix: `swanlink up` (and the routing repair it runs) aborted with "RTNETLINK answers: File exists" when `bypass geo` was on. With well over a thousand rules, `ip rule show | grep -q` died of SIGPIPE under `pipefail`, so swanlink thought the rule was missing and tried to add it again.

## 1.8.1 — 2026-12-15

- The interactive menu (`sudo swanlink`) covers the commands added since 1.5.0:
  - Server: adding a client with the reverse, relay or SSH method; deleting a client certificate; the TCP/TLS listeners (start, status, remove); reverse dialers (list, paste a `reverse accept` line, remove).
  - Client: `bypass` (add, remove, re-apply, and the country list: status, on, off, update); autostart on boot; `via` with no input shows the current method.
  - Everywhere: uninstall swanlink (on a server it also offers to remove the VPN server).

## 1.8.0 — 2026-12-15

- New `swanlink bypass geo on [CC]`: sends every IPv4 network of a country (default Iran) outside the tunnel, so Iranian IPs and domains hosted in Iran go direct. `geo off`, `geo update` and `geo status` manage it; the list is fetched from ipdeny.com (fallback ipverse) and cached in `/etc/swanlink`.
- Bypass rules are now added and removed in one batch (`ip -batch`, `iptables-restore`) instead of one process per rule.

## 1.7.3 — 2026-12-15

- Public IP lookups (`status`, `up`, the client's post-install check, relay hints) try api.ipify.org, icanhazip.com and checkip.amazonaws.com in turn. Where ipify is blocked, `status` showed "Public IP: unknown" even with a working tunnel.

## 1.7.2 — 2026-12-09

- Fix: a TCP stream (`--reverse`, `serve`, `--via-ssh`) could stay "established" on both ends while a filter silently dropped its data, so `up` failed until the service was restarted by hand. Seen with `--reverse` after a client was down for a few hours. Both ends now send a heartbeat every 10 s, and a side whose peer sends heartbeats drops the stream after 40 s of silence; the server's reverse dialer then reconnects. Unacknowledged data also ends a stream after 30 s. Ends still on an older helper keep working, without the timeout.
- `swanlink update` now refreshes `/etc/swanlink/udptcp.py` and restarts the services that use it. Updating from 1.7.1 or older runs the old `update`, so run `sudo swanlink helper-refresh` once afterwards. Update both the server and the clients.
## 1.7.1 — 2026-12-09

- Fix: `bypass add` and `bypass apply` stopped with "RTNETLINK answers: File exists" when two entries resolve to the same address (two hostnames on one server). Each address now gets its rules once.

## 1.7.0 — 2026-12-09

- New: `swanlink bypass add|remove|list|apply` on a client sends traffic to chosen hosts, IPs or CIDRs directly, outside the tunnel, for the host and its Docker containers. Everything else still goes through the VPN. Hostnames are resolved again each time the tunnel comes up. Works on clients provisioned by any version after `swanlink update`; the client command from the server is unchanged.
- `swanlink status` on a client lists the bypassed destinations. `swanlink remove` also removes the bypass rules and list.

## 1.6.3 — 2026-12-09

- `reverse offer`: only one offer runs at a time. A second one used to see the first one's ports as taken and offer almost nothing; it now stops with the first one's pid.
- `reverse offer`: Ctrl-C or any failure now closes the ufw rules it opened and restarts the paused reverse helper. Rules left by an offer that was killed hard are removed at the next offer (only rules marked `swanlink-offer`).

## 1.6.2 — 2026-12-09

- Fix: `reverse offer` on a client already using the reverse method left out its current port, because swanlink's own helper still listens there (also after `down`). It now pauses the helper during the offer, so that port is offered too, and starts it again if the offer fails.

## 1.6.1 — 2026-12-09

- Fix: `reverse offer`, `test` and switching away from `reverse` could delete a ufw rule the user had added for the same port and server IP. swanlink now only deletes rules it added (marked with its comment) and leaves existing rules alone. It never adds or deletes rules other than "PORT/tcp ALLOW from the VPN server".
- Ports used by something else are no longer offered or used: `reverse offer`, `via reverse`, `test` and `serve` skip or refuse TCP ports that have a listener, or that iptables NAT forwards elsewhere (Docker, port forwards). The server's per-client UDP port and the test's UDP port also skip ports in use.

## 1.6.0 — 2026-12-09

- New: `swanlink reverse offer` on a client finds a port the server can dial, so you don't pick one by hand. The client listens on common web/CDN ports and every port ufw allows (opened to the server only), and prints a `swanlink reverse accept ...` line. Pasted on the server, it tests every port, keeps only those where data gets back, dials the fastest, and the client switches to the reverse method by itself. Works on clients provisioned by any version after `swanlink update`.
- The client picks the address the server should dial from its own default route when that address is public, instead of an IP-echo service, which names the shared gateway on some networks.

## 1.5.1 — 2026-12-09

- Clients provisioned before 1.5.0 now find `swanlink serve` without a new command from the server: `swanlink test` and `via auto` also try tcp and tls on the default ports (14501, 14502) when the client has no `/etc/swanlink/client.env`. So on an old client, `sudo swanlink update && sudo swanlink via auto` is enough for tcp/tls. Reverse still needs a new command (`swanlink show <name> --reverse ...`), because only the server knows the client's token.

## 1.5.0 — 2026-12-09

- New: several ways to reach the server, for networks that drop IKEv2. All of them carry the same IKEv2 and IPsec packets, so the whole host and Docker still go through the VPN.
  - `swanlink serve` on the server accepts IKEv2 inside TCP (port 14501) and TLS (port 14502). Replaces `bridge-server`, which speaks the same protocol on its TCP port.
  - `swanlink add <name> --reverse HOST[:PORT]`: the server dials the client (default port 14503), for networks that block connections out but allow them in. The client accepts only the server, which proves itself with a per-client token. `swanlink reverse list|remove` manages the dialers; `revoke` and `delete` remove them.
  - `add --relay ADDR` (repeatable) offers relays as methods.
- When the server offers more than the direct method, the one-line client command also installs swanlink on the client, tests every method and connects through the best one. Otherwise it is the same command as before (byte for byte).
- New client command `swanlink test`: sends IKEv2 requests through every method and shows replies and round-trip time. `swanlink via` takes `auto`, `tcp`, `tls` and `reverse`.
- `add --no-auto` prints the plain direct command.

## 1.4.2 — 2026-12-08

- Fix clients where `status` says the tunnel is up but traffic still goes out directly. strongSwan adds its `lookup 220` routing rule only when charon starts, and systemd-networkd deletes rules it didn't create whenever it reconfigures a link (DHCP renew, `netplan apply`). New clients now get `/etc/systemd/networkd.conf.d/swanlink.conf` (`ManageForeignRoutingPolicyRules=no`, `ManageForeignRoutes=no`), and the up/down hook adds the rule back on every connect.
- Existing clients: `sudo swanlink up` (or `via`) installs the networkd setting, adds the rule to the up/down hook and restores the missing rule, without a new command from the server.
- `status` shows "up, but traffic bypasses it" when the tunnel is up but the rule is missing. `remove` deletes the networkd setting.

## 1.4.1 — 2026-11-29

- Fix `down`, `remove` and `via` hanging for minutes when the server can't be reached. `ipsec down` waits for the server to confirm the delete; swanlink now stops waiting after 10 seconds.

## 1.4.0 — 2026-11-29

- New server command `bridge-server [PORT]`: the VPN server accepts SSH-bridged clients on a TCP port (default 14501) and hands their IKEv2 to Libreswan. The bridge machine then needs no helper, only an ssh port forward: `swanlink bridge ... --tcp-port 14501`, or `RemoteForward 127.0.0.1:14501 <server>:14501` in `~/.ssh/config`. Each connection gets its own UDP socket, so it serves any number of clients. `status` on the server shows it.

## 1.3.0 — 2026-11-29

- New client command `via`: `swanlink via direct`, `via ssh` or `via <relay>` switches how an existing client reaches the server, without a new command from the server. It rewrites `right=` and the SSH bridge lines in `/etc/ipsec.conf`, adds or removes the bridge lines in the up/down hook, installs or removes the `swanlink-sshudp` helper, and restarts strongSwan. `swanlink via` alone shows the current status. Also in the client menu.

## 1.2.3 — 2026-11-29

- Fix `--via-ssh` clients stalling at `IKE_AUTH`. strongSwan started on port 500, then after NAT detection moved the remote port from the helper's 14500 to 4500, its own socket. The client now uses `leftikeport=4500` from the start, so the remote port stays at 14500.

## 1.2.2 — 2026-11-29

- Fix `--via-ssh` clients never connecting. strongSwan saw that the peer (`127.0.0.1`) is a local address and swapped the ends of the connection ("unable to resolve %any"). The client command now sets `charon.plugins.stroke.allow_swap = no` in `/etc/strongswan.d/swanlink-sshbridge.conf`.
- Fix the SSH bridge dropping strongSwan's first IKE messages. They leave from port 500 without the non-ESP marker that the server's UDP 4500 expects, so the client helper now adds the marker and strips it from replies.

## 1.2.1 — 2026-11-29

- The client command and `relay` (when it installs nginx) no longer stop when `apt-get update` fails, for example when a third-party repo such as Docker's answers 403. They print a warning and install from the cached package lists. If a package really can't be installed, `apt-get install` still stops the script.

## 1.2.0 — 2026-11-29

- New `add --via-ssh` and `bridge` for networks that block IKEv2 but allow SSH. The client's strongSwan talks to a local helper (`swanlink-sshudp`), which carries IKEv2 over an SSH reverse forward. `swanlink bridge <user@client> <vpn-server>`, run on a machine that can reach the server, sends it on to the server's UDP 4500. Docker traffic still goes through the tunnel. The default client command is unchanged.
- `status` on a `--via-ssh` client shows whether the bridge is connected.
- `remove` also removes the SSH bridge helper.
- Fix `status` printing an extra "unknown" line under "Autostart: disabled".

## 1.1.2 — 2026-11-14

- `add` and `setup` now delete the `NAME.p12`, `NAME.sswan` and `NAME.mobileconfig` files that hwdsl2's `ikev2.sh` exports to the home directory. They hold a copy of the client's private key and swanlink doesn't use them. Files that existed before the command ran are left alone. To get them back for a phone or laptop, run `sudo ikev2.sh --exportclient NAME`.

## 1.1.1 — 2026-10-24

- Fix `relay --iptables` failing with "relay-iptables.sh: No such file or directory" on a host where `/etc/swanlink` didn't exist yet.
- Fix `install.sh` ending with "tmp: unbound variable" after a successful install.

## 1.1.0 — 2026-10-24

- A swanlink client can now also be a relay. `relay` switches to `--iptables` on a client, because strongSwan holds UDP 500/4500. The relay keeps forwarding while the local tunnel is down.
- `relay` in nginx mode refuses to start when another process (for example charon) holds UDP 500/4500, instead of leaving nginx unable to listen.
- iptables relay: the DNAT rule skips packets coming from the VPN server, so the server's packets to a client running on the relay box are never sent back to the server.
- The client command refuses to run on an nginx relay.
- `status` shows both the client and the relay on a host that is both, and the client menu can add or remove a relay.

## 1.0.1 — 2026-10-23

- Fix shellcheck SC2015 warnings that failed CI: the certificate export check and the nginx reload during relay removal now use explicit `if` blocks. No behavior change.

## 1.0.0 — 2026-10-23

First release.

- `setup`: installs the IKEv2 VPN server through hwdsl2/setup-ipsec-vpn.
- `add` / `show`: print a one-line client command, copy it to the clipboard (local tools or OSC 52) and optionally save it to a file.
- `list`, `revoke`, `delete`: manage clients.
- Client side: `up`, `down`, `enable`, `disable`, `remove`. These also work with tunnels named `cgvpn` from the original script.
- Relay support: `relay <vpn-server>` forwards UDP 500/4500 through nginx (default) or iptables, and `add --via RELAY` creates clients that connect through it.
- `status` detects whether the host is a server, a relay or a client.
- `update`, `uninstall`, and an interactive menu.
- `install.sh` installs in one line and can run a command right after (`bash -s -- <command>`).
