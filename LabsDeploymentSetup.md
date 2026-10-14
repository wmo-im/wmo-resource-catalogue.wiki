# WMO Resource Catalogue Labs Deployment and Setup

## Overview

This page describes the deployment of wmo-resource-catalogue on WIS2 Labs, available at https://wmo-resource-catalogue.labs.wis2.io.

### Infrastructure

wmo-resource-catalogue is deployed to the European Weather Cloud (EWC) (`ubuntu-24.04-2025060410260`), with ports 443 and 8883 enabled.

### Software

wmo-resource-catalogue is powered by the [wmo-resource-catalogue ](https://github.com/wmo-im/wmo-resource-catalogue ) Reference Implementation.

## Deployment

### Initial setup

```bash
sudo apt update
sudo apt install make git vim unzip nginx  -y
# install Docker as per https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
# update Docker group privileges as per https://docs.docker.com/engine/install/linux-postinstall 
```

### Traefik and certificates

Deployment, proxy and certificates are automatically managed by Traefik / Let's Encrypt.

### wmo-resource-catalogue

wmo-resource-catalogue is deployed as follows:

```bash
git clone https://github.com/wmo-im/wmo-resource-catalogue.git
cd wmo-resource-catalogue
```

The default setup requires the following changes:

```diff
diff --git a/docker-compose.traefik.yml b/docker-compose.traefik.yml
index e7c3fa4..07fe4e9 100644
--- a/docker-compose.traefik.yml
+++ b/docker-compose.traefik.yml
@@ -33,7 +33,7 @@ services:
     labels:
       - traefik.enable=true
       - traefik.docker.network=wmo-resource-catalogue-net
-      - traefik.http.routers.catalogue-api.rule=Host(`HOSTNAME`)
+      - traefik.http.routers.catalogue-api.rule=Host(`wmo-resource-catalogue.labs.wis2.io`)
       - traefik.http.routers.catalogue-api.entrypoints=websecure
       - traefik.http.routers.catalogue-api.tls=true
       - traefik.http.routers.catalogue-api.tls.certresolver=le
@@ -43,12 +43,12 @@ services:
     labels:
       - traefik.enable=true
       - traefik.docker.network=wmo-resource-catalogue-net
-      - traefik.tcp.routers.mqtt.rule=HostSNI(`HOSTNAME`)
+      - traefik.tcp.routers.mqtt.rule=HostSNI(`wmo-resource-catalogue.labs.wis2.io`)
       - traefik.tcp.routers.mqtt.entrypoints=mqtt
       - traefik.tcp.routers.mqtt.tls.certresolver=le
       - traefik.tcp.services.mqtt.loadbalancer.server.port=1883
 
-      - traefik.http.routers.mqtt-ws.rule=Host(`HOSTNAME`) && PathPrefix(`/mqtt`)
+      - traefik.http.routers.mqtt-ws.rule=Host(`wmo-resource-catalogue.labs.wis2.io`) && PathPrefix(`/mqtt`)
       - traefik.http.routers.mqtt-ws.entrypoints=websecure
       - traefik.http.routers.mqtt-ws.tls=true
       - traefik.http.routers.mqtt-ws.tls.certresolver=letsencrypt
@@ -56,12 +56,12 @@ services:
 
   wmo-resource-catalogue-grafana:
     environment:
-      - GF_SERVER_ROOT_URL=https://grafana.HOSTNAME/
+      - GF_SERVER_ROOT_URL=https://grafana.wmo-resource-catalogue.labs.wis2.io/
       - GF_SERVER_SERVE_FROM_SUB_PATH=false
     labels:
       - traefik.enable=true
       - traefik.docker.network=wmo-resource-catalogue-net
-      - traefik.http.routers.catalogue-grafana.rule=Host(`grafana.HOSTNAME`)
+      - traefik.http.routers.catalogue-grafana.rule=Host(`grafana.wmo-resource-catalogue.labs.wis2.io`)
       - traefik.http.routers.catalogue-grafana.entrypoints=websecure
       - traefik.http.routers.catalogue-grafana.tls=true
       - traefik.http.routers.catalogue-grafana.tls.certresolver=le
diff --git a/wmo-resource-catalogue.env b/wmo-resource-catalogue.env
index e479532..e6d4f0f 100644
--- a/wmo-resource-catalogue.env
+++ b/wmo-resource-catalogue.env
@@ -1,5 +1,5 @@
 export WMO_RESOURCE_CATALOGUE_LOGGING_LEVEL=DEBUG
-export WMO_RESOURCE_CATALOGUE_API_URL=http://localhost:8000
+export WMO_RESOURCE_CATALOGUE_API_URL=https://wmo-resource-catalogue.labs.wis2.io
 export WMO_RESOURCE_CATALOGUE_API_URL_DOCKER=http://wmo-resource-catalogue-api:8080
 export WMO_RESOURCE_CATALOGUE_BACKEND_TYPE=Elasticsearch
 export WMO_RESOURCE_CATALOGUE_BACKEND_CONNECTION=http://wmo-resource-catalogue-backend:9200
@@ -9,7 +9,7 @@ export WMO_RESOURCE_CATALOGUE_CACHE_RETENTION_SECONDS=3600
 export WMO_RESOURCE_CATALOGUE_WIS2_GDC_CENTRE_ID=ca-eccc-msc-global-discovery-catalogue
 export WMO_RESOURCE_CATALOGUE_WIGOS_GOFC_CENTRE_ID=ca-eccc-msc-global-observing-facility-catalogue
 export WMO_RESOURCE_CATALOGUE_COLLECTOR_URL=http://wmo-resource-catalogue-metrics-collector:8006
-export WMO_RESOURCE_CATALOGUE_GB=mqtts://everyone:everyone@globalbroker.meteo.fr:8883
+export WMO_RESOURCE_CATALOGUE_GB=wss://everyone:everyone@globalbroker.meteo.fr:443/mqtt
 #export WMO_RESOURCE_CATALOGUE_GB=${WMO_RESOURCE_CATALOGUE_BROKER_URL}
 export WMO_RESOURCE_CATALOGUE_WIS2_GDC_GB_TOPIC=cache/a/wis2/+/metadata
 export WMO_RESOURCE_CATALOGUE_WIGOS_GOFC_GB_TOPIC=cache/a/wigos/+/metadata
@@ -55,3 +55,6 @@ export WMO_RESOURCE_CATALOGUE_GB_LINK_INMET="br-inmet-global-broker,mqtts://ever
 #export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_HOURS=hours of service
 #export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_INSTRUCTIONS=contact instructions
 #export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_ROLE=host
+
+# set Let's Encrypt email
+export ACME_EMAIL=you@example.com
```

At this point wmo-resource-catalogue can be started as follows by running the `Makefile` startup target:

```bash
make traefik
```

wmo-resource-catalogue should then be available at https://wmo-resource-catalogue.labs.wis2.io