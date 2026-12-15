# swanlink

Set up an IKEv2 VPN server and connect other Linux servers to it, with one command on each side.

```text
 ┌──────────────────────┐   sudo swanlink add box1    ┌────────────────────────┐
 │  VPN server          │ ──────────────────────────▶ │ one-line command       │
 │  Libreswan + IKEv2   │                             │ (copied to clipboard)  │
 └──────────────────────┘                             └───────────┬────────────┘
            ▲                                                     │ paste
            │            IKEv2 / IPsec (all traffic)              ▼
            └──────────────────────────────────────── ┌────────────────────────┐
                                                      │ client server (box1)   │
                                                      │ strongSwan, host +     │
                                                      │ Docker traffic via VPN │
                                                      └────────────────────────┘
```

- **Server:** installs [hwdsl2/setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn) (Libreswan, IKEv2 with certificates).
- **Client:** `swanlink add <name>` prints one shell line. Paste it on any Debian or Ubuntu machine. It installs strongSwan, sets up the tunnel and sends **all** traffic through the VPN, Docker containers included. The command needs nothing else on the client: no files to copy, no `scp`.
- **Manage:** list, show again or revoke clients. On a client, bring the tunnel up or down.
- **Blocked networks:** if a client's network drops IKEv2, the server can offer more ways in: IKEv2 inside TCP or TLS, relays, or a reverse connection where the server dials the client. The client command then tests them all and uses the best one. See [Several ways to connect](#several-ways-to-connect).

## Quick start

**1. Install swanlink** (on the server, and on clients if you want `up`/`down` there):

```bash
curl -fsSL https://raw.githubusercontent.com/syblock/swanlink/main/install.sh | sudo bash
```

**2. Set up the VPN server:**

```bash
sudo swanlink setup
```

**3. Create a client and get its command:**

```bash
sudo swanlink add office-box
```

swanlink prints a line like this and copies it to your clipboard:

```text
echo H4sIAAAAAAACA+1a...== | base64 -d | gunzip | sudo bash
```

**4. Paste that line on the client machine.** It connects and then prints the client's new public IP. That IP should be your VPN server's IP.

You can also install and run a command in one step:

```bash
curl -fsSL https://raw.githubusercontent.com/syblock/swanlink/main/install.sh | sudo bash -s -- setup
curl -fsSL https://raw.githubusercontent.com/syblock/swanlink/main/install.sh | sudo bash -s -- add office-box
```

Run `sudo swanlink` with no arguments for an interactive menu.

## Commands

### On the VPN server

| Command | What it does |
|---|---|
| `swanlink setup [--dns NAME] [--ip ADDR] [--force]` | Install the IKEv2 VPN server |
| `swanlink add <name>` | Create a client and print its connect command |
| `swanlink show <name>` | Print the connect command for an existing client again |
| `swanlink list` | List clients |
| `swanlink revoke <name> [-y]` | Revoke a client; it can no longer connect |
| `swanlink delete <name> [-y]` | Delete a client certificate (does **not** revoke it) |
| `swanlink serve [--tcp-port N] [--tls-port N] [--no-tcp\|--no-tls] [--sni NAME]` / `status` / `remove` | Also accept IKEv2 inside TCP (default 14501) and TLS (default 14502). See [Several ways to connect](#several-ways-to-connect) |
| `swanlink reverse [list \| remove <name>]` | List or remove the reverse dialers set up with `add --reverse` |
| `swanlink reverse accept <name> <ip> <token> <ports>` | Paste the line from `reverse offer` on a client: test its ports and dial it on the best one |
| `swanlink bridge-server [PORT]` / `status` / `remove` | Accept SSH-bridged clients on TCP `PORT` (default 14501), so the bridge machine only needs an ssh port forward. See [Connecting through an SSH bridge](#connecting-through-an-ssh-bridge) |

Options for `add` and `show`:

| Option | Meaning |
|---|---|
| `--server ADDR` | The server's identity and address. Default: the server's IKEv2 ID (its DNS name or public IP) |
| `--via RELAY` | Connect through a relay at `RELAY` instead of straight to the server. See [Connecting through a relay](#connecting-through-a-relay) |
| `--via-ssh` | Connect through an SSH bridge, for networks that block IKEv2 but allow SSH. See [Connecting through an SSH bridge](#connecting-through-an-ssh-bridge) |
| `--relay RELAY` | Offer a relay as one more method for the client to test. Repeatable |
| `--reverse HOST[:PORT]` | Offer the reverse method: the server dials the client at `HOST:PORT` (default port 14503) |
| `--no-auto` | Print the plain direct command even when the server offers more methods |
| `-o, --out FILE` | Also save the command to `FILE` (mode 600) |
| `--raw` | Print only the command: no colors, no clipboard. Useful in scripts |
| `--no-copy` | Do not copy to the clipboard |
| `--no-sudo` | Generate `… \| bash` instead of `… \| sudo bash`, for clients without `sudo` that you log into as root |

### On a client

| Command | What it does |
|---|---|
| `swanlink up` | Bring the tunnel up |
| `swanlink down` | Bring the tunnel down. Traffic goes out directly |
| `swanlink enable` / `disable` | Turn reconnect on boot on or off (on by default) |
| `swanlink remove [-y]` | Remove the tunnel and its keys from this machine |
| `swanlink reverse offer [--ports LIST] [--ip ADDR]` | Let the server find a port it can dial this client on. Prints a line to paste on the server, then switches to the reverse method |
| `swanlink test` | Test every way this client knows to reach the server. Shows how many IKEv2 requests got an answer and the round-trip time |
| `swanlink via [auto\|direct\|tcp\|tls\|reverse\|ssh\|ADDR]` | Show or change how the tunnel reaches the server. `auto` tests every method and uses the best one. Keeps the certificate, so you don't need a new command from the server |
| `swanlink bypass [list \| add DEST... \| remove DEST... \| apply]` | Send traffic to some hosts, IPs or CIDRs directly instead of through the tunnel. See [Reaching some destinations directly](#reaching-some-destinations-directly) |
| `swanlink bypass geo [status \| on [CC] \| off \| update [CC]]` | Send every address of a country (default `ir`) directly. See [Reaching some destinations directly](#reaching-some-destinations-directly) |

The client commands also work on machines set up by the older version of this script, where the connection is named `cgvpn`.

You don't need swanlink on a client. Without it, you can manage the tunnel with strongSwan directly:

```bash
sudo ipsec status swanlink
sudo ipsec down swanlink
sudo ipsec up swanlink
```

### On a relay

| Command | What it does |
|---|---|
| `swanlink relay <vpn-server> [--iptables]` | Forward UDP 500 and 4500 to the VPN server. Uses nginx by default, or iptables if this host is also a client |
| `swanlink relay status` | Show the relay's mode, target and listening ports |
| `swanlink relay remove` | Remove the relay |

### On a bridge machine

| Command | What it does |
|---|---|
| `swanlink bridge <user@client> <vpn-server> [--port N \| --tcp-port N] [-- SSH_OPTIONS]` | Carry a `--via-ssh` client's IKEv2 traffic over SSH. No root needed. `--tcp-port` only forwards to a `bridge-server` |

### Both sides

| Command | What it does |
|---|---|
| `swanlink status` | Show server status and connected clients, or client tunnel state and public IP |
| `swanlink update` | Update swanlink to the latest version. Also refreshes the TCP helper (`/etc/swanlink/udptcp.py`) and restarts the services that use it |
| `swanlink uninstall [--vpn]` | Remove swanlink. `--vpn` also uninstalls the VPN server and **all** client certificates |
| `swanlink menu` | Interactive menu |

## Several ways to connect

Some networks drop IKEv2 (UDP 500 and 4500), and some drop every connection out to the VPN server while still letting connections in. The server can offer more ways to reach it. All of them carry the same IKEv2 and IPsec packets, so the whole host and its Docker containers still go through the VPN.

| Method | How it reaches the server | Set up on the server |
|---|---|---|
| `direct` | UDP 500/4500 to the server | always offered |
| a relay address | UDP 500/4500 through a relay | `swanlink relay` on the relay box, then `add --relay ADDR` |
| `tcp` | IKEv2 inside a TCP stream to port 14501 | `swanlink serve` |
| `tls` | the same stream inside TLS, so it looks like HTTPS, port 14502 | `swanlink serve` |
| `reverse` | the server dials the client on TCP, by default port 14503 | `add <name> --reverse CLIENT_IP[:PORT]` |
| `ssh` | through an SSH bridge | `add --via-ssh`, see [below](#connecting-through-an-ssh-bridge) |

When the server offers more than `direct`, the client command still is one line to paste, and it also:

1. installs swanlink itself on the client, the same version as the server (no download needed);
2. writes the methods to `/etc/swanlink/client.env`;
3. sends a few IKEv2 requests through every method and picks the one with the most answers, then the lowest round-trip time;
4. connects that way and prints the public IP, as usual.

Example: a client in a network that only allows connections in.

```bash
# on the VPN server
sudo swanlink serve                                  # optional: tcp + tls
sudo swanlink add box1 --reverse 203.0.113.50:8080   # dial box1 on TCP 8080
```

Paste the printed line on `box1`. It prints something like:

```text
==> Testing each way to reach 198.51.100.10
  METHOD             REPLIES  RTT      NOTE
  direct             0/4      -
  tcp                0/4      -        connect 112ms
  tls                0/4      -        handshake timed out
  reverse            4/4      104ms
 ✓  Best: reverse
```

**Let swanlink find the port.** You don't have to know which port the client's network lets in. On a client that already has a tunnel config (any version, after `swanlink update`):

```bash
sudo swanlink reverse offer
```

It listens on common web and CDN ports (8080, 80, 443, 8443, 2052–2096, ...) plus every TCP port ufw allows, opens them in ufw for the server only, and prints one line for the server:

```text
sudo swanlink reverse accept box1 203.0.113.50 <token> 8080,8443,8880,...
```

Ports that something else uses (a listener, or a Docker/iptables port forward) are never offered. swanlink only adds ufw rules of the form "PORT/tcp ALLOW from the VPN server", and later deletes only the ones it added; rules you already have, such as 22, 80 or 443, are left alone.

Paste it on the VPN server. The server tests every port, counting only those where data gets back (some filters let the connection open and then drop everything), sets up its dialer on the fastest one and tells the client. The client then switches to `reverse` by itself and closes the other ports. The offer waits 15 minutes. Options: `--ports 8080,9000` to offer only those, `--ip ADDR` if the server should dial a different address.

Later, on the client:

```bash
sudo swanlink test          # test again
sudo swanlink via auto      # switch to the best method now
sudo swanlink via tls       # or pick one yourself
```

Things to know:

- `serve` uses a self-signed TLS certificate. Clients don't check it: the IKEv2 certificate inside already proves the server's identity. `--sni NAME` sets the name clients send in the TLS handshake. `serve` opens its ports in ufw if ufw is active, and replaces `bridge-server`, since it accepts the same streams on its TCP port.
- For `reverse`, the client listens on the port and opens it in ufw for the server's IP only. The server proves itself with a per-client token from the command. Pick a port the client's network lets in; in some data centers only a few ports, such as 8080, are open. Each client keeps a fixed UDP port on the server (`127.0.0.2`), so restarting its dialer (`swanlink-reverse@NAME`) doesn't break the tunnel.
- `tcp`, `tls`, `reverse` and `ssh` run IPsec over TCP, so they are slower than UDP on lossy links. `auto` prefers UDP when both work about equally well.
- The server's methods are read when the command is made. After `serve` or a new relay, run `swanlink show <name>` and paste the new command on the client.
- Clients set up before 1.5.0: run `sudo swanlink update && sudo swanlink via auto`. It also tries `tcp` and `tls` on the default ports. For `reverse`, run `sudo swanlink reverse offer` on the client and paste its line on the server.

## Connecting through a relay

Clients can connect to a relay instead of the VPN server's IP. The relay only forwards encrypted IKEv2 packets (UDP 500 and 4500), so clients still leave the internet with the VPN server's IP.

```text
client ──UDP 500/4500──▶ relay (198.51.100.7) ──▶ VPN server (203.0.113.10) ──▶ internet
```

**1. On the relay box** (any Debian or Ubuntu machine that is not the VPN server, client or not):

```bash
curl -fsSL https://raw.githubusercontent.com/syblock/swanlink/main/install.sh | sudo bash -s -- relay 203.0.113.10
```

This installs nginx with its `stream` module and forwards both ports. Open UDP 500 and 4500 on the relay's firewall. To use kernel forwarding instead of nginx, add `--iptables`. It's lighter, and a systemd unit (`swanlink-relay`) restores the rules on boot.

The relay box can also be a swanlink client. Its strongSwan holds UDP 500 and 4500, so nginx can't listen there, and `relay` switches to `--iptables` on its own. The relay runs in its own unit, so it keeps forwarding while the local tunnel is down. The reverse order needs `--iptables` too: the client command refuses to run on an nginx relay.

If your nginx already has a `stream {}` block, swanlink stops and asks you to add `include /etc/nginx/swanlink/*.conf;` inside it, because nginx allows only one `stream` block.

**2. On the VPN server**, create clients that use the relay:

```bash
sudo swanlink add office-box --via 198.51.100.7
```

The client connects to `198.51.100.7` (`right=`) but still checks the VPN server's certificate identity (`rightid=203.0.113.10`).

The relay only changes the IP that clients connect to. IKEv2 traffic still looks like IKEv2, so a relay won't help on a network that blocks the protocol itself. For that case, see the next section.

## Connecting through an SSH bridge

Use this when the client's network blocks IKEv2 (UDP 500 and 4500) but you can still SSH into the client. Another machine, such as your PC, carries the client's IKEv2 packets over that SSH connection.

```text
client strongSwan ──UDP──▶ helper ──TCP──▶ ssh -R ══ SSH ══▶ your PC ──UDP 4500──▶ VPN server ──▶ internet
          127.0.0.1:14500        127.0.0.1:14501             swanlink bridge
```

The client still runs IPsec, so the whole host and its Docker containers go through the VPN, as with a direct connection. Your SSH session into the client keeps working, because replies to it leave from the host's real IP, which the tunnel doesn't capture.

**1. On the VPN server**, create the client with `--via-ssh` (or re-issue an existing one with `show`):

```bash
sudo swanlink add office-box --via-ssh
```

**2. On your PC** (any Linux or macOS machine with `ssh` and `python3` that can reach the VPN server over UDP), start the bridge and leave it running:

```bash
swanlink bridge admin@office-box 203.0.113.10
```

It opens `ssh -N -R 127.0.0.1:14501:127.0.0.1:14501 admin@office-box` and relays the packets to the server's UDP port 4500. If SSH drops, it reconnects every 5 seconds. Pass extra ssh options after `--`, for example `-- -p 2222 -i ~/.ssh/key`. To bridge several clients from one PC at once, give each one its own `--port`.

**3. Paste the client command on the client.** Besides the usual setup, it installs a small Python helper as the `swanlink-sshudp` service and points strongSwan at it (`right=127.0.0.1`, `rightikeport=14500`, `leftikeport=4500`, `forceencaps=yes`). Because `127.0.0.1` is a local address, it also sets `allow_swap = no` in `/etc/strongswan.d/swanlink-sshbridge.conf`, so strongSwan doesn't swap the two ends of the connection. `swanlink status` on the client shows whether the bridge is connected.

**Without a helper on your PC.** Run the UDP end on the VPN server instead, and your PC only forwards TCP:

```text
client helper ──TCP──▶ ssh -R ══ SSH ══▶ your PC ──TCP 14501──▶ VPN server: bridge-server ──UDP──▶ Libreswan
```

```bash
sudo swanlink bridge-server            # on the VPN server; open TCP 14501 in its firewall
```

Then on your PC, either run `swanlink bridge admin@office-box 203.0.113.10 --tcp-port 14501`, or skip swanlink there and add one line to the client's entry in `~/.ssh/config`. Every `ssh office-box` then carries the tunnel:

```text
Host office-box
    RemoteForward 127.0.0.1:14501 203.0.113.10:14501
    ServerAliveInterval 15
```

`bridge-server` gives each connection its own UDP socket, so it serves any number of clients. Anyone can connect to the TCP port, but they still need a client certificate, as with UDP 4500.

Things to know:

- The tunnel is only up while the bridge runs. Stopping it, or losing the PC's network, drops the client back to its normal connection.
- IPsec now runs over TCP, so expect it to be slower than a direct connection, especially on lossy links.
- The client's sshd must allow TCP forwarding (`AllowTcpForwarding yes`, the default).
- If the PC's network drops without closing the SSH session, the client's sshd keeps port 14501 until it notices, and new bridge connections fail with "remote port forwarding failed". The bridge retries on its own. To shorten the wait, set `ClientAliveInterval 15` and `ClientAliveCountMax 3` in the client's `/etc/ssh/sshd_config`.
- To switch an existing client, run `sudo swanlink via ssh` on it. To go back, run `sudo swanlink via direct`, or `sudo swanlink via 198.51.100.7` for a relay. `via` keeps the certificate, so you don't need a new command from the server. `swanlink remove` also removes the helper.

## Reaching some destinations directly

A client sends all its traffic through the VPN. Sometimes a few destinations should not go that way: a server in the client's own country that blocks the VPN server's IP, or a service that only accepts the client's own IP. `swanlink bypass` sends traffic to those destinations straight out of the client's own network, while everything else keeps using the tunnel:

```bash
sudo swanlink bypass add intranet.example.ir 185.105.239.0/24
swanlink bypass list
sudo swanlink bypass remove 185.105.239.0/24
```

- It covers the host and its Docker containers.
- Entries are IPv4 addresses, IPv4 CIDRs or hostnames. Hostnames are resolved when the rules are applied: on `add` and `remove`, each time the tunnel comes up, and on `swanlink bypass apply`. If a hostname's address changes, run `apply`.
- The list is kept in `/etc/swanlink/bypass` and survives reconnects and reboots. `swanlink status` shows it.
- It works on clients set up by any version: no new command from the server is needed. Run `sudo swanlink update` first if the client has an older swanlink.

**Whole country (geo list).** `sudo swanlink bypass geo on` sends every IPv4 address registered in Iran (about 1,700 networks) outside the tunnel. A domain hosted in Iran resolves to one of those addresses, so Iranian sites need no entry in the list, and an IP is covered the same way. Pass another two-letter code to use a different country (`geo on de`); one country at a time.

```bash
sudo swanlink bypass geo on        # fetch the list once and apply it
swanlink bypass geo                # status: on/off, networks, date
sudo swanlink bypass geo update    # refresh the list (ipdeny.com, or ipverse on GitHub)
sudo swanlink bypass geo off
```

The list is cached in `/etc/swanlink/geo-ir.zone` and is only downloaded by `geo on` (when missing) and `geo update`; reconnects and reboots reuse the cached file. The explicit list above still works alongside it, for example for an Iranian site hosted abroad. A `.ir` domain on a foreign CDN is not covered by the geo list; add it by name.

How it works: for each destination, swanlink adds a routing rule (priority 210, before the tunnel's table 220) that sends it to the main routing table. The kernel then uses the host's real IP as the source, which the IPsec policy doesn't cover, so the packet leaves directly. For containers, a `MASQUERADE` rule (comment `swanlink-bypass`) placed above the tunnel's SNAT rule gives them the real IP too. The first `add` also adds one line to the up/down hook, so the rules are rebuilt each time the tunnel comes up.

## Copying to the clipboard

`add` and `show` try these methods in order:

1. `wl-copy`, `xclip`, `xsel` or `pbcopy` if you run swanlink on a desktop.
2. **OSC 52**, a terminal escape sequence. Your terminal copies the text even over SSH. It works in iTerm2, kitty, WezTerm, Alacritty, Windows Terminal, foot and recent xterm. In tmux, run `set -g set-clipboard on`.

If neither works, copy the printed line by hand, or use `--out FILE` / `--raw`.

## What the client command does

The command is a gzip+base64 encoded shell script that contains the client certificate, its private key and the CA certificate. On the client it:

1. Refuses to run if Libreswan is running, which means the machine is a VPN server.
2. Moves a leftover, stopped Libreswan `ipsec` binary aside so `ipsec` means strongSwan.
3. Installs `strongswan`, `strongswan-starter`, `libcharon-extra-plugins`, `iptables` and `iproute2`.
4. Backs up `/etc/ipsec.conf` and `/etc/ipsec.secrets` to `*.bak.<timestamp>`.
5. Writes the certificates, the key and a `swanlink` connection that sends `0.0.0.0/0` through the tunnel. The tunnel reconnects automatically (DPD and close restart, retries forever) and starts on boot.
6. Installs an up/down hook that:
   - adds `ip rule … suppress_prefixlength 0`, so LAN and Docker bridge routes stay local and only the default route uses the VPN;
   - SNATs Docker traffic (`172.16.0.0/12`) to the VPN virtual IP, so containers also go through the tunnel;
   - clamps TCP MSS to 1360 to avoid MTU black holes;
   - adds strongSwan's `lookup 220` routing rule again if something removed it.
7. Tells systemd-networkd not to delete routing rules and routes it didn't create (`/etc/systemd/networkd.conf.d/swanlink.conf`). Without this, a DHCP renew or `netplan apply` can leave the tunnel up while traffic bypasses it.
8. Starts the tunnel and prints the host's public IP. If Docker is installed, it also prints a container's public IP.

## Requirements

- **Server:** any OS supported by [setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn#requirements): Ubuntu, Debian, CentOS/Rocky/Alma, Amazon Linux, Alpine and others. Open UDP ports 500 and 4500.
- **Client:** Debian or Ubuntu, run as root or with `sudo`.

## Security notes

- **The client command contains a private key.** Treat it like a password. Don't paste it into chats or tickets, and don't commit it.
- hwdsl2's `ikev2.sh` exports `NAME.p12`, `NAME.sswan` and `NAME.mobileconfig` to the home directory whenever it creates a client, including the default `vpnclient` made during `setup`. swanlink deletes these right after `add` and `setup`, because they hold the private key and the client command doesn't need them. If you want them for a phone or a laptop, run `sudo ikev2.sh --exportclient NAME`. Installs older than 1.1.2 left them behind, so check `/root` and your home directory.
- Give each client machine its own name. If two machines use the same certificate, they keep disconnecting each other.
- Use `revoke` to cut off a client. `delete` only removes the certificate from the server, and a copy that was already handed out keeps working until it expires. A revoked name can't be used again.
- Before you pipe any script from the internet into `sudo bash`, read it. Both `install.sh` and `swanlink` are short, plain bash.

## Troubleshooting

| Symptom | Check |
|---|---|
| Client tunnel doesn't come up | `sudo journalctl -u strongswan-starter -n 50` on the client and `sudo journalctl -u ipsec -n 50` on the server. Make sure UDP 500 and 4500 are open on the server and its cloud firewall |
| Host IP is right but containers aren't | `sudo iptables -t nat -L POSTROUTING -n \| grep swanlink`. The SNAT rule must be there |
| Some sites hang (large pages, TLS) | MTU problem. Check that the `TCPMSS` rules exist in `iptables -t mangle -L -n` |
| `tcp`/`tls`/`reverse` client stays down | `swanlink status` on the client shows whether the stream is connected. On the server: `journalctl -u swanlink-serve` or `journalctl -u swanlink-reverse@NAME`. Run `swanlink test` to see which methods answer |
| `--via-ssh` client stays down | On the client: `swanlink status` shows the bridge state, and `journalctl -u swanlink-sshudp -n 20` should show "stream connected". If it doesn't, check the `swanlink bridge` output on your PC |
| Lost SSH to the client after connecting | Your SSH source is now routed through the VPN. Connect through the VPN server's IP, or add a route for your admin IP through the original gateway |

## Credits

The server side uses [hwdsl2/setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn) by Lin Song. The client side uses [strongSwan](https://www.strongswan.org/).

## License

[MIT](LICENSE)
