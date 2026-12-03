<h1 align="center">Surfshark One Pro - Privacy and Security Suite on Windows 10/11</h1>

<p align="center"><i>Surfshark One Pro bundles a VPN, antivirus scanning, an alternative ID generator, and breach monitoring into one Windows application. It is aimed at remote workers and privacy-conscious households who want several protective tools managed from a single dashboard.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0a7ea4?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Surfshark One Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://works-team.github.io/surfshark-one-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Surfshark One Pro

Surfshark One Pro is a subscription-based privacy and security suite from Surfshark that combines a VPN client with antivirus protection, an alternative ID generator, and a data breach alert service in one installer. Where most competitors sell these as separate products or separate apps, Surfshark One Pro puts them behind a single login and a single window, so a scan, a tunnel, and a breach report are all a click apart. It is software you pay for, not a free or open-source utility, and it is built for everyday home and remote-work use rather than enterprise deployment.

On Windows the suite runs as a background service with a small tray control panel and a larger main window. The VPN component handles encrypted traffic for the whole machine, the antivirus module watches downloads, external drives, and scheduled scans, and the breach monitor ties the other pieces together by checking the addresses you register. It sits alongside your browser, your password manager, and your existing file backups rather than replacing them, which is the usual shape for an all-in-one security suite on a desktop.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit), version 1809 or later | Windows 11, current build |
| CPU | Dual-core 1.5 GHz | Quad-core 2.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Any internet connection that supports VPN protocols | Wired or stable Wi-Fi for sustained VPN use |
| Storage | 500 MB free space | 1 GB free space for logs and scan data |
| Account | Active Surfshark One Pro subscription | Same, with multi-device plan for phones and tablets |

## What It Does

* Encrypts all outbound Windows traffic through a VPN tunnel and lets you pick from a list of server locations by country or city.
* Scans folders, downloads, external drives, and the running system for malware and quarantines anything it flags.
* Generates alternative email addresses and phone numbers you can hand out instead of your real ones.
* Checks your registered email addresses against known data breach databases and reports what leaked and when.
* Switches the VPN on automatically for chosen Wi-Fi networks so untrusted hotspots are covered without you remembering to connect.
* Provides a kill switch that cuts internet access if the tunnel drops, preventing traffic from leaking outside it.
* Cleans tracking cookies and browser residue through a small cleanup panel that runs on demand.

## Why It's Useful

The most common reason people install a suite like this is that they are doing work from a coffee shop or a hotel Wi-Fi network and do not want to trust it. Turning on the VPN takes a click, and the kill switch means a dropped connection does not quietly expose what you were doing. That alone covers a lot of the ordinary remote-work cases.

The antivirus side matters because Windows machines still pick up things through email attachments and installers downloaded from search results. Having a scanner that runs on a schedule and checks new downloads, without having to buy and manage a second program, keeps the machine in one piece. It is not a substitute for good judgment, but it catches the routine stuff.

Breach alerts and the alternative ID tool address a slower problem: your email address ending up in someone else's database. A breach report tells you which service leaked and when, which is the cue to change that password. The ID generator is useful when a site demands an email before you can read a single article, and you would rather not give it your real one.

## Getting Started

1. Download the Surfshark One Pro installer from the Surfshark website and run it, accepting the default install location.
2. Sign in with the account that holds your Surfshark One Pro subscription, or create one if you bought the plan at checkout.
3. On first launch, set the VPN to connect automatically on startup under Settings > VPN > Auto-connect, and turn on the kill switch on the same screen.
4. Open the Antivirus tab and run a full scan once, so the baseline state of the machine is known.
5. Add your main email address under the Breach alerts section and let the first report finish, then review any hits.
6. Try the alternative ID tool by generating one address and forwarding it to your real inbox, which confirms the relay works.

## Common Tasks

**Connect to a specific country.** Open the main window, click the location picker, type the country name, and choose a server. The status bar turns green when the tunnel is up.

**Schedule a weekly antivirus scan.** Go to Antivirus > Scans, choose Scheduled, pick a day and time when the machine is usually on, and save. The scan runs in the background and reports through a notification.

**Check whether an address was breached.** Open Breach alerts, add the address, and press Check now. The results list each breach, the data involved, and the date it was reported.

**Set up the kill switch before travel.** Open Settings > VPN, enable Kill switch, and leave the protocol on automatic. From then on, any tunnel drop blocks traffic until the VPN reconnects.

## FAQ

### Does Surfshark One Pro replace Windows Defender?

No, it runs alongside it. The suite's antivirus module is a separate scanner, and running two real-time engines at once can slow file operations, so many users disable one engine and keep the other as a scheduled backup scanner.

### Can I use one Surfshark One Pro subscription on more than one Windows PC?

Yes, the plan allows multiple simultaneous devices rather than a single machine. Each Windows PC installs the client separately and signs in with the same account, and the device list is managed from the Surfshark web dashboard.

### What happens to my browsing if the VPN disconnects unexpectedly?

With the kill switch enabled, internet access is blocked until the tunnel comes back up, so open pages stall instead of falling back to your normal connection. With it disabled, traffic returns to the regular adapter, which is the thing the kill switch exists to prevent.

### Does the alternative ID tool change my existing email address?

No, it creates new addresses that forward to the inbox you nominate. You keep your real address and use the generated ones when a site asks for contact details you would rather not hand over.

## Notes

Surfshark One Pro is a commercial product of Surfshark B.V. Windows is a trademark of Microsoft Corporation. Features and plan limits are set by the vendor and can change between releases; check the Surfshark website for the current subscription terms.