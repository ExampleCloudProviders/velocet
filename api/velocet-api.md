# Velocet Partner Operations Guide

**Velocet Networks B.V.** · Version 3.2 · Updated 4 November 2026

How Velocet partners onboard customers, request changes and cancellations, and reconcile the monthly partner billing file, plus a short reference of the customer-facing Edge Configuration API.

This guide is for resellers and distributors who sell Velocet. It describes how customer accounts are created and changed, which products and SKUs you can sell, and the format of the monthly billing file you receive.

> **Note:** Velocet does not offer a partner or provisioning API. Customer accounts are created and changed by Velocet operations from requests you submit in the Partner Portal, and billing data is delivered as a monthly CSV file. The Edge Configuration API described in section 8 is for customers to configure their own service; it cannot create accounts, place orders or return billing data.

| Task | How | Turnaround |
| --- | --- | --- |
| Onboard a customer | Customer onboarding form in the Partner Portal | 1 business day |
| Change plan, products or regions | Service request in the Partner Portal | 2 business days |
| Cancel a customer | Service request in the Partner Portal | 2 business days; effective at month end |
| Get billing data | Monthly partner billing file (SFTP and Partner Portal) | 3rd business day of the month |
| Configure a customer's service | Customer dashboard or Edge Configuration API | Immediate |

| System | Address |
| --- | --- |
| Partner Portal | `https://partners.velocet.example` |
| Billing file SFTP | `sftp.partners.velocet.example`, port 22 |
| Edge Configuration API | `https://api.velocet.example/edge/v2` |

## Contents

1. Partner operations at a glance
2. Customer onboarding
3. Service requests
4. Product codes
5. Partner billing file
6. File delivery and SFTP
7. Corrections and disputes
8. Edge Configuration API
9. Support and contacts

## 1. Partner operations at a glance

_Partner accounts, roles, business days and how requests are tracked._

### Partner account

Each partner has a partner ID (for example `P10482`) and a Partner Portal organisation. Distributors have one partner ID and record the reseller on each customer; the billing file of a distributor covers the customers of all its resellers.

| Portal role | Can |
| --- | --- |
| Partner admin | Manage portal users, SFTP keys and partner contacts; everything below |
| Operations | Submit onboarding forms and service requests; view customer accounts |
| Billing | Download billing files and invoices; open billing disputes |
| Read only | View customer accounts, requests and billing files |

### Business days and cut-off

- Velocet partner operations works Monday to Friday, 08:00 to 20:00 CET, except Dutch public holidays.
- Requests submitted after 16:00 CET are counted from the next business day.
- Turnaround times are measured from submission to the status `Completed` in the Partner Portal.

### Request tracking

Every onboarding form and service request gets a request number (for example `REQ-2026-118342`) and moves through the statuses below. The portal emails the submitter at every status change.

| Status | Meaning |
| --- | --- |
| `Submitted` | Received by Velocet, waiting for review |
| `In review` | Being checked by partner operations |
| `Waiting for partner` | Information is missing or unclear; the request comment says what is needed. The turnaround clock stops |
| `Completed` | Done; the confirmation email holds the details (for example the Velocet account ID) |
| `Rejected` | Not carried out; the reason is in the request |

## 2. Customer onboarding

_The customer onboarding form, its fields, the process and turnaround._

To onboard a customer, submit the customer onboarding form in the Partner Portal (Customers → Onboard a customer). Velocet operations creates the customer's Velocet account within one business day and emails an admin invite to the customer's administrator. Bulk onboarding of more than 20 customers is available by uploading the same fields as a CSV template from the same page.

### Form fields

| Field | Required | Format and rules |
| --- | --- | --- |
| Customer reference | yes | Your own account ID for the customer, up to 64 characters, unique within your partner ID. It appears on every billing file row |
| Company legal name | yes | As it should appear on the account |
| Reseller | distributors only | The reseller that sells to the customer, from your reseller list |
| Registered address | yes | Street, city, postal code, country (ISO 3166-1 alpha-2) |
| Tax ID | no | VAT or tax number |
| Primary domain | yes | The customer's main domain, for example `harbourline.example`; used for the duplicate check |
| Admin contact | yes | First name, last name, work email and phone of the person who receives the admin invite |
| Technical contact | no | Name and email for incident notifications |
| Products | yes | One or more of CDN, Image Optimizer, Edge Functions, Edge Shield. CDN is always enabled |
| Rate plan | yes | `Standard` (pay as you go) or `Committed spend` |
| Minimum monthly commitment | committed spend only | Amount in USD, EUR or GBP; at least 3,000. A signed commitment agreement must be attached |
| Commitment term | committed spend only | 12, 24 or 36 months |
| Delivery regions | yes | `All regions` (default) or `North America and Europe only` |
| Expected monthly traffic | yes | Estimated GB delivered and requests per month, for capacity planning |
| Spend alert threshold | no | Monthly amount at which Velocet emails you and the customer |
| Requested start date | no | Default is as soon as possible |

### What happens next

1. The form is checked for completeness and screened against export-control and sanctions lists.
2. Velocet checks that the primary domain does not belong to an existing Velocet account.
3. Velocet operations creates the account, applies your partner price list and the selected rate plan, and enables the requested products.
4. The admin contact receives an invite email from `noreply@velocet.example`; the link is valid for 7 days and can be re-sent from the Partner Portal.
5. You receive a confirmation email with the Velocet account ID (for example `va_4KX9P2`), and the account appears under Customers in the Partner Portal.

Usage is billed from the moment the account is created. The first billing file row for a new customer appears in the file for the month in which the account was created.

### Reasons for rejection

| Reason | What to do |
| --- | --- |
| Duplicate customer reference | Use a new reference, or submit a service request for the existing account |
| Domain belongs to another Velocet account | Ask the customer to request a transfer of the existing account to you |
| Sanctions or export-control match | Contact your partner manager |
| Commitment agreement missing or unsigned | Attach the signed agreement and resubmit |

## 3. Service requests

_Plan changes, product and region changes, suspensions and cancellations._

Every change to a customer account that is not configuration (configuration is done by the customer in the dashboard or the Edge Configuration API) is requested with a service request in the Partner Portal (Customers → select the customer → New service request). Service requests are completed within 2 business days.

| Request type | Effective | Notes |
| --- | --- | --- |
| Change rate plan (Standard to Committed spend) | First day of the next month | Signed commitment agreement required; submit by the 20th to be effective next month |
| Change minimum monthly commitment | First day of the next month | Increases at any time; decreases only at the end of the commitment term |
| Enable or disable a product | On completion | Disabling Edge Functions removes deployed functions after 30 days |
| Change delivery regions | On completion | Usage before the change is billed at the regions served |
| Change admin contact | On completion | A new admin invite is sent |
| Suspend for non-payment | Within 4 business hours | Traffic is no longer served; usage stops. Resume with a new request |
| Cancel the customer | End of the current calendar month | Usage until the end of the month is billed; account data is deleted 30 days later |
| Transfer a customer to you | First day of the next month | Requires the customer's written consent |

### Cancellation

A cancellation is effective at the end of the calendar month in which it is completed. The customer keeps full service until then. The billing file of that month is the last one that holds rows for the customer. A customer on a committed-spend agreement can be cancelled only at the end of the commitment term, unless the agreement says otherwise; earlier cancellation requests are rejected.

### What cannot be requested

- Velocet does not take orders for individual products or quantities: products are enabled on the account and charged by measured usage.
- Prices cannot be set per customer by the partner. Your partner price list applies to every customer; you set your own resale prices.
- Accounts cannot be moved between partner IDs without a transfer request.

## 4. Product codes

_Every metered SKU with its unit and tiering rules._

Every Velocet product is charged by measured usage. The SKUs below are the values of the `sku` column in the billing file. Partner unit costs are in your partner price list in the Partner Portal (Billing → Price list).

| SKU | Description | Unit | Measured as | Tiered |
| --- | --- | --- | --- | --- |
| `VC-CDN-GB-NAEU` | CDN data delivered, North America and Europe | `GB` | Bytes sent to end users from points of presence in the region, 10^9 bytes per GB | Yes, by monthly volume |
| `VC-CDN-GB-APAC` | CDN data delivered, Asia Pacific | `GB` | As above | Yes, by monthly volume |
| `VC-CDN-GB-LATAM` | CDN data delivered, Latin America | `GB` | As above | Yes, by monthly volume |
| `VC-CDN-GB-MEA` | CDN data delivered, Middle East and Africa | `GB` | As above | Yes, by monthly volume |
| `VC-CDN-REQ` | CDN HTTPS requests | `10,000 requests` | HTTP and HTTPS requests served, divided by 10,000 | No |
| `VC-IMG-REQ` | Image Optimizer requests | `10,000 requests` | Requests served with an image transformation, divided by 10,000 | No |
| `VC-EDGEFN-INV` | Edge Functions invocations | `1M invocations` | Function invocations, divided by 1,000,000 | No |
| `VC-EDGEFN-CPU` | Edge Functions CPU time above 50 ms | `1M CPU-ms` | CPU milliseconds above 50 ms per invocation, divided by 1,000,000 | No |
| `VC-SHIELD-REQ` | Edge Shield WAF-inspected requests | `1M requests` | Requests inspected by the WAF, excluding requests blocked during a declared DDoS attack, divided by 1,000,000 | No |
| `VC-COMMIT-SHORTFALL` | Minimum monthly commitment shortfall | `commitment` | Commitment minus the month's usage at committed retail rates, if positive; quantity is always 1, `suggested_retail_price` is the shortfall and `unit_cost` the shortfall at partner price | No |

### Tiered data rates

Data-delivered SKUs are tiered per customer account, per region and per calendar month: the first 10 TB, the next 40 TB, the next 100 TB, and everything above 150 TB each have their own rate. The billing file holds one row per SKU, with `unit_cost` set to the blended rate (`amount` divided by `quantity`, rounded to 6 decimals). `amount` is authoritative; the tier breakdown of each row is shown in the Partner Portal (Billing → Usage detail).

```text
Example: 18,420.512 GB delivered in North America and Europe, standard partner rates

Tier 1   10,000.000 GB x 0.033750 = 337.500000
Tier 2    8,420.512 GB x 0.026250 = 221.038440
                                    ----------
amount                              558.538440
unit_cost = 558.538440 / 18,420.512 = 0.030322
```

> **Note:** Rows of customers on committed-spend agreements carry `rate_plan` = `commit` and already include the commitment discount.

## 5. Partner billing file

_File format, column specification and a sample._

The partner billing file holds the metered usage of all your customers for one calendar month at your partner price, with the suggested retail price next to it. It has **one row per customer per SKU per period**: a customer that used three SKUs in October has three rows in the October file. Credits, adjustments and commitment shortfalls are separate rows with their own `line_type`.

### Format

- CSV as defined in RFC 4180: comma-separated, fields containing commas or quotes are enclosed in double quotes.
- UTF-8 without byte order mark, LF line endings.
- The first row is the header with the column names below, in this order. New columns are only ever added at the end and are announced 60 days ahead.
- Decimal point `.`, no thousands separators. Quantities and unit prices have 6 decimals; amounts have 6 decimals and are rounded to 2 decimals on the invoice.
- Dates are ISO 8601 (`YYYY-MM-DD`). The period is always one calendar month in UTC.
- A file with no usage still has the header row.

### Columns

| # | Column | Type | Description |
| --- | --- | --- | --- |
| 1 | `period_start` | date | First day of the billing period |
| 2 | `period_end` | date | Last day of the billing period |
| 3 | `partner_id` | string(10) | Your partner ID, for example `P10482` |
| 4 | `customer_reference` | string(64) | The customer reference you gave in the onboarding form |
| 5 | `velocet_account_id` | string(16) | Velocet account ID, for example `va_4KX9P2` |
| 6 | `customer_name` | string(200) | Company legal name on the account |
| 7 | `sku` | string(32) | Product code (see Product codes) |
| 8 | `description` | string(200) | SKU description, or the reason for a credit or adjustment |
| 9 | `region` | enum | `naeu`, `apac`, `latam`, `mea` for data-delivered SKUs; `global` for every other SKU |
| 10 | `quantity` | decimal(18,6) | Measured quantity in `unit`; 1 for shortfall, credit and adjustment rows |
| 11 | `unit` | string(32) | `GB`, `10,000 requests`, `1M invocations`, `1M CPU-ms`, `1M requests`, `commitment` or `credit` |
| 12 | `unit_cost` | decimal(18,6) | Partner price per unit (blended for tiered SKUs); negative for credits |
| 13 | `suggested_retail_price` | decimal(18,6) | Suggested retail price per unit, at standard or committed rates |
| 14 | `amount` | decimal(18,6) | Partner amount: what Velocet invoices you for the row |
| 15 | `retail_amount` | decimal(18,6) | Quantity at suggested retail prices, for reference |
| 16 | `currency` | enum | `USD`, `EUR` or `GBP`; your partner billing currency |
| 17 | `line_type` | enum | `usage`, `commitment_shortfall`, `credit` or `adjustment` |
| 18 | `rate_plan` | enum | `standard` or `commit` |

### Sample

```csv
period_start,period_end,partner_id,customer_reference,velocet_account_id,customer_name,sku,description,region,quantity,unit,unit_cost,suggested_retail_price,amount,retail_amount,currency,line_type,rate_plan
2026-10-01,2026-10-31,P10482,ACC-3000,va_4KX9P2,Harbourline Media Ltd,VC-CDN-GB-NAEU,"CDN data delivered, North America and Europe",naeu,18420.512000,GB,0.030322,0.040429,558.538440,744.717920,USD,usage,standard
2026-10-01,2026-10-31,P10482,ACC-3000,va_4KX9P2,Harbourline Media Ltd,VC-CDN-GB-APAC,"CDN data delivered, Asia Pacific",apac,2210.004000,GB,0.056250,0.075000,124.312725,165.750300,USD,usage,standard
2026-10-01,2026-10-31,P10482,ACC-3000,va_4KX9P2,Harbourline Media Ltd,VC-CDN-REQ,"CDN HTTPS requests, per 10,000",global,48213.770000,"10,000 requests",0.005625,0.007500,271.202456,361.603275,USD,usage,standard
2026-10-01,2026-10-31,P10482,ACC-3000,va_4KX9P2,Harbourline Media Ltd,VC-SHIELD-REQ,"Edge Shield WAF-inspected requests, per million",global,482.137700,1M requests,0.750000,1.000000,361.603275,482.137700,USD,usage,standard
2026-10-01,2026-10-31,P10482,ACC-3117,va_7RQ3MD,Pinecrest Outfitters Inc,VC-CDN-GB-NAEU,"CDN data delivered, North America and Europe",naeu,96240.880000,GB,0.021083,0.028111,2029.064850,2705.419800,USD,usage,commit
2026-10-01,2026-10-31,P10482,ACC-3117,va_7RQ3MD,Pinecrest Outfitters Inc,VC-IMG-REQ,"Image Optimizer requests, per 10,000",global,9120.400000,"10,000 requests",0.405000,0.540000,3693.762000,4925.016000,USD,usage,commit
2026-10-01,2026-10-31,P10482,ACC-3117,va_7RQ3MD,Pinecrest Outfitters Inc,VC-EDGEFN-INV,"Edge Functions invocations, per million",global,212.448100,1M invocations,0.405000,0.540000,86.041481,114.721974,USD,usage,commit
2026-10-01,2026-10-31,P10482,ACC-3204,va_9DN5HC,Kestrel Games GmbH,VC-CDN-GB-NAEU,"CDN data delivered, North America and Europe",naeu,1520.400000,GB,0.030375,0.040500,46.182150,61.576200,USD,usage,commit
2026-10-01,2026-10-31,P10482,ACC-3204,va_9DN5HC,Kestrel Games GmbH,VC-CDN-REQ,"CDN HTTPS requests, per 10,000",global,3104.200000,"10,000 requests",0.005063,0.006750,15.715013,20.953350,USD,usage,commit
2026-10-01,2026-10-31,P10482,ACC-3204,va_9DN5HC,Kestrel Games GmbH,VC-COMMIT-SHORTFALL,"Minimum monthly commitment shortfall, commitment 3,000.00",global,1.000000,commitment,2188.102838,2917.470450,2188.102838,2917.470450,USD,commitment_shortfall,commit
2026-10-01,2026-10-31,P10482,ACC-2954,va_2HM8TW,Lindqvist Audio AB,VC-CDN-GB-NAEU,"Service level credit for September 2026",naeu,1.000000,credit,-45.000000,-60.000000,-45.000000,-60.000000,USD,credit,standard
```

### Reconciliation rules

- The sum of `amount` over all rows equals the net amount of the partner invoice for the same period, before tax.
- `customer_reference` and `velocet_account_id` identify the customer; use `velocet_account_id` if a reference was changed during the month.
- A customer onboarded during the month has rows from its creation date; a cancelled customer has rows until the end of the month of cancellation.
- `retail_amount` is informational only. Velocet never invoices end customers of partners.

## 6. File delivery and SFTP

_Schedule, file naming, SFTP access and Partner Portal download._

The billing file for a month is published on the 3rd business day of the following month by 12:00 CET, at the same time as the partner invoice. For example, the October 2026 file was published on 4 November 2026. Files are delivered to your SFTP folder and can be downloaded in the Partner Portal (Billing → Billing files).

### File naming

```text
velocet_billing_<partner_id>_<YYYY-MM>_v<NN>.csv
velocet_billing_<partner_id>_<YYYY-MM>_v<NN>.csv.sha256

Example:
velocet_billing_P10482_2026-10_v01.csv
velocet_billing_P10482_2026-10_v01.csv.sha256
```

`<NN>` is the file version, starting at `01`. The `.sha256` file holds the SHA-256 checksum of the CSV file in hexadecimal. The CSV file is written first; process it only once the checksum file is present.

### SFTP access

| Setting | Value |
| --- | --- |
| Host | `sftp.partners.velocet.example` |
| Port | `22` |
| Username | `YOUR_SFTP_USERNAME` (shown in Partner Portal → Settings → SFTP) |
| Authentication | SSH key only (Ed25519 or RSA 4096). Upload your public key in Partner Portal → Settings → SFTP; passwords are not accepted |
| Host key fingerprint | `SHA256:YOUR_HOST_KEY_FINGERPRINT` (shown in the Partner Portal; verify it on first connection) |
| Source IP addresses | Up to 10 IPv4 or IPv6 addresses or ranges, registered in the Partner Portal |
| Folder | `/outbound/billing/`, read only |
| Retention | 13 months; older files remain downloadable in the Partner Portal for 7 years |

```text
sftp -i ~/.ssh/velocet_billing YOUR_SFTP_USERNAME@sftp.partners.velocet.example
sftp> cd /outbound/billing
sftp> get velocet_billing_P10482_2026-10_v01.csv
sftp> get velocet_billing_P10482_2026-10_v01.csv.sha256
```

### Notifications

When a file is published, the billing contacts of the partner receive an email with the file name, the number of rows, the total amount and the checksum. The same information is shown in the Partner Portal.

## 7. Corrections and disputes

_Re-issued files, adjustments in later months and how to dispute a line._

### Re-issued files

If Velocet finds an error in a published file within 10 business days of publication, it re-issues the complete file for the same period with the next version number (for example `_v02`) and a credit note or corrected invoice. A re-issued file **replaces** the previous version entirely: discard every row of the earlier version. Re-issues are announced by email with the reason.

### Adjustments in a later file

Errors found after 10 business days, and accepted disputes, are corrected in the next monthly file with rows of `line_type` `adjustment` (or `credit` for service level credits). These rows carry the period of the file they appear in, and `description` names the period being corrected.

### Disputing a line

1. Open a service request of type `Billing dispute` within 30 days of the file's publication, naming the file, the `velocet_account_id` and the `sku`.
2. Velocet billing answers within 5 business days with the usage detail from the edge logs.
3. An accepted dispute is corrected by re-issue or adjustment as described above.

> **Note:** Customers can see their own usage in the dashboard and through the Edge Configuration API analytics endpoint. Those figures are operational and may differ slightly from the billing file because of late-arriving logs; the billing file is authoritative.

## 8. Edge Configuration API

_The customer-facing API for zones, hostnames, purge, edge rules and traffic analytics._

The Edge Configuration API lets a Velocet customer configure its own service. Every token belongs to one customer account and only reaches that account's zones.

> **Note:** This API is not a partner API. It cannot create or delete accounts, enable products, change rate plans, place orders or return billing or cost data. Partners who manage a customer's configuration use a token created by the customer for them.

### Authentication

Create an API token in the dashboard (Account → API tokens). A token has permissions per zone (`zone.read`, `zone.write`, `purge`, `rules.write`, `analytics.read`) and an optional expiry date. Send it as a bearer token.

```http
GET https://api.velocet.example/edge/v2/zones HTTP/1.1
Authorization: Bearer YOUR_API_TOKEN
```

- JSON over HTTPS; dates are ISO 8601 in UTC.
- Rate limit: 1,200 requests per 5 minutes per token, `429` with `Retry-After` when exceeded.
- Errors: `400` invalid request, `401` invalid token, `403` token lacks the permission, `404` not found, `429` rate limited.

### List zones

`GET /zones`

A zone is a domain with its hostnames and configuration.

**Example response**

```json
{
  "data": [
    {
      "id": "zn_81QX2",
      "name": "harbourline.example",
      "status": "active",
      "hostnames": 4,
      "created_at": "2026-03-11T10:22:00Z"
    }
  ],
  "next_cursor": null
}
```

### Add a hostname

`POST /zones/{zone_id}/hostnames`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| hostname | string | yes | Fully qualified hostname |
| origin | string | yes | Origin host or origin pool ID |
| tls | string | no | `managed` (default) or the ID of an uploaded certificate |

**Example request**

```json
{
  "hostname": "cdn.harbourline.example",
  "origin": "origin.harbourline.example",
  "tls": "managed"
}
```

**Example response**

```json
{
  "id": "hn_5TW2",
  "hostname": "cdn.harbourline.example",
  "status": "pending_dns",
  "cname_target": "harbourline.velocet-edge.example"
}
```

**Errors**

| Status | Code | Meaning |
| --- | --- | --- |
| 409 | hostname_exists | The hostname is already in use by a Velocet account |

### Purge cache

`POST /zones/{zone_id}/purge`

**Request body**

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| urls | array | no | Up to 500 URLs |
| tags | array | no | Cache tags |
| prefixes | array | no | URL prefixes |
| everything | boolean | no | Purge the whole zone |

**Example request**

```json
{
  "tags": [
    "product-1042",
    "homepage"
  ]
}
```

**Example response**

```json
{
  "id": "prg_9K2MV",
  "status": "completed",
  "completed_in_ms": 118
}
```

### Replace the edge rules

`PUT /zones/{zone_id}/rules`

Replaces the ordered list of cache, header, redirect and WAF rules of the zone. Use `GET` on the same path to read them.

**Example request**

```json
{
  "rules": [
    {
      "match": "path starts_with '/static/'",
      "action": "cache",
      "ttl": 2592000
    },
    {
      "match": "path eq '/login' and method eq 'POST'",
      "action": "rate_limit",
      "limit": 20,
      "period": 60
    }
  ]
}
```

**Example response**

```json
{
  "version": 37,
  "rules": 2,
  "deployed_at": "2026-11-04T09:12:44Z"
}
```

### Read traffic analytics

`GET /zones/{zone_id}/analytics/traffic`

Operational traffic figures for the customer's own zone. These are not billing records and carry no prices.

**Parameters**

| Name | In | Type | Required | Description |
| --- | --- | --- | --- | --- |
| since | query | string | yes | Start time, ISO 8601 |
| until | query | string | yes | End time, ISO 8601 |
| interval | query | string | no | `1m`, `1h` or `1d` |

**Example response**

```json
{
  "zone_id": "zn_81QX2",
  "interval": "1d",
  "series": [
    {
      "time": "2026-11-03T00:00:00Z",
      "requests": 15521400,
      "cached_requests": 14980110,
      "bytes_out": 612448812201,
      "threats_blocked": 8812
    }
  ]
}
```

## 9. Support and contacts

_Who to contact for onboarding, billing, incidents and escalations._

| Topic | Contact | Hours and response |
| --- | --- | --- |
| Onboarding and service requests | Partner Portal requests; `partner-ops@velocet.example` | Monday to Friday, 08:00 to 20:00 CET; within the request turnaround |
| Billing file and invoices | `partner-billing@velocet.example` | Monday to Friday; within 2 business days, disputes within 5 |
| Customer incidents | Customer dashboard or `support@velocet.example` | 24/7; 15 minutes for severity 1 |
| Escalations | Your partner manager | Monday to Friday |

### Service levels for partner operations

| Service | Target | Measured |
| --- | --- | --- |
| Customer onboarding | 1 business day | 98% of complete requests per month |
| Service requests | 2 business days | 95% of complete requests per month |
| Billing file publication | 3rd business day, 12:00 CET | Every month |
| Billing dispute answer | 5 business days | 95% per quarter |

Planned changes to this guide, the billing file format or the product codes are announced to partner admins at least 60 days in advance.

---

© 2026 Velocet Networks B.V.. Partner operations: partner-ops@velocet.example. Partner billing: partner-billing@velocet.example.
