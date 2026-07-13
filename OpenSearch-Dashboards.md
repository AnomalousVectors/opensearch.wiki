# OpenSearch Dashboards

UI for exploring data in the Anomalous Vectors OpenSearch stack. For installation and lifecycle commands, see **[Home - Quick Start](Home#quick-start)**. For API validation and ingest destinations, see **[OpenSearch](OpenSearch)**.

Hub image: [anomalousvectors/opensearch-dashboards](https://hub.docker.com/r/anomalousvectors/opensearch-dashboards)

Examples use `https://127.0.0.1:5601` and local credentials `admin` / `admin` unless you set a different password at first start. On Windows PowerShell, use **`curl.exe`**.

---

## After data is indexed

When documents exist in OpenSearch, Dashboards is where you typically:

- Browse and filter records in **Discover** (Lucene or DQL)
- Define **index patterns** (or data views, depending on Dashboards version) so fields and time ranges resolve correctly
- Inspect structured fields while working through an assessment

Curated saved visualizations are not baked into the image yet. Discover plus carefully chosen index patterns is the primary analysis path.

Exporter configuration (including Burp Suite export) lives with those tools — see the [Burp Exporter wiki](https://github.com/AnomalousVectors/burp-exporter/wiki). This page assumes indexes already contain documents, or that you are preparing patterns for indexes you expect shortly.

Large HTTP bodies and similar fields: see [OpenSearch - Large documents and Discover](OpenSearch#large-documents-and-discover).

---

## Endpoints

| Context | URL |
|---------|-----|
| From the host (default) | `https://127.0.0.1:5601` |
| Login | `https://127.0.0.1:5601/app/login` |
| Discover | `https://127.0.0.1:5601/app/data-explorer/discover` |
| Index patterns (management) | `https://127.0.0.1:5601/app/management/opensearch-dashboards/indexPatterns` |

Accept the browser warning for the local self-signed certificate.

Sign in as **`admin`** with the OpenSearch admin password from first start ([Home - Admin password](Home#admin-password)). Dashboards does not maintain a separate password store. The start script also supplies that password to Dashboards for its backend connection to OpenSearch on each run.

---

## Validate Dashboards

```shell
curl.exe -sk -u admin:admin -H "osd-xsrf: true" "https://127.0.0.1:5601/api/status"
```

---

## Discover and index patterns

Official background: [Discover](https://docs.opensearch.org/latest/dashboards/discover/index-discover/), [Index patterns](https://docs.opensearch.org/latest/dashboards/management/index-patterns/).

### Recommended sequence

1. Confirm indexes and document counts on the [OpenSearch](OpenSearch) API (`_cat/indices`, `_count`).
2. Create an index pattern whose title matches the index (or expression) you care about.
3. Set the time field to the timestamp your documents actually use (chosen by the ingest tool, not by this stack).
4. Open Discover, select that pattern, and adjust the time range until events appear.

If you create patterns before any matching indexes exist, Discover may error until data appears. Prefer creating patterns after at least one successful ingest, then refresh field lists if mappings evolve.

### Create an index pattern in the UI

1. Open Discover: `https://127.0.0.1:5601/app/data-explorer/discover`.
2. Create an index pattern when prompted, or open [Index patterns](https://127.0.0.1:5601/app/management/opensearch-dashboards/indexPatterns).
3. Enter the index name or pattern (for example `YOUR_INDEX` or a prefix expression).
4. Choose the correct time field, then create the pattern.
5. Return to Discover; the index should be searchable and responsive to refresh.

### Create an index pattern via API (file form)

Write `index-pattern.json` (adjust `title`, pattern id, and `timeFieldName` to match your data):

```json
{
  "attributes": {
    "title": "YOUR_INDEX",
    "timeFieldName": "meta.indexed_at",
    "fields": "[{\"name\":\"meta.indexed_at\",\"type\":\"date\",\"esTypes\":[\"date\"],\"searchable\":true,\"aggregatable\":true,\"readFromDocValues\":true}]"
  }
}
```

```shell
curl.exe -sk -u admin:admin \
  -X POST "https://127.0.0.1:5601/api/saved_objects/index-pattern/YOUR_INDEX?overwrite=true" \
  -H "osd-xsrf: true" -H "Content-Type: application/json" \
  --data-binary "@index-pattern.json"
```

List patterns:

```shell
curl.exe -sk -u admin:admin -H "osd-xsrf: true" \
  "https://127.0.0.1:5601/api/saved_objects/_find?type=index-pattern&per_page=100"
```

Delete a pattern (by saved-object id):

```shell
curl.exe -sk -u admin:admin -X DELETE \
  "https://127.0.0.1:5601/api/saved_objects/index-pattern/YOUR_INDEX" \
  -H "osd-xsrf: true"
```

---

## Example: Burp Exporter default index names (optional)

[Burp Exporter](https://github.com/AnomalousVectors/burp-exporter) documents default index names such as `tool-burp-traffic`, `tool-burp-findings`, `tool-burp-sitemap`, `tool-burp-settings`, and `tool-burp-exporter`. Use the file-based pattern above once per index (set `title` / URL id accordingly, with time field `meta.indexed_at` when that is what the exporter writes).

Exporter destination authentication and TLS options belong in the [Burp Exporter wiki](https://github.com/AnomalousVectors/burp-exporter/wiki). If you create patterns before any matching indexes exist, Discover may error until data appears. Prefer creating patterns after those indexes have received data at least once, then refresh field lists if mappings evolve.

Then open Discover: `https://127.0.0.1:5601/app/data-explorer/discover`.

---

## See also

- [Home](Home) — Quick Start, credentials, upgrades
- [OpenSearch](OpenSearch) — API validation, queries, and common stack issues
