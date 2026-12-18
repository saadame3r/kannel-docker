# Kannel SMS Gateway Configuration

A modular configuration for the [Kannel](https://www.kannel.org/) open-source SMS gateway. It sets up a bearerbox (core), an smsbox exposing an HTTP send API, and a **fake SMSC** for local development and testing, so no real carrier connection is needed.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration Reference](#configuration-reference)
- [Usage](#usage)
- [Logging](#logging)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This repository holds a ready-to-deploy Kannel setup, split into separate files so each component can be maintained on its own:

| Component     | Purpose                                                        |
|---------------|----------------------------------------------------------------|
| **Bearerbox** | Core process: routes messages between SMSCs and smsboxes        |
| **Smsbox**    | Exposes the HTTP `sendsms` API and handles SMS services        |
| **Fake SMSC** | Simulated SMS center for development and integration testing   |

---

## Architecture

```
 ┌──────────────┐   HTTP :12013    ┌──────────┐   :12001   ┌─────────────┐   :10000   ┌───────────┐
 │  Client/App  │ ───────────────▶ │  smsbox  │ ─────────▶ │  bearerbox  │ ─────────▶ │ Fake SMSC │
 └──────────────┘                  └──────────┘            └─────────────┘            └───────────┘
                                                                  │
                                                                  │ :12000
                                                                  ▼
                                                           Admin HTTP interface
```

---

## Repository Structure

```
kannel/
├── kannel_server.conf          # Core (bearerbox) config, users, routes and services
├── modules.d/
│   └── smsbox_server.conf      # Smsbox configuration
├── smsc.d/
│   └── fake_smsc.conf          # Fake SMSC connection for testing
└── README.md
```

The main file pulls in the module files with `include` directives:

```conf
include = "/etc/kannel/modules.d/smsbox_server.conf"
include = "/etc/kannel/smsc.d/fake_smsc.conf"
```

---

## Prerequisites

- Linux server (Debian/Ubuntu, RHEL/CentOS or similar)
- Kannel **1.4.x** or later
- Root or `sudo` access

Install Kannel:

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install kannel kannel-extras

# RHEL / CentOS (EPEL)
sudo yum install epel-release && sudo yum install kannel
```

> `kannel-extras` provides the `fakesmsc` utility used for testing.

---

## Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd kannel
   ```

2. **Copy the configuration into place**

   ```bash
   sudo mkdir -p /etc/kannel/modules.d /etc/kannel/smsc.d
   sudo cp kannel_server.conf /etc/kannel/
   sudo cp modules.d/*.conf /etc/kannel/modules.d/
   sudo cp smsc.d/*.conf /etc/kannel/smsc.d/
   ```

3. **Create the log and spool directories**

   ```bash
   sudo mkdir -p /var/log/kannel/spool/bearerbox_server
   sudo chown -R kannel:kannel /var/log/kannel
   ```

4. **Start the services**

   ```bash
   sudo bearerbox -v 0 /etc/kannel/kannel_server.conf &
   sudo smsbox   -v 0 /etc/kannel/kannel_server.conf &
   ```

---

## Configuration Reference

### Core: `kannel_server.conf`

| Parameter          | Value                    | Description                                   |
|--------------------|--------------------------|-----------------------------------------------|
| `admin-port`       | `12000`                  | HTTP admin interface port                     |
| `admin-allow-ip`   | `192.168.21.51`          | IP allowed to reach the admin interface       |
| `smsbox-port`      | `12001`                  | Port smsboxes use to connect to bearerbox     |
| `box-allow-ip`     | `192.168.21.51`          | IP allowed to connect as a box                |
| `dlr-storage`      | `internal`               | Delivery-report storage backend               |
| `store-file`       | `.../kannel_server.store`| Message queue persistence file                |
| `log-level`        | `0`                      | `0` = debug, `1` = info, `2` = warning, ...   |

The core file also defines:

- **`sendsms-user`**: credentials for the HTTP send API
- **`smsbox-route`**: routes traffic from an smsbox to a given SMSC
- **`sms-service`**: the default reply for incoming (MO) messages

### Smsbox: `modules.d/smsbox_server.conf`

| Parameter        | Value       | Description                            |
|------------------|-------------|----------------------------------------|
| `smsbox-id`      | `WebAPI`    | Smsbox identifier used for routing     |
| `bearerbox-host` | `localhost` | Bearerbox host to connect to           |
| `sendsms-port`   | `12013`     | HTTP port for the `sendsms` API        |
| `global-sender`  | `12013`     | Default sender ID for outgoing SMS     |

### SMSC: `smsc.d/fake_smsc.conf`

| Parameter | Value   | Description                          |
|-----------|---------|--------------------------------------|
| `smsc`    | `fake`  | SMSC type (Kannel fake SMSC)         |
| `smsc-id` | `FAKE1` | SMSC identifier used for routing     |
| `port`    | `10000` | Port the fake SMSC client connects to|

### Port Summary

| Port    | Service                  |
|---------|--------------------------|
| `10000` | Fake SMSC                |
| `12000` | Bearerbox admin (HTTP)   |
| `12001` | Bearerbox ↔ smsbox       |
| `12013` | Smsbox `sendsms` API     |

---

## Usage

### Start the fake SMSC client

```bash
fakesmsc -H localhost -r 10000 -i 0.1 -m 1 "100 200 text hello"
```

### Send an SMS through the HTTP API

```bash
curl "http://localhost:12013/cgi-bin/sendsms?username=<user>&password=<pass>&to=200&from=100&text=Hello+World"
```

A successful request returns:

```
0: Accepted for delivery
```

### Check gateway status

```bash
curl "http://localhost:12000/status?password=<admin-password>"
```

### Admin commands

| Action    | URL                                                   |
|-----------|-------------------------------------------------------|
| Status    | `http://<host>:12000/status?password=<pwd>`           |
| Suspend   | `http://<host>:12000/suspend?password=<pwd>`          |
| Resume    | `http://<host>:12000/resume?password=<pwd>`           |
| Shutdown  | `http://<host>:12000/shutdown?password=<pwd>`         |

---

## Logging

| Log File                                   | Contents                       |
|--------------------------------------------|--------------------------------|
| `/var/log/kannel/bearerbox_server.log`     | Bearerbox core events          |
| `/var/log/kannel/access_server.log`        | Per-message access log         |
| `/var/log/kannel/smsbox_server.log`        | Smsbox events                  |
| `/var/log/kannel/access_smsbox_server.log` | Smsbox access log              |

The bearerbox access log uses a custom `access-log-format` that records the SMSC, service, sender, recipient, message UUID, flags, message body and UDH for each message.

Follow the logs live:

```bash
tail -f /var/log/kannel/*.log
```

---

## Security Considerations

> ⚠️ **This configuration is meant for development and testing.**

Before deploying to production:

- **Change all default credentials** (`admin-password`, `sendsms-user` password). Do not commit real credentials to version control.
- **Restrict access** with `admin-allow-ip` and `box-allow-ip`, and firewall ports `12000`, `12001` and `12013`.
- **Replace the fake SMSC** with a real carrier connection (SMPP, HTTP, etc.) in `smsc.d/`.
- **Raise `log-level`** to `1` or higher to avoid writing message contents to debug logs.

---

## Troubleshooting

| Symptom                                   | Likely Cause / Fix                                                                 |
|-------------------------------------------|------------------------------------------------------------------------------------|
| `smsbox` cannot connect to bearerbox      | Check that `box-allow-ip` includes the smsbox host (e.g. `127.0.0.1` for localhost) |
| Messages queued but never delivered       | Make sure `smsc-id` in `smsbox-route` / `accepted-smsc` matches the SMSC's `smsc-id` |
| Messages not routed to the smsbox         | Make sure `smsbox-id` in `smsbox-route` matches the smsbox's `smsbox-id`            |
| Admin interface returns `Denied`          | Make sure the client IP is listed in `admin-allow-ip`                               |
| Bearerbox fails at startup                | Check that the log and spool directories exist and are writable                     |

---

## License

This configuration is provided as-is. Kannel itself is distributed under the [Kannel Software License](https://www.kannel.org/LICENSE).
