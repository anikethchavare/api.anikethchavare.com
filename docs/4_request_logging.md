# api.anikethchavare.com / docs / 4_request_logging.md

This document defines the telemetry pipeline and MongoDB document schema used to log API transactions in the `api.request_logs` collection. It is used for historical auditing and performance tracking.

<hr>

## 1. 📊 Logging Schema

The table below defines the exact fields extracted from the network lifecycle and stored as documents in the MongoDB `request_logs` collection (under the `api` database).

| Field Name | Data Type                  | Source | Description |
| :--- |:---------------------------| :--- | :--- |
| `_id` | `String`                     | Middleware | The unique `request_id` (`req_...`) tracking the lifecycle of the transaction. |
| `success` | `Boolean`                  | HTTP Response | Indicates whether the API request was completed successfully. |
| `message` | `String`                     | HTTP Response | The human-readable string message explaining the outcome of the transaction. |
| `data` | `Object`                    | HTTP Response | The internal payload document containing the core response data. |
| `meta` | `Object`                    | HTTP Response | Contextual metadata document containing extra fields (e.g., rate limits, errors). |
| `api_version` | `String`                     | Application | The semantic version of the running API instance. |
| `timestamp` | `Date (UTC)` | Middleware | The exact UTC date and time the transaction was processed. |
| `status_code` | `Int32`                  | HTTP Response | The final HTTP status code returned to the client (e.g., `200`, `404`, `500`). |
| `ip_address` | `String`                     | HTTP Header | The IP address of the client making the request (supports IPv4 and IPv6). |
| `user_agent` | `String \| Null`                     | HTTP Header | The client application or browser details initiating the network request. |
| `origin` | `String`                     | HTTP Header | The domain or scheme where the request originated from (CORS indicator). |
| `path` | `String`                     | HTTP Request | The absolute path endpoint targeted by the client (e.g., `/v1/sample`). |
| `vercel_execution_id` | `String \| Null`                     | Environment | The specific internal function execution ID assigned by the Vercel serverless platform. |
| `http_version` | `String \| Null`                     | HTTP Request | The HTTP protocol version used for the connection (e.g., `1.1`, `2`). |
| `error_details` | `String \| Null` | HTTP Response | The complete stack trace string capturing unhandled server exceptions (`null` if successful). |

<hr>

## 2. 🧹 Data Retention

To optimize storage space and protect transactional telemetry, the `request_logs` collection uses an automated **30-day Time-To-Live (TTL)** index on the `timestamp` field in MongoDB Atlas. Documents older than 30 days are automatically purged by MongoDB without requiring external scheduled jobs.

<hr>

## 3. 🧭 Next Guide

* **[5_setup.md](./5_setup.md) $\rightarrow$** Proceed to the setup guide to learn how to clone, configure, and deploy the complete API application locally.