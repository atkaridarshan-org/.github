# Logging

How services write logs, so that every service can be searched and shown in the same dashboards without extra setup.

## The rules

1. **Write to stdout, one JSON object per line.** The platform collects it. Do not write log files or send logs anywhere yourself.
2. **Every line has `time` (ISO 8601), `level` and `msg`.** Levels are `debug`, `info`, `warn`, `error` and `fatal`.
3. **`msg` is a fixed sentence, and values go in their own fields.** `{"msg":"Book created","bookId":"42"}` can be searched and counted; `"Created book 42"` cannot.
4. **One line per finished request**, with the fields below.
5. **Do not log health checks.** Answer them at `/healthz`, which probes and the load balancer use.
6. **Never log request or response headers, bodies, query strings, IP addresses or secrets.** They can hold tokens or personal data, and everyone who can sign in to Grafana can read every log.
7. **`error` means somebody should look at it.** A client sending a bad request is not an error of the service.

## Request lines

| Field | Example | |
|---|---|---|
| `msg` | `request completed` | Always this text |
| `method` | `GET` | |
| `path` | `/api/books/42` | Without the query string |
| `status` | `200` | Number |
| `durationMs` | `12` | Number. Leave it out for static files |

```json
{"time":"2026-12-22T09:48:58.444Z","level":"info","msg":"request completed","method":"GET","path":"/api/books","status":200,"durationMs":7}
```

The Service overview dashboard builds traffic, errors and response time from `status` and `durationMs`.

## Labels

The platform adds `namespace` and `container` as labels, and `pod` and `level` as metadata. Services do not add labels: Loki slows down when labels have many values, so an ID belongs in a field.

```logql
{namespace="bookstore-prod", container="bookstore-backend"} | json | status >= 500
```

## Examples

- Node.js without dependencies: the new-service template in `software-templates`
- Node.js with pino: `logger.js` and `index.js` in `bookstore-backend`
- nginx: `nginx.conf` in `bookstore-frontend`

Third-party software keeps its own format. The platform reads the level from the common ones.
