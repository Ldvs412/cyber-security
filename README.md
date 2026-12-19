# Home SOC lab

A small security operations lab running on my MacBook. A Wazuh SIEM watches an Ubuntu server, and I make changes on
that server to see what gets detected. I'm Luan, a Year 12 student in the UK, and this repo records what I've built
and what I learned doing it.

## Lab at a glance

![Sudoers rule firing at level 12](lab/screenshots/03-custom-rule-high-alerts.png)

| | |
|---|---|
| **Working now** | Wazuh 4.14 SIEM and a monitored Ubuntu victim, real-time file integrity monitoring on `/etc`, a custom rule flagging sudoers changes as level 12 (MITRE T1548.003) |
| **Tested** | File changes, new and deleted users, `sudo` use, package installs and a failed SSH login all show up as alerts |
| **Next** | Install the Kali attacker, then my first full write-up: detecting an SSH brute-force attack |

## What's in here

| Folder | What it is |
|---|---|
| [`lab/`](lab/) | My home SOC lab: a Wazuh SIEM and a monitored victim server running as VMs on my MacBook, with a Kali attacker planned |
| [`writeups/`](writeups/) | Template for my detection write-ups. The first one is next |

## Next steps

- [ ] Install the Kali attacker VM
- [ ] First full write-up: detecting an SSH brute-force attack
- [ ] Capture and explain my own traffic in Wireshark (DNS, the TCP handshake, HTTPS)
- [ ] A Python log parser that flags suspicious logins

## Why blue team

I like the idea of being the person who works out what actually happened. Entry-level alert triage is likely to be
automated more and more, so I'm aiming at the skills behind it: building detections, investigating incidents and
understanding the systems underneath.

## How I built this

I used Claude (an AI assistant) as a tutor while building the lab. It helped me with the instructions and the
logic behind each step, wrote the setup scripts and the custom sudoers rule, and helped me structure this repo.
I ran the detection tests on the victim and read the alerts myself.

## Rules I stick to

I only attack machines I own inside my own lab, or platforms that say it's allowed (TryHackMe, OverTheWire, picoCTF).

## Log

| Date | What I did |
|---|---|
| 2026-09-26 | Wrote the roadmap |
| 2026-10-12 | Started the home SOC lab: UTM, unattended Ubuntu installs, first VM |
| 2026-10-13 | Got Wazuh and the victim running, set up real-time file monitoring, added my first custom rule and ran my first detection tests ([lab log](lab/README.md#build-log)) |
