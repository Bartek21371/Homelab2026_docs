# Homelab 2026
*Homelab Infrastructure Documentation*
![](Attachments/Rackphoto.jpg)

## 1. About
This is my first homelab, which allow me to learn about networking,administration,devops.
Homelab helping me not only in learning but also provide services which allow me to save money on subscriptions or are usefull.

## 2. Infrastructure Overview
General diagram of infrastructure:![](Attachments/Homelab_Diagram_INF.svg)

### Tech stack

<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://img.icons8.com/?size=100&id=22813&format=png&color=000000"></td>
        <td><a href="https://www.docker.com/">Docker</a></td>
        <td>Docker for quick deploy applications</td>
    </tr>
	<tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/openwrt.svg"></td>
        <td><a href="https://openwrt.org/">OpenWrt</a></td>
        <td>OpenWrt replace stock firmware for more options like cli support or VPN support</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/proxmox.svg"></td>
        <td><a href="https://www.proxmox.com/en/">Proxmox</a></td>
        <td>Proxmox is virtualization platform that combine KVM virtual machines and LXC containers</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/navidrome.svg"></td>
        <td><a href="https://www.navidrome.org/">Navidrome</a></td>
        <td>Navidrome is self hosted streaming service for music</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/vaultwarden-light.svg"></td>
        <td><a href="https://vaultwarden.com/">Vaultwarden</a></td>
        <td>Vaultwarden is lightweight server for self-hosting manager of passwords/tokens etc.</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/pi-hole.svg"></td>
        <td><a href="https://pi-hole.net/">PiHole</a></td>
        <td>PiHole is ad blocker that acts like DNS sinkhole (I use Cloudflare for dns queries)</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/grafana.svg"></td>
        <td><a href="https://grafana.com/">Grafana</a></td>
        <td>Grafana for visualization and monitoring in RT (metrics from Prometheus)</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/prometheus.svg"></td>
        <td><a href="https://prometheus.io/">Prometheus</a></td>
        <td>Prometheus for storing metrics as time series and send alerts</td>
    </tr>
</table>

## 3. Network
Diagram of network:
![](Attachments/Homelab_network.png)

	Access of VLANs:
		VLAN 10 (Managment):
			+Allow-Mgmt-to-Proxmox
			+Allow-Mgmt-to-Navidrome
			+Mgmt-to-PiHole-Web
			+Allow-Mgmt-to-Proxmox-MonitoringVM
			-Don't have access to VLAN 20
			-Don't have access to VLAN 30
		VLAN 20 (Server):
			-Don't have access to VLAN 10
			-Don't have access to VLAN 30
		VLAN 30 (Clients):
			+Clients-to-PiHole-DNS
			-Don't have access to VLAN 10
			-Don't have access to VLAN 20
Tailscale(VPN)-working on proxmox host and VM(Ubuntu-docker,Monitoring) for access away of home. \
There is also MagicDNS from tailscale for services: \
  - Bitwarden(App on phone or extension on browser for using Vaultwarden) \
  - Substreamer(mobile app for navidrome) 

## 4. Hardware
🔴**LANBERG Open Rack 10″ 9U 280x300 mm** \
🔴**Patch panel Lanberg PPU6-9012-B 12 port 1U 10" cat.6** \
🔴**Shelf to rack 10" 310mm Lanberg (1U/254x180mm)** \
🟢**Mini PC**: \
  - Dell Optiplex 7040 \
  - CPU: i5-6500T \
  - RAM: 32GB 2666MHz DDR4 (Micron) \
  - SSD: 256GB (Samsung PM991a NVMe) \
  - HDD: 1TB (HDD-TOSHIBA_MQ01ABD100) \
🔵**Router TP-LINK Archer C6 v2.0** \
🔵**Switch TP-LINK SG108E** \
🟡**Power strip PDU RACK 10" 1U 16A 4xSCHUKO 1.8m Qoltec**
## 5. Features
- [ ] Done doing metrics for grafana with prometheus (Node-exporters, cadvisor?)
- [ ] Fix problem with Tailscale VPN that don't isolate VLANs
- [ ] Paperless-NGX (for documents)
- [ ] Make audit of security
- [ ] Cloudflare ??
- [ ] Home Assistant (connect Kilowatt-hour meter, maybe buy bulb wifi) but problem with wifi 2.4GHz
- [ ] SMARTD metrics for grafana
- [ ] Nextcloud ?
- [ ] NetBox (source of info of network)

