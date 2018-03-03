## Traefik integration

If there's a local traefik reverse-proxy on your development environment, you
can access the site through http://drupalfr.docker/

Alternative hostnames can be provided by setting environment variables, for
instance using a .env file. See the example.env file for the available
variables.

A Traefik configuration and docker-compose.yml are in the `conf/traefik` folder
to ease the usage.

To start Traefik:

```bash
cd conf/traefik
docker-compose pull
docker-compose up
```