# Podman role

Minimal role to install podman, enable timer for auto updates.

Also sets up subuid/subgid rangers for `containers` user as required for the user namespaces, see https://docs.podman.io/en/v4.6.1/markdown/options/userns.container.html for reference. The subuid/subgid range is selected to be above SUB_UID_MAX/SUB_GID_MAX and hence would never be autoallocated by `adduser` or such.
