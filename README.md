# Opencanary-Tines-Security-Workflow


A deception and alerting workflow built using **OpenCanary** as a decoy service and **Tines** to ingest, parse, filter, and alert on suspicious interactions.

## What Did I Build?

Imagine your house has a real front door, and you also put up a **fake "Admin Login" door** in the hallway that leads nowhere.

* Normal people never touch that fake door.
* If a hacker or automated bot knocks on it and types a username and password, **nothing real is exposed** instead, a silent alarm goes off.
* That alarm travels to an automation tool (**Tines**), filters out normal startup noise, and sends you a **clean email alert** saying who tried to get in, which fake door they hit, and what credentials they tried.
* Obv, used copilot for a little help in this.

Right now, the project is working end-to-end:
1. **OpenCanary** runs fake doors locally (an HTTP login decoy on port `8080` and an HTTP proxy decoy on port `8081`; FTP on port `21` is turned off to keep things focused).
2. A test login attempt triggers an event and sends it over a webhook to **Tines**.
3. **Tines** receives the event (`HTTP 201`) and sends the email alert.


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

## Tines Setup (How the Automation Works)

On your Tines storyboard, the workflow connects four building blocks in order:

1. **Webhook**
   * Receives incoming JSON payloads from OpenCanary's `WebhookHandler` (`HTTP 201` on acceptance).
   * Keep the live Webhook URL and any secret/auth settings in your local runtime config—never commit them to Git.
2. **Event Transform**
   * Parses the `message` field so downstream steps can read `logtype`, `node_id`, `src_host`, `dst_port`, and `logdata` (`USERNAME`, `PASSWORD`, `SKIN`) directly.
3. **Trigger (Noise Filter)**
   * Checks that `logtype` is **not** `1001` (startup/heartbeat messages), so only real decoy interactions continue.
4. **Send Email**
   * Sends a human-readable alert email whenever a real probe (such as `logtype: 3001`) passes the Trigger.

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


Note: For my very beginner friends, 

**What curl Actually Is ?**

Think of curl as a web browser without a screen. Instead of clicking buttons or typing into a form in Chrome/Safari, you tell curl in the terminal to send a web request to an address and print the server's reply.

**Check Tines:**

- Confirm the Webhook receives the event.
- Confirm Event Transform parses event_transform.alert.logtype as 3001.
- Confirm Trigger allows 3001 through (while filtering out 1001 heartbeats).

Confirm Send Email delivers the alert with resolved values instead of literal =event_transform... text. You can also re-emit a 3001 event from the Trigger action's Events tab while tuning the email layout.


Breaking Down the Fake-Login Command
Bash
curl -i -X POST http://127.0.0.1:8080/index.html -d "username=admin&password=Password123"
curl: Launch the command-line web client.

-i: Include the response headers (like HTTP/1.1 200 OK) alongside the page response so you can see whether the server answered.

-X POST: Send a POST request (the kind a website uses when you submit a login form), rather than just loading a page (GET).

[http://127.0.0.1:8080/index.html](http://127.0.0.1:8080/index.html): Target your own Mac (127.0.0.1 is "localhost" / loopback) on port 8080, where your fake HTTP login decoy (nasLogin) is listening. Nothing leaves your machine to attack a real website.

-d "username=admin&password=Password123": Attach fake form data—simulating an attacker or bot trying to sign in as admin with Password123.

What happens when you run it: OpenCanary catches the attempt, logs a 3001 alert with those details, forwards it to Tines over your webhook (HTTP 201), and Tines emails you.

Commands to Start the Project
Activate your Python virtual environment (from your opencanary folder):

Bash
source env/bin/activate
Start OpenCanary in foreground/dev mode (loads /etc/opencanaryd/opencanary.conf and streams logs right in the terminal):

Bash
opencanaryd --dev
Send a test probe (in a second terminal tab):

Bash
curl -i -X POST http://127.0.0.1:8080/index.html -d "username=admin&password=Password123"
Commands to Stop & Verify It Stopped
Normal stop (foreground --dev): Click into the OpenCanary terminal and press Ctrl + C.

Fallback stop (if a process hangs or you used background mode):

Bash
pkill -f opencanaryd
(Note: opencanaryd --stop often errors on macOS if /var/run/opencanaryd.pid isn't there.)

Verify ports are free:

Bash
lsof -i :8080 -i :8081 -i :21 || echo "Ports 8080, 8081, and 21 are free"
(Empty lsof output or exit code 1 with no matches is normal—those red crosses in VS Code's terminal just mean "nothing found," not a broken server.)


## Commands: Start, Test, and Stop

### 1. Start the Decoys
```bash
source env/bin/activate
opencanaryd --dev

### 2. Simulate a Fake Login Attempt
In a second terminal window, send a fake form submission to your local decoy (127.0.0.1 = this computer only):

Bash
**curl -i -X POST [http://127.0.0.1:8080/index.html](http://127.0.0.1:8080/index.html) -d "username=admin&password=Password123"**

curl: Sends a web request from the terminal (like an invisible browser).

-i: Shows response headers in the output.

-X POST: Submits data like a login form.

-d "...": Sends the test username and password that OpenCanary records and Tines emails you about.


### 3. Stop & Confirm Ports Are Free

Press Ctrl + C in the opencanaryd --dev terminal.

If needed, run pkill -f opencanaryd.

Check that nothing is still listening:

Bash

**lsof -i :8080 -i :8081 -i :21 || echo "Decoy ports are free"**


```

## Future Enhancements

**Automated Containment / Quarantine:** Add an HTTP Request or script/webhook step in Tines to block offending source IPs at a firewall/gateway or trigger host isolation workflows.

**Threat Intelligence Enrichment:** Query an IP reputation API (such as AbuseIPDB or VirusTotal) between the Trigger and Send Email actions to include reputation context in alerts.

**Additional Decoys:** Enable extra services (such as SSH or FTP) in opencanary.conf and verify how their logtype values appear in Tines.


---


## Why This Is a Great Beginner Project

* **Teaches *deception* (honeypots), not just blocking:** Most beginners only learn firewalls or scanners; setting up decoys shows how defenders spot attackers early.
* **Real automation habits (SOAR):** Wiring a tool to an email alert mirrors how security teams cut down manual log-watching.
* **Safe to test locally:** You can simulate an attack with a single `curl` command against `127.0.0.1` without risking real accounts or production servers.
* **Honest engineering trade-offs:** Disabling FTP to focus on HTTP, separating local runtime configs from the repo, and knowing which log lines are harmless noise (like OpenCanary logging `HTTP 201` as a warning when Tines accepts a webhook) are practical debugging skills and many more...

---
