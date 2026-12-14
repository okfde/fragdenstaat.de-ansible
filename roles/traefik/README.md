# Traefik role

Sets up traefik reverse proxy managed via quadlet/systemd.

## Adding vhosts/services

The task file `roles/traefik/tasks/router.yml` is provided for usage in other roles/playbooks.

```yaml
- name: Update reverse proxy configuration
  ansible.builtin.include_role:
    name: traefik
    tasks_from: _rewrite_prom_config.yml
    apply:
      delegate_to: edge1.okfn.de
  vars:
    traefik_service: <service>
    traefik_service_host: <service-host>
    traefik_service_upstream_url: "http://<internal-service-url>"
```
