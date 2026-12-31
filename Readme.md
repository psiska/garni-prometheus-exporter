# Archival notice

This project is no longer maintained. For up-to-date solution head to https://github.com/psiska/prometheus-garni-exporter

# Garni weather station prometheus exporter

## What

This nginx configuration accepts data values from [Garni 1025 Arcus](https://www.garnitechnology.com/garni-1025-arcus/) weather station and exposes them for Prometheus.

## How

Garni 1025 Arcus supports sending the measured values meteo-service (e.g. wunderground) or to the server of choice.

This nginx lua script will accept push data from meteo station and expose endpoint for prometheus to consume data points.

This nginx configuration exposes 2 endpoints

- /weatherstation/updateweatherstation.php
- /weather/prometheus

## Installation

### Nginx

On arch linux install following packages:

```shell
pacman -S nginx-mainline
paru -S lua-resty-core nginx-mainline-mod-lua
```


### Nginx config

1. copy file to your nginx config dir server
2. include from main file 'include garni.conf;'
3. modify listen port to your taste

### Prometheus

Include following config in your prometheus config (Usually /etc/prometheus/prometheus.yml)

Given that prometheus runs on same host as nginx.

```yaml
scrape_configs:
  - job_name: "garni"
    static_configs:
      - targets: ["localhost:8091"]
    metrics_path: /weather/prometheus
````


## Other projects

- [buffy007/garni](https://github.com/buffy007/garni) - PHP script for Garni weather station
