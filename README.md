# Controwl

This repository is the community hub for [Controwl](https://controwl.dev).
Rather than keep whales on speed dial and community members "managed", community interaction is developer-centric;
looking and feeling much like an open-source project.

### Community Links

- [Feature Requests](https://github.com/Zalphion/Controwl-Server/issues/views/MDQ6VmlldzM5MjYw)
- [Bug Reports](https://github.com/Zalphion/Controwl-Server/issues/views/MDQ6VmlldzQzNDc4)
- [Planned Changes](https://github.com/Zalphion/Controwl-Server/issues/views/MDQ6VmlldzQzNDc5)
- [Discussions and Community Support](https://github.com/Zalphion/Controwl-Server/discussions)

### Premium Support
Available with a paid subscription.
Email controwl (at) zalphion (dot) com from your corporate email domain (when applicable).

## Documentation

Currently available here as Markdown.  TBD if an SSG will be used later.
A Github Wiki is currently not planned, as it does not support effective moderation for public contributions.
Community contributions to this repository are welcome.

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
    --env POSTGRES_URI=postgresql://localhost:5432/controwl
    --env POSTGRES_USERNAME=postgres
    --env POSTGRED_PASSWORD=letmein
    --env GOOGLE_CLIENT_ID=google_client_id \
    --env GOOGLE_CLIENT_SECRET=google_client_secret \
    -p 8000:8000 \
    ghcr.io/zalphion/controwl:latest
```
