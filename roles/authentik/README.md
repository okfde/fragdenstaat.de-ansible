# Authentik role

Installs authentik and configures routing definition for the reverse proxy.

The role variable `authentik_reverse_proxy` defines a pre-existing podman network that is shared with the reverse proxy traefik. See `traefik_reverse_proxy` in the traefik role.

This role sets up three container services that are managed as quadlets with systemd: `authentik-server.service`, `authentik-worker.service` and `authentik-postgres.service` that are part of `authentik.target`, with `systemctl restart authentik.target` being the equivalent to `docker compose restart`.

## Updates

Patch releases are updated automatically from registry.
