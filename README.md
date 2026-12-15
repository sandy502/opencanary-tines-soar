# Opencanary-Tines-SOAR


An end-to-end deception and SOAR alerting workflow built on macOS using **OpenCanary** as a decoy service and **Tines** to ingest, parse, filter, and alert on suspicious interactions.


> **Current Scope Note:** This lab runs OpenCanary locally on macOS (HTTP decoy on port `8080`, HTTP proxy on port `8081`) and uses a free Tines workspace (which does not include the Cases API), so automated notifications are delivered via **Send Email** rather than Tines Cases.

---

## Architecture & Data Flow


```
+-------------------------------------------------------------------+
| macOS Host (OpenCanary)                                           |
|  - HTTP Decoy (Synology DiskStation login) on port 8080           |
|  - HTTP Proxy on port 8081                                        |
|  - Forwards JSON alerts via HTTP POST to Tines Webhook            |
+-------------------------------------------------------------------+
                                  │
                                  ▼
+-------------------------------------------------------------------+
| Tines Storyboard                                                  |
|  1. Webhook          ──▶ Receives raw event (webhook.body.message)|
|  2. Event Transform  ──▶ =JSON_PARSE(webhook.body.message)        |
|  3. Trigger          ──▶ event_transform.alert.logtype != 1001    |
|  4. Send Email       ──▶ Dynamic formula pills in Subject & Body  |
+-------------------------------------------------------------------+

```



## Project Structure


Plaintext

**opencanary-tines-soar/**

**├── .gitignore          # Excludes virtual environments, logs, and secrets**

**├── README.md           # Full setup, Tines configuration, and testing guide**

**└── opencanary.conf     # Sanitized OpenCanary config (ports 8080/8081 + placeholder URL)**



---



**Step 1: OpenCanary Setup on macOS**

Copy and configure opencanary.conf:

Copy **opencanary.conf** to **/etc/opencanaryd/opencanary.conf** (or the config path used by your OpenCanary installation) and replace the placeholder URL:

Plaintext

**https://<your-tines-tenant>[.tines.com/webhook/](https://.tines.com/webhook/)<your-webhook-id>**

with your actual Tines Webhook URL.

Verify decoy ports:

**HTTP: 8080**

**HTTP Proxy: 8081**

Start OpenCanary:

Run in foreground development mode while testing:

Bash

opencanaryd --dev

(Optional: once verified, you can start/stop it as a daemon with opencanaryd --start and opencanaryd --stop.)


---


**Step 2: Tines SOAR Configuration**

Because Tines configuration lives in your Tines storyboard rather than inside Git, recreate these four actions in order:

1. Webhook Action
Purpose: Receives HTTP POST JSON payloads sent by OpenCanary.

Incoming Field: The raw event string arrives under **webhook.body.message**.

2. Event Transform Action
Purpose: Converts the stringified JSON payload in webhook.body.message into structured fields so downstream actions can query individual attributes.

Formula:

Plaintext

**=JSON_PARSE(webhook.body.message)**

Resulting Fields: Exposes alert attributes under event_transform.alert.* (such as node_id, logtype, src_host, dst_port, and logdata).

3. Trigger Action (Noise Filtering)
Purpose: Drops routine OpenCanary startup heartbeat events (logtype: 1001) so email alerts only fire on actual decoy interactions (such as logtype: 3001 HTTP login attempts).

Condition:

Plaintext

**event_transform.alert.logtype != 1001**

4. Send Email Action (Alerting)
   
Purpose: Sends a formatted alert email whenever the Trigger passes an event.

Important Formula Pill Rule: In Tines Send Email fields, insert dynamic values as formula pills (using the + pill picker / {{ ... }} pill syntax) rather than typing raw = strings as plain text, otherwise literal =event_transform... text will appear in the email.

Use these formula pills in your Send Email body:

Plaintext

**Honeypot Alert Triggered!
Node: [Pill: event_transform.alert.node_id]
Log Type: [Pill: event_transform.alert.logtype]
Source IP: [Pill: event_transform.alert.src_host]
Target Port: [Pill: event_transform.alert.dst_port]
Captured Data: [Pill: JSON_STRINGIFY(event_transform.alert.logdata)]**

(Tip: You can also inspect individual credential fields like **event_transform.alert.logdata.USERNAME** and **event_transform.alert.logdata.PASSWORD** if present in the payload.)

Sample Event Payload (logtype: 3001)

When a client sends a login attempt to the HTTP decoy on port 8080, OpenCanary emits an event resembling:

**JSON
{
  "node_id": "fileserver-backup-01",
  "logtype": 3001,
  "src_host": "127.0.0.1",
  "dst_port": 8080,
  "logdata": {
    "USERNAME": "admin",
    "PASSWORD": "Password123"
  }
}**


---


**Step 3: Testing the Pipeline**

Send a test HTTP POST login probe to the decoy on port 8080:

Bash
**curl -X POST [http://127.0.0.1:8080/index.html](http://127.0.0.1:8080/index.html) -d "username=admin&password=Password123"**


**Check Tines:**

- Confirm the Webhook receives the event.
- Confirm Event Transform parses event_transform.alert.logtype as 3001.
- Confirm Trigger allows 3001 through (while filtering out 1001 heartbeats).

Confirm Send Email delivers the alert with resolved values instead of literal =event_transform... text. You can also re-emit a 3001 event from the Trigger action's Events tab while tuning the email layout.




## Future Enhancements

**Automated Containment / Quarantine:** Add an HTTP Request or script/webhook step in Tines to block offending source IPs at a firewall/gateway or trigger host isolation workflows.

**Threat Intelligence Enrichment:** Query an IP reputation API (such as AbuseIPDB or VirusTotal) between the Trigger and Send Email actions to include reputation context in alerts.

**Additional Decoys:** Enable extra services (such as SSH or FTP) in opencanary.conf and verify how their logtype values appear in Tines.
