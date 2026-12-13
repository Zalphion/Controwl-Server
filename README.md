# Controwl

> Feature Flags for Developers

- **Feature Flags**: with Advanced Rollout Strategies and Audiences
- **Dynamic Config**: Keep your application subscribed to updates
- **Low Cost**: Flat Pricing with a full-featured Free Tier

## Editions

### Cloud

> Let us do the heavy lifting for you.  Simple and efficient.

Get started with a free account at https://app.controwl.dev

### Hosted

> Host on your own network.  Take full control of access and availability.

Read [HOSTED.md](https://github.com/Zalphion/Controwl-Server/blob/main/HOSTED.md) to get started,
or get your hands dirty right now.

```sh
$ docker run \
    --env DATABASE_TYPE=SqliteMemory \
    --env SQLITE_FILE=/tmp/app.db
    --env GOOGLE_CLIENT_ID=google_client_id \
    --env GOOGLE_CLIENT_SECRET=google_client_secret \
    -p 8000:8000 \
    ghcr.io/zalphion/controwl:latest
```
