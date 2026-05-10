# Ansible Role: Apache2 + PHP

Deze role installeert Apache2 en PHP op een Ubuntu server.

## Variabelen

- `http_port`: poort waarop Apache luistert (standaard: 80)

## Hoe je het gebruikt:

```yaml
- hosts: webservers
  roles:
    - tiffieeee.apache2
```
