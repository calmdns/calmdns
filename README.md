<p align="center">
  <img src="frontend/logo.svg" width="96" alt="Calm DNS logo">
</p>

<h1 align="center">Calm DNS</h1>

<p align="center">
  <strong>Take control of your home's DNS.</strong><br>
  Install with one command, set up on an interactive screen.<br>
  Block ads, scams and dangerous sites. Turn off one person's internet at bedtime.<br>
  Lock distractions away with Focus mode. Give everyone their own profile.<br>
  Encrypted DNS with free certificates. No cloud, no subscription. Built on AdGuard Home.
</p>

<p align="center" id="languages">
  🌍 <strong>Available in 8 languages</strong><br>
  English · Deutsch · Français · Español · Italiano · Português · 日本語 · العربية<br>
  <sub>Starts in your browser's language. Want another language, or found a mistake? <a href="https://github.com/calmdns/calmdns/issues">Let us know</a>.<br>
  Portuguese, Japanese and Arabic haven't been checked by native speakers yet, so corrections are very welcome.</sub>
</p>

<p align="center">
  <img src="demo.gif" width="800" alt="One command installs Calm DNS, the setup runs on an interactive screen, then the dashboard opens"><br>
  <sub>Sped up and made with example data</sub>
</p>

> [!TIP]
> **Official download:** Calm DNS is published only here on GitHub, at [github.com/calmdns/calmdns](https://github.com/calmdns/calmdns).
> Please don't download it from other sites, so you can be sure you have the original, up-to-date version. You'll find its SHA-256 on the [Releases page](https://github.com/calmdns/calmdns/releases).

> [!NOTE]
> Calm DNS is an early release. Try it on a spare computer before you put your whole home on it.

## Quick start

Made for Ubuntu, Debian, Linux Mint, Fedora, RHEL, Rocky, AlmaLinux, Oracle Linux, Amazon Linux, Arch, openSUSE and similar systems
([see the list](#supported-linux-systems)):

```bash
git clone https://github.com/calmdns/calmdns.git calmdns-installer
cd calmdns-installer
sudo python3 calmdns.py
```

1. Type `y` to confirm. The installer sets up Docker, AdGuard Home and Calm DNS.
2. Open the address shown in the terminal.
3. Follow the setup on the screen. That's it. At the end, Calm DNS checks itself and shows you whether everything works.

**Everything is in one file.** You can also download only `calmdns.py` from the Releases page and run it the same way. It installs Calm DNS in the `calmdns`
folder in your home folder. To update, run a newer `calmdns.py`; your settings are kept.
It holds all source files as plain text, so you can read everything first. Only the sounds at its end are encoded.
To look at the files without installing: `python3 calmdns.py --dir preview --unpack`.

See [Install](#install) for details.

## Why Calm DNS?

AdGuard Home is a powerful DNS blocker, but setting it up means working with Docker, ports, blocklists and filter rules.
Calm DNS installs it for you, asks a few questions and gives your family a panel they can understand.

- **No filter rules to write.** Every protection is a switch.
- **A profile for each person.** Your child, your work laptop and you can all have different rules.
- **No subscription, no cloud account.** The panel, its settings and your DNS history stay on your computer.

## Highlights

- ✨ **Interactive setup in your browser:** choose with switches and cards, and Calm DNS configures AdGuard Home for you. It suggests blocklists for your computer's memory and device brands, and shows when your device is protected.
- 👨‍👩‍👧 **A profile for everyone**, with its own rules, statistics and password
- 📵 **Turn off a child's internet** now, on a timer or on a schedule
- 🎯 **Focus mode** that you can't cancel until the time is up
- 🛡️ **Protection from ads, trackers, scams and dangerous sites**, with switches instead of filter rules
- 🔄 **Update AdGuard Home from the panel**, with an automatic way back if something goes wrong

## All features

### 👨‍👩‍👧 Profiles and family

- **Profile types:** create Child, Work and Other profiles, and pick one on the "Who's using Calm DNS?" screen.
- **Safe defaults:** dangerous sites and risky domain endings are blocked in every new profile. Child profiles also start with adult sites blocked and safe search on.
- **Ready-made protection:** no need to know every switch. When you add a profile, pick what fits: Younger child, Teenager, Safe work, Fewer distractions or Extra careful (for someone new to the internet). Every setting can be changed later.
- **Private profiles:** when you create a Work or Other profile, choose whether the admin can open it, or hide it from the profile list. The admin can then only delete it, turn off its internet or set a new password. Child profiles always stay open to the admin.
- **Forgot your password?** The sign-in page sends a request to the admin, who sets a new one.
- **Own sign-in:** give a profile a password (at least 10 characters). Children can see their profile but can't change it. Owners of Work and Other profiles can change their own settings and password. Everyone sees only their own profile; only the admin can create profiles.
- **Internet off:** stop all sites and apps on any profile's devices with one switch, for a set time of up to 7 days, or at the same hours every week.
- **Devices at home:** see the devices using your DNS and choose a profile for each one.
- **Safe search:** hide explicit results, with a separate switch for each search engine and video site.
- **Category blocking:** block adult, gambling and piracy sites, each with its own switch.

### 🎯 Apps and focus

- **Block apps:** search for a service or browse by category, such as social media, messaging, games, streaming, shopping, AI and dating. Block one app or a whole category.
- **Focus mode:** block apps for up to 30 days. They unblock by themselves when the time is up.
- **Lock:** choose whether you can stop early. A locked session can't be cancelled in the panel, only made longer.
- **Weekly schedules:** block apps at certain hours, such as bedtime, or allow them *only* at certain hours. Schedules can be locked too, can run past midnight and follow daylight saving time.
- **Allow only these sites:** block everything on a profile except the sites you list.

### 🛡️ Protection

- **Ads and trackers** for the whole home
- **Dangerous sites:** phishing, scams, fake shops and known malware sites
- **Risky domain endings** that scammers often use, such as .zip, .top and .click
- **Look-alike addresses**, such as "example.com" written with a letter from another alphabet
- **Link shorteners** that hide where a link goes
- **VPN, proxy and DNS bypass:** blocks known services that apps use to get around your rules
- **DNS rebinding protection** stops websites from reaching your router, cameras and other home devices
- **Device tracking:** blocks usage data that phones, computers, TVs and streaming devices send to their makers
- **Pause protection** for one profile while blocked apps and Focus mode stay in place

### ✏️ Your own rules

- **Block or always allow** any site, including its subdomains, for each profile
- **Block a whole domain ending**, such as .xyz
- **Custom DNS:** send a name such as `nas.home` to a device on your network
- **Shared blocklists:** choose from AdGuard's catalog or add a list by its address. Turn lists on and off, delete your own, and see rule counts and update times.

### 📊 Statistics and privacy

- **Today's totals** and an hourly chart of the last 24 hours, for each profile
- **Why sites were blocked:** ads, dangerous sites, adult content, apps, your own rules and more
- **Most visited and most blocked** sites, recent activity, devices, DNS servers and response times
- **You choose how long history is kept.** On a new AdGuard Home, it starts at 24 hours.
- **Turn off history** for a profile, download it as a CSV file, or delete statistics for one profile or everyone

### ✨ Setup

- **One installer** for Docker, AdGuard Home and Calm DNS. It also helps free port 53 and can connect to an AdGuard Home you already have.
- **Step-by-step setup** with an opening animation, optional music and button sounds
- **Memory check:** see how much memory your computer has, choose how much to use and get blocklists that fit
- **DNS providers:** choose Cloudflare, Google, Quad9 or AdGuard. Each is tested first and encryption is used when your network allows it.
- **DNS modes:** load balancing, parallel requests or fastest IP address
- **Speed and cache settings** with suggested values already filled in
- **Connection test** that tells you when your device is protected
- **Final check that runs by itself:** AdGuard Home, the blocklists, the DNS ports and encrypted DNS from your device. If a port is blocked, it tells you which address to use instead. Browsers can't test port 53 from outside, so for that you run one short command. You can repeat the check in the panel at any time.

### 🔒 Encrypted DNS (optional)

- **Use your own domain** for DNS over HTTPS and DNS over TLS, at home only or outside it too
- **HTTPS for the dashboard:** turn it on in the setup screen and Calm DNS sets up nginx with your domain's certificate on port 8443. The dashboard can have its own address, such as `calm.example.com:8443`, next to `dns.example.com` for your devices. AdGuard Home and your other nginx sites aren't touched.
- **Free Let's Encrypt certificate:** the setup shows which DNS records to add, checks them and installs the certificate
- **Automatic renewal** for domains on Cloudflare, plus a reminder window with a "Renew now" button and a `renew_cert.py` script
- **A DNS address for each profile**, so it's recognized even when the device's IP address changes
- **Guides** for iPhone, iPad, Mac, Windows, Android, Linux, PlayStation, Xbox, OpenWrt, TP-Link and other routers, with a ready-made profile to download for Apple devices

### ⚙️ Management and security

- **Admin page:** search profiles, set a new password, sign them out on all devices, turn their internet on or off, or delete them
- **Safe updates:** settings are backed up first. If the new AdGuard Home doesn't answer, the previous version and settings come back.
- **Fresh lists:** profile protection lists are checked every 6 hours and shared blocklists every 12 hours
- **Sign-in protection:** after 5 wrong passwords a name locks for 30 minutes for the address that tried, so strangers can't lock you out. Addresses that try many names are locked too. Short and common passwords aren't accepted, and panel passwords are stored only as salted hashes.
- **The installer runs as root, the panel doesn't.** The panel runs in the background as a normal user and starts with the computer. Only two small helpers do: one updates AdGuard Home, the other sets up nginx if you want HTTPS.
- **"Site blocked" page (optional)** for sites that use HTTP
- **Eight languages:** English, German, French, Spanish, Italian, Portuguese, Japanese and Arabic (with a full right-to-left layout). Is yours missing? [Let us know](#languages). Works on phones too and respects your reduced motion setting.

## What it adds to AdGuard Home

AdGuard Home does the blocking. Calm DNS adds:

| | AdGuard Home | With Calm DNS |
|---|:---:|:---:|
| Blocks ads and trackers for the whole home | ✅ | ✅ |
| Different settings for each device | ✅ | ✅ |
| Family profiles with their own sign-in | – | ✅ |
| Private profiles the admin can't open | – | ✅ |
| Timed internet off for a profile | – | ✅ |
| Focus mode with a lock | – | ✅ |
| Blocklists suggested for your memory and device brands | – | ✅ |
| Shows the DNS records you need, then gets a free certificate | – | ✅ |
| Installer that frees port 53 for you | – | ✅ |
| Update button when running in Docker | – | ✅ |

You can still open AdGuard Home's own dashboard whenever you need its advanced settings.

## Install

**You need** a Linux computer with systemd (such as Ubuntu, Debian, Fedora, Rocky, Arch or openSUSE), Python 3.10 or newer and an administrator password.
If your system comes with an older Python, the installer uses a newer one next to it or tells you how to add it.
It should stay on all day: while it is off, devices that use it for DNS can't open websites.

1. Get `calmdns.py` as shown in [Quick start](#quick-start) and open its folder in a terminal.
2. See what the installer would do. This only unpacks the files and installs nothing:
   ```bash
   sudo python3 calmdns.py --check
   ```
3. Install:
   ```bash
   sudo python3 calmdns.py
   ```
4. Open the address shown in the terminal and follow the setup.

The installer sets up Docker and the official AdGuard Home image if you don't have them. If another program is using port 53,
it shows you which one and asks before changing anything. It knows systemd-resolved, dnsmasq, BIND, Unbound, dnscrypt-proxy, Pi-hole,
NetworkManager's own DNS server and Docker containers. For ports 443, 853 and 5000 it asks about each program separately. If AdGuard Home
can't start, everything that was stopped is started again. The networks of virtual machines are never touched; you'll see how to change them yourself.

**To protect your home,** enter this computer's IP address as the DNS server in your router, or on each device.

| To do this | Run this in the `calmdns` folder in your home folder |
|---|---|
| Stop or start the panel | `sudo systemctl stop calmdns` / `sudo systemctl start calmdns` |
| See what the panel is doing | `sudo journalctl -u calmdns -n 50` |
| Set a new password if you forgot yours | `python3 reset_password.py` |

### Supported Linux systems

The installer recognizes your system and gets Docker the right way for it. You need systemd and Python 3.10 or newer.

| System | Where Docker comes from | Python |
|---|---|---|
| Ubuntu 22.04+, Debian 12+, Raspberry Pi OS 12+ | Docker's install script | Ready |
| Linux Mint, Pop!_OS and others based on Ubuntu or Debian | The system's own package | Ready on current versions |
| Fedora | Docker's install script | Ready |
| RHEL, CentOS Stream, Rocky, AlmaLinux, Oracle Linux | Docker's install script or package repository | On version 9, first run `sudo dnf install python3.12` |
| Amazon Linux 2023 | The system's own package | First run `sudo dnf install python3.11` |
| Arch, Manjaro, EndeavourOS | The system's own package | Ready |
| openSUSE Tumbleweed, Leap | The system's own package | On Leap 15, first run `sudo zypper install python311` |

**Not supported:** systems without systemd (such as Alpine, Void or Devuan), NixOS, Windows and macOS.

This is an early release and not every system has been tested yet. If something doesn't work on yours, please open an issue and include the output of
`sudo python3 calmdns.py --check`.

## Good to know

- **DNS blocking has limits.** It doesn't work on mobile data, and it can't remove ads served from the same address as the content, as on some video sites.
- **Changes can take a few seconds** while AdGuard Home reloads its lists.
- **Certificates renew by themselves only with Cloudflare.** They last at most 90 days. If your domain uses Cloudflare, save an API token once and Calm DNS renews them. Otherwise renew on the domain page before then.
- **The computer's owner is always in control.** A focus lock works in the panel, but someone who can sign in to AdGuard Home or change a device's DNS can get around it.
- **Some hosting providers block port 53.** The final check shows what gets through. Without port 53, add a domain and use encrypted DNS on ports 443 and 853. Routers and game consoles usually need port 53.
- **It isn't an antivirus.** It blocks known dangerous sites but doesn't remove viruses.
- **The panel opens only on the computer it runs on**, unless you turn on HTTPS with nginx in the setup screen. On a server with a public IP address, it opens on that address over
  unencrypted HTTP, so allow only your own IP address through the firewall.
- **What leaves your home:** DNS questions go to the DNS provider you choose. Blocklists and updates are downloaded from their publishers.

## Built with

[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) · [HaGeZi's DNS blocklists](https://github.com/hagezi/dns-blocklists) · [FastAPI](https://fastapi.tiangolo.com) · SQLite · plain HTML, CSS and JavaScript

Calm DNS is an independent project. It is not affiliated with or endorsed by AdGuard. AdGuard is a trademark of its owner.
