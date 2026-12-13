# Feature Control: Hosted

> Host on your own network. Take full control of access and availability.

- **Postgres Server Optional**: Sometimes you just can't beat the simplicity of Sqlite
- **Distroless Image**: No shell, package manager, or extra bloat to compromise you
- **No Security Theatre**: Any "master secret key" is just a pretence at confidentiality

## Quick-Start

```sh
$ docker run \
    --env DATABASE_TYPE=SqliteMemory \
    --env SQLITE_FILE=/tmp/app.db
    --env GOOGLE_CLIENT_ID=google_client_id \
    --env GOOGLE_CLIENT_SECRET=google_client_secret \
    -p 8000:8000 \
    ghcr.io/zalphion/controwl:latest
```

Then navigate your browser to http://localhost:8000

## Environment Variables

**Note:** At least one identity provider is required.

| Name                    | Required    | Description                                                                                                                                                           |
| ----------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DATABASE_TYPE           | Yes         | Permitted values: `Postgres`, `Sqlite`, and `SqliteMemory`.                                                                                                           |
| ORIGIN                  | No          | URI for identity provider redirects. e.g. `https://features.acme.corp:8443`. **Default**: `http://localhost:$PORT`                                                    |
| PORT                    | No          | Port the web service will bind to. **Default**: `8000`                                                                                                                |
| POSTGRES_URI            | Conditional | Required when `DATABASE_TYPE` is `Postgres`. Requires a virtual database to be selected; schema is optional. e.g. `postgresql://mydb:5432/corp?current_schema=public` |
| POSTGRES_USERNAME       | Conditional | Required when `DATABASE_TYPE` is `Postgres`. Requires full control over the selected schema                                                                           |
| POSTGRES_PASSWORD       | Conditional | Required when `DATABASE_TYPE` is `Postgres`                                                                                                                           |
| SQLITE_FILE             | Conditional | Required when `DATABASE_TYPE` is `Sqlite`. Location of the sqlite database file. e.g. `/var/lib/controwl/app.db`                                                      |
| SDK_CACHE_MAX_AGE       | No          | **ISO8601 Duration**. `max-age` cache-control directive. Higher means greater cache efficiency at the risk of larger drift. **Default**: `PT10S`                      |
| GOOGLE_CLIENT_ID        | No          | Enables Google Identity Provider                                                                                                                                      |
| GOOGLE_CLIENT_SECRET    | Conditional | Required when `GOOGLE_CLIENT_ID` is set                                                                                                                               |
| GITHUB_CLIENT_ID        | No          | Enables GitHub Identity Provider                                                                                                                                      |
| GITHUB_CLIENT_SECRET    | Conditional | Required when `GITHUB_CLIENT_ID` is set                                                                                                                               |
| GITLAB_CLIENT_ID        | No          | Enables GitLab Identity Provider                                                                                                                                      |
| GITLAB_CLIENT_SECRET    | Conditional | Required when `GITLAB_CLIENT_ID` is set                                                                                                                               |
| MICROSOFT_CLIENT_ID     | No          | Enables Microsoft Identity Provider                                                                                                                                   |
| MICROSOFT_CLIENT_SECRET | Conditional | Required when `MICROSOFT_CLIENT_ID` is set                                                                                                                            |
| SESSION_LENGTH          | No          | **ISO8601 Duration**. Length of a web session before it expires. **Default**: `P7D`                                                                                   |
| EMAIL_DOMAIN_WHITELIST  | No          | Comma-seperated list of domains to permit for user emails. e.g. `mycorp.com,acme.org`. **Default**: `NULL`                                                            |

## Identity Providers

At least one Identity Provider is required for login:

- Google
- GitHub
- GitLab
- Microsoft

[TODO: Instructions](TODO)

## Database Support

### Postgresql

When in doubt, use Postgres. It's required when you want:

- multi-node deployments
- application replicas for performance and reliability
- automated backups and recovery from your RDBMS

### Sqlite

A simple, file-based database that's ideal for small-scale deployments.
Ensure you use a persistent volume, or you'll lose data when the container restarts.

### SqliteMemory

Only use for testing. You'll always lose data when the container restarts.

## Docker Tags & Versioning

Find the available docker tags in the [Github Container Repository](https://github.com/Zalphion/Controwl-Server/pkgs/container/controwl).

We follow [Semantic Versioning](https://semver.org/).

- `1.2.3`: Pinned to an exact patch release
- `1.2`: Tracks the latest patch for a specific minor version (recommended)
- `1`: Tracks the latest minor version for a specific major version
- `latest`: Tracks the latest stable release
- `snapshot`: Tracks the latest passing build

## Source Availability

The [Dockerfile](https://github.com/Zalphion/Controwl-Server/blob/main/Dockerfile)
and [Release Pipeline](https://github.com/Zalphion/Controwl-Server/blob/main/.github/workflows/release.yml)
are publicly available for your inspection. The source code of the application itself is proprietary and unavailable.

## Deployment

If you're contemplating a self-hosted deployment, then we'll defer to you on all the infrastructure decisions.
If you're unsure how to deploy a production-ready docker application, then the
[Cloud Edition](https://app.controwl.dev) will be a better fit for you.

These are the components necessary for your deployment.

### Container Runtime

To run and manage replicas and health checks for the server.
[Docker Container](https://github.com/Zalphion/Controwl-Server/pkgs/container/controwl).

e.g. Amazon ECS, Kubernetes, Docker Compose

### Load Balancer / Reverse Proxy

While not strictly necessary within a private network, the server isn't designed for public reachability; it lacks TLS and security rules.
One will also be necessary to balance load to a multi-replica deployment.

e.g. AWS EC2 Application Load Balancer

### Database

An embedded Sqlite database is perfectly capable of serving a single-node server.
But a Postgres RDBMS will greatly reduce the chance of accidental data-loss.

e.g. Amazon RDS
