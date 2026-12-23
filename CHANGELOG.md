# Changelog & Release Notes — Symposit MCASE

All notable changes to **Symposit MCASE** (*Modular Compliance Appliance for Secure Edges*) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning](https://semver.org/).

---

## [1.0.0-rc1] — 2026-12-23 (`v1.0.0-rc1-2027q1`)

**Customer Release Candidate 1 Golden ISO built** for testing on Hyper-V Gen 2, VirtualBox, and HP t740 hardware:
- **ISO:** `mcase-appliance-v1.0.0-rc1-2027q1-ubuntu2404-amd64.iso` (**3.8 GB**, `1,949,656` sectors)
- **SHA-256:** `f7040b2e3e9dc9adb74a569f031a69bb18903f95223ee4adf7745e7170d8fa13`
- **Embedded Public Key:** Symposit production Ed25519 master public key (private key kept offline)
- **Bundled Offline Assets:** Offline `.deb` package pool (**590 `.deb` packages / 387 MB** incl. `cockpit`, `nmap`, `suricata`, `gvm`, `libpam-pwquality`), container images (`oxidized-latest.tar.gz` 116 MB + `evebox-latest.tar.gz` 46 MB), Suricata rules (`emerging.rules.tar.gz` 5.5 MB Proofpoint ET Open), OpenSCAP content (`ssg-ubuntu2404-ds.xml` 8.6 MB OpenSCAP SSG Ubuntu 24.04).
- **Note:** Hyper-V Gen 2 VMs require Secure Boot template set to **`Microsoft UEFI Certificate Authority`** (and DVD Drive first in boot order).

---

## [1.0.0] — 2026-12-23 (`v1.0.0-2027q1`)

**Initial v1.0 General Release** for TAA-compliant edge hardware (**HP t740 Thin Client**, AMD Ryzen Embedded V1756B) targeting **Ubuntu 24.04 LTS (Noble Numbat)**.

### Release Highlights

- **Turnkey, offline-capable compliance appliance** built with zero external `npm` runtime dependencies (Node.js 22+).
- **Physical dual-NIC separation** isolating management traffic (`enp*`) from passive, unaddressed OT/ICS SPAN/TAP monitoring (`enx*`).
- **All-Regime v1.0 Licensing:** A single 365-day, Ed25519-signed, hardware-bound offline license unlocks `core` and all **11 sector compliance regimes** (12 total), with a 30-day evaluation trial and fail-safe **Grace / Read-Only** mode on expiry.
- **Complete Symposit-branded documentation suite** including Markdown guides, clickable-TOC **Operator's Manual PDF**, and **Quick Start Guide PDF**.

### Added

#### Admin Web UI & Authentication
- Zero-dependency local Admin Web UI (`server.mjs` + `public/index.html`) serving on port `8443`.
- **First-boot bootstrap** with a cryptographically random one-time Setup Code (`XXXX-XXXX`, mode `0600`), permanently locked (`HTTP 409`) and deleted once configured.
- **Admin session & STIG auth management** using `scrypt` password hashing (16-byte random salt, **DISA STIG 15+ char complexity policy**), Linux PAM sync (`chpasswd` for `mcase-admin` / Cockpit `:9090`), **3-strike / 15-minute lockout** (`HTTP 423`), **password history** (`remember = 5`), in-UI **Change Password** (`POST /api/change-password`), authorized-use consent banner, `crypto.timingSafeEqual` verification, `HttpOnly; SameSite=Strict` session cookies (`mcase_session`), and a **10-minute inactivity timeout**.
- **Multi-SSH-Key management** (`GET /api/ssh-keys`, `POST /api/ssh-keys`, `DELETE /api/ssh-keys/:id`) with SHA-256 fingerprints, duplicate detection (`409`), per-key revocation, and automatic SSH disable when the last key is removed.
- **Live Appliance Telemetry & Interfaces** dashboard (10-second auto-refresh) showing CPU, RAM, Disk (Log Vault), uptime, OS target, and Management vs. Passive SPAN NIC roles.
- **Network, NTP & Syslog Vault Settings** supporting DHCP or Static IPv4 (strict CIDR validation), Chrony NTP server, syslog retention days (default `365`) & vault cap GB (default `50`), and optional upstream SIEM/Wazuh forwarding (`tcp-tls`, `tcp`, or `udp`).
- Automatic generation of Ubuntu-ready configs under `<stateDir>/generated/`:
  - `99-mcase-nics.yaml` (Netplan v2 keeping `enx*` unaddressed)
  - `60-mcase-forward.conf` (`rsyslog` forwarding rule)
- **Live Compliance Scorecard** view and **`MCASE-AUDITOR-PACKET-V1`** JSON export (`GET /api/export`).

#### Compliance Regimes
All 12 regimes included in v1.0 under a valid trial or All-Regime license:
- `core` — Core Edge Baseline (CIS Controls v8: 1, 2, 8, 11; FIPS 140-3 / LUKS2+TPM2)
- `water-cpg` — Water, Wastewater & Dams (CISA CPGs, EPA AWIA §2013, NIST SP 800-82)
- `airport-tsa` — Airports & Aviation Facilities (TSA Security Directives, CISA CPGs, CIS IG2)
- `muni-cis` — General Municipal & Cyber Insurance (CIS Controls v8 IG1/IG2, NIST CSF 2.0)
- `cjis` — Police, 911 Dispatch & Courts (FBI CJIS Security Policy v5.9+)
- `nerc-cip` — Municipal Electric & Co-ops (NERC CIP-003 Low-Impact BES, CISA CPGs)
- `k12-cis` — K–12 Schools & Public Libraries (CIS Controls v8 IG1, NIST CSF 2.0)
- `hipaa-ems` — Fire / EMS & County Health (HIPAA Security Rule §164.312, NIST SP 800-66)
- `dot-transit` — Traffic Signals & Smart-City / DOT (CISA CPGs, NIST SP 800-82, CIS IG1)
- `pci-dss` — Payment Kiosks & Utility Billing (PCI DSS v4.0 Req. 1, 2, 10, 11)
- `cmmc-171` — Contractors & Defense-Adjacent (CMMC Level 1/2, NIST SP 800-171)
- `maritime-mtsa` — Municipal Ports & Maritime (USCG MTSA 33 CFR 105, CISA CPGs)

#### Registered Compliance Applications (`COMPLIANCE_APPS`)
Cross-framework control mappings and Web UI launch links for all 10 appliance apps:
- **Zeek + Suricata** (`zeek-suricata`, SPAN / EveBox `:5636`)
- **rsyslog + TPM Vault** (`syslog-vault`, `UDP 514` / `TCP-TLS 6514`)
- **OpenSCAP (`oscap`)** (`openscap`, Local CLI / Cron)
- **Lynis** (`lynis`, Local Timer)
- **Oxidized Config Vault** (`oxidized`, SSH / SNMP, `:8888`)
- **OpenVAS / Greenbone** (`openvas`, HTTPS `:9392` — *IT/DMZ only; never OT/ICS*)
- **Ubuntu Cockpit / MCASE UI** (`cockpit`, HTTPS `:8443` / `:9090`)
- **AIDE + auditd (FIM)** (`aide-auditd`, Local Timer)
- **Chrony (Verified NTP)** (`chrony-ntp`, `UDP 123`)
- **Restic Encrypted Vault** (`restic-backup`, Local Timer)

#### Offline Ed25519 Licensing & CLI
- Ed25519 signing keypair generation, canonical JSON payload signing, and offline verification (`license.mjs`).
- Deterministic Hardware ID derivation (`XXXX-XXXX-XXXX-XXXX`) from `/sys/class/dmi/id/product_uuid` and `/etc/machine-id`.
- Vendor CLI (`cli.mjs`) with `init-keys`, `hw-id`, `issue`, `issue-addon`, and `verify` commands.
- **30-day evaluation trial** out of the box and **Grace / Read-Only mode** on expiration (passive logging continues uninterrupted; regime changes and Auditor Packet exports lock until renewed).
- Forward-compatible support for Phase 2 hardware-bound per-regime unlock keys (`MCASEADD1...` via `/api/regimes/unlock`).

#### Golden ISO Builder & First-Boot
- `build-iso.sh` to repack an official Ubuntu 24.04 LTS Live Server ISO into an unattended `nocloud` Golden ISO (**<8 GB target**, ~4.0–4.4 GB with offline bundles) with SHA-256 checksum.
- `scripts/fetch-deb-pool.sh` to download all quarterly `.deb` packages and transitive dependencies + generate a local `Packages.gz` index for the offline `.deb` pool.
- Automatic bundling of the offline `.deb` pool, OpenSCAP SSG profiles, Suricata ET Open rules, and Zeek/Suricata/Oxidized container tarballs when present. **Greenbone / OpenVAS Community Feeds remain intentionally outside the ISO** as a separate signed bundle so the ISO fits any 8 GB USB drive and feeds refresh independently.
- `autoinstall/user-data.yaml` with HP t740 LVM storage layout, compliance package baseline (`podman`, `rsyslog`, `tpm2-tools`, `clevis`, `clevis-tpm2`, `clevis-luks`, `openscap-scanner`, `lynis`, `auditd`, `aide`, `aide-common`, `restic`, `ufw`, `chrony`, `gnupg`, `nodejs`), offline `.deb` repo installation, `mcase-firstboot.service` & `mcase-ui.service` (`MCASE_STATE_DIR=/var/lib/mcase`, native TLS on `8443/tcp`), dual-NIC Netplan seed, SSH password-auth disabled, and UFW default-deny firewall (`8443/tcp`, `9090/tcp`, `514/udp`, `6514/tcp`).
- `firstboot/mcase-firstboot.sh` to regenerate `machine-id`, SSH host keys, and a unique 2048-bit RSA self-signed TLS cert (825-day validity), generate the one-time Setup Code before writing `/etc/issue`, detect TPM 2.0 readiness, enable promiscuous mode on `enx*`, and write the zero-login `/etc/issue` console banner.

#### Documentation & Branded PDFs
- Operator's Manual (Markdown — Consolidated) *(Quick Start, Compliance Architecture, Applications Guide, Offline Updaters & Naming Convention)*
- `mcase-quick-start-v1.0.0-2027q1.pdf` *(Symposit-branded, dated December 22, 2026)*
- `mcase-operators-manual-v1.0.0-2027q1.pdf` *(Symposit-branded, clickable Table of Contents, dated December 22, 2026)*
- Reproducible headless-browser PDF generator.
- Documents **10-minute Admin UI session inactivity timeout** and Symposit support contact details.

#### Offline Updates & Greenbone Feed Importer
- **Signed MCASE Update Importer** (`mcase-apply-update.sh`): Verifies Ed25519 `manifest.sig` against `/etc/mcase/symposit-public.pem`, blocks path traversal/escaping symlinks, loads optional `images/*.tar*` Podman tarballs, atomically swaps `/opt/mcase` (keeping `/opt/mcase.prev`), health-checks `http(s)://127.0.0.1:8443/api/status` with **automatic rollback**, and re-baselines **AIDE** (`aideinit --yes`). Never modifies `/var/lib/mcase/` or `/var/log/mcase-vault/`.
- **Optional Update Check:** Fetches `latest.json` from `https://github.com/symposit/symposit-mcase-releases` (overridable via `MCASE_UPDATE_URL`).
- **Greenbone Community Feed Importer** (`mcase-greenbone-feed-import.sh`): Verifies offline feed tarballs against the pinned Greenbone GPG key (`GBCommunitySigningKey.asc`, fingerprint `8AE4BE429B60A59B311C2E739823FAA60ED1E580`), validates every `sha256sums.asc` signature and file hash, blocks Zip Slip/escaping symlinks, and atomically swaps into `/var/lib/mcase/feeds/active`. Reports feed freshness (`fresh` ≤ 7d, `aging` 8–30d, `stale` > 30d, `never`).

#### Automated Tests
- Unit tests for Ed25519 signing, tamper rejection, hardware binding, expiry/grace mode, and `MCASEADD1` add-on unlock keys (`license.test.mjs`).
- Unit tests for Greenbone feed verification, freshness calculation, and archive traversal checks (`feeds.test.mjs`).
- Unit tests for signed update manifest verification, semver comparison, and update bundle handling (`updates.test.mjs`).
- Integration tests for first-boot setup, auth enforcement, network config generation, licensing, regime activation, scorecard, and Auditor Packet export (`server.test.mjs`).

### Security

- Enforces zero default passwords via self-destructing one-time Setup Code.
- Enforces DISA STIG password policy (`minlen=15`, upper/lower/digit/symbol, `remember=5`), OS-level `pwquality.conf` / `faillock.conf` / `pwhistory.conf`, `TMOUT=600`, `UMASK 027`, and `/etc/issue.net` SSH warning banner.
- Uses `scrypt` password hashing, `crypto.timingSafeEqual` for Setup Code and password verification, 3-strike / 15-minute login lockout (`HTTP 423`), and a **10-minute session inactivity timeout**.
- Locks all mutating endpoints (`/api/network`, `/api/license`, `/api/regimes`, `/api/regimes/unlock`) and `/api/export` behind `requireAuth()`.
- Preserves strict physical isolation on the USB SPAN NIC (`dhcp4: false`, `dhcp6: false`, `link-local: []`, promiscuous listen-only).

### Known Limitations & Release Notes

- **Local Dev vs. Golden ISO Services:** Running the Admin Web UI server locally starts the Admin Web UI over plain HTTP on `127.0.0.1:8443` without the appliance OS containers (Zeek/Suricata/EveBox, Oxidized, OpenVAS/Greenbone, Cockpit). On the packaged HP t740 Golden ISO, terminate HTTPS with `/etc/mcase/tls/mcase.crt` and `.key`.
- **Generated Network & Forwarder Configs:** Saving network settings in the Admin UI writes `99-mcase-nics.yaml` and `60-mcase-forward.conf` into `<stateDir>/generated/`. Applying them to `/etc/netplan/` and `/etc/rsyslog.d/` is currently a host-side step on the appliance.
- **Scorecard Observations:** The Live Compliance Scorecard currently uses baseline edge observations defined in the appliance's regime definitions; automated ingestion connectors from live sensor outputs are planned for a future release.
- **Co-Termed Mid-Year Upgrades:** The vendor licensing CLI currently fixes issued license terms to `365` days.
- **Naming Convention:** Locked in the Operator's Manual (Part IV â€” Naming & Versioning Convention) with baseline Golden ISO `mcase-appliance-v1.0.0-2027q1-ubuntu2404-amd64.iso`.
- **Documentation Note:** The generated PDFs carry the release build date **December 22, 2026**; PDF releases are refreshed by Symposit whenever the documentation is updated.

---

## Support & Contact

For technical support, license renewals, RMA key re-issues, or deployment assistance:

- **Submit a Ticket / Email:** [support@symposit.com](mailto:support@symposit.com)
- **Phone:** 703.972.1250
- **Mailing Address:** Symposit LLC · 3060 Williams Drive, Ste 3074, Fairfax, VA 22031
