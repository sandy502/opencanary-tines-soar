## 1. Webhook (Intake)

```json
{
  "webhook": {
    "body": {
      "message": "{\"dst_host\": \"127.0.0.1\", \"dst_port\": 8080, \"local_time\": \"2026-12-22 09:39:59.576492\", \"local_time_adjusted\": \"2026-12-22 15:09:59.576513\", \"logdata\": {\"HOSTNAME\": \"127.0.0.1\", \"PASSWORD\": \"<REDACTED_PASSWORD>\", \"PATH\": \"/index.html\", \"SKIN\": \"nasLogin\", \"USERAGENT\": \"curl/8.7.1\", \"USERNAME\": \"admin\"}, \"logtype\": 3001, \"node_id\": \"fileserver-backup-01\", \"src_host\": \"127.0.0.1\", \"src_port\": 53302, \"utc_time\": \"2026-12-22 09:39:59.576508\"}"
    },
    "headers": {
      "x_forwarded_for": "<REDACTED_PUBLIC_IP>",
      "x_forwarded_proto": "https",
      "x_forwarded_port": "443",
      "host": "<your-tines-tenant>.tines.com",
      "x_amzn_trace_id": "<REDACTED_TRACE_ID>",
      "user_agent": "python-requests/2.33.0",
      "accept_encoding": "gzip, deflate, zstd",
      "accept": "*/*",
      "content-type": "application/json",
      "content-length": "505",
      "version": "HTTP/1.1",
      "request-method": "POST",
      "date": "Tue, 22 Dec 2026 09:40:00 UTC",
      "request_ip": "<REDACTED_PUBLIC_IP>"
    },
    "response": {
      "body": {
        "status": "ok"
      },
      "status": 201
    }
  }
}
```

---


## 2. Event Transform (Payload Unpacking)

```json

{
  "event_transform": {
    "alert": {
      "dst_host": "127.0.0.1",
      "dst_port": 8080,
      "local_time": "2026-12-22 09:39:59.576492",
      "local_time_adjusted": "2026-12-22 15:09:59.576513",
      "logdata": {
        "HOSTNAME": "127.0.0.1",
        "PASSWORD": "<REDACTED_PASSWORD>",
        "PATH": "/index.html",
        "SKIN": "nasLogin",
        "USERAGENT": "curl/8.7.1",
        "USERNAME": "admin"
      },
      "logtype": 3001,
      "node_id": "fileserver-backup-01",
      "src_host": "127.0.0.1",
      "src_port": 53302,
      "utc_time": "2026-12-22 09:39:59.576508"
    }
  }
}
```

---

## 3. Condition (Noise Filter)


```json


{
  "condition": {
    "rule_matched": true,
    "rule_results": [
      {
        "type": "field!=value",
        "path": "<<event_transform.alert.logtype>>",
        "matched": true,
        "field": "3001",
        "value": "1001"
      }
    ],
    "path_results": [
      {
        "uid": "<REDACTED_UID>",
        "name": null,
        "matched": true,
        "rule_results": [
          {
            "type": "field!=value",
            "path": "<<event_transform.alert.logtype>>",
            "matched": true,
            "field": "3001",
            "value": "1001"
          }
        ]
      }
    ]
  }
}
```

---

## 4. Send Email (Alert Output)


```json


{
  "send_email": {
    "status": "success",
    "mail": {
      "to": [
        "<recipient-1@example.com>",
        "<recipient-2@example.com>"
      ],
      "reply_to": "<reply-to@example.com>",
      "sender_address": null,
      "sender_name": "<Sender Name>",
      "cc": [],
      "bcc": [],
      "subject": "Canary Alert: HTTP Login on =fileserver-backup-01",
      "body": "Honeypot Alert Triggered!\nNode: = fileserver-backup-01\nLog Type: = 3001\nSource IP: = 127.0.0.1\nTarget Port: = 8080\nCaptured Data: =JSON_STRINGIFY({\"HOSTNAME\":\"127.0.0.1\",\"PASSWORD\":\"<REDACTED_PASSWORD>\",\"PATH\":\"/index.html\",\"SKIN\":\"nasLogin\",\"USERAGENT\":\"curl/8.7.1\",\"USERNAME\":\"admin\"})",
      "headers": null,
      "content_type": null,
      "advanced_html": true,
      "attachments": []
    }
  }
}

```
