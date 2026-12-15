# OpenCanary + Tines SOAR Alerting Lab

Automated deception and response workflow running OpenCanary on macOS and forwarding decoy events to Tines for filtering and email alerting.

## Architecture
`OpenCanary (HTTP 8080 / Proxy 8081)` -> `Tines Webhook` -> `Event Transform (JSON_PARSE)` -> `Trigger (logtype != 1001)` -> `Send Email`

## Setup
1. Copy `opencanary.conf` to `/etc/opencanaryd/opencanary.conf` and replace the placeholder Tines webhook URL with your real webhook URL.
2. Run OpenCanary on macOS:
   ```bash
   opencanaryd --dev
3. In Tines, parse incoming events in **Event Transform** using `=JSON_PARSE(webhook.body.message)`, filter out startup heartbeats (`logtype: 1001`) with a **Trigger** (`event_transform.alert.logtype != 1001`), and map alert fields via formula pills inside a **Send Email** action.

## Test HTTP Decoy Alert
bash
curl -X POST http://127.0.0.1:8080/index.html -d "username=admin&password=Password123"

