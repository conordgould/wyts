# Wyze cloud HTTP API and authentication inventory

Research date: 2026-08-11  
Originating ticket: [conordgould/wyts#2](https://github.com/conordgould/wyts/issues/2)

## Executive summary

Wyze publishes only the credential-exchange and token-refresh portion of this
interface. The device, event, and service endpoints are internal mobile-app APIs,
not a supported general-purpose public API. An SDK specification should therefore
treat authentication as **first-party documented but rate-limited**, and every
post-login operation as **reverse-engineered, version-sensitive behavior**.

The evidenced lifecycle is:

1. A user creates one personal API Key/Key ID pair in Wyze's developer console.
2. `POST https://auth-prod.api.wyze.com/api/user/login` receives `Keyid` and
   `Apikey` headers plus an email and a triple-MD5 password.
3. A successful response returns an access token, refresh token, user ID, and MFA
   challenge fields. Access tokens last 2 days; refresh tokens last 30 days.
4. The client should persist and reuse both tokens. It should refresh through
   `POST https://api.wyzecam.com/app/user/refresh_token`, not repeatedly log in.
5. Most account, device, and event operations use `api.wyzecam.com`; some device
   families use separate signed services. There is no single uniform transport.

No real credentials or authenticated probes were used in this research.

## Evidence method and confidence

- **High**: current first-party Wyze documentation or a first-party response
  example published by Wyze.
- **Medium**: behavior implemented by a maintained client and traceable to a
  concrete request/response shape. This is reproducible source evidence, but the
  underlying API remains unsupported.
- **Low**: old traffic reports, behavior represented by only one implementation,
  or an interpretation that could have changed server-side.

Source implementations were pinned rather than cited at moving branch URLs:

- `shauntarves/wyze-sdk` at
  [`1677fd0` (2026-07-23)](https://github.com/shauntarves/wyze-sdk/tree/1677fd0ccdf3b39c71f3465ec560b55798d4bef4)
- `noelportugal/wyze-node` at
  [`d556f1b` (2026-06-19)](https://github.com/noelportugal/wyze-node/tree/d556f1b141af527d79c2916eba199e6209c52cf2)
- `mrlt8/docker-wyze-bridge` at
  [`bf89374` (2024-09-30)](https://github.com/mrlt8/docker-wyze-bridge/tree/bf893749b748f142199c9bce14fac44f8a661d6e)

## Authentication and session lifecycle

### API-key login

**Direct evidence — high confidence.** Wyze documents:

```http
POST /api/user/login
Host: auth-prod.api.wyze.com
Keyid: <personal key ID>
Apikey: <personal API key>
Content-Type: application/json

{"email":"…","password":"md5(md5(md5(password)))"}
```

The published success shape is flat rather than wrapped:

```json
{
  "access_token": "lvtx.…",
  "refresh_token": "lvtx.…",
  "user_id": "…",
  "mfa_options": null,
  "mfa_details": null,
  "sms_session_id": null,
  "email_session_id": null
}
```

Wyze permits only one API key per user at a time; creating another requires
deleting the existing key. The documentation does not state an API-key expiry.
It does state that access and refresh tokens are valid for 2 and 30 days,
respectively. [Wyze, “Creating an API Key”](https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key)

The password transform is a compatibility protocol, not safe password storage:
MD5 is applied three times and the resulting value is still a reusable login
secret. An SDK must never log the password, hash, API key, or returned tokens.

### Refresh

**Direct evidence — high confidence.** Wyze documents:

```http
POST /app/user/refresh_token
Host: api.wyzecam.com
Content-Type: application/json

{
  "app_ver": "wyze_developer_api",
  "app_version": "wyze_developer_api",
  "phone_id": "wyze_developer_api",
  "refresh_token": "…",
  "sc": "wyze_developer_api",
  "sv": "wyze_developer_api",
  "ts": 4070908800000
}
```

The response uses the common application envelope:

```json
{
  "ts": "…",
  "code": "…",
  "msg": "…",
  "data": {
    "access_token": "…",
    "refresh_token": "…"
  }
}
```

Wyze explicitly warns that login is rate-limited and instructs clients to use
refresh instead of repeatedly logging in. The refresh endpoint is also described
as rate-limited, but no numeric quota is published.
[Wyze, “Creating an API Key”](https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key)

Specification consequences:

- Store the rotated refresh token as well as the new access token.
- Serialize refresh per account to avoid concurrent rotation races.
- Re-login only when no valid refresh token remains.
- Back off on HTTP `429`; do not infer a stable quota.
- Redact all credential fields and `Authorization`, `access_token`, `Apikey`, and
  `Keyid` headers from telemetry.

### MFA and challenge handling

**First-party account policy — high confidence.** Wyze says 2FA is enabled by
default for accounts and currently supports email, SMS, and authenticator-app
codes. Third-party sign-in accounts rely on their identity provider instead.
[Wyze, “Two-Factor Authentication”](https://support.wyze.com/hc/en-us/articles/360024402052-Two-Factor-Authentication)
[Wyze Security & Trust](https://www.wyze.com/pages/security-trust)

**Developer-login challenge shape — medium confidence.** The published API-key
success example includes `mfa_options`, `mfa_details`, `sms_session_id`, and
`email_session_id`, but does not document non-null challenge responses.
A maintained implementation handles this state machine:

1. Call `/api/user/login`.
2. If `access_token` is present, authentication is complete.
3. If `mfa_options` contains `TotpVerificationCode`, take the authenticator
   application ID from `mfa_details.totp_apps[0].app_id`, then submit
   `mfa_type`, `verification_id`, and the one-time code to `/user/login`.
4. Otherwise, request an SMS code with
   `POST /user/login/sendSmsCode?mfaPhoneType=Primary&sessionId=…&userId=…`,
   then submit the returned session ID and code to `/user/login`.

Evidence:
[`AuthServiceClient.user_login`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/service/auth_service.py)

Important limitations:

- Email challenge fields are visible in the first-party schema, but the surveyed
  implementation has no email challenge branch. Email MFA over this developer
  login is therefore **unverified**.
- TOTP can be automated by generating a code locally, but storing a TOTP seed
  materially increases credential sensitivity. Prefer an injected one-time code
  or an explicit secret-store integration.
- The maintained flow falls back from “not TOTP” to SMS. A specification should
  instead model challenge types explicitly and reject unknown types safely.
- SSO, social login, OAuth, and passkeys are not represented by the documented
  email/password contract. Do not claim support. A native Wyze password is a
  precondition of this particular flow (inference, medium confidence).

## Common request and response shapes

### Core application transport

**Implementation evidence — medium confidence.** Most methods use
`https://api.wyzecam.com/` and `POST` JSON. The maintained Python client injects:

```json
{
  "access_token": "…",
  "app_name": "com.hualai",
  "app_ver": "com.hualai___<version>",
  "app_version": "<version>",
  "phone_id": "<UUID>",
  "phone_system_type": "2",
  "sc": "<service constant>",
  "sv": "<operation constant>",
  "ts": 0
}
```

Operation-specific fields are merged into that envelope.
[`ApiServiceClient.api_call`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/service/api_service.py)

The access token is commonly in the JSON body or an `access_token` header, not
uniformly in an RFC 6750 `Authorization: Bearer` header. WebRTC signaling is a
documented implementation exception that does use Bearer auth.
[`docker-wyze-bridge api.py`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzecam/api.py)

The core response convention is `{code,msg,ts,data}`. Existing implementations
accept success codes `0` and `1`; error code `2001` is treated as an expired or
invalid access token. Because login and specialized services use other shapes,
the SDK should parse envelopes per transport rather than force one global schema.

### Device discovery

`POST /app/v2/home_page/get_object_list` is the broad account inventory call.
Its `data.device_list` records are discriminated mainly by `product_type` and
`product_model`; common identity/state fields include `mac`, `nickname`,
`firmware_ver`, `timezone_name`, `device_params`, and parent-device identifiers.
Owned and shared devices may both appear.
[`ApiServiceClient.get_object_list`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/service/api_service.py)
[`DeviceParser`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/models/devices/__init__.py)

Unknown device types must be retained as generic records rather than discarded:
Wyze adds models faster than reverse-engineered clients update their parsers.

## Reproducibly represented endpoint inventory

Unless marked “official,” these are internal endpoints represented by current
source implementations and should carry medium confidence.

### Account and generic devices (`api.wyzecam.com`)

- `POST /app/user/refresh_token` — rotate session tokens (**official**)
- `POST /app/user/get_user_info` — account profile
- `POST /app/user/logout` — terminate session
- `POST /app/v2/home_page/get_object_list` — homes/groups/devices
- `POST /app/device/get_device_info` and
  `/app/v2/device/get_device_Info` — device detail
- `POST /app/v2/device/get_property_list` — read device properties
- `POST /app/v2/device_list/get_property_list` — batch property read
- `POST /app/v2/device/set_property` and `set_property_list` — writes
- `POST /app/v2/auto/run_action` and `run_action_list` — commands
- `POST /app/v2/device/timer/get|set|cancel` — delayed actions
- `POST /app/v2/plug/usage_record_list` — plug usage

Request fields for property calls are consistently `device_mac`,
`device_model`, property ID (`pid`), and string property value (`pvalue`).
Action calls use `instance_id`, `provider_key`, `action_key`, and
`action_params`.
[`api_service.py`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/service/api_service.py)

### Events

- `POST /app/v2/device/get_event_list`
- `POST /app/v2/device_event/set_read_state_list`

The list request includes `device_mac_list`, `event_value_list`,
`event_tag_list`, `begin_time`, `end_time`, `event_type`, `order_by`, and
`count`. The maintained client constrains `count` to 1–20 and ordering to 1
(chronological) or 2 (reverse chronological). Treat 20 as an observed client/API
constraint, not a published global quota.

Event records include `event_id`, `device_mac`, `event_ts`, `event_category`,
`event_params`, `event_value`, `file_list`, `tag_list`, and `read_state`.
Represented alarm categories include motion, sound, smoke, carbon monoxide,
sensor trigger, doorbell, scene, and face; represented AI tags include person,
face, vehicle, pet, package, crying, barking, and meowing.
[`events model`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/models/events/__init__.py)

There is no evidenced public REST subscription endpoint. A maintained 2026
implementation describes FCM/APNs as app-bound and recommends polling the event
list, de-duplicating by `event_id`, then optionally marking records read.
This is implementation guidance, not a first-party availability guarantee.
[`wyze-node notifications guide`](https://github.com/noelportugal/wyze-node/blob/d556f1b141af527d79c2916eba199e6209c52cf2/docs/guides/notifications.md)

### Specialized services

These transports reuse the access token but have distinct hosts, signing, request
serialization, and response conventions:

- `wyze-earth-service.wyzecam.com/plugin/earth/*` — IoT properties and
  sub-devices.
- `wyze-sirius-service.wyzecam.com/plugin/sirius/*` — wall-switch/IoT
  properties.
- `wyze-venus-service-vn.wyzecam.com/plugin/venus/*` — robot-vacuum status,
  control, maps, history, and IoT properties.
- `wyze-scale-service.wyzecam.com/plugin/scale/*` and
  `wyze-pluto-service.wyzecam.com/plugin/pluto/*` — scale settings, members,
  goals, and health records.
- `yd-saas-toc.wyzecam.com/openapi/*` — lock, keypad, gateway, lock records,
  remote control, and PIN management.
- `wyze-platform-service.wyzecam.com/app/v2/platform/*` — app variables and
  profile.
- `app-core.cloud.wyze.com/app/v4/device/*` — newer signed device calls.
- `webrtc.api.wyze.com/signaling/device/{mac}` and
  `app.wyzecam.com/app/v4/camera/get-streams` — camera stream negotiation.
- `hms.api.wyze.com` and `wyze-membership-service.wyzecam.com` — Home
  Monitoring state/subscription data.

Evidence:
[`wyze-sdk service clients`](https://github.com/shauntarves/wyze-sdk/tree/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/service)
and
[`wyze-node transport map`](https://github.com/noelportugal/wyze-node/blob/d556f1b141af527d79c2916eba199e6209c52cf2/docs/reference/transports.md).

Signing constants embedded in mobile-derived clients are intentionally not
reproduced here. The specification should isolate each signing strategy behind a
transport interface, keep constants out of logs, and expect server-side rotation.

## Regions

**What is evidenced:**

- The surveyed clients use fixed production hostnames; none selects a device API
  host from an account-region parameter.
- Wyze's current account documentation exposes a Region field and says it cannot
  be changed manually.
  [Wyze App Account & Password](https://support.wyze.com/hc/en-us/articles/360032757851-Wyze-App-Account-Password)
- Wyze says it uses AWS infrastructure.
  [Wyze Security & Trust](https://www.wyze.com/pages/security-trust)

**What is not evidenced:** a complete list of account regions, region-specific
HTTP base URLs, data-residency guarantees, or a supported country matrix for
these APIs. The `-vn` substring in the vacuum hostname is not sufficient evidence
of a selectable geographic region. Model region as opaque account/device
metadata until first-party traffic or schemas demonstrate routing behavior.

## Rate constraints and retry policy

- **High confidence:** login and refresh are rate-limited; no numeric limit is
  published. Prefer refresh and token reuse.
- **Medium confidence:** responses can carry `X-RateLimit-Remaining` and
  `X-RateLimit-Reset-By`. A maintained camera client stops before remaining
  reaches 10, but that is its local safety policy, not the server quota.
  [`RateLimitError`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzecam/api.py)
- **Low/stale confidence:** a 2022 captured `429` showed both headers and a
  shared-IP login limit. It establishes header existence, not today's threshold.
  [docker-wyze-bridge#280](https://github.com/mrlt8/docker-wyze-bridge/issues/280)
- No reproducible numeric limits were found for device, event, or specialized
  service operations.

Use bounded exponential backoff with jitter for `429` and transient `5xx`,
honor a parseable reset header, avoid automatic retries for physical actions
(unlock, garage, device command) unless an idempotency rule is known, and apply
an SDK-side polling budget for events.

## Device coverage

The broadest current typed implementation covers:

- cameras and base stations;
- bulbs (color, white, mesh), light strips, and switches;
- plugs and outdoor plugs;
- contact/entry and motion sensors;
- locks, lock keypads, and gateways;
- thermostats and room sensors;
- scales;
- robot vacuums;
- alarm events.

[`wyze-sdk README`](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/README.md)

A second maintained implementation additionally represents garage controllers
and Home Monitoring, while warning that HMS requires a subscription.
[`wyze-node home devices`](https://github.com/noelportugal/wyze-node/blob/d556f1b141af527d79c2916eba199e6209c52cf2/docs/guides/home-devices.md)

Coverage means “a current source implementation has code for the family,” not
that every retail model, firmware, region, or operation was verified. An SDK
specification should expose generic devices/properties first, add typed adapters
incrementally, preserve unknown fields, and attach provenance/freshness to each
model mapping.

## Recommended SDK boundaries

1. **Auth session** — personal API key login, explicit challenge state, atomic
   token rotation, secret redaction, and no implicit repeated login.
2. **Core app transport** — operation-specific `sc`/`sv`, common body envelope,
   and `{code,msg,data}` parsing.
3. **Signed service transports** — separate implementations for Ex/HMAC, lock,
   cloud-v4, HMS, and stream signaling; do not leak signing details into device
   models.
4. **Generic inventory model** — lossless unknown fields plus optional typed
   device adapters.
5. **Event poller** — explicit cursor/de-duplication policy, configurable budget,
   and no promise of real-time delivery.
6. **Capability/provenance metadata** — source revision, last verification date,
   confidence, region/model limitations, and whether an operation is read-only,
   idempotent, or physically consequential.

## Open verification gaps

- Capture sanitized first-party app traffic for non-null TOTP, SMS, and email
  challenge responses and failed/expired challenge errors.
- Verify whether API-key login now bypasses any challenge modes in practice.
- Record actual token-expiry error bodies and refresh-token rotation semantics.
- Probe unauthenticated service metadata only where safe; authenticated endpoint
  verification requires a user-owned test account and is outside this ticket.
- Establish current event pagination behavior beyond 20 records.
- Establish per-service rate headers and quotas without stress testing.
- Map account Region values to routing behavior and product availability.
- Build a model/firmware fixture corpus from sanitized discovery responses.

Until those gaps are closed, the endpoint inventory is suitable for a cautious,
adapter-based SDK specification, not a claim of an official stable Wyze API.
