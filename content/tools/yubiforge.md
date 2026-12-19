+++
title = "YubiForge — OpenPGP Key Forge and YubiKey Provisioning"
date = 2026-12-18T00:00:00Z
draft = false
wip = true
tags = ["tool", "openpgp", "gnupg", "yubikey", "hardening", "debian", "ubuntu"]
summary = "Bash tool that generates a hardened RSA 4096 OpenPGP key offline, in RAM, and provisions identical subkeys on several YubiKeys, with encrypted signed backups, renewal, subkey rotation and revocation."
+++

## Summary

**YubiForge** is a single Bash script that generates a hardened **OpenPGP** key on an offline Debian or Ubuntu machine and provisions one or more **YubiKeys** with it. The primary key only certifies and stays offline; three subkeys (Sign, Encrypt, Authenticate) are copied **identically** to every YubiKey, so any of them works everywhere. The script then covers the rest of the key's life: encrypted and signed backups, a new YubiKey, renewal, a lost YubiKey, new or retired e-mail addresses, revocation, and the daily workstation.

It does not invent a new way of using OpenPGP smart cards. It applies well-known practices, the ones documented in guides such as the widely used [YubiKey-Guide](https://github.com/drduh/YubiKey-Guide) by drduh, with the most secure choice as the default, and **checks** the result at each step. It does not manage the other YubiKey applications (FIDO2, PIV, OATH, OTP), and it does not build a live system for you.

| | |
|---|---|
| **Repository** | [github.com/fabdotnet/YubiForge](https://github.com/fabdotnet/YubiForge) |
| **License** | [MIT](https://github.com/fabdotnet/YubiForge/blob/main/LICENSE) |
| **Language** | Bash (single file) + a small embedded Python helper (yubikit) |
| **Platforms** | Debian 13 (installed or live session), Ubuntu 26.04 LTS |
| **Hardware** | YubiKey 4 or 5 with the OpenPGP application |
| **Algorithm** | RSA 4096 with CNSA preferences (AES-256, SHA-512/384), no elliptic curves |

## Motivation

Putting an OpenPGP key on a YubiKey the right way is not hard, but it is **long**: an offline machine, a temporary GnuPG home, a dozen `gpg --edit-key` and `--card-edit` sessions, PINs, touch policies, backups, revocation certificates, a paper copy. Then, two years later, the same again to renew the subkeys, usually with half of the steps forgotten.

The reference for this is the [YubiKey-Guide](https://github.com/drduh/YubiKey-Guide). I followed it myself to generate the key on my first YubiKey (a YubiKey 5 NFC). That key is now being replaced by one forged with YubiForge, and will be kept only for older messages. The guide is excellent: it is detailed, explains its choices and covers more platforms than this tool ever will (Debian Live, a NixOS live image, OpenBSD, macOS). Following it by hand still leaves room for human error: a subkey moved to the card before the backup was made, a PIN left at its factory value, a second YubiKey that GnuPG does not recognize, a backup copied to an unencrypted USB stick.

I wanted the same practices as a **repeatable procedure**:

- the same commands every time, with the most secure choice as the default;
- refusals when the environment is not safe (network up, swap active);
- an audit of the key and a verification of every backup, instead of trusting my memory;
- a documented path for the boring and stressful days: renewal, a lost YubiKey, a revocation.

YubiForge automates and verifies those practices. It does not replace the guides that explain them; reading one first is still the best way to understand what the script does.

### Relation to the YubiKey-Guide

The table compares YubiForge's defaults with the guide's recommendations, as read in the guide's README in November 2026. Where they differ, both choices are defensible; the guide explains its own reasons.

| Topic | YubiKey-Guide | YubiForge |
|---|---|---|
| Form | Step-by-step manual procedure, each command explained | One script running the same kind of steps, with checks between them |
| Environment | Ordered list from a daily system to an air-gapped machine; Debian Live as a practical baseline; a NixOS live image | Debian 13 (installed or live) or Ubuntu 26.04, offline and swap checks, working directory in RAM |
| Algorithm | RSA 4096 recommended; Ed25519 suggested for the authentication subkey if SSH servers need it | RSA 4096 only, with CNSA preferences (AES-256, SHA-512/384) |
| Certify key expiration | None (revocation certificates instead) | 5 years by default, extended with `renew` |
| Subkey expiration | 2 years | 2 years by default |
| Touch | Optional, set with `ykman` | Required by default (`fixed`) |
| PIN KDF | Optional hardening | Enabled by default |
| Several YubiKeys | Documented (`learn --force` to switch the stub) | `yubikey` programs them all with the same subkeys; switching on the workstation still uses `learn --force`, documented in each backup |
| Renew / rotate subkeys | Documented procedures | `renew` and `rotate` commands |
| Platforms | Linux, OpenBSD, macOS | Debian 13 and Ubuntu 26.04 LTS only |

## How it works

```
   CONNECTED                      OFFLINE (no route, no swap, RAM only)                 CONNECTED
 ┌──────────┐   ┌──────────────────────────────────────────────────────────────┐   ┌──────────────┐
 │  setup   │──▶│ guide · cards · generate · backup · yubikey · backup · wipe  │──▶│ workstation  │
 │ packages │   │        /dev/shm/yubiforge (tmpfs)                            │   │ public key + │
 │ pcscd    │   │                 │                       │                    │   │ YubiKey only │
 └──────────┘   │                 ▼                       ▼                    │   └──────────────┘
                │        YubiKey 1 … N             encrypted archive           │
                │      identical S/E/A subkeys     (LUKS medium) + paperkey    │
                └──────────────────────────────────────────────────────────────┘
```

**The key model.** The primary key has the **Certify** capability only. It never goes to a YubiKey and only lives in the offline working directory and in the encrypted backup. The three subkeys are generated once and copied to every YubiKey planned at generation time (at least two are advised): the YubiKeys are interchangeable, and losing one does not lock you out. A YubiKey can also be added later, from the backup.

**The algorithm.** RSA 4096, and nothing else: no elliptic curves at all. On 2 December 2026, the NSA [advised an immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), citing quantum computing and recently disclosed discoveries that affect some cryptographic systems in use. Its advisory [*Immediate Actions to Push Toward Post-Quantum*](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) asks to flag every algorithm approved neither in CNSA 2.0 nor in CNSA 1.0, EdDSA and every elliptic curve other than P-384 / P-521 included, and names CNSA 1.0 as a possible interim solution where post-quantum algorithms are not available yet. No YubiKey supports ML-KEM or ML-DSA today, so YubiForge stays within CNSA 1.0: RSA 4096 (the minimum is 3072 bits), AES-256, and SHA-384 / SHA-512 as the only hash preferences (SHA-384 in CNSA 1.0, SHA-384 or SHA-512 in CNSA 2.0). CNSA 1.0 also allows ECDSA and ECDH on P-384, but YubiForge leaves them out: one algorithm for every YubiKey, and no exposure to ECDSA side channels such as EUCLEAK. RSA 4096 also works on every YubiKey 4 and 5 and with all OpenPGP software. `--no-cnsa` adds AES-192/128 and SHA-256 for older correspondents.

**The working directory** is `/dev/shm/yubiforge`, in RAM. Core dumps are disabled. `wipe` overwrites and removes it, and refuses to run while something changed since the last backup.

| Area | Commands | Purpose |
|---|---|---|
| Preparation | `setup`, `guide`, `cards`, `entropy` | Packages, pcscd access, clock and ptrace checks, entropy diagnostics; what each choice changes; firmware and existing keys of the connected YubiKeys |
| Key creation | `generate`, `audit` | Certify-only primary key and S/E/A subkeys, with a GOOD / FAIR / WEAK summary before anything is generated; best-practice audit of the key, plus Sequoia's `sq cert lint` when available |
| Provisioning | `yubikey` | Reset and program each YubiKey: subkeys, PINs, KDF, touch and signature PIN policies |
| Backups | `backup`, `restore`, `wipe` | One encrypted, signed archive; reload into RAM; erase the working directory |
| Lifecycle | `renew`, `alias`, `rotate`, `revoke` | Extend expiry; add or revoke e-mail addresses; replace the subkeys after a loss; revoke the whole key |
| Daily use | `workstation`, `status` | Configure the connected daily machine with the public key only: SSH through gpg-agent, git signing, Thunderbird |

## Offline, in RAM, or not at all

The commands that handle secret material (`generate`, `yubikey`, `restore`, `renew`, `rotate`) check two things before doing anything:

- **The network.** The machine must have no **default route** (IPv4 or IPv6) and no network interface **up with an address**: unplugging the cable while the Wi-Fi is still associated does not count as offline. With NetworkManager, the script offers to disconnect (`nmcli networking off` and `nmcli radio all off`, which survive a reboot), then checks again. A machine that still looks online needs an explicit "yes" to continue, and is refused outright in non-interactive mode (`-y`).
- **The swap.** An active swap is refused, because RAM pages, the working directory included, could be written to disk. zram is accepted, since it stays in RAM. The check reads `/proc/swaps` directly.

Two more points appear in the summary and in `setup`. The **clock**: the UTC time becomes the key creation date, and a clock earlier than the script's release date is rated WEAK. **Yama `ptrace_scope`**: at 0, another process of the same user could read the script's memory, which is rated FAIR.

Secrets never appear in a command line or in the environment. The passphrase reaches GnuPG through a file descriptor, and the PINs reach the YubiKey through the **yubikit** Python API, reading them from file descriptor 3, instead of `ykman` arguments that any local process could read in `/proc/*/cmdline`. Generated secrets are cleared from the screen and the terminal scrollback once written down.

One trap worth knowing: on Debian and Ubuntu, systemd erases a user's files in `/dev/shm` a few seconds after their last session ends. The script warns about it: **stay logged in until the backup is done**.

## Protection profiles

The protection level is chosen at `generate`, stored, and reused by `yubikey`. The default is the strictest one.

| `--protection` | Touch policy on the YubiKey | Signature PIN on the YubiKey | PIN on the workstation |
|---|---|---|---|
| `maximum` (default) | `fixed`: touch for every use, locked (only an OpenPGP reset removes it) | `always` | every signature, decryption and SSH use |
| `high` | `on`: touch for every use, can be relaxed later with the admin PIN | `always` | every operation |
| `standard` | `cached`: one touch valid 15 s | `once` | once per session |

Each setting can be overridden on its own (`--touch`, `--signature-pin`, `--daily-pin`). The reasoning behind `fixed`: malware that learns the admin PIN still cannot turn the touch requirement off. The cost is that changing it means reprogramming the YubiKey from the backup.

## PINs and secrets

Every secret is random by default, read from `/dev/random` (which waits for the kernel generator to be initialized), and each one can be typed instead:

| Secret | Default | Why |
|---|---|---|
| Key passphrase | random, 150 bits (`XXXXX-XXXXX-…`) | Protects the secret key in the backup |
| Backup password | random, 150 bits, shown once and retyped | Encrypts the whole backup archive |
| User PIN | random, 8 digits | Typed every day, blocked after 3 tries |
| Admin PIN | random, 150 bits | Rarely typed |
| Reset code | none; random 150 bits with `--reset-code` | Unblocks the user PIN without the admin PIN |

Digits are the deliberate compromise for the user PIN: the YubiKey blocks it after 3 wrong tries, so 8 random digits leave 3 chances in 100 million, and digits are easy to type on a keypad or on a phone over NFC. A random PIN that happens to be trivial (`12345678`) is drawn again, and a trivial typed PIN is refused. The admin PIN and the reset code are rarely used, so they get 150 bits: they would resist brute force even if the YubiKey try counter were bypassed. The PIN **KDF** is enabled, so the YubiKey never receives the PIN in clear.

`yubikey` writes a **secrets sheet** (fingerprint, passphrase, backup password, PINs, serial numbers) in the RAM working directory, to be copied by hand or stored on a second encrypted medium kept elsewhere. `backup` never copies it, and `wipe` erases it. The sheet itself reminds that printing it leaves a copy in the print spool and often in the printer memory.

The cardholder data (name, login, language, URL) is **not** written to the YubiKey by default: anyone can read it without a PIN. `--card-holder`, `--lang` and `--url` set it when you want it.

## Backups

A backup is **one encrypted archive**, `yubiforge-backup-<date>.tar.gz.gpg`: a tar.gz encrypted with AES-256, iterated SHA-512 S2K and integrity protection, under its own backup password. Nothing in it (identity, YubiKey serial numbers, revocation certificates) is readable without that password, and the file name says nothing about the key. A `.README.txt` next to it explains how to open it. Writing it to a LUKS medium adds a second layer.

Inside the archive:

- the secret keys, also encrypted with the key passphrase, inside an extra AES-256 envelope (GnuPG always exports secret keys with an AES-128 / SHA-1 S2K, which cannot be configured);
- the public key and the SSH public key;
- four revocation certificates, one per reason;
- the paper key (`paperkey.txt`), to print;
- the GnuPG configuration, the YubiKey serial numbers, the generation reports (choices, entropy, audit) and a copy of the script itself;
- a README with the commands to check and use the backup **by hand**, without trusting any script;
- a `SHA256SUMS` file listing everything, **signed** by the key's signing subkey: with the YubiKey when it holds that subkey (PIN, then touch), otherwise with the passphrase.

`restore`, `revoke` and `workstation` open the archive in RAM, refuse a changed or added file and a bad signature, then check that the signer is **your** key: a connected YubiKey holding the signing subkey, or the fingerprint written on your secrets sheet. A backup without a signature is only used after a warning and an explicit fingerprint confirmation.

One practical note on `workstation --from <archive>`: it brings the complete backup to a connected machine, and the backup password is typed there. To avoid that, copy only the public files of the backup to the daily machine, keeping the folder layout, and point `--from` to that folder; the files are still checked against the signed `SHA256SUMS`. The README inside the backup lists them.

## Lifecycle

Generating the key is the easy part. Most of the script is about what happens afterwards, and each case starts from the backup on an offline machine.

| Situation | Commands | Result |
|---|---|---|
| New YubiKey | `restore --from <backup>`, `yubikey`, `backup` | The new YubiKey gets the same subkeys |
| Key close to expiry | `restore`, `renew`, `backup`, send the public key | Primary key and subkeys each extended for their own period; the YubiKeys need no change |
| New or obsolete e-mail address | `restore`, `alias --add …` / `alias --remove …`, `backup`, send the public key | User ID added, or revoked (still visible); the YubiKeys need no change |
| Lost or stolen YubiKey | `restore`, `rotate`, `backup`, `yubikey`, send the public key | Old subkeys revoked, new ones created; identity and received signatures kept; every remaining YubiKey reprogrammed |
| Compromised primary key, retired identity | `revoke --from <backup> --reason …`, send the revoked key | The whole key revoked from a revocation certificate, no passphrase needed |
| Every backup lost | printed `paperkey.txt` + public key | The secret key is rebuilt from paper (procedure in the backup README) |

Default validity is **5 years** for the primary key and **2 years** for the subkeys, asked separately at generation time (2 to 20 and 1 to 10 years). The expiration is a safety net: if every backup and revocation certificate is lost, the key still stops being valid on its own.

## Design Decisions

- **RSA 4096 only.** One algorithm that works on every YubiKey 4 and 5, with every OpenPGP client, and that is approved in CNSA 1.0 (RSA of at least 3072 bits). It is also not concerned by **EUCLEAK** (Yubico advisory YSA-2024-03, an ECDSA side channel needing physical access, on firmware before 5.7.0), since no ECDSA key is ever created. The key is generated on the offline machine, never on the device, so the old **ROCA** issue (YSA-2017-01, RSA keys generated on some YubiKey 4) does not apply either; `cards` still prints a note for those firmware ranges.
- **Mandatory keyboard and mouse entropy.** The Linux kernel generator is strong once initialized, and `generate` refuses to run when the entropy diagnostics fail. On top of it, random typing and mouse movements are mixed into the kernel pool (without crediting it), plus 4096 bits from the YubiKey hardware RNG when one is connected. The YubiKey RNG is an **extra** source, never the only one: if a flaw were found later in that generator, the other sources would still protect the key.
- **Secrets through file descriptors only.** No PIN, passphrase or reset code in `argv` or in the environment.
- **Encrypted and signed backups, verified before use.** A backup reveals nothing without its password, and a changed file, an added file or a signature from another key is refused.
- **Configuration is generated, never copied.** GnuPG configuration files are never taken from a backup, and `workstation` imports only your public key and trusts only it. A tampered backup cannot slip in a malicious `gpg.conf` or an extra key.
- **Nothing without confirmation.** `generate` shows a GOOD / FAIR / WEAK summary of every choice and generates nothing until it is confirmed. Erasing a YubiKey that already holds other keys requires typing `ERASE <serial>`.
- **Only the OpenPGP application is touched.** FIDO2, PIV, OATH and OTP are left alone, except an optional `--disable-otp` for the accidental `cccc…` strings.

## Validation

The tool was tested with real hardware: two YubiKey 5C NFC, an older firmware (5.4.3) and a recent one (5.8.0), each one through the full workflow, plus a scenario with both plugged in where one is declared lost and the other is reprogrammed after `rotate`.

Besides the development machine, every release is replayed on **brand-new virtual machines**, Debian 13 and Ubuntu 26.04 LTS, built from cloud images with nothing preinstalled: `setup` online, then the whole workflow with the virtual network card unplugged and the YubiKey passed through over USB. Those fresh runs found issues that incremental testing on a long-lived machine had missed (the pcscd / polkit restriction to active local sessions, `/dev/shm` erased at logout, packages missing on a minimal system), which is why they are part of every release. The full workflow was also run from an official **Debian 13 live** image, across two boots, with the backup on a LUKS stick.

Touch policies need a finger, so they were tested by hand: with `maximum`, signature, decryption and SSH each needed a touch, and an operation without touch was refused after 15 seconds; with `cached`, one touch covered the next 15 seconds; `on` could be relaxed with the admin PIN, `fixed` could not. Finally, no passphrase, PIN or reset code was found in any file left on disk or in RAM by the script, and no secret appeared in any process command line while a YubiKey was being programmed.

## Limitations

- **Not post-quantum.** RSA 4096 does not resist a quantum computer. When post-quantum YubiKeys and OpenPGP implementations exist, the plan is simple: generate a new key and revoke this one (`guide`, section 3).
- **Best effort.** There is no roadmap; the tool is maintained as time allows.
- **Two platforms only**: Debian 13 and Ubuntu 26.04 LTS. `apt`, `pcscd`, polkit and systemd behave differently elsewhere; other distributions were not tested.
- **Not a live system builder.** YubiForge checks what it can see (routes, interfaces, swap) on the running system. A dedicated air-gapped machine or a live system booted without storage, as the YubiKey-Guide recommends, remains a stronger environment, and the script runs there too on a Debian 13 live session.
- **Entropy needs a mouse.** Keyboard and mouse collection are mandatory; reading the mouse may need `sudo`.

## Getting Started

```bash
git clone https://github.com/fabdotnet/YubiForge.git
cd YubiForge
./yubiforge.sh setup                     # CONNECTED: packages, pcscd, polkit, diagnostics
# --- go offline (generate offers nmcli), sudo swapoff -a, plug in the YubiKeys ---
./yubiforge.sh guide                     # what each choice changes
./yubiforge.sh generate --name "<First Last>" --email <address>
./yubiforge.sh backup --dest <encrypted-media>   # before touching any YubiKey
./yubiforge.sh yubikey                   # programs the YubiKeys planned at generate
./yubiforge.sh backup --dest <encrypted-media>   # records the YubiKeys, signed with one
./yubiforge.sh wipe                      # erase the RAM working directory
# --- on the daily machine (connected), as your own user ---
./yubiforge.sh workstation --from <backup-archive-or-public-folder> --git
```

`./yubiforge.sh --help` lists every option; the README generated in each backup explains how to check and use it by hand.

## References

- [YubiForge repository](https://github.com/fabdotnet/YubiForge) — source and README
- [YubiForge LICENSE](https://github.com/fabdotnet/YubiForge/blob/main/LICENSE) — MIT
- [drduh/YubiKey-Guide](https://github.com/drduh/YubiKey-Guide) — the reference manual guide for OpenPGP keys on a YubiKey
- [Yubico — PGP](https://developers.yubico.com/PGP/) — OpenPGP on the YubiKey
- [Yubico — YubiKey Manager](https://developers.yubico.com/yubikey-manager/) — `ykman` and the yubikit Python library
- [Yubico security advisory YSA-2024-03](https://www.yubico.com/support/security-advisories/ysa-2024-03/) — EUCLEAK
- [Yubico security advisory YSA-2017-01](https://www.yubico.com/support/security-advisories/ysa-2017-01/) — ROCA
- [NSA — NSA advises immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) — press release, 2 December 2026
- [NSA — Immediate Actions to Push Toward Post-Quantum](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) — the advisory (PDF); algorithms to flag (EdDSA, curves other than P-384 / P-521), CNSA 1.0 as an interim solution, CNSA 1.0 and 2.0 algorithm tables
- [GnuPG documentation](https://www.gnupg.org/documentation/) — `gpg`, `gpg-agent`, `scdaemon`
- [Paperkey](https://www.jabberwocky.com/software/paperkey/) — paper backup of OpenPGP secret keys

## Disclaimer

YubiForge is not affiliated with or endorsed by Yubico. YubiKey is a trademark of Yubico AB.

The tool handles real secret keys: read the guide, test it with a spare YubiKey first, and keep your backups, secrets sheet and revocation certificates safe. Programming a YubiKey resets its OpenPGP application and erases any key it held.

## Credits

Developed by Fabien MAISONNETTE (FabDotNET).
