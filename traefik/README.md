# traefik

Example playbook for deploying Traefik with Consul Catalog provider.

---

Traefik is configured to redirect all HTTP connections to HTTPS, so it's imperative you override LetsEncrypt configuration values for it to be able to request SSL certificates on your behalf. Please leave the default value of `caServer` intact while you are testing - it's configured to point at ACME staging server, so you won't run up against the [rate limits](https://letsencrypt.org/docs/rate-limits/) while testing.

Production CA server is [https://acme-v02.api.letsencrypt.org/directory](https://acme-v02.api.letsencrypt.org/directory)

Example playbook:

```yml
---
# Deploys Traefik edge router

- name: Provision Traefik edge router
  hosts: all
  vars:
    traefik_environment:
      CONSUL_HTTP_TOKEN: b1gs33cr3t
    traefik_config:
      entryPoints:
        web:
          address: ":80"
          http:
            redirections:
              entryPoint:
                to: websecure
                scheme: https
                permanent: true
        websecure:
          address: ":443"
        vpn:
          address: ":1194"
      providers:
        consulCatalog:
          exposedByDefault: false
          endpoint:
            address: 127.0.0.1:8500
      certificatesResolvers:
        letsencrypt:
          acme:
            email: admin@example.com
            caServer: https://acme-staging-v02.api.letsencrypt.org/directory
            storage: "{{ traefik_data_dir }}/acme.json"
            httpChallenge:
              entryPoint: web
  roles:
    - traefik
```

More configuration options and explanations in the [defaults/main.yml](/traefik/defaults/main.yml)

## Consul ACL token policy

I've configured my Consul cluster with default policy of deny, so it's imperative `CONSUL_HTTP_TOKEN` has the correct ACL policy applied or else Traefik won't be able to configure itself via the [Catalog API](https://www.consul.io/api/catalog.html).

Here's an example policy with correct access rights:

```hcl
service "" {
  policy = "read"
}

node "" {
  policy = "read" 
}
```

This token is passed to Traefik in the systemd service configuration.
