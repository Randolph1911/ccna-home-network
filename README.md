# My Home Network in Cisco Packet Tracer

A map of the devices in my home, built in Cisco Packet Tracer 9.0.1 to practice the basics from my CCNA class.

![My home network in Packet Tracer](home-network.png)

## What I built

One home router, standing in for my Xfinity gateway, connects 12 devices in four rooms.

| Room | Devices | Connection |
|---|---|---|
| Mother's Room | TV, phone, tablet | Wi-Fi |
| Office | Laptop | Wi-Fi |
| Office | Printer | Ethernet cable |
| Living Room | TV | Wi-Fi |
| Living Room | Chewbacca's PS5 (my dog's console 🐕🎮) | Ethernet cable |
| My Room | TV, phone, tablet, laptop | Wi-Fi |

## Steps

1. Placed a **HomeRouter-PT-AC** (PT = Packet Tracer model, AC = Wi-Fi 5 / 802.11ac).
2. Added end devices and named each one.
3. Swapped the laptops' Ethernet cards for **WPC300N** Wi-Fi cards (power off, swap module, power on).
4. Connected the printer and PS5 to the router's **LAN** ports with **copper straight-through** cables. I did not use the Internet (WAN) port.
5. Set every device to **DHCP** so the router hands out addresses (192.168.0.x, gateway 192.168.0.1).
6. Pinged between devices to test the network, using Packet Tracer's envelope tool (Simple PDU). Both pings worked:
   - Chewbacca PS5 → My Laptop: **Successful**
   - Mom Phone → Office Printer: **Successful**

## What I learned

- **LAN vs WAN:** the router's Ethernet ports face inside the house (LAN). The Internet port faces the outside world (WAN).
- **DHCP vs static:** DHCP lends an address automatically, as a lease. A static address is typed in by hand and doesn't change.
- **MAC vs IP:** a MAC address is built into the network card and stays with the device. An IP address depends on the network the device joins.
- **Link lights:** green means the link is up. Orange means the port is still starting up.

## Files

- `home-network.png`: screenshot of the finished network
