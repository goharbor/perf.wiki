# Background

  Currently, the `perf` repository provides the ability of performance testing, includes prepare different size data on a fresh installed harbor and run API tests, finally a performance report can be generated after running the tests. In addition to focusing on performance test reports, the runtime metrics are also very important for us to help analyze performance problems. For example, we also need resource usage and distributed tracing capabilities to help locate performance bottlenecks. So here is an example to show how to set up a monitoring environment.

# Installation

## Deploy harbor

Harbor v2.4: https://github.com/goharbor/harbor/releases/tag/v2.4.0

We can download offline installer to install harbor, `harbor.yml` configuration should be modified before install to enable monitor related features.

Uncomment metric related fields to enable harbor metrics.
```yaml
metric:
  enabled: true
  port: 9090
  path: /metrics
```

Uncomment trace related fields to enable harbor tracing.
```yaml
trace:
  enabled: true
  jaeger:
    endpoint: http://targetIP:14268/api/traces
```

## Cadvisor & Postgresql exporter

We use [cadvisor](https://github.com/google/cadvisor) to analyzes resource usage and performance characteristics of harbor containers and [postgresql exporter](https://github.com/prometheus-community/postgres_exporter) to expose postgresql metrics.

cadvisor
```bash
VERSION=v0.37.5# use the latest release version from https://github.com/google/cadvisor/releases
sudo docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --volume=/dev/disk/:/dev/disk:ro \
  --publish=8080:8080 \
  --detach=true \
  --name=cadvisor \
  --privileged \
  --device=/dev/kmsg \
  gcr.io/cadvisor/cadvisor:$VERSION
```

postgresql exporter
```bash
pg_ip=`docker inspect harbor-db | jq -r .[0].NetworkSettings.Networks.harbor_harbor.IPAddress`
docker run \
      -d \
      -p 9187:9187 \
      --network harbor_harbor \
      -e DATA_SOURCE_NAME="postgresql://postgres:root123@$pg_ip:5432/postgres?sslmode=disable" \
    quay.io/prometheuscommunity/postgres-exporter:v0.10.0
```

## Prometheus & Grafana & Jaeger

We use [prometheus](https://prometheus.io/), [grafana](https://grafana.com/) and [jaeger](https://www.jaegertracing.io/) as monitor components, below is a sample docker-compose YAML to deploy these components.

docker-compose.yml
```yaml
version: '3.8'

networks:
  monitoring:
    driver: bridge

volumes:
  prometheus_data: {}
  grafana_data: {}

services:
  prometheus:
    image: prom/prometheus:v2.31.1
    container_name: prometheus
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
      - '--web.enable-lifecycle'
    ports:
      - "9090:9090"
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:8.2.3
    container_name: grafana
    restart: unless-stopped
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"
    networks:
      - monitoring

  jaeger:
    image: jaegertracing/all-in-one:1.26
    container_name: jaeger
    restart: unless-stopped
    ports:
      - "16686:16686"
      - "14268:14268"
      - "14250:14250"
    networks:
      - monitoring
```

prometheus.yaml
```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "harbor-advisor"
    static_configs:
    - targets: ["targetIP:8080"]

  - job_name: "harbor-db-exporter"
    static_configs:
    - targets: ["targetIP:9187"]

  - job_name: 'harbor-exporter'
    static_configs:
        # Scrape metrics from the Harbor exporter component
    - targets: ['targetIP:9090']

  - job_name: 'harbor-core'
    params:
        # Scrape metrics from the Harbor core component
      comp: ['core']
    static_configs:
    - targets: ['targetIP:9090']

  - job_name: 'harbor-registry'
    params:
        # Scrape metrics from the Harbor registry component
      comp: ['registry']
    static_configs:
    - targets: ['targetIP:9090']

  - job_name: 'harbor-jobservice'
    params:
        # Scrape metrics from the Harbor jobservice component
      comp: ['jobservice']
    static_configs:
    - targets: ['targetIP:9090']
```

After these components container be healthy, we can open the browser with http://targetIP:3000 to access the grafana, then we need add prometheus as data source, and then import dashboard to grafana. Here are some useful dashboards from community.

* [Harbor Dashboard](https://github.com/goharbor/harbor/blob/main/contrib/grafana-dashborad/metrics-example.json)
* [Cadvisor Dashboard](https://grafana.com/grafana/dashboards/13946)
* [Postgresql Dashboard](https://grafana.com/grafana/dashboards/9628)



# Performance Test

clone
```bash
$ git clone https://github.com/goharbor/perf
$ cd perf
```

prepare data
```bash
$ HARBOR_URL=https://admin:password@harbor.domain HARBOR_SIZE=ci go run mage.go prepare
```

run tests
```bash
$ HARBOR_URL=https://admin:password@harbor.domain go run mage.go
```

More details about [How to run the performance test](https://github.com/goharbor/perf/blob/main/README.md)


