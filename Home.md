# Anomalous Vectors OpenSearch

> In early development. Expect breaking changes and incomplete surfaces.

> Example hostnames such as `opensearch.url` and `opensearch-dashboards.url` appear in some commands and configs. Replace them with IPs or resolvable names.

Custom [OpenSearch](https://opensearch.org/) and [OpenSearch Dashboards](https://docs.opensearch.org/latest/dashboards/) for structured analysis of application assessment data. Stand up a local instance, point exporters and other tools at it, then search and review indexed findings in Dashboards. The [code repository](https://github.com/AnomalousVectors/opensearch) holds Compose, start scripts, and image sources; runtime images are on Docker Hub. This wiki is the primary documentation.

The usual path today is engagement-oriented: run the stack beside your tooling (for example [Burp Exporter](https://github.com/AnomalousVectors/burp-exporter) — see its [wiki](https://github.com/AnomalousVectors/burp-exporter/wiki) for export setup), land data in indexes, and analyze it here. The stack is a single-node local deployment, not a multi-node production cluster.

| Page                                               | Contents                                                                 |
| -------------------------------------------------- | ------------------------------------------------------------------------ |
| **[Home](Home)** (this page)                       | Orientation, prerequisites, **Quick Start**, credentials, TLS, URLs, upgrades |
| **[OpenSearch](OpenSearch)**                       | API endpoints, validation, ingest destinations, common stack issues      |
| **[OpenSearch Dashboards](OpenSearch-Dashboards)** | UI access, Discover, index patterns, analysis after import               |

---

## Hub images and tags

- [anomalousvectors/opensearch](https://hub.docker.com/r/anomalousvectors/opensearch)
- [anomalousvectors/opensearch-dashboards](https://hub.docker.com/r/anomalousvectors/opensearch-dashboards)

Images use versioned tags such as `3.7.0-av.1` (there is no floating `latest`). To move to newer images, see [Upgrading images](#upgrading-images). Published builds target **linux/amd64** and **linux/arm64**.

---

## Prerequisites

- **Docker** with **Compose V2** (`docker compose version`). Install from Docker’s docs rather than distribution-default packages when possible:
  - [Docker Desktop](https://docs.docker.com/desktop/) (Windows, macOS, and Linux) — includes Compose
  - [Docker Engine](https://docs.docker.com/engine/install/) (Linux) — follow the guide for your distribution; see also [Install Docker Compose](https://docs.docker.com/compose/install/)
- **Git**, to obtain and update the code repository.

---

## Quick Start

```shell
git clone https://github.com/AnomalousVectors/opensearch.git
cd opensearch
cp .env.example .env
```

Edit `.env` using the comments in `.env.example` as a guide:

- Set **`DATA_VOLUME_ROOT`** to a persistent path **outside** the repository (indexes, logs, TLS material)
- Adjust **`OPENSEARCH_JAVA_OPTS`** (`-Xms` / `-Xmx`) for the size of datasets you expect to retain

### Start

Linux / macOS (set execute bits once after clone if required):

```shell
chmod +x scripts/*.sh
./scripts/start.sh
```

Windows (PowerShell, repository root):

```powershell
.\scripts\start.ps1
```

Behavior of the start script:

1. **First run** (no OpenSearch data yet under `${DATA_VOLUME_ROOT}/data`):
   - Prompts for an initial `admin` password (with confirmation)
   - Reminds you to save it
   - Starts OpenSearch (TLS certificates generate under `${DATA_VOLUME_ROOT}/certs`)
   - Validates the password
   - Starts Dashboards
2. **Subsequent runs**:
   - Starts OpenSearch
   - Prompts for the admin password and validates it
   - Starts Dashboards with that credential for the Dashboards-to-OpenSearch connection for this run only
   - The password is not written to `.env`

Certificates are self-signed and intended for local use. To use your own, see [TLS certificates](#tls-certificates).

### Stop, destroy, and health

Linux / macOS:

```shell
./scripts/stop.sh
./scripts/destroy.sh
./scripts/health.sh
```

Windows:

```powershell
.\scripts\stop.ps1
.\scripts\destroy.ps1
.\scripts\health.ps1
```

`stop` and `destroy` remove Compose containers and the associated network (`destroy` runs `compose down --remove-orphans`). Neither removes files under `DATA_VOLUME_ROOT`. Delete that directory only when you intend a full reset.

Compose from the repository root remains available, for example `docker compose -f compose.yml ps` or `docker compose -f compose.yml logs -f`.

After the stack is healthy, point ingest tools at the OpenSearch API ([OpenSearch](OpenSearch)). That page also covers post-import API checks (counts, search, refresh), cross-platform `curl` usage, and gotchas such as single-node **yellow** status and large document fields. Reviewing indexed data in the UI is covered under [OpenSearch Dashboards](OpenSearch-Dashboards).

---

## Admin password

On first start, the script asks you to create the OpenSearch `admin` password. **Retain it outside the repository.** This project does not store that plaintext password in `.env`. OpenSearch persists only a hash. Use the same credential for Dashboards login and for API access as user `admin`.

Recovery and rotation are your responsibility. If the current password is known, see OpenSearch’s [Change Password API](https://docs.opensearch.org/latest/api-reference/security/authentication/change-password/). For broader Security plugin recovery, begin with OpenSearch’s documentation on [applying security configuration](https://docs.opensearch.org/latest/security/configuration/security-admin/).

---

## TLS certificates

On first start, if `${DATA_VOLUME_ROOT}/certs` is missing required files, the stack generates a local self-signed CA and server certificates there.

### Use your own certificates

Place your files in `${DATA_VOLUME_ROOT}/certs` before starting (or replace the generated files and restart). This stack expects:

| File | Role |
|------|------|
| `root-ca.pem` | CA certificate (trusted by OpenSearch and Dashboards) |
| `node.pem` | OpenSearch HTTP/transport certificate |
| `node-key.pem` | OpenSearch private key |
| `dashboards.pem` | OpenSearch Dashboards certificate |
| `dashboards-key.pem` | OpenSearch Dashboards private key |

Optional: `root-ca-key.pem` if you want the stack tooling able to mint additional leaf certificates from that CA.

The entrypoint creates only **missing** files, so a complete custom set in that directory is left as-is.

---

## URLs

From the host, use:

- OpenSearch API: `https://127.0.0.1:9200` (or your published port)
- Dashboards UI: `https://127.0.0.1:5601` (accept the self-signed certificate warning)

Inside Compose, OpenSearch is also reachable as `https://opensearch.url:9200` (service alias). See the note at the top of this page about example hostnames.

---

## Upgrading images

```shell
cd opensearch
git pull
scripts/start.sh # or .\scripts\start.ps1 on Windows
```

Your data under `DATA_VOLUME_ROOT` is left in place.

---

## Contributing and license

Issues and pull requests are welcome on the [code repository](https://github.com/AnomalousVectors/opensearch). The project is licensed under the [MIT License](https://github.com/AnomalousVectors/opensearch/blob/main/LICENSE).
