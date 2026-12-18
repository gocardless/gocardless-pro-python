<!-- This file is generated, please add to it using `knope document-change` in the client-library-templates repo -->
# Changelog

## 3.31.0 (2026-12-18)

### Features

- Add `payment_held_for_screening` and `refund_held_for_screening` scenario simulators for testing the payer date of birth request flow in the sandbox

## 3.30.0 (2026-12-16)

### Features

- add mandate_reference to mandate import entries

## 3.29.1 (2026-12-09)

### Fixes

#### Fix the webhook example in the README

The example called `Webhook.parse` and `Webhook.parse_with_meta`, which do not exist, with the
signature header and secret in the wrong order. It now uses
`webhooks.parse(body, secret, signature_header)` and `webhooks.parse_with_meta(...)`.

#### Treat a missing or non-ASCII Webhook-Signature header as an invalid signature

Verifying a webhook whose `Webhook-Signature` header was missing (or, in Python, contained
non-ASCII characters) previously raised a `TypeError`, `ArgumentError` or `NullPointerException`
rather than the library's invalid signature error, so handlers that only catch the
invalid signature error returned a 500 instead of 498. These cases are now reported as an
invalid signature.

In Ruby, `signature_header` may now be `nil`: `.signature_valid?` returns `false` and `.parse`
raises `InvalidSignatureError`.

#### Reject an empty webhook secret when verifying webhook signatures

Previously, verifying a webhook with an empty secret (for example because the environment
variable holding it was set but empty) computed the HMAC with an empty key, which anyone
can do, so a forged webhook would be accepted. An empty secret is now rejected with an error.

## 3.29.0 (2026-12-04)

### Features

- Add `POST /customers/{id}/date_of_birth` to submit a customer's date of birth in response to a `request_for_information_required` event

## 3.28.1 (2026-12-04)

### Fixes

- Correct Payer Name Verification wording for Collect bank account details and Bank Details Lookups, and document sandbox behaviour

## 3.28.0 (2026-11-17)

### Features

- Add `mandate_cancelled` scenario simulator for ACH, Autogiro, Bacs, BECS, Betalingsservice, PAD and SEPA mandates

## 3.27.0 (2026-11-11)

### Features

#### Add `resources.mandate` to billing requests

Billing requests now include the created mandate's `id` and `reference` in `resources.mandate` once the mandate request has been fulfilled. Before then, `resources.mandate` is not present.

This means you no longer need a follow-up `GET /mandates/{id}` just to read the mandate reference, for example after calling `POST /billing_requests/create_with_actions` with auto-fulfilment.

This is backward compatible - existing integrations are unaffected.

## 3.26.0 (2026-11-10)

### Features

- Add `mandate_submitted` scenario simulator for Bacs, Autogiro and Betalingsservice mandates, and allow `mandate_activated` to run on `submitted` mandates

## 3.25.0 (2026-11-05)

### Features

#### Add `status` field to institutions

The `status` of an institution (`enabled`, `disabled` or `temporarily_disabled`) is now documented on the institution resource and exposed in the client libraries. The API already returned this field, so integrations calling the API directly are unaffected.

## 3.24.0 (2026-10-29)

### Features

#### Add account_information_request to billing_request

Add `account_information_request` field on billing requests, in both create and
response, and the `links.account_information_request` ID.

## 3.23.1 (2026-10-29)

### Fixes

- Update documentation links for new docs site

## 3.23.0 (2026-10-28)

### Features

#### Use Billing Requests instead of Redirect Flows and Payer Authorisations

Redirect Flows and Payer Authorisations are legacy APIs and cannot be used by new integrators. If you use `client.redirect_flows` and `client.payer_authorisations`, migrate to [Billing Requests](https://developer.gocardless.com/api-reference/#billing-requests), which cover the same flows (and more) through a single API. The [integration planner](https://docs.gocardless.com/docs/collect-payments/integration-planner) is a good place to start.

The legacy methods are now marked as deprecated with a `DeprecationWarning` at runtime and a `Deprecated:` docstring note. Behaviour is unchanged. Python hides `DeprecationWarning` by default outside `__main__` and test runners, but projects running with `-W error` will see these calls fail until they migrate.

## 3.22.0 (2026-10-26)

### Features

#### Add a `timeout` client option, with a 60 second default

`Client` now accepts a `timeout` argument that is passed to `requests` on every call, so a request that gets no response in time raises `requests.Timeout`. It takes seconds, or a `(connect, read)` tuple to set the two limits separately, or `None` to wait indefinitely.

```python
client = gocardless_pro.Client(access_token=token, environment='live', timeout=10)
```

Previously requests had no timeout, so a stalled connection could hang forever. Requests now time out after 60 seconds by default. If you rely on requests taking longer than that, pass a larger `timeout` or `None`.

Requests that time out are retried by the library's existing automatic retry logic before the error is raised.

## 3.21.0 (2026-10-12)

### Features

#### Add `include` parameter to mandates

Includes linked resources in the response. Use `customer` to embed customer details, or `bank_account` to embed bank account details.

## 3.20.2 (2026-10-07)

### Fixes

- Remove unused definitions from schema

## 3.20.1 (2026-10-06)

### Fixes

#### Fix Institutions include_disabled request param to a string enum

This field is only used in request parameters on GET requests. Parameters on
GET requests are querystrings and can only ever be strings.

Therefore any attempt was rejected with "One of your parameters was incorrectly
typed" - "\"true\" is not a boolean.".

This string enum "true" or "false" is our general pattern for parameters like this.

## 3.20.0 (2026-10-06)

### Features

#### Add previously undocumented fields to billing_request

Add `payment_request.retry_if_possible` - On failure, automatically retry payments using intelligent retries.
Add `actions.available_country_codes` - list of currencies the current mandate supports

## 3.19.0 (2026-10-06)

### Features

- Updates the public institutions API to allow merchants to provide the include_disabled query param and see institution status per feature

## 3.18.2 (2026-10-06)

### Fixes

#### Document `required` fields on several API resource responses

Several resource response schemas were missing `required` field lists,
even though the fields are always present in the actual response.
Added accurate `required` arrays (and fixed a few hardcoded docs
examples that predated them) for: `payment`, `bank_details_lookup`,
`billing_request_template`, `currency_exchange_rate`, `mandate_import`,
`mandate_import_entry`, `negative_balance_limit`, `payer_authorisation`,
`payout`, `payout_item`, `refund`, `scenario_simulator`,
`scheme_identifier`, `tax_rate`, `verification_detail` and `logo`.

This is a documentation-only change; API behaviour is unchanged.

## 3.18.1 (2026-10-06)

### Fixes

#### Stop the generated idempotency key persisting in caller-owned state

The generated `Idempotency-Key` was written into state owned by the caller: the
headers dictionary in Python, and the request object in .NET. An application that
reused either across independent create calls — a module-level custom-header
template, or one request object in a loop — sent the first call's key every time.
The API answers each repeat with `409 idempotent_creation_conflict`, which these
clients resolve by default by returning the resource the first call created, so
later creates returned the wrong resource with no error.

The key is now generated per call without touching the caller's own objects, and
remains stable across network retries of the same call.

## 3.18.0 (2026-10-06)

### Features

#### Reject request paths that would leave the configured base URL

The low-level request path was joined onto the configured base URL with a resolving
join, which follows a path the way a browser follows a link. An absolute URL
(`https://host/x`) or a scheme-relative one (`//host/x`) replaced the configured
origin outright while the Authorization header was still attached, so an application
that passed untrusted input as a path could send its API token to a host of someone
else's choosing.

A path that is not a relative reference is now rejected before the join. Paths
containing dot segments remain valid: they resolve against the base URL and cannot
leave its origin.

#### Reject URL parameters that could change which endpoint is addressed

A URL parameter is a single path segment — a resource identity — but the escaping
applied to one varied by language, and in Go, Node, PHP and .NET there was none at
all. A value carrying path syntax could move a request to an endpoint the caller
never asked for: `find("../mandates")` reached the mandates collection, and
`find("?limit=500")` injected a query parameter.

Escaping alone cannot fix this, because `.` and `..` are dot segments that a path
resolver strips whether or not they are encoded, and an empty value addresses the
collection rather than one resource. Values that could change which endpoint is
addressed are therefore rejected rather than escaped: `/`, `?`, `#`, control
characters, `.`, `..` and the empty string now raise an error instead of producing a
request that quietly 404s. Everything else is escaped as before.

No valid GoCardless resource identity contains any of these characters, so correct
code is unaffected. Ruby and Java previously encoded `/` as `%2F` and sent the
request; they now raise.

## 3.17.0 (2026-10-05)

### Features

- Fixed postal_code and country_code fields on Scheme Identifiers to correctly allow null values.

## 3.16.0 (2026-10-02)

### Features

- Fixed response_body_truncated, response_headers_content_truncated, and response_headers_count_truncated fields on Webhooks to correctly allow null values.

## 3.15.0 (2026-10-02)

### Features

- Fixed the email field in merchant_contact_details on Billing Request Flows to correctly allow null values.

## 3.14.1 (2026-10-02)

### Fixes

- Fixed the url field on Bank Authorisations to correctly allow null values.

## 3.14.0 (2026-10-01)

### Features

- Made account_number_ending nullable across all resources that reference this shared definition

## 3.13.0 (2026-10-01)

### Features

- Added `language` and `phone_number` properties to prefilled_customer in Billing Request Flows.

## 3.12.0 (2026-10-01)

### Features

#### Fixes to mandate property definitions

* Add missing `consent_parameters` properties: `id`, `scheme`, `currency`, `fixed_amount_per_payment`
* Make `max_amount_per_period`, `max_payments_per_period` and `end_date` nullable
* Add missing `period_alignment` to `period_alignment` enum

### Fixes

#### Fix `GET /institutions` documentation incorrectly listing `status` and `autocompletes_collect_bank_account` fields

These fields are only returned by `GET /billing_requests/{identity}/institutions`, not by the top-level `GET /institutions` endpoint. This is a documentation-only fix; API behaviour is unchanged.

## 3.11.6 (2026-10-01)

### Fixes

#### Correct supported type list for /customer_notifications/{id}/actions/handle

Only `payment_created`, `mandate_created` and `subscription_created` are supported for now, but the enum implied it was more event types.

The enum is unchanged to avoid breaking consumers dependent on the ordering.

## 3.11.5 (2026-09-30)

### Fixes

- Add missing bank_name property to payer_authorisation bank_account schema

## 3.11.4 (2026-09-30)

### Fixes

- Fix nullable metadata reference in billing_request list response schema

## 3.11.3 (2026-09-30)

### Fixes

#### Refine types for billing_request amount fields

The API and client libraries accept string or integer for amount-type fields.
We only emit those same fields as integer.
However, the schema incorrectly specified string or integer for the response as well as the request.

## 3.11.2 (2026-09-30)

### Fixes

- Prune unused definitions from the schema

## 3.11.1 (2026-09-29)

### Fixes

- Add missing institution properties to billing_request schema

## 3.11.0 (2026-09-29)

### Features

#### Add `payer_name_verification_result` to bank details lookups

Bank details lookups now return a `payer_name_verification_result` field when an `account_holder_name` is supplied and a payer name verification check is performed. It can be `full`, `close`, `cannot_perform_verification` or `null`

## 3.10.0 (2026-09-25)

### Features

#### Add `interval` param to `GET /reporting/metrics` for aggregating results by day, week, or month

You can now pass `interval` (`daily`, `weekly`, or `monthly`) when fetching metrics to have values aggregated over that period, instead of only receiving a single value for the full `start_date`/`end_date` range.

## 3.9.2 (2026-09-22)

### Fixes

- Fix example values for a small number of fields to comply with the schema

## 3.9.1 (2026-09-22)

### Fixes

- Fix schema definition/component names to avoid losing types in openapi schema

## 3.9.0 (2026-09-17)

### Features

- Add "reference" to Create Bank Account Holder Verification

## 3.8.3 (2026-09-16)

### Fixes

- Clean up docs and use a shared definition of event `include` and `resource_type` enums

## 3.8.2 (2026-09-14)

### Fixes

#### Fix nullable field declarations and missing properties across multiple resources

Adds `null` to type declarations for fields that legitimately return nil across redirect_flows, webhooks, scheme_identifiers, customer_bank_accounts, outbound_payments, and billing_request_with_actions. Also adds the missing `period_alignment` property to mandate consent_parameters.

## 3.8.1 (2026-09-14)

### Fixes

#### Add missing enum values to schema definitions

Adds `sepa_credit_transfer` and `sepa_instant_credit_transfer` to the complete scheme enum, adds hosted payment flow sources to the event source/type enum, and makes `creditor_type` nullable for legacy creditors.

## 3.8.0 (2026-09-11)

### Features

#### Use specific sub-endpoints URLs for create /instalment_schedules: with_schedule and with_dates

The two variants for creating an instalment_schedule were surfaced as separate functions. However, they both went to the same URL and endpoint on the backend.

This created some bugs in generating our openapi schema and therefore our API reference documentation.

Therefore, we've added specific URLs for each endpoint aliased to the original one: `POST /instalment_schedules/with_dates` or `POST /instalment_schedules/with_schedule`.

The existing POST /instalment_schedules endpoint is unchanged and will remain available for the foreseeable future.

Client libraries will now use the specific endpoint matching the method - if you are stubbing the HTTP call you may need to update those stubs.

## 3.7.5 (2026-09-09)

### Fixes

- Add remember_me to ui_components bootstrap endpoint

## 3.7.4 (2026-09-08)

### Fixes

#### Remove incorrect Pro/Enterprise restriction from mandate and customer bank account endpoints

The "Create a mandate", "Reinstate a mandate", and "Create a customer bank account" endpoints incorrectly stated they were restricted to GoCardless Pro and Enterprise accounts. Custom payment pages are available to any merchant — they are not package-restricted.

## 3.7.3 (2026-09-07)

### Fixes

- Update code samples to match change to integer types for amounts etc

## 3.7.2 (2026-09-04)

### Fixes

#### Define common titles for common types

The intention is to make it possible to define common types in generated code.
Instead of ~37 different currency enum types which are all equivalent, we could have one.

## 3.7.1 (2026-09-02)

### Fixes

- Fix typo in Mandate next_possible_standard_ach_charge_date description

## 3.7.0 (2026-09-01)

### Features

#### Add `app_connected_organisations` export type

Exports can now be created with `resource_type: app_connected_organisations`, allowing connected merchant details to be exported.

## 3.6.4 (2026-08-27)

### Fixes

- Fix typo in subscription status description

## 3.6.3 (2026-08-13)

### Fixes

- Fix typo in mandate_import_entry status description

## 3.6.2 (2026-08-13)

### Fixes

- Fix typo in mandate_import_entry status description

## 3.6.1 (2026-08-13)

### Fixes

- Fix typo in mandate_import_entry status description

## 3.6.0

Start of automated changelog tracking with Knope; new entries are added via `knope document-change` in the client-library-templates repo.

## 3.4.0

- **Bug Fixes:**
  - Fixed `JSONDecodeError` when calling endpoints that return `204 No Content` responses (e.g. `customers.remove()`) - fixes [#96](https://github.com/gocardless/gocardless-pro-python/issues/96)
  - Fixed pagination cursor handling that was raising `KeyError` on endpoints without cursors (e.g. `institutions.list_for_billing_request`)
  - Fixed POST/PUT request body envelope wrapping to use schema-defined envelopes instead of inferred ones
  - Fixed invalid Python 3 syntax that was causing compatibility issues
  - Improved error messages by including HTTP status code in malformed response errors

- **Breaking Changes:**
  - Removed Python 2 compatibility shim (Python 2 has been EOL for 6+ years, and this library already uses Python 3-only features like f-strings)
  - Removed unused `six` dependency (was never actually imported in the codebase)
  - Documented minimum Python version as 3.10

- **Improvements:**
  - README cleanup and documentation updates
  - Added missing tests for paginator

## 3.1.0
- Added `mandate_request_constraints` to Billing Request templates
- `constraints[max_amount_per_payment]` is required for Billing Requests Creation, if they contain PayTo `mandate_request`

## 2.5.0
- Add endpoints for route `/outbound_payments`

## 2.4.0

- Added new field called "status" to GET /billing_requests/<billing_request_id>/institutions endpoint

## 2.3.0

- Added new endpoint `/balance` that the balances for a creditor

## 2.2.0

- Added `status` filter parameter to Mandate Import Entries.
- Added `processing_errors` response field to Mandate Import Entry.

## 2.1.0

- Added `mandate_request[consent_type]` parameter to Billing Request creation.
- Added `constraints[payment_method]` parameter to Billing Request creation.
- Added `subscription_request` parameter to Billing Request creation.
- Added `instalment_schedule_request` parameter to Billing Request creation.

## 1.53.0

- Added `/exports` APIs and added `exports` as a new event type available for Embed merchants

## 1.52.0

- Added new endpoints `/branding/logos` and `/branding/payer_themes` available for Embed merchants

## 1.51.0

- Added `payer_requested_dual_signature` field for Billing Request Confirmation endpoint.
  
## 1.50.0

- Added `payment[faster_ach]` parameter to Payment creation.
- Added `payment[faster_ach]` response field to Payment responses.
- Added `mandate[next_possible_standard_ach_charge_date]` response field to Mandate responses.

## 1.49.0

- Expose the GET `/transferred_mandates` endpoint

## 1.48.0

- Added a new field `verification_status` to creditor_bank_accounts API's response

## 1.47.0

- Add rate limit response headers as properties on the client

## 1.46.2

- Remove nose in favour of pytest
- Remove inaccessible MandateRequestConstraints resource

## 1.46.1

- Fix throwing error on empty 204 responses

## 1.46.0

- Added refund_funds_returned to payout item types
- Added funds_settlement to the mandate model

## 1.45.0

- Added request_pointer to validation errors

## 1.44.0
- Update pagination definition (non-functional change)
## 1.43.0

- Added a new field, links[creditor] to the scheme identifier create API
- Added a new API to set and retrieve negative balances
- Added a new bank_reference_prefix to the creditor API
- Removed the bank_redirect field from the institutions API
- Added an autocompletes_collect_bank_account field to the institutions API
- Removed the creditor API endpoint to apply scheme identifiers

## 1.42.0

- Added `country_code` as a required parameter to the List Institutions for Billing Request API.

## 1.40.0

- Added `show_success_redirect_button` in the Billing Request Flow model.

## 1.39.0

- Adding GET `/verification_details` endpoint to allow integrators to list verification details for a creditor

## 1.38.0

- Adding POST `/verification_details` endpoint to allow integrators to submit information against creditors for KYC checks

- Expose scheme identifiers for CREATE/GET/LIST via the API and allow them to be applied to creditors via the `/creditors/:identity/actions/apply_scheme_identifier` route added

## 1.37.0

- Added background conversion of boolean values to string values in GET requests

## 1.36.1

- Added `authorisation_source` parameter to the Mandate creation API and `mandate_request[authourisation_source]` parameter to the BillingRequest creation API. This field is required for offline mandates.

## 1.36.0

- Added `authorisation_source` parameter to the Mandate creation API and `mandate_request[authourisation_source]` parameter to the BillingRequest creation API. This field is required for offline mandates.

## 1.34.0

- Added `language` parameter to [Billing Request Flow](https://developer.gocardless.com/api-reference#billing-request-flows-create-a-billing-request-flow) creation.

## 1.33.0

- Added `mandate_request[description]` and `mandate_request[constraints]` parameters to Billing Request creation
- Added `consent_parameters` to mandate

## 1.32.0

- Added support for `prefilled_customer` and `prefilled_bank_account` in Billing Request Flow

## 1.31.0

- Added `reference` field to Mandate Request in Billing Request

## 1.30.0

- Initial support for PayTo

## 1.29.0

- Added `ip_address` to `customer_billing_detail` property in Billing Request.

## 1.28.0

- Added support for billing request fallbacks

## 1.27.0

- Release Block API

## 1.21.0

- Added a new event called `payer_authorisation_completed` for an upcoming resource type called `payer_authorisation` which provides `customer`, `customer_bank_account`, `mandate` and `payer_authorisation` links

## 1.20.0

- Added support for applying tax to transaction and surcharge fees.
  - Added `taxes` to payout_items.
  - Added `tax_currency` to payout.
  - Added `tax_rates` endpoint.
  - Added a payout `tax_exchange_rates_confirmed` webhook to know when the exchange rate has been finalised for all fees in the payout.

## 1.19.0

- adds `not_retried_reason` to payment failed event

## 1.18.0

* support new update instalment schedules route

## 1.17.0

* fix: support new keys in creditor events
* support payout metadata
* support new update payouts route

## 1.16.1

* Adds metadata param to redirect flow creation endpoint
* Adds the ability to pause and resume a subscription
* Modify the earliest charge date for paused subscriptions

## 1.16.0

* uses new instalment schedules schema (with two different create methods)
* adds 'count' field to subscriptions response

## 1.15.1

* Add support for `currency_exchange_rates`

## 1.15.0

* support for creditor webhooks
* support for raising an error on Idempotency Key Conflicts

## 1.14.0

* add `will_attempt_retry` field to payment failed events

## 1.13.0

* add `retry_if_possible` field on payments, subscriptions and instalment_schedules

## 1.12.1

* Adds 3 additional fields on the creditors API

## 1.12.0

* Adds support for Instalment Schedules
* Exposed 'bounced' status on payouts

## 1.11.0

* Add fx_payout_currency to creditor
* Add fx to payment, payout and refund

## 1.10.0

* Addition of the customer removal API
* Support account_type in bank account API

## 1.9.0

* Add webhooks module for parsing webhook bodies.

## 1.8.0

* Add support for passing customer address fields to the Mandate PDFs
  creation endpoint.

## 1.7.0

* Add support for the new `app_fee` attribute returned by the Subscriptions API
* Improve the documentation of the Mandate PDFs API

## 1.6.0

* Add new [Mandate Imports API](https://developer.gocardless.com/api-reference/#core-endpoints-mandate-imports)

## 1.5.0 / 2018-04-11

* Add `mandate` to `Refund` links
* Add `mandate` to `PayoutItem` links
* Add `default_aud_payout_account` to `Creditor` links

## 1.4.0 / 2018-03-16

* Add `default_dkk_payout_account` to Creditor
* Add `danish_identity_number` to Customer

## 1.3.1 / 2017-12-04

* Fix README.rst for correct display on PyPI.

## 1.3.0 / 2017-12-04

* Add `can_create_refunds` to `creditor` response.

## 1.2.0 / 2017-11-13

Add `payout_items` API.

## 1.1.0 / 2017-09-18

* Add `confirmation_url` to Redirect Flows

## 1.0.0 / 2017-05-19

* Add safe retrying for requests where possible:
  * Automatically retry requests that fail due to network or GoCardless errors.
  * Automatically add an [idempotency key](https://developer.gocardless.com/api-reference/#making-requests-idempotency-keys) for POST requests if not provided manually
  * **Breaking change**: Automatically retrieve and return the existing resource in the event of a `409 idempotent_creation_conflict` response. This changes previous behaviour - instead of seeing an exception at this point, the client will now automatically retrieve the original resource that was created with that idempotency key.
* Support the new `verification_status` attribute in the Creditors API, which may be either `action_required`, `in_review` or `successful`. See the new ["Helping your users get verified" section in the partner guide](https://developer.gocardless.com/getting-started/partners/helping-your-users-get-verified/) for details.
* Add `GoCardless-Client-Library` and `GoCardless-Client-Version` headers to aid identification of requests
* Add support for Python 3.5 and Python 3.6

## 0.3.0 / 2017-02-22

* Add `scheme_identifiers` and `logo_url` to `creditor` resource
* Updates documentation
* Add `new_mandate` to `event` `Links`
* Add `new_mandate` and `customer` to `mandate` `Links`
* Remove unused `count` from `subscription` response

## 0.2.5 / 2017-02-21

* Add `six` dependency

## 0.2.4 / 2017-01-17

* Fix bug in setup.py preventing installation for some users (see #9)

## 0.2.3 / 2016-08-03

* Allow passing in custom headers (e.g. Accept-Language)
* Add `payments_require_approval` to Mandates
* Add `deducted_fees` to Payouts

## 0.2.2 / 2016-03-16

* Fix duplicate bank account error string representation (#4)

## 0.2.1 / 2016-02-05

* Exclude tests from the installed package

## 0.2.0 / 2015-12-15

* Add new API attributes to resource classes:
  * `BankDetailsLookup.bic`
  * `Creditor.default_sek_payout_account`
  * `Customer.language`
  * `Customer.swedish_identity_number`
  * `Event.organisation`
  * `RedirectFlow.customer`
  * `Refund.reference`

## 0.1.2 / 2015-07-13

* Fix support for endpoints that use "data" as the request envelope
* Make exception string representations more detailed

## 0.1.1 / 2015-07-08

* Update to api version 2015-07-06
* Add more detailed user agent header

## 0.1.0 / 2015-07-08

Initial public release. This library is in beta until it hits 1.0, so backwards
incompatible changes may be made in minor version releases.
