# Choosing who plays

Setup asks "who connects to this server". The answer decides which address the servers give to the game client. You can change it later: stop the servers and open **Settings**, **Network** in the panel, or run `tposeidon setup` again.

| Choice | Setup name | Use it when | What you do |
|---|---|---|---|
| This PC only | `local`, **Only this computer** | You play alone, or you test. | Nothing. The servers listen on 127.0.0.1. |
| Home or office network | `lan`, **Friends on my network** | Friends are on the same router or Wi-Fi. | Type this PC's address on the network. Allow the ports in the Windows firewall. |
| Internet | `internet`, **Anyone on the internet** | Friends are somewhere else. | Type your public IP or a domain name. Allow the ports in the firewall and forward them on your router. |

## The ports

Players need these TCP ports. These are the defaults. `tposeidon status` shows the ones you use.

| Port | Server |
|---|---|
| 9980 | Lobby (login). The game client always uses port 9980 for the lobby. Do not change it. |
| 10006 | Channel (character select) |
| 13336 | System (chat, friends, party, guild) |
| 22006 | Game server 1 |
| 23006 | Game server 2 |
| 9990 | Item shop and the web port. Open it if the item shop is on. Friends who use the launcher also log in through this port. |

Open only these ports. Do not open 16646 (the Master server) and never open 5432 (PostgreSQL).

## Option 1. Only this PC

1. In setup choose **Only this computer**.
2. Run `tposeidon start`, then `tposeidon play`.

That is all.

## Option 2. Friends on your network (LAN)

1. Find this PC's address on your network. Open `cmd` and type `ipconfig`. Look for "IPv4 Address", for example `192.168.1.20`. Setup also proposes an address.
2. In setup choose **Friends on my network** and type that address.
3. Allow the ports in the Windows firewall (see below).
4. Your friends connect to that address. See [Playing and the launcher](Playing-and-the-launcher).

Tip: set a fixed address for this PC in your router, so the address does not change. If it changes, your friends cannot connect until you change it in **Settings**, **Network**.

## Option 3. Players over the internet

1. Find your public address. This is the IP address the internet sees, or a domain name that points to your PC. Your internet provider or your router's status page shows the IP address. A home address can change after a router restart, so a domain name that you keep up to date is better.
2. In setup choose **Anyone on the internet** and type that address or domain. Do not type `http://` and do not type a port.
3. Allow the ports in the Windows firewall (see below).
4. Forward the ports on your router (see below).
5. Read [Hosting securely](Hosting-securely) before you tell people the address.

### Think before you host from home

Your home IP address ends up in every player's client, so anyone can find it. If someone floods it, your whole household loses its internet. The connection guard in tPoseidon cannot stop a flood that fills your internet line. If you host for strangers, rent a small server instead. See [Hosting securely](Hosting-securely).

## Windows firewall

The first time a server starts listening, Windows asks to allow it. Allow the tPoseidon programs and nothing more.

To add the ports by hand:

1. Press the Windows key and type `Windows Defender Firewall with Advanced Security`. Open it.
2. Click **Inbound Rules**, then **New Rule...**.
3. Choose **Port**, then **Next**.
4. Choose **TCP**. In "Specific local ports" type `9980,10006,13336,22006,23006,9990`. Press **Next**.
5. Choose **Allow the connection**. Press **Next** twice.
6. Give it a name, for example `tPoseidon`, and press **Finish**.

If your item shop is off, leave out 9990.

On Linux with ufw: `sudo ufw allow 9980,10006,13336,22006,23006,9990/tcp`.

## Router port forwarding

Every router looks different. The steps are the same.

1. Open your router's web page. The address is often `192.168.1.1` or `192.168.0.1`. It is printed on the router.
2. Find "Port forwarding", "Virtual server" or "NAT".
3. For each port in the table above, add a rule: protocol TCP, external port = internal port, and the internal address = the LAN address of the PC that runs tPoseidon.
4. Save.

To test, ask a friend outside your network to connect. Testing with your own public IP from inside your network often fails on many routers, even when the forwarding is right.

## Behind a proxy

If players connect through a TCP proxy service, set the public address in setup to the proxy's address. The proxy must forward every port in the table. Read the "Behind a proxy" part of [Hosting securely](Hosting-securely).
