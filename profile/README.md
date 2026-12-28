<p align="center"><img src="banner.png" alt="Nimisto: your DNS, on your servers. The open-source control panel for PowerDNS" width="100%"></p>

**Nimisto is a self-hosted web panel for PowerDNS.** It installs with Docker on your own server, gives every user an account
with limits, and keeps your nameservers in step.

**[Install version 1.0.0](https://github.com/nimisto/app#installation)** · [Documentation](https://github.com/nimisto/app/blob/main/docs/README.md)

### What it does

- **Zones and records:** primary, secondary and reverse zones, import and export, checks before a mistake goes live
- **DNSSEC:** one button signs a zone and shows the DS record for the registrar
- **Accounts:** user groups with limits for zones, records and API requests, two-factor sign-in, audit log
- **Nameservers:** a script sets up each secondary, and the panel checks that they answer
- **Automation:** REST API, signed webhooks, and an API that ISPmanager can use

![The records of a zone in the Nimisto panel](panel.png)

### Repositories

| Repository | What it is |
|---|---|
| [app](https://github.com/nimisto/app) | the panel, its Docker images and the installer |
| [cli](https://github.com/nimisto/cli) | command-line client, zones as YAML |
| [terraform-provider-nimisto](https://github.com/nimisto/terraform-provider-nimisto) | zones and records in Terraform |
| [certbot-dns-nimisto](https://github.com/nimisto/certbot-dns-nimisto) | wildcard certificates with Certbot |
| [octodns-nimisto](https://github.com/nimisto/octodns-nimisto) | octoDNS provider |

### Free, and staying so

Apache License 2.0. Nimisto is a non-commercial project: no paid edition, no hosted service, no paid support.
Created and maintained by [Alexey Morozov](https://github.com/morozov-alexey).
