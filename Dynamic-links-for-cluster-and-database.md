# MetaClusterLinks

`MetaClusterLinks` are specified in the `links` field of the cluster metadata. The value can be a JSON array or a string containing a serialized JSON array.

## Format

```ts
type MetaClusterLinks = MetaClusterLink[];

type MetaClusterLink = {
  url: string;
  type: 'cluster' | 'database';
  title?: string;
  context?: string;
  description?: string;
};
```

Required fields:

- `url` — a URL or URL template.
- `type` — the scope where the link applies:
  - `cluster` — the link is shown for the cluster;
  - `database` — the link is shown for the database.

Optional fields:

- `title` — the link text. If omitted, a default title is used for some known `context` values.
- `context` — the purpose of the link: affects the icon, default title/description, and link deduplication. See the list of [supported contexts](#existing-cluster_link_context-values).
- `description` — the link description. If omitted, a default description is used for some known `context` values.

Links without a `title` and without a default title for their `context` are not displayed. Links with unresolved placeholders in `url` are not displayed either.

## URL substitutions

You can use placeholders in `url`:

- `{name}` — taken from the current source (`cluster` for `type: 'cluster'`, `database` for `type: 'database'`);
- `{cluster.name}` — explicitly from the cluster data;
- `{database.name}` — explicitly from the database data.

The URL-encoded form `%7Bcluster.name%7D` is also supported. Substitution values are treated as URL component values and are always encoded with `encodeURIComponent`. Do not use placeholders for structural URL parts: the scheme, host, path separators, or query separators. These parts must be specified directly in the template.

## Example

```json
[
  {
    "type": "cluster",
    "context": "monitoring",
    "url": "https://monitoring.example.com/cluster/{name}"
  },
  {
    "type": "database",
    "context": "logging",
    "title": "Database logs",
    "url": "https://logs.example.com/?cluster={cluster.name}&database={database.name}"
  },
  {
    "type": "cluster",
    "context": "audit-logs",
    "title": "Audit logs",
    "url": "https://logs.example.com/audit/{name}"
  }
]
```

## Existing `CLUSTER_LINK_CONTEXT` values

| Context      | Value        | Purpose             |
| ------------ | ------------ | ------------------- |
| `CORES`      | `cores`      | links to core dumps |
| `LOGGING`    | `logging`    | links to logs       |
| `SLO_LOGS`   | `slo-logs`   | links to SLO logs   |
| `AUDIT_LOGS` | `audit-logs` | links to audit logs |
| `MONITORING` | `monitoring` | links to monitoring |

An unknown `context` is allowed, but it uses the standard link icon, and `title` must be set explicitly.
