# Stripe API Shallow Clone — Specification

A shallow clone of the Stripe REST API. Every endpoint returns correctly-shaped JSON with dummy data. No real payment processing, no persistent storage required (in-memory is fine). The goal is a drop-in replacement for integration tests and local development against Stripe.

---

## Table of Contents

1. [Global Conventions](#1-global-conventions)
2. [Customers](#2-customers)
3. [Payment Methods](#3-payment-methods)
4. [Payment Intents](#4-payment-intents)
5. [Charges](#5-charges)
6. [Products](#6-products)
7. [Prices](#7-prices)
8. [Subscriptions](#8-subscriptions)
9. [Invoices](#9-invoices)
10. [Refunds](#10-refunds)
11. [Balance](#11-balance)
12. [Checkout Sessions](#12-checkout-sessions)
13. [Setup Intents](#13-setup-intents)

---

## 1. Global Conventions

### 1.1 Base URL

```
https://api.stripe.com/v1
```

Our clone should serve the same paths under whatever host it runs on (e.g. `http://localhost:12111/v1/customers`).

### 1.2 Authentication

Every request must include a Bearer token via the `Authorization` header:

```
Authorization: Bearer sk_test_abc123
```

- Any string prefixed with `sk_test_` should be accepted.
- Missing or malformed tokens return **401**.
- The clone does not need to validate the token beyond checking the prefix.

### 1.3 Content Type

Stripe accepts `application/x-www-form-urlencoded` request bodies. Our clone should accept **both** form-encoded and `application/json` for convenience.

Responses are always `application/json`.

### 1.4 Versioning

Stripe sends a `Stripe-Version` header (e.g. `2025-04-30.basil`). Our clone should:

- Accept the header if present.
- Echo it back in the response.
- Ignore the actual value (we implement one version).

### 1.5 Idempotency

Stripe supports an `Idempotency-Key` header on POST requests. Our clone should accept it but can ignore replay semantics.

### 1.6 Pagination

All **list** endpoints accept:

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `limit` | integer | 10 | Number of objects (1–100) |
| `starting_after` | string | — | Cursor: return objects created after this ID |
| `ending_before` | string | — | Cursor: return objects created before this ID |

List response envelope:

```json
{
  "object": "list",
  "url": "/v1/customers",
  "has_more": false,
  "data": []
}
```

### 1.7 Error Responses

| Status | Meaning |
|--------|---------|
| 400 | Bad request / missing required params |
| 401 | Invalid or missing API key |
| 402 | Request failed (card declined, etc.) |
| 404 | Resource not found |
| 429 | Rate limited |

Error body:

```json
{
  "error": {
    "type": "invalid_request_error",
    "message": "No such customer: 'cus_nonexistent'",
    "code": "resource_missing",
    "param": "customer"
  }
}
```

Error `type` values: `api_error`, `card_error`, `idempotency_error`, `invalid_request_error`.

### 1.8 ID Conventions

Every object gets a unique ID with a resource-specific prefix:

| Resource | Prefix | Example |
|----------|--------|---------|
| Customer | `cus_` | `cus_NffrFeUfNV2Hib` |
| Payment Method | `pm_` | `pm_1MqLiJLkdIwHu7ixUEgbFab6` |
| Payment Intent | `pi_` | `pi_3MtwBwLkdIwHu7ix28a3tqPa` |
| Charge | `ch_` | `ch_3MtwBwLkdIwHu7ix28a3tqPa` |
| Product | `prod_` | `prod_NWjs8kKbJWmuuc` |
| Price | `price_` | `price_1MoBy5LkdIwHu7ixZhnattbh` |
| Subscription | `sub_` | `sub_1MowQVLkdIwHu7ixeRlqHVzs` |
| Subscription Item | `si_` | `si_Na6dGzTDyVPcAQ` |
| Invoice | `in_` | `in_1MtHbELkdIwHu7ixl4OzzPMv` |
| Refund | `re_` | `re_1Nispe2eZvKYlo2Cd31jOCgZ` |
| Setup Intent | `seti_` | `seti_1MoBy5LkdIwHu7ixUEgbFab6` |
| Checkout Session | `cs_test_` | `cs_test_a1b2c3d4e5` |
| Balance Transaction | `txn_` | `txn_1MiN3gLkdIwHu7ixxapQk0F5` |

Generate IDs as `{prefix}{random_alphanumeric(14-24)}`.

### 1.9 Common Object Fields

Every Stripe object includes:

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Prefixed unique ID |
| `object` | string | Resource type (e.g. `"customer"`) |
| `created` | integer | Unix timestamp (seconds) |
| `livemode` | boolean | Always `false` for our clone |
| `metadata` | object | Arbitrary string→string map, defaults to `{}` |

---

## 2. Customers

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/customers` | Create a customer |
| `GET` | `/v1/customers/:id` | Retrieve a customer |
| `POST` | `/v1/customers/:id` | Update a customer |
| `DELETE` | `/v1/customers/:id` | Delete a customer |
| `GET` | `/v1/customers` | List customers |

### Create / Update Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | no | Full name or business name |
| `email` | string | no | Email address |
| `phone` | string | no | Phone number |
| `description` | string | no | Arbitrary description |
| `address` | object | no | `line1`, `line2`, `city`, `state`, `postal_code`, `country` |
| `shipping` | object | no | `name` (required), `address`, `phone` |
| `metadata` | object | no | Key-value pairs |
| `payment_method` | string | no | PM ID to attach |
| `balance` | integer | no | Balance in cents |
| `invoice_prefix` | string | no | 3–12 uppercase alphanumeric |
| `invoice_settings` | object | no | `default_payment_method`, `footer`, `custom_fields`, `rendering_options` |
| `preferred_locales` | array | no | Language preference codes |
| `tax_exempt` | enum | no | `none` \| `exempt` \| `reverse` |

### Response Object

```json
{
  "id": "cus_NffrFeUfNV2Hib",
  "object": "customer",
  "address": {
    "city": "San Francisco",
    "country": "US",
    "line1": "510 Townsend St",
    "line2": null,
    "postal_code": "94103",
    "state": "CA"
  },
  "balance": 0,
  "created": 1680893993,
  "currency": "usd",
  "default_source": null,
  "delinquent": false,
  "description": "My first test customer",
  "discount": null,
  "email": "jenny@example.com",
  "invoice_prefix": "0759376C",
  "invoice_settings": {
    "custom_fields": null,
    "default_payment_method": null,
    "footer": null,
    "rendering_options": null
  },
  "livemode": false,
  "metadata": {},
  "name": "Jenny Rosen",
  "next_invoice_sequence": 1,
  "phone": "+15555555555",
  "preferred_locales": [],
  "shipping": null,
  "tax_exempt": "none",
  "test_clock": null
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `cus_` prefix |
| `object` | string | no | `"customer"` |
| `address` | object | yes | Standard address fields |
| `balance` | integer | no | In cents |
| `created` | integer | no | Unix timestamp |
| `currency` | string | yes | 3-letter ISO |
| `default_source` | string | yes | Legacy payment source ID |
| `delinquent` | boolean | no | Always `false` for clone |
| `description` | string | yes | |
| `discount` | object | yes | Active discount, `null` for clone |
| `email` | string | yes | |
| `invoice_prefix` | string | yes | |
| `invoice_settings` | object | no | Nested settings |
| `livemode` | boolean | no | `false` |
| `metadata` | object | no | |
| `name` | string | yes | |
| `next_invoice_sequence` | integer | no | Starts at `1` |
| `phone` | string | yes | |
| `preferred_locales` | array | no | |
| `shipping` | object | yes | `name`, `address`, `phone` |
| `tax_exempt` | string | no | Default `"none"` |
| `test_clock` | string | yes | `null` for clone |

### Delete Response

```json
{
  "id": "cus_NffrFeUfNV2Hib",
  "object": "customer",
  "deleted": true
}
```

---

## 3. Payment Methods

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/payment_methods` | Create |
| `GET` | `/v1/payment_methods/:id` | Retrieve |
| `POST` | `/v1/payment_methods/:id` | Update |
| `GET` | `/v1/payment_methods` | List (requires `customer` param) |
| `GET` | `/v1/customers/:cid/payment_methods` | List customer's PMs |
| `GET` | `/v1/customers/:cid/payment_methods/:id` | Retrieve customer's PM |
| `POST` | `/v1/payment_methods/:id/attach` | Attach to customer |
| `POST` | `/v1/payment_methods/:id/detach` | Detach from customer |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `type` | enum | **yes** | `card`, `us_bank_account`, `sepa_debit`, etc. |
| `card` | object | conditional | Required if `type=card`: `number`, `exp_month`, `exp_year`, `cvc` |
| `billing_details` | object | no | `address`, `email`, `name`, `phone` |
| `metadata` | object | no | |

### Attach Parameters

| Parameter | Type | Required |
|-----------|------|----------|
| `customer` | string | **yes** |

### List Parameters

| Parameter | Type | Required |
|-----------|------|----------|
| `customer` | string | **yes** |
| `type` | enum | no |

### Response Object (type=card)

```json
{
  "id": "pm_1MqLiJLkdIwHu7ixUEgbFab6",
  "object": "payment_method",
  "billing_details": {
    "address": {
      "city": null,
      "country": null,
      "line1": null,
      "line2": null,
      "postal_code": null,
      "state": null
    },
    "email": null,
    "name": null,
    "phone": null
  },
  "card": {
    "brand": "visa",
    "checks": {
      "address_line1_check": null,
      "address_postal_code_check": null,
      "cvc_check": "pass"
    },
    "country": "US",
    "display_brand": "visa",
    "exp_month": 8,
    "exp_year": 2026,
    "fingerprint": "Xt5EWLLDS7FJjR1c",
    "funding": "credit",
    "generated_from": null,
    "last4": "4242",
    "networks": {
      "available": ["visa"],
      "preferred": null
    },
    "three_d_secure_usage": {
      "supported": true
    },
    "wallet": null
  },
  "created": 1679945299,
  "customer": null,
  "livemode": false,
  "metadata": {},
  "type": "card"
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `pm_` prefix |
| `object` | string | no | `"payment_method"` |
| `type` | string | no | `card`, `us_bank_account`, etc. |
| `created` | integer | no | |
| `customer` | string | yes | Customer ID when attached |
| `livemode` | boolean | no | |
| `metadata` | object | no | |
| `billing_details` | object | no | `address`, `email`, `name`, `phone` |
| `card` | object | yes | Present when type=card |
| `card.brand` | string | — | `visa`, `mastercard`, `amex`, `discover`, `diners`, `jcb`, `unionpay`, `unknown` |
| `card.last4` | string | — | Last 4 digits |
| `card.exp_month` | integer | — | 1–12 |
| `card.exp_year` | integer | — | 4-digit year |
| `card.funding` | string | — | `credit`, `debit`, `prepaid`, `unknown` |
| `card.country` | string | yes | 2-letter ISO |
| `card.fingerprint` | string | yes | Random string for clone |
| `card.display_brand` | string | yes | |
| `card.checks` | object | yes | `address_line1_check`, `address_postal_code_check`, `cvc_check` |
| `card.networks` | object | yes | `available` (array), `preferred` (string or null) |
| `card.three_d_secure_usage` | object | yes | `supported` (bool) |
| `card.wallet` | object | yes | `null` for clone |
| `card.generated_from` | object | yes | `null` for clone |

### Dummy Card Behavior

When creating a payment method with `type=card`, the clone should:

- Accept any card number but derive `last4` from the last 4 digits of `number`.
- Set `brand` based on first digit: 4→visa, 5→mastercard, 3→amex, 6→discover, else `unknown`.
- Store `exp_month` and `exp_year` as provided.
- Always set `cvc_check` to `"pass"`.
- Generate a random `fingerprint`.

---

## 4. Payment Intents

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/payment_intents` | Create |
| `GET` | `/v1/payment_intents/:id` | Retrieve |
| `POST` | `/v1/payment_intents/:id` | Update |
| `GET` | `/v1/payment_intents` | List |
| `POST` | `/v1/payment_intents/:id/confirm` | Confirm |
| `POST` | `/v1/payment_intents/:id/capture` | Capture (for manual capture) |
| `POST` | `/v1/payment_intents/:id/cancel` | Cancel |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amount` | integer | **yes** | Amount in smallest currency unit (cents) |
| `currency` | string | **yes** | 3-letter ISO lowercase (e.g. `usd`) |
| `customer` | string | no | Customer ID |
| `description` | string | no | |
| `metadata` | object | no | |
| `payment_method` | string | no | PM ID |
| `confirm` | boolean | no | If `true`, confirm immediately |
| `capture_method` | enum | no | `automatic` (default), `automatic_async`, `manual` |
| `automatic_payment_methods` | object | no | `enabled` (bool) |
| `payment_method_types` | array | no | e.g. `["card"]` |
| `receipt_email` | string | no | |
| `setup_future_usage` | enum | no | `off_session`, `on_session` |
| `shipping` | object | no | |
| `statement_descriptor` | string | no | |
| `statement_descriptor_suffix` | string | no | |
| `return_url` | string | no | |
| `off_session` | boolean | no | |

### Confirm Parameters

| Parameter | Type | Required |
|-----------|------|----------|
| `payment_method` | string | no |
| `return_url` | string | no |

### Capture Parameters

| Parameter | Type | Required |
|-----------|------|----------|
| `amount_to_capture` | integer | no (defaults to full amount) |

### Status Transitions

The clone should implement this state machine:

```
                 ┌─────────────────────────┐
                 │  requires_payment_method │ ← created without PM
                 └────────────┬────────────┘
                              │ (PM attached)
                 ┌────────────▼────────────┐
                 │  requires_confirmation   │ ← created with PM but confirm=false
                 └────────────┬────────────┘
                              │ /confirm
          ┌───────────────────┼───────────────────┐
          │                   │                    │
  ┌───────▼───────┐  ┌───────▼───────┐   ┌───────▼───────┐
  │  processing   │  │requires_action│   │requires_capture│
  └───────┬───────┘  └───────────────┘   └───────┬───────┘
          │                                       │ /capture
          │               ┌───────────┐           │
          └───────────────► succeeded ◄───────────┘
                          └───────────┘

  Any non-terminal state ──/cancel──► canceled
```

For the clone, confirming a PI with a valid PM should transition straight to `succeeded` (or `requires_capture` if `capture_method=manual`).

### Response Object

```json
{
  "id": "pi_3MtwBwLkdIwHu7ix28a3tqPa",
  "object": "payment_intent",
  "amount": 2000,
  "amount_capturable": 0,
  "amount_details": {
    "tip": {}
  },
  "amount_received": 2000,
  "application": null,
  "application_fee_amount": null,
  "automatic_payment_methods": {
    "allow_redirects": "always",
    "enabled": true
  },
  "canceled_at": null,
  "cancellation_reason": null,
  "capture_method": "automatic",
  "client_secret": "pi_3MtwBwLkdIwHu7ix28a3tqPa_secret_YrKJUKribcBjcG8HVhfZluoGH",
  "confirmation_method": "automatic",
  "created": 1680800504,
  "currency": "usd",
  "customer": null,
  "description": null,
  "last_payment_error": null,
  "latest_charge": "ch_3MtwBwLkdIwHu7ix28a3tqPa",
  "livemode": false,
  "metadata": {},
  "next_action": null,
  "on_behalf_of": null,
  "payment_method": "pm_1MqLiJLkdIwHu7ixUEgbFab6",
  "payment_method_configuration_details": null,
  "payment_method_options": {
    "card": {
      "installments": null,
      "mandate_options": null,
      "network": null,
      "request_three_d_secure": "automatic"
    }
  },
  "payment_method_types": ["card"],
  "processing": null,
  "receipt_email": null,
  "setup_future_usage": null,
  "shipping": null,
  "statement_descriptor": null,
  "statement_descriptor_suffix": null,
  "status": "succeeded",
  "transfer_data": null,
  "transfer_group": null
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `pi_` prefix |
| `object` | string | no | `"payment_intent"` |
| `amount` | integer | no | In cents |
| `amount_capturable` | integer | no | Non-zero when `requires_capture` |
| `amount_details` | object | no | `{ "tip": {} }` |
| `amount_received` | integer | no | Equals `amount` when succeeded |
| `automatic_payment_methods` | object | yes | |
| `canceled_at` | integer | yes | Timestamp when canceled |
| `cancellation_reason` | string | yes | `abandoned`, `duplicate`, `fraudulent`, `requested_by_customer` |
| `capture_method` | string | no | `automatic`, `automatic_async`, `manual` |
| `client_secret` | string | no | `{id}_secret_{random}` |
| `confirmation_method` | string | no | `automatic` or `manual` |
| `created` | integer | no | |
| `currency` | string | no | |
| `customer` | string | yes | |
| `description` | string | yes | |
| `last_payment_error` | object | yes | `type`, `code`, `message`, `param`, `decline_code` |
| `latest_charge` | string | yes | `ch_` ID, created on successful confirm |
| `livemode` | boolean | no | |
| `metadata` | object | no | |
| `next_action` | object | yes | `null` for clone (no 3DS) |
| `payment_method` | string | yes | |
| `payment_method_options` | object | yes | |
| `payment_method_types` | array | no | |
| `processing` | object | yes | `null` |
| `receipt_email` | string | yes | |
| `setup_future_usage` | string | yes | |
| `shipping` | object | yes | |
| `statement_descriptor` | string | yes | |
| `statement_descriptor_suffix` | string | yes | |
| `status` | string | no | See state machine above |
| `transfer_data` | object | yes | `null` |
| `transfer_group` | string | yes | `null` |

### Clone Behavior

- On create with `confirm=true` and a valid `payment_method`: auto-generate a Charge, set status to `succeeded` (or `requires_capture` if `capture_method=manual`).
- On `/confirm`: same as above.
- On `/capture`: transition from `requires_capture` → `succeeded`, set `amount_received`.
- On `/cancel`: set status to `canceled`, set `canceled_at`.
- `client_secret` format: `{pi_id}_secret_{random_24_chars}`.

---

## 5. Charges

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/charges` | Create a charge (legacy) |
| `GET` | `/v1/charges/:id` | Retrieve |
| `POST` | `/v1/charges/:id` | Update |
| `GET` | `/v1/charges` | List |
| `POST` | `/v1/charges/:id/capture` | Capture |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `amount` | integer | **yes** | In cents |
| `currency` | string | **yes** | 3-letter ISO |
| `customer` | string | no | Customer ID |
| `source` | string | no | Payment source (legacy) |
| `description` | string | no | |
| `metadata` | object | no | |
| `capture` | boolean | no | Default `true`; if `false`, auth only |
| `receipt_email` | string | no | |
| `statement_descriptor` | string | no | |
| `statement_descriptor_suffix` | string | no | |

### Response Object

```json
{
  "id": "ch_3MtwBwLkdIwHu7ix28a3tqPa",
  "object": "charge",
  "amount": 2000,
  "amount_captured": 2000,
  "amount_refunded": 0,
  "application": null,
  "application_fee": null,
  "application_fee_amount": null,
  "balance_transaction": "txn_1MiN3gLkdIwHu7ixxapQk0F5",
  "billing_details": {
    "address": {
      "city": null,
      "country": null,
      "line1": null,
      "line2": null,
      "postal_code": null,
      "state": null
    },
    "email": null,
    "name": null,
    "phone": null
  },
  "calculated_statement_descriptor": "STRIPE* EXAMPLE",
  "captured": true,
  "created": 1680800504,
  "currency": "usd",
  "customer": "cus_NffrFeUfNV2Hib",
  "description": "Payment for order #1234",
  "disputed": false,
  "failure_balance_transaction": null,
  "failure_code": null,
  "failure_message": null,
  "fraud_details": {},
  "livemode": false,
  "metadata": {},
  "on_behalf_of": null,
  "outcome": {
    "network_status": "approved_by_network",
    "reason": null,
    "risk_level": "normal",
    "risk_score": 32,
    "seller_message": "Payment complete.",
    "type": "authorized"
  },
  "paid": true,
  "payment_intent": "pi_3MtwBwLkdIwHu7ix28a3tqPa",
  "payment_method": "pm_1MqLiJLkdIwHu7ixUEgbFab6",
  "payment_method_details": {
    "card": {
      "amount_authorized": 2000,
      "brand": "visa",
      "checks": {
        "address_line1_check": null,
        "address_postal_code_check": null,
        "cvc_check": "pass"
      },
      "country": "US",
      "exp_month": 8,
      "exp_year": 2026,
      "fingerprint": "Xt5EWLLDS7FJjR1c",
      "funding": "credit",
      "last4": "4242",
      "network": "visa",
      "three_d_secure": null,
      "wallet": null
    },
    "type": "card"
  },
  "receipt_email": null,
  "receipt_number": null,
  "receipt_url": "https://pay.stripe.com/receipts/payment/example",
  "refunded": false,
  "refunds": {
    "object": "list",
    "data": [],
    "has_more": false,
    "url": "/v1/charges/ch_3MtwBwLkdIwHu7ix28a3tqPa/refunds"
  },
  "status": "succeeded"
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `ch_` prefix |
| `object` | string | no | `"charge"` |
| `amount` | integer | no | |
| `amount_captured` | integer | no | |
| `amount_refunded` | integer | no | Incremented by refunds |
| `balance_transaction` | string | yes | `txn_` ID |
| `billing_details` | object | no | |
| `calculated_statement_descriptor` | string | yes | |
| `captured` | boolean | no | |
| `created` | integer | no | |
| `currency` | string | no | |
| `customer` | string | yes | |
| `description` | string | yes | |
| `disputed` | boolean | no | Always `false` for clone |
| `failure_code` | string | yes | |
| `failure_message` | string | yes | |
| `fraud_details` | object | no | `{}` for clone |
| `livemode` | boolean | no | |
| `metadata` | object | no | |
| `outcome` | object | yes | Always `"authorized"` for clone |
| `paid` | boolean | no | |
| `payment_intent` | string | yes | |
| `payment_method` | string | yes | |
| `payment_method_details` | object | yes | `type` + type-specific hash |
| `receipt_email` | string | yes | |
| `receipt_number` | string | yes | |
| `receipt_url` | string | yes | Dummy URL |
| `refunded` | boolean | no | `true` when fully refunded |
| `refunds` | object | no | Embedded list |
| `status` | string | no | `succeeded`, `pending`, `failed` |

---

## 6. Products

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/products` | Create |
| `GET` | `/v1/products/:id` | Retrieve |
| `POST` | `/v1/products/:id` | Update |
| `DELETE` | `/v1/products/:id` | Delete |
| `GET` | `/v1/products` | List |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | **yes** | Display name |
| `active` | boolean | no | Default `true` |
| `description` | string | no | |
| `id` | string | no | Custom product ID |
| `images` | array | no | Up to 8 URLs |
| `metadata` | object | no | |
| `default_price_data` | object | no | Inline price creation: `currency`, `unit_amount`, `recurring` |
| `shippable` | boolean | no | |
| `statement_descriptor` | string | no | Max 22 chars |
| `tax_code` | string | no | |
| `unit_label` | string | no | Max 12 chars |
| `url` | string | no | |

### Response Object

```json
{
  "id": "prod_NWjs8kKbJWmuuc",
  "object": "product",
  "active": true,
  "created": 1678833149,
  "default_price": null,
  "description": "Comfortable cotton t-shirt",
  "images": [],
  "livemode": false,
  "marketing_features": [],
  "metadata": {},
  "name": "Gold Plan",
  "package_dimensions": null,
  "shippable": null,
  "statement_descriptor": null,
  "tax_code": null,
  "unit_label": null,
  "updated": 1678833149,
  "url": null
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `prod_` prefix |
| `object` | string | no | `"product"` |
| `active` | boolean | no | |
| `created` | integer | no | |
| `default_price` | string | yes | Price ID |
| `description` | string | yes | |
| `images` | array | no | |
| `livemode` | boolean | no | |
| `marketing_features` | array | no | Objects with `name` field |
| `metadata` | object | no | |
| `name` | string | no | |
| `package_dimensions` | object | yes | `height`, `length`, `weight`, `width` (floats) |
| `shippable` | boolean | yes | |
| `statement_descriptor` | string | yes | |
| `tax_code` | string | yes | |
| `unit_label` | string | yes | |
| `updated` | integer | no | Unix timestamp |
| `url` | string | yes | |

### Delete Response

```json
{
  "id": "prod_NWjs8kKbJWmuuc",
  "object": "product",
  "deleted": true
}
```

---

## 7. Prices

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/prices` | Create |
| `GET` | `/v1/prices/:id` | Retrieve |
| `POST` | `/v1/prices/:id` | Update |
| `GET` | `/v1/prices` | List |

Note: Prices are immutable by design in Stripe. Updates only allow changing `active`, `metadata`, `nickname`, and `lookup_key`.

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `currency` | string | **yes** | 3-letter ISO |
| `product` | string | conditional | Product ID (required unless `product_data`) |
| `product_data` | object | conditional | Inline product: `name` (required) |
| `unit_amount` | integer | conditional | Amount in cents (required for `per_unit`) |
| `unit_amount_decimal` | string | no | Decimal string (up to 12 places) |
| `active` | boolean | no | Default `true` |
| `billing_scheme` | enum | no | `per_unit` (default) or `tiered` |
| `recurring` | object | no | `interval` (**required** within: `day`/`week`/`month`/`year`), `interval_count`, `usage_type` (`licensed`/`metered`) |
| `metadata` | object | no | |
| `nickname` | string | no | |
| `tax_behavior` | enum | no | `inclusive`, `exclusive`, `unspecified` |
| `lookup_key` | string | no | Max 200 chars |
| `transform_quantity` | object | no | `divide_by`, `round` (`up`/`down`) |

### Response Object

```json
{
  "id": "price_1MoBy5LkdIwHu7ixZhnattbh",
  "object": "price",
  "active": true,
  "billing_scheme": "per_unit",
  "created": 1679431181,
  "currency": "usd",
  "custom_unit_amount": null,
  "livemode": false,
  "lookup_key": null,
  "metadata": {},
  "nickname": null,
  "product": "prod_NZKdYqrwEYx6iK",
  "recurring": {
    "interval": "month",
    "interval_count": 1,
    "meter": null,
    "usage_type": "licensed"
  },
  "tax_behavior": "unspecified",
  "tiers_mode": null,
  "transform_quantity": null,
  "type": "recurring",
  "unit_amount": 1000,
  "unit_amount_decimal": "1000"
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `price_` prefix |
| `object` | string | no | `"price"` |
| `active` | boolean | no | |
| `billing_scheme` | string | no | `per_unit` or `tiered` |
| `created` | integer | no | |
| `currency` | string | no | |
| `custom_unit_amount` | object | yes | |
| `livemode` | boolean | no | |
| `lookup_key` | string | yes | |
| `metadata` | object | no | |
| `nickname` | string | yes | |
| `product` | string | no | Product ID |
| `recurring` | object | yes | `null` for one-time prices |
| `recurring.interval` | string | — | `day`, `week`, `month`, `year` |
| `recurring.interval_count` | integer | — | |
| `recurring.meter` | string | yes | |
| `recurring.usage_type` | string | — | `licensed` or `metered` |
| `tax_behavior` | string | yes | |
| `tiers_mode` | string | yes | `graduated` or `volume` |
| `transform_quantity` | object | yes | |
| `type` | string | no | `one_time` or `recurring` |
| `unit_amount` | integer | yes | In cents |
| `unit_amount_decimal` | string | yes | |

---

## 8. Subscriptions

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/subscriptions` | Create |
| `GET` | `/v1/subscriptions/:id` | Retrieve |
| `POST` | `/v1/subscriptions/:id` | Update |
| `DELETE` | `/v1/subscriptions/:id` | Cancel |
| `GET` | `/v1/subscriptions` | List |
| `POST` | `/v1/subscriptions/:id/resume` | Resume paused subscription |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `customer` | string | **yes** | Customer ID |
| `items` | array | **yes** | Each: `price` (Price ID, **required**), `quantity` (default 1) |
| `default_payment_method` | string | no | PM ID |
| `description` | string | no | Max 500 chars |
| `metadata` | object | no | |
| `collection_method` | enum | no | `charge_automatically` (default) or `send_invoice` |
| `days_until_due` | integer | no | For `send_invoice` |
| `cancel_at_period_end` | boolean | no | |
| `payment_behavior` | enum | no | `allow_incomplete`, `default_incomplete`, `error_if_incomplete` |
| `trial_period_days` | integer | no | |
| `trial_end` | integer or `"now"` | no | |
| `billing_cycle_anchor` | integer | no | UTC timestamp |
| `proration_behavior` | enum | no | `create_prorations`, `none`, `always_invoice` |
| `automatic_tax` | object | no | `enabled` (bool) |
| `currency` | string | no | |

### Cancel (DELETE) Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `cancellation_details` | object | no | `comment`, `feedback` |
| `invoice_now` | boolean | no | Generate final invoice |
| `prorate` | boolean | no | |

### Response Object

```json
{
  "id": "sub_1MowQVLkdIwHu7ixeRlqHVzs",
  "object": "subscription",
  "application": null,
  "application_fee_percent": null,
  "automatic_tax": {
    "disabled_reason": null,
    "enabled": false,
    "liability": null
  },
  "billing_cycle_anchor": 1679609767,
  "billing_cycle_anchor_config": null,
  "cancel_at": null,
  "cancel_at_period_end": false,
  "canceled_at": null,
  "cancellation_details": {
    "comment": null,
    "feedback": null,
    "reason": null
  },
  "collection_method": "charge_automatically",
  "created": 1679609767,
  "currency": "usd",
  "current_period_end": 1682288167,
  "current_period_start": 1679609767,
  "customer": "cus_NffrFeUfNV2Hib",
  "days_until_due": null,
  "default_payment_method": null,
  "default_source": null,
  "default_tax_rates": [],
  "description": null,
  "discounts": [],
  "ended_at": null,
  "invoice_settings": {
    "account_tax_ids": null,
    "issuer": {
      "type": "self"
    }
  },
  "items": {
    "object": "list",
    "data": [
      {
        "id": "si_Na6dGzTDyVPcAQ",
        "object": "subscription_item",
        "billing_thresholds": null,
        "created": 1679609768,
        "metadata": {},
        "price": {
          "id": "price_1MoBy5LkdIwHu7ixZhnattbh",
          "object": "price",
          "active": true,
          "billing_scheme": "per_unit",
          "created": 1679431181,
          "currency": "usd",
          "livemode": false,
          "lookup_key": null,
          "metadata": {},
          "nickname": null,
          "product": "prod_NZKdYqrwEYx6iK",
          "recurring": {
            "interval": "month",
            "interval_count": 1,
            "meter": null,
            "usage_type": "licensed"
          },
          "tax_behavior": "unspecified",
          "tiers_mode": null,
          "transform_quantity": null,
          "type": "recurring",
          "unit_amount": 1000,
          "unit_amount_decimal": "1000"
        },
        "quantity": 1,
        "subscription": "sub_1MowQVLkdIwHu7ixeRlqHVzs",
        "tax_rates": []
      }
    ],
    "has_more": false,
    "url": "/v1/subscription_items?subscription=sub_1MowQVLkdIwHu7ixeRlqHVzs"
  },
  "latest_invoice": "in_1MowQWLkdIwHu7ixuzkSPfKd",
  "livemode": false,
  "metadata": {},
  "next_pending_invoice_item_invoice": null,
  "on_behalf_of": null,
  "pause_collection": null,
  "payment_settings": {
    "payment_method_options": null,
    "payment_method_types": null,
    "save_default_payment_method": "off"
  },
  "pending_invoice_item_interval": null,
  "pending_setup_intent": null,
  "pending_update": null,
  "schedule": null,
  "start_date": 1679609767,
  "status": "active",
  "test_clock": null,
  "transfer_data": null,
  "trial_end": null,
  "trial_settings": {
    "end_behavior": {
      "missing_payment_method": "create_invoice"
    }
  },
  "trial_start": null
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `sub_` prefix |
| `object` | string | no | `"subscription"` |
| `status` | string | no | `incomplete`, `incomplete_expired`, `trialing`, `active`, `past_due`, `canceled`, `unpaid`, `paused` |
| `customer` | string | no | |
| `currency` | string | no | |
| `created` | integer | no | |
| `current_period_start` | integer | no | |
| `current_period_end` | integer | no | Start + interval |
| `start_date` | integer | no | |
| `cancel_at` | integer | yes | |
| `cancel_at_period_end` | boolean | no | |
| `canceled_at` | integer | yes | |
| `cancellation_details` | object | yes | `comment`, `feedback`, `reason` |
| `ended_at` | integer | yes | |
| `billing_cycle_anchor` | integer | no | |
| `collection_method` | string | no | |
| `days_until_due` | integer | yes | |
| `default_payment_method` | string | yes | |
| `default_source` | string | yes | |
| `default_tax_rates` | array | no | |
| `description` | string | yes | |
| `discounts` | array | no | |
| `items` | object | no | List of subscription items (expanded) |
| `latest_invoice` | string | yes | Invoice ID |
| `livemode` | boolean | no | |
| `metadata` | object | no | |
| `payment_settings` | object | no | |
| `schedule` | string | yes | |
| `trial_end` | integer | yes | |
| `trial_start` | integer | yes | |
| `trial_settings` | object | yes | |
| `automatic_tax` | object | no | |
| `invoice_settings` | object | no | |
| `pending_setup_intent` | string | yes | |
| `pending_update` | object | yes | |
| `test_clock` | string | yes | |

### Clone Behavior

- On create: set `status` to `active` (or `trialing` if `trial_period_days` > 0).
- Compute `current_period_end` = `current_period_start` + interval.
- Generate a dummy Invoice for `latest_invoice`.
- On cancel (DELETE): set `status` to `canceled`, `canceled_at` to now, `ended_at` to now.

---

## 9. Invoices

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/invoices` | Create |
| `GET` | `/v1/invoices/:id` | Retrieve |
| `POST` | `/v1/invoices/:id` | Update |
| `DELETE` | `/v1/invoices/:id` | Delete (draft only) |
| `GET` | `/v1/invoices` | List |
| `POST` | `/v1/invoices/:id/finalize` | Finalize draft → open |
| `POST` | `/v1/invoices/:id/pay` | Pay |
| `POST` | `/v1/invoices/:id/send` | Send for manual payment |
| `POST` | `/v1/invoices/:id/void` | Void |
| `POST` | `/v1/invoices/:id/mark_uncollectible` | Mark uncollectible |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `customer` | string | **yes** | Customer ID |
| `auto_advance` | boolean | no | Auto-finalize |
| `collection_method` | enum | no | `charge_automatically` or `send_invoice` |
| `description` | string | no | |
| `metadata` | object | no | |
| `subscription` | string | no | Subscription ID |
| `days_until_due` | integer | no | |
| `due_date` | integer | no | Unix timestamp |
| `footer` | string | no | |
| `custom_fields` | array | no | `name`, `value` pairs |
| `currency` | string | no | |

### Status Transitions

```
draft ──/finalize──► open ──/pay──► paid
                       │
                       ├──/void──► void
                       │
                       └──/mark_uncollectible──► uncollectible
```

### Response Object

```json
{
  "id": "in_1MtHbELkdIwHu7ixl4OzzPMv",
  "object": "invoice",
  "account_country": "US",
  "account_name": "Stripe Docs",
  "amount_due": 1000,
  "amount_paid": 1000,
  "amount_remaining": 0,
  "amount_shipping": 0,
  "attempt_count": 1,
  "attempted": true,
  "auto_advance": true,
  "automatic_tax": {
    "enabled": false,
    "liability": null,
    "status": null
  },
  "billing_reason": "manual",
  "collection_method": "charge_automatically",
  "created": 1680644467,
  "currency": "usd",
  "custom_fields": null,
  "customer": "cus_NffrFeUfNV2Hib",
  "customer_address": null,
  "customer_email": "jenny@example.com",
  "customer_name": "Jenny Rosen",
  "customer_phone": null,
  "customer_shipping": null,
  "customer_tax_exempt": "none",
  "customer_tax_ids": [],
  "default_payment_method": null,
  "default_source": null,
  "default_tax_rates": [],
  "description": null,
  "discount": null,
  "discounts": [],
  "due_date": null,
  "effective_at": 1680644467,
  "ending_balance": 0,
  "footer": null,
  "hosted_invoice_url": "https://invoice.stripe.com/i/acct_example/test_example",
  "invoice_pdf": "https://pay.stripe.com/invoice/acct_example/test_example/pdf",
  "lines": {
    "object": "list",
    "data": [],
    "has_more": false,
    "url": "/v1/invoices/in_1MtHbELkdIwHu7ixl4OzzPMv/lines"
  },
  "livemode": false,
  "metadata": {},
  "next_payment_attempt": null,
  "number": "0759376C-0001",
  "paid": true,
  "paid_out_of_band": false,
  "payment_intent": "pi_3MtwBwLkdIwHu7ix28a3tqPa",
  "period_end": 1680644467,
  "period_start": 1680644467,
  "post_payment_credit_notes_amount": 0,
  "pre_payment_credit_notes_amount": 0,
  "receipt_number": null,
  "rendering": null,
  "shipping_cost": null,
  "shipping_details": null,
  "starting_balance": 0,
  "statement_descriptor": null,
  "status": "paid",
  "status_transitions": {
    "finalized_at": 1680644467,
    "marked_uncollectible_at": null,
    "paid_at": 1680644467,
    "voided_at": null
  },
  "subscription": null,
  "subtotal": 1000,
  "subtotal_excluding_tax": 1000,
  "tax": null,
  "test_clock": null,
  "total": 1000,
  "total_discount_amounts": [],
  "total_excluding_tax": 1000,
  "total_tax_amounts": [],
  "webhooks_delivered_at": 1680644467
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `in_` prefix |
| `object` | string | no | `"invoice"` |
| `status` | string | yes | `draft`, `open`, `paid`, `uncollectible`, `void` |
| `amount_due` | integer | no | In cents |
| `amount_paid` | integer | no | |
| `amount_remaining` | integer | no | |
| `amount_shipping` | integer | no | |
| `attempt_count` | integer | no | |
| `attempted` | boolean | no | |
| `auto_advance` | boolean | no | |
| `billing_reason` | string | yes | `subscription_create`, `subscription_cycle`, `subscription_update`, `manual` |
| `collection_method` | string | no | |
| `created` | integer | no | |
| `currency` | string | no | |
| `customer` | string | no | |
| `customer_email` | string | yes | Snapshot from customer at creation |
| `customer_name` | string | yes | |
| `custom_fields` | array | yes | |
| `default_payment_method` | string | yes | |
| `description` | string | yes | |
| `due_date` | integer | yes | |
| `effective_at` | integer | yes | |
| `ending_balance` | integer | yes | |
| `footer` | string | yes | |
| `hosted_invoice_url` | string | yes | Dummy URL for clone |
| `invoice_pdf` | string | yes | Dummy URL for clone |
| `lines` | object | no | Embedded list of line items |
| `livemode` | boolean | no | |
| `metadata` | object | no | |
| `next_payment_attempt` | integer | yes | |
| `number` | string | yes | `{invoice_prefix}-{sequence}` |
| `paid` | boolean | no | |
| `paid_out_of_band` | boolean | no | |
| `payment_intent` | string | yes | |
| `period_end` | integer | no | |
| `period_start` | integer | no | |
| `receipt_number` | string | yes | |
| `starting_balance` | integer | no | |
| `statement_descriptor` | string | yes | |
| `status_transitions` | object | no | `finalized_at`, `marked_uncollectible_at`, `paid_at`, `voided_at` |
| `subscription` | string | yes | |
| `subtotal` | integer | no | |
| `subtotal_excluding_tax` | integer | yes | |
| `total` | integer | no | |
| `total_discount_amounts` | array | no | |
| `total_excluding_tax` | integer | yes | |
| `total_tax_amounts` | array | no | |

### Delete Response

```json
{
  "id": "in_1MtHbELkdIwHu7ixl4OzzPMv",
  "object": "invoice",
  "deleted": true
}
```

---

## 10. Refunds

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/refunds` | Create |
| `GET` | `/v1/refunds/:id` | Retrieve |
| `POST` | `/v1/refunds/:id` | Update |
| `GET` | `/v1/refunds` | List |
| `POST` | `/v1/refunds/:id/cancel` | Cancel |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `charge` | string | conditional | Charge ID (required if no `payment_intent`) |
| `payment_intent` | string | conditional | PI ID (required if no `charge`) |
| `amount` | integer | no | Amount in cents (defaults to full charge) |
| `reason` | enum | no | `duplicate`, `fraudulent`, `requested_by_customer` |
| `metadata` | object | no | |

### Response Object

```json
{
  "id": "re_1Nispe2eZvKYlo2Cd31jOCgZ",
  "object": "refund",
  "amount": 1000,
  "balance_transaction": "txn_1MiN3gLkdIwHu7ixxapQk0F5",
  "charge": "ch_3MtwBwLkdIwHu7ix28a3tqPa",
  "created": 1692942318,
  "currency": "usd",
  "description": null,
  "destination_details": {
    "card": {
      "reference": "123456789012",
      "reference_status": "available",
      "reference_type": "acquirer_reference_number",
      "type": "refund"
    },
    "type": "card"
  },
  "failure_balance_transaction": null,
  "failure_reason": null,
  "instructions_email": null,
  "metadata": {},
  "next_action": null,
  "payment_intent": "pi_3MtwBwLkdIwHu7ix28a3tqPa",
  "reason": "requested_by_customer",
  "receipt_number": null,
  "source_transfer_reversal": null,
  "status": "succeeded",
  "transfer_reversal": null
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `re_` prefix |
| `object` | string | no | `"refund"` |
| `amount` | integer | no | In cents |
| `balance_transaction` | string | yes | `txn_` ID |
| `charge` | string | yes | |
| `created` | integer | no | |
| `currency` | string | no | |
| `description` | string | yes | |
| `destination_details` | object | yes | |
| `failure_balance_transaction` | string | yes | |
| `failure_reason` | string | yes | |
| `instructions_email` | string | yes | |
| `metadata` | object | no | |
| `next_action` | object | yes | |
| `payment_intent` | string | yes | |
| `reason` | string | yes | `duplicate`, `fraudulent`, `requested_by_customer`, `expired_uncaptured_charge` |
| `receipt_number` | string | yes | |
| `status` | string | no | `pending`, `requires_action`, `succeeded`, `failed`, `canceled` |

### Clone Behavior

- Refunds always succeed immediately (`status: "succeeded"`).
- Update the parent Charge's `amount_refunded` and `refunded` fields.

---

## 11. Balance

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/v1/balance` | Retrieve current balance |

This is a **singleton** — no create, update, delete, or list.

### Response Object

```json
{
  "object": "balance",
  "available": [
    {
      "amount": 2186080,
      "currency": "usd",
      "source_types": {
        "card": 2186080
      }
    }
  ],
  "connect_reserved": [
    {
      "amount": 0,
      "currency": "usd"
    }
  ],
  "instant_available": [
    {
      "amount": 2186080,
      "currency": "usd",
      "source_types": {
        "card": 2186080
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "usd",
      "source_types": {
        "card": 0
      }
    }
  ]
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `object` | string | no | `"balance"` (no `id` field) |
| `livemode` | boolean | no | |
| `available` | array | no | `amount`, `currency`, `source_types` per entry |
| `connect_reserved` | array | yes | Same shape |
| `instant_available` | array | yes | Same shape |
| `pending` | array | no | Same shape |

### Clone Behavior

Return a static balance object. Optionally track charges/refunds to make the numbers realistic, but not required.

---

## 12. Checkout Sessions

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/checkout/sessions` | Create |
| `GET` | `/v1/checkout/sessions/:id` | Retrieve |
| `POST` | `/v1/checkout/sessions/:id` | Update |
| `GET` | `/v1/checkout/sessions` | List |
| `GET` | `/v1/checkout/sessions/:id/line_items` | List line items |
| `POST` | `/v1/checkout/sessions/:id/expire` | Expire |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mode` | enum | **yes** | `payment`, `setup`, `subscription` |
| `line_items` | array | conditional | Required for `payment` and `subscription` modes |
| `line_items[].price` | string | **yes** | Price ID |
| `line_items[].quantity` | integer | **yes** | |
| `success_url` | string | no | Redirect on success |
| `cancel_url` | string | no | Redirect on cancel |
| `customer` | string | no | Existing customer ID |
| `customer_email` | string | no | |
| `metadata` | object | no | |
| `payment_method_types` | array | no | e.g. `["card"]` |
| `billing_address_collection` | enum | no | `auto` or `required` |
| `automatic_tax` | object | no | `enabled` (bool) |
| `expires_at` | integer | no | Unix timestamp (30 min – 24 hr from creation) |
| `payment_intent_data` | object | no | PI overrides |
| `subscription_data` | object | no | Subscription overrides |
| `locale` | string | no | |
| `client_reference_id` | string | no | |
| `currency` | string | conditional | Required for `setup` mode |

### Response Object

```json
{
  "id": "cs_test_a1b2c3d4e5f6g7h8i9",
  "object": "checkout.session",
  "after_expiration": null,
  "allow_promotion_codes": null,
  "amount_subtotal": 2000,
  "amount_total": 2000,
  "automatic_tax": {
    "enabled": false,
    "liability": null,
    "status": null
  },
  "billing_address_collection": null,
  "cancel_url": "https://example.com/cancel",
  "client_reference_id": null,
  "client_secret": null,
  "consent": null,
  "consent_collection": null,
  "created": 1679609767,
  "currency": "usd",
  "custom_fields": [],
  "custom_text": {
    "after_submit": null,
    "shipping_address": null,
    "submit": null,
    "terms_of_service_acceptance": null
  },
  "customer": "cus_NffrFeUfNV2Hib",
  "customer_creation": "always",
  "customer_details": {
    "address": null,
    "email": "jenny@example.com",
    "name": "Jenny Rosen",
    "phone": null,
    "tax_exempt": "none",
    "tax_ids": []
  },
  "customer_email": null,
  "expires_at": 1679696167,
  "invoice": null,
  "invoice_creation": {
    "enabled": false,
    "invoice_data": {
      "account_tax_ids": null,
      "custom_fields": null,
      "description": null,
      "footer": null,
      "issuer": null,
      "metadata": {},
      "rendering_options": null
    }
  },
  "livemode": false,
  "locale": null,
  "metadata": {},
  "mode": "payment",
  "payment_intent": "pi_3MtwBwLkdIwHu7ix28a3tqPa",
  "payment_link": null,
  "payment_method_collection": "if_required",
  "payment_method_configuration_details": null,
  "payment_method_options": {},
  "payment_method_types": ["card"],
  "payment_status": "paid",
  "shipping_address_collection": null,
  "shipping_cost": null,
  "shipping_details": null,
  "status": "complete",
  "submit_type": null,
  "subscription": null,
  "success_url": "https://example.com/success",
  "total_details": {
    "amount_discount": 0,
    "amount_shipping": 0,
    "amount_tax": 0
  },
  "url": "https://checkout.stripe.com/c/pay/cs_test_a1b2c3d4e5f6g7h8i9"
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `cs_test_` prefix |
| `object` | string | no | `"checkout.session"` |
| `mode` | string | no | `payment`, `setup`, `subscription` |
| `status` | string | no | `open`, `complete`, `expired` |
| `payment_status` | string | no | `paid`, `unpaid`, `no_payment_required` |
| `amount_subtotal` | integer | yes | In cents |
| `amount_total` | integer | yes | In cents |
| `currency` | string | yes | |
| `customer` | string | yes | |
| `customer_details` | object | yes | `address`, `email`, `name`, `phone`, `tax_exempt`, `tax_ids` |
| `customer_email` | string | yes | |
| `payment_intent` | string | yes | For `payment` mode |
| `subscription` | string | yes | For `subscription` mode |
| `invoice` | string | yes | |
| `success_url` | string | yes | |
| `cancel_url` | string | yes | |
| `url` | string | yes | Dummy checkout URL |
| `expires_at` | integer | no | |
| `created` | integer | no | |
| `livemode` | boolean | no | |
| `metadata` | object | no | |
| `payment_method_types` | array | no | |
| `client_reference_id` | string | yes | |
| `total_details` | object | no | `amount_discount`, `amount_shipping`, `amount_tax` |

### Clone Behavior

- Sessions are created in `status: "open"`, `payment_status: "unpaid"`.
- The clone doesn't serve a real checkout page. The `url` field can point to a dummy URL.
- For testing, provide a way to "complete" a session (e.g. a custom endpoint or auto-complete on retrieve).
- `/expire` transitions status to `expired`.

---

## 13. Setup Intents

### Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/v1/setup_intents` | Create |
| `GET` | `/v1/setup_intents/:id` | Retrieve |
| `POST` | `/v1/setup_intents/:id` | Update |
| `GET` | `/v1/setup_intents` | List |
| `POST` | `/v1/setup_intents/:id/confirm` | Confirm |
| `POST` | `/v1/setup_intents/:id/cancel` | Cancel |

### Create Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `customer` | string | no | Customer ID |
| `description` | string | no | |
| `metadata` | object | no | |
| `payment_method` | string | no | PM ID |
| `payment_method_types` | array | no | e.g. `["card"]` |
| `automatic_payment_methods` | object | no | `enabled` (bool) |
| `confirm` | boolean | no | Confirm immediately |
| `usage` | enum | no | `off_session` (default) or `on_session` |
| `return_url` | string | no | |

### Response Object

```json
{
  "id": "seti_1MoBy5LkdIwHu7ixUEgbFab6",
  "object": "setup_intent",
  "application": null,
  "automatic_payment_methods": {
    "allow_redirects": "always",
    "enabled": true
  },
  "cancellation_reason": null,
  "client_secret": "seti_1MoBy5LkdIwHu7ixUEgbFab6_secret_NXHhKUNqFsB9DkAD",
  "created": 1679431181,
  "customer": "cus_NffrFeUfNV2Hib",
  "description": null,
  "flow_directions": null,
  "last_setup_error": null,
  "latest_attempt": null,
  "livemode": false,
  "mandate": null,
  "metadata": {},
  "next_action": null,
  "on_behalf_of": null,
  "payment_method": "pm_1MqLiJLkdIwHu7ixUEgbFab6",
  "payment_method_configuration_details": null,
  "payment_method_options": {
    "card": {
      "mandate_options": null,
      "network": null,
      "request_three_d_secure": "automatic"
    }
  },
  "payment_method_types": ["card"],
  "single_use_mandate": null,
  "status": "requires_payment_method",
  "usage": "off_session"
}
```

### Field Reference

| Field | Type | Nullable | Notes |
|-------|------|----------|-------|
| `id` | string | no | `seti_` prefix |
| `object` | string | no | `"setup_intent"` |
| `status` | string | no | `requires_payment_method`, `requires_confirmation`, `requires_action`, `processing`, `canceled`, `succeeded` |
| `client_secret` | string | no | `{id}_secret_{random}` |
| `created` | integer | no | |
| `customer` | string | yes | |
| `description` | string | yes | |
| `last_setup_error` | object | yes | `type`, `code`, `message`, `param` |
| `latest_attempt` | string | yes | |
| `livemode` | boolean | no | |
| `mandate` | string | yes | |
| `metadata` | object | no | |
| `next_action` | object | yes | `null` for clone |
| `payment_method` | string | yes | |
| `payment_method_options` | object | yes | |
| `payment_method_types` | array | no | |
| `usage` | string | no | `off_session` or `on_session` |
| `automatic_payment_methods` | object | yes | |
| `cancellation_reason` | string | yes | `abandoned`, `requested_by_customer`, `duplicate` |
| `flow_directions` | array | yes | |

### Clone Behavior

- On create without PM: `status: "requires_payment_method"`.
- On create with PM: `status: "requires_confirmation"`.
- On `/confirm` with valid PM: `status: "succeeded"`.
- On `/cancel`: `status: "canceled"`.

---

## Endpoint Summary

| # | Resource | Endpoints | Total |
|---|----------|-----------|-------|
| 1 | Customers | CRUD + List | 5 |
| 2 | Payment Methods | CRUD + List + Attach/Detach + Customer routes | 8 |
| 3 | Payment Intents | CRUD + List + Confirm/Capture/Cancel | 7 |
| 4 | Charges | CRUD + List + Capture | 5 |
| 5 | Products | CRUD + List + Delete | 5 |
| 6 | Prices | CRU + List | 4 |
| 7 | Subscriptions | CRUD + List + Resume | 6 |
| 8 | Invoices | CRUD + List + Finalize/Pay/Send/Void/MarkUncollectible | 10 |
| 9 | Refunds | CRUD + List + Cancel | 5 |
| 10 | Balance | Retrieve | 1 |
| 11 | Checkout Sessions | CRUD + List + LineItems + Expire | 6 |
| 12 | Setup Intents | CRUD + List + Confirm/Cancel | 6 |
| | **Total** | | **68** |
