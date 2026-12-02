<div align="center">

<img src="./assets/hero.svg" alt="Ashen One — Artem Galan, platform engineer apprentice" width="100%"/>

</div>

```bash
$ whoami --verbose
> artem galan · platform engineer apprentice @ nine internet solutions
> linux, virtualization, networking · the stuff under everything else
> currently: tickets by day, my own datacenter server by night

$ cat /etc/motd
> i break things on purpose so they don't break on accident.
> linux every day, proxmox at night, soulslikes in between.
```

<br/>

<img src="./assets/stats.svg" alt="Character sheet — soul level 183" width="100%"/>

<br/>

## 🛡️ Equipment

**Daily drivers**

![Linux](https://img.shields.io/badge/Linux-0d1a36?style=for-the-badge&logo=linux&logoColor=7dd3fc)
![Arch](https://img.shields.io/badge/EndeavourOS%20·%20Arch-0d1a36?style=for-the-badge&logo=archlinux&logoColor=7dd3fc)
![KDE](https://img.shields.io/badge/KDE%20Plasma-0d1a36?style=for-the-badge&logo=kde&logoColor=7dd3fc)
![Bash](https://img.shields.io/badge/Bash%20·%20zsh-0d1a36?style=for-the-badge&logo=gnubash&logoColor=7dd3fc)
![Git](https://img.shields.io/badge/Git-0d1a36?style=for-the-badge&logo=git&logoColor=7dd3fc)
![Vim](https://img.shields.io/badge/Vim-0d1a36?style=for-the-badge&logo=vim&logoColor=7dd3fc)

**Infrastructure & virtualization**

![Proxmox](https://img.shields.io/badge/Proxmox-0d1a36?style=for-the-badge&logo=proxmox&logoColor=7dd3fc)
![ZFS](https://img.shields.io/badge/ZFS-0d1a36?style=for-the-badge&logo=openzfs&logoColor=7dd3fc)
![Docker](https://img.shields.io/badge/Docker-0d1a36?style=for-the-badge&logo=docker&logoColor=7dd3fc)
![Puppet](https://img.shields.io/badge/Puppet-0d1a36?style=for-the-badge&logo=puppet&logoColor=7dd3fc)
![Nutanix](https://img.shields.io/badge/Nutanix-0d1a36?style=for-the-badge&logo=nutanix&logoColor=7dd3fc)
![systemd](https://img.shields.io/badge/systemd-0d1a36?style=for-the-badge&logo=linux&logoColor=7dd3fc)

**Networking & security**

![OPNsense](https://img.shields.io/badge/OPNsense-0d1a36?style=for-the-badge&logo=opnsense&logoColor=7dd3fc)
![WireGuard](https://img.shields.io/badge/WireGuard-0d1a36?style=for-the-badge&logo=wireguard&logoColor=7dd3fc)
![Tailscale](https://img.shields.io/badge/Tailscale-0d1a36?style=for-the-badge&logo=tailscale&logoColor=7dd3fc)
![DNS](https://img.shields.io/badge/DNS%20·%20Mail-0d1a36?style=for-the-badge&logo=cloudflare&logoColor=7dd3fc)
![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt%20·%20TLS-0d1a36?style=for-the-badge&logo=letsencrypt&logoColor=7dd3fc)

**Code**

![Python](https://img.shields.io/badge/Python-0d1a36?style=for-the-badge&logo=python&logoColor=7dd3fc)
![Flask](https://img.shields.io/badge/Flask-0d1a36?style=for-the-badge&logo=flask&logoColor=7dd3fc)
![C++](https://img.shields.io/badge/C++-0d1a36?style=for-the-badge&logo=cplusplus&logoColor=7dd3fc)
![HTML](https://img.shields.io/badge/HTML%20·%20CSS-0d1a36?style=for-the-badge&logo=html5&logoColor=7dd3fc)

**Hardware & IoT**

![ESP32](https://img.shields.io/badge/ESP32%20·%20ESPHome-0d1a36?style=for-the-badge&logo=espressif&logoColor=7dd3fc)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-0d1a36?style=for-the-badge&logo=homeassistant&logoColor=7dd3fc)
![PC builds](https://img.shields.io/badge/PC%20builds-0d1a36?style=for-the-badge&logo=nvidia&logoColor=7dd3fc)

<br/>

## 💀 Bosses defeated

> Every one of these killed me at least once before it went down.

- **The only platform engineer in the room** — finished the Basislehrjahr as the best apprentice of the year.
- **A failing disk in a live RAIDZ2 pool** — found it with SMART, pulled it from the pool, swapped it in the datacenter, resilvered. No data lost.
- **The DNS zones that refused to die** — cleaned up the zones of a whole batch of blocked customer accounts, checking delegation, MX and A records one by one, so nobody lost their mail by accident.
- **Let's Encrypt vs. a firewall that kept resetting itself** — tracked it down to Puppet reverting a manual change, fixed it the right way in Hiera.
- **Encrypted dual boot without losing a byte** — Windows next to a LUKS2 + btrfs EndeavourOS install, headers backed up, keys preserved.
- **A datacenter server from scrap parts** — hidden disks behind a RAID controller, JBOD mode, ZFS, a router VM on its own public IP. Installed it myself.
- **Every PC I've built** — my own, my brother's, a friend's 9800X3D beast.

<br/>

## 🗺️ Side quests

| Quest | Loot | Status |
|-------|------|--------|
| **Personal data dashboard** · school project lead | Python, Flask, Docker, Tailscale. Pulls Last.fm, Steam, OpenDota, weather and system metrics into one self-hosted page. Led a team of three. | ✅ cleared |
| **[backloggd-covers](https://gitlab.com/artem_galan/backloggd-covers)** | Python tool that grabs covers for my whole Backloggd library via the IGDB API, so I can build tier lists without suffering. | ✅ cleared |
| **CO₂ sensor** | ESP32 + SCD30 + a tiny OLED, wired into Home Assistant with automations and a dashboard. Tells me when to open the window. | ✅ cleared |
| **Homelab** | Proxmox on mini PCs: Jellyfin, a backup server, a self-hosted Obsidian sync hub, game servers for friends over Tailscale. | 🔥 ongoing |
| **artemhousing01** | My own server in a real datacenter. ZFS RAIDZ2, OPNsense, the works. | 🔥 ongoing |
| **ssd-sync** | Automatic backups to an external SSD the moment it's plugged in, via a systemd path watcher and rsync. | 🔥 ongoing |
| **C++ era (2023)** | [Card validator](https://github.com/AshenOne17/simple-credit-card-validator) with Luhn, [blackjack](https://github.com/AshenOne17/simple-black-jack), a [login system](https://github.com/AshenOne17/login-registration-system), [CodeWars katas](https://github.com/AshenOne17/CodeWars). Where it all started. | 📜 archived |

<br/>

## 🔥 At the bonfire

*What I do when nothing is on fire (in the bad way).*

<table>
<tr>
<td width="50%" valign="top">

**🎮 Games**
- Soulslikes and anything with great boss design: **Sekiro**, **Dark Souls**, **Hollow Knight**
- Story that hits: **The Witcher 3**, **Divinity: Original Sin 2**, **The Last of Us**, **Mass Effect 2**, **Disco Elysium**
- Atmosphere over everything: **Signalis**, **Dead Space**, **Silent Hill 2**
- **Dota 2**, ~5000 MMR, love-hate relationship, mostly hate
- A modded **PSP** with an Evangelion theme and a horror library, because nostalgia
- Counting down to **Path of Exile 2**

</td>
<td width="50%" valign="top">

**🎧 Music**
- Blackgaze & atmospheric black metal — **Deafheaven**, **Sylvaine**
- Deathcore & heavy stuff — **Lorna Shore**, **Shadow of Intent**, **Loathe**
- Breakcore & atmospheric DnB — **Sewerslvt** (top 0.1% listener, send help)
- Rock that means a lot to me — **Skryabin**, **Okean Elzy**
- Game and film soundtracks on repeat
- I run a small **music review channel** on Telegram

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🌍 Been to**

🇮🇹 🇨🇦 🇬🇷 🇧🇬 🇪🇬 🇧🇪 🇩🇪 🇦🇹 and counting. I want to see a lot more.

</td>
<td width="50%" valign="top">

**🕹️ The buried dream**

I wanted to be a game designer before I wanted to be anything else. That dream isn't dead. It's just hollowed, waiting at a bonfire.

</td>
</tr>
</table>

<br/>

## 📜 Current quest log

- [x] Survive the üK on virtualization platforms
- [x] Rack my own server in a datacenter
- [ ] Turn this profile into something I'm proud of *(you're looking at it)*
- [ ] Publish my homelab and server setup as proper documentation
- [ ] Build a portfolio page
- [ ] Make something small and playable again

<br/>

<div align="center">

### Summon sign

<a href="mailto:artemgalan17@gmail.com"><img src="https://img.shields.io/badge/Email-0d1a36?style=for-the-badge&logo=gmail&logoColor=7dd3fc"/></a>
<a href="https://gitlab.com/artem_galan"><img src="https://img.shields.io/badge/GitLab-0d1a36?style=for-the-badge&logo=gitlab&logoColor=7dd3fc"/></a>
<a href="https://www.last.fm/user/AshenOne17"><img src="https://img.shields.io/badge/Last.fm-0d1a36?style=for-the-badge&logo=lastdotfm&logoColor=7dd3fc"/></a>
<a href="https://steamcommunity.com/id/slipknot01"><img src="https://img.shields.io/badge/Steam-0d1a36?style=for-the-badge&logo=steam&logoColor=7dd3fc"/></a>

<sub>Don't you dare go hollow.</sub>

</div>
