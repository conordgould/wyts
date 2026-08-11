# Native Wyze LAN protocols and device coverage

Research date: 2026-08-11
Originating ticket: [wyts#3](https://github.com/conordgould/wyts/issues/3)

## Question and scope

What native LAN transports, discovery mechanisms, handshakes, commands, events,
schemas, security properties, and device generations are reproducibly evidenced
for Wyze devices today?

“Native” here means a protocol spoken by stock Wyze device firmware. A bridge's
RTSP, WebRTC, MQTT, REST, or WebSocket output is not counted as native merely
because the bridge exposes it locally. Custom firmware and the Wyze Sense USB
dongle are recorded as boundaries, not LAN protocols.

Confidence labels:

- **High** — current source encodes the wire behavior and names tested hardware
  or firmware; ideally corroborated by another implementation or first-party
  material.
- **Medium** — source encodes the behavior, but evidence is older, coverage is
  asserted rather than tested, or a proprietary binary remains in the path.
- **Low** — issue/forum report or inference without a current independent
  implementation.

## Findings at a glance

1. **TUTK/IOTC is the best-evidenced native camera LAN family.** A current,
   source-level implementation connects directly to a camera IP over UDP,
   establishes an IOTC session protected by DTLS, authenticates with Wyze's
   `HL` challenge-response protocol, and transports video, audio, intercom, and
   a small set of controls. Initial account inventory still obtains the camera
   IP, P2P UID, ENR secret, MAC, model, and DTLS flag from Wyze cloud APIs.[^1][^2]
2. **Gwell/GUTES is a second, incompatible camera family.** A maintained 2026
   implementation evidences direct-LAN UDP H.264 for Video Doorbell Pro, with
   GUTES discovery/signaling, certification, and session-key stages. Its normal
   mode still contacts a “Mars” signaling server; fully offline operation
   intercepts and replaces that traffic and still requires previously acquired
   account/device material.[^3]
3. **Wyze Bulb Color and BR30 have an evidenced local HTTP command path.** The
   last reproducible implementation is from 2023: HTTP port 88, JSON
   `/device_request`, and an AES-CBC-encrypted `characteristics` value keyed by
   the bulb ENR. It needs cloud-derived inventory/key material and has no
   evidenced local event stream. Treat this as stale, model-specific evidence,
   not a general Wyze lighting protocol.[^4]
4. **Stock RTSP is now directly evidenced for Cam v3 and Cam Pan v3.** Wyze's
   February 2026 production announcement names firmware `4.36.16.5654` and
   `4.50.16.5654`, respectively.[^5] The older special RTSP branch for Cam v2,
   Cam v3, and original Cam Pan remains a separate, delisted/unsupported
   firmware lineage.[^6]
5. **No reproducible native LAN API was found for the rest of the catalog.**
   Cloud wrappers for plugs, white bulbs, light strips, switches, locks,
   thermostats, vacuums, scales, and Sense v2 do not establish LAN support.
   Matter is not currently an evidenced Wyze transport. Absence of public
   evidence is not proof that firmware has no local protocol.

## 1. TUTK/IOTC cameras

### Evidence and freshness

The strongest current evidence is go2rtc at commit
[`c245815e`](https://github.com/AlexxIT/go2rtc/commit/c245815e75e2a5fd60b4290f12bfc04e55a984d3)
(2026-07-13). It is a native Go implementation rather than a wrapper around the
vendor SDK. Its Wyze documentation states that streaming is direct to the
camera's local IP after one cloud inventory load, and its source implements the
IOTC, DTLS, AV, `HL`, media, and backchannel layers.[^1][^2]

docker-wyze-bridge at
[`bf893749`](https://github.com/mrlt8/docker-wyze-bridge/commit/bf893749b748f142199c9bce14fac44f8a661d6e)
(2024-09-30) is older but broader. It wraps the ThroughTek library and contains
the most extensive executable catalog of Wyze `HL` controls and legacy
authentication variants.[^7] Its own FAQ is explicit that stream traffic can
remain local while startup, long-term offline operation, and some commands
still depend on cloud services.[^8]

### Transport and discovery

- **Network/session:** UDP carrying ThroughTek IOTC/Kalay session traffic. In
  LAN mode the peer is the camera's LAN address; ThroughTek P2P and cloud relay
  are alternative connection modes in SDK-based clients, not distinct Wyze
  application protocols.[^8]
- **Current discovery/bootstrap:** go2rtc does not perform unauthenticated LAN
  enumeration. It calls Wyze's account API and reads `ip`, `p2p_id`, `enr`,
  `mac`, `product_model`, and `dtls`; it skips camera records with no IP. It then
  constructs a direct-IP URI from those fields.[^1][^2]
- **Implication:** “local streaming” does not mean “zero-cloud enrollment.”
  A client can reuse cached bootstrap fields for later local sessions, but ENR
  and UID are credentials, not discoverable public metadata.
- **Port:** current direct clients permit the IOTC negotiation to select a UDP
  port; the observed remote port is therefore not a stable application port
  that should be used as a discovery contract.[^2]

### Layered handshake

The current DTLS path is:

1. Derive an IOTC AuthKey from `SHA-256(ENR || uppercase(MAC))`, encode the first
   six digest bytes with a modified Base64 alphabet, and derive the DTLS PSK
   from `SHA-256(ENR)`.[^9]
2. Establish the IOTC session and DTLS 1.2. The independently implemented custom
   suite is ECDHE-PSK with ChaCha20-Poly1305 and SHA-256.[^10]
3. Complete the TUTK AV client login.
4. Send `K10000` in an `HL` frame, optionally advertising acceptable audio
   encoders. Receive `K10001` with a status byte and 16-byte challenge.
5. Produce the response with XXTEA. Status selects the default key, the first
   16 ENR bytes, or a two-stage 32-byte ENR transform. Send `K10002` with the
   16-byte response, a random four-byte session ID, and requested media flags.
6. Receive `K10003`, whose payload may contain JSON `connectionRes` and
   `cameraInfo`, then open media channels.[^2]

The older SDK-backed implementation also supports a `K10008`/`K10009` auth
variant carrying `phone_id` and `open_user_id`; therefore the application auth
variant is firmware/generation dependent.[^7]

### Framing and schemas

- Wyze command frames begin with `HL`, use a 16-byte header, carry a protocol
  version, little-endian command ID and payload length, then a command-specific
  payload.[^2][^7]
- Payloads are not governed by one schema. They include packed integers/bytes,
  JSON auth and camera-information objects, and indexed parameter maps.
- Media uses separate video, audio, return-audio, and reliable-data channels.
  Current code recognizes H.264/H.265 video and AAC, G.711 μ-law/A-law, PCM,
  and Opus audio.[^1][^2]
- `K10020` demonstrates schema instability: it requests numbered camera
  parameters and returns JSON, but IDs above the common low range differ across
  firmware. Consumers should preserve unknown fields and bind interpretations
  to model plus firmware, rather than generate one global typed schema.[^11]

### Reproducibly encoded commands

Current go2rtc deliberately implements the streaming subset:

- `10000`–`10003`: authentication;
- `10010`/`10011`: enable video, audio, or return-audio channels;
- `10052`/`10053`: doorbell/outdoor-style resolution selection;
- `10056`/`10057`: general resolution and bitrate selection;
- AV frame receive and two-way audio send.[^2]

The older, broader docker-wyze-bridge source additionally encodes:

- camera information/parameter reads (`10020`);
- status light, night vision, IR LED, image flip, bitrate/FPS, camera time,
  OSD timestamp/logo, and still-photo controls;
- motion-alarm settings, motion tagging, and pan-camera motion tracking;
- pan/tilt position, relative movement, cruise points, and pan scan;
- battery/accessory, integrated floodlight/white-light, alarm-flash, and
  model-dependent native RTSP controls.[^7][^11]

Not every command works on every model or firmware. In particular,
docker-wyze-bridge identifies camera **power/privacy** as a Wyze cloud
`run_action`, not a TUTK LAN command.[^11]

### Events

The reproducible local push surface is media: encoded audio/video frames and
request responses. The surveyed native clients do not expose a general
unsolicited TUTK event subscription for motion, person, sound, doorbell, or
cloud clip events. Motion-related `K` commands configure or read detection
settings; they do not establish an event stream. docker-wyze-bridge's public
“motion” state requires a separate motion API/BOA path, while power and
notifications are cloud-backed.[^11]

Therefore a design may confidently treat live frames as local events, but
should mark semantic detections and notification events as a protocol gap
unless separately evidenced per model/firmware.

### Security properties

- In the current implementation, DTLS provides authenticated encryption and
  forward secrecy at the transport layer through ECDHE-PSK and
  ChaCha20-Poly1305. ENR is both bootstrap secret material and the root of the
  AuthKey/PSK derivations; a URI or log containing ENR is credential exposure.[^9][^10]
- The inner `HL` XXTEA challenge is application authentication, not evidence
  that legacy non-DTLS media has modern confidentiality or integrity.
- CISA's 2021 ThroughTek advisories cover old SDKs, `nossl`, missing AuthKey,
  missing DTLS, P2PTunnel, and RDT configurations. They document cleartext and
  access-control risks and recommend AuthKey plus DTLS.[^12][^13] These are
  **platform-level conditions**, not proof that every listed Wyze firmware was
  vulnerable.
- Operationally, keep cameras isolated, avoid exposing TUTK or bridge ports to
  the internet, cache bootstrap secrets only in protected storage, and redact
  generated connection URIs.

### Device and generation coverage

**High confidence, model-and-firmware tested in the current native client:**[^1]

- Cam v4 (`HL_CAM4`): `4.52.9.4188` (TransCode) and `4.52.9.5332`
  (HMAC-SHA1), H.264/AAC.
- Cam v3 (`WYZE_CAKP2JFUS`): `4.36.14.3497`, H.264/PCM.
- Cam v2 (`WYZEC1-JZ`): `4.9.9.3006`, H.264/PCMU.
- Video Doorbell v2 (`HL_DB2`): `4.51.3.4992`, H.264/PCM.

**Medium confidence, identified as TUTK and supported by the 2024 SDK-backed
implementation, but not pinned to a current tested firmware in the newer
client:**[^1][^8]

- Cam v1, Cam v3 Pro;
- Cam Pan v1/v2/v3 and Pan Pro;
- Cam Outdoor v1/v2;
- original Floodlight and Floodlight v2;
- original Video Doorbell.

**Not TUTK in current evidence:** Cam Pan v4, Cam OG, OG Telephoto, and OG
(2025) are identified as Gwell-family devices. Floodlight Pro, Doorbell Pro,
Battery Cam Pro, Battery Video Doorbell, Duo Cam models, Solar Cam Pan, Window
Cam, and Bulb Cam remain unknown or unsupported in the current TUTK matrix.[^1]

## 2. Gwell/GUTES cameras

### Evidence and transport

Cryze commit
[`64210b5b`](https://github.com/carTloyal123/cryze/commit/64210b5bb180a218a279f48ab3b0233ac6198e02)
(2026-05-24) is maintained source plus extracted proprietary SDK libraries. Its
current deliverable is explicitly a Video Doorbell Pro bridge.[^3]

GUTES is UDP with a 28-byte little-endian frame header:

- protocol byte (`0x7f` relay, `0x7e` session, `0x70` broadcast);
- type, frame length, encrypted terminal ID, sequence number, check value, and
  option flags;
- `DETECT` for server discovery/RTT, `CERTIFY` for session key exchange,
  `LIST` for relay lists, `CALLING` for session initiation, `MTP_RES_RESP` for
  NAT/direct-peer information, and `MTP_DATA` for video.[^3]

The normal flow contacts a Mars server for about 6 KB of signaling per session,
then carries video directly over LAN UDP. The offline mode replaces Mars
locally and redirects the device's expected DNS/UDP path with network rules.
That is a local replacement of a native cloud dependency, not a naturally
cloud-free pairing flow.[^3]

### Security and schema

Cryze documents RC5-based terminal-ID protection with a static
`www.gwell.cc` key, per-frame encryption derived from header bytes, and a
32-byte session value recovered during `CERTIFY` using a key slice from the
Mars access token.[^3] This is direct implementation evidence, but it is not a
formal security analysis. Static shared material and proprietary token-derived
crypto should not be described as equivalent to DTLS.

The implementation uses Wyze account/API bootstrap and extracts proprietary
libraries from the Wyze APK. Its native input is GUTES; the RTSP/WebRTC/HLS
endpoints served by go2rtc are bridge APIs.

### Coverage and gaps

- **Medium confidence:** Video Doorbell Pro, direct LAN H.264 after signaling;
  current README and architecture are specific to this model.[^3]
- **Low-to-medium confidence:** Cam OG and other Gwell models have historical
  project reports, while current go2rtc labels Pan v4 and the OG family as
  Gwell. The current Cryze deliverable does not provide the same pinned,
  source-level coverage matrix for them.[^1]
- Commands beyond stream setup, two-way audio, semantic events, firmware
  variation, and model-general schemas remain gaps.

## 3. Wyze Bulb Color / BR30 local HTTP

The clearest executable record is `dgmltn/wyze-python` commit
[`e995c536`](https://github.com/dgmltn/wyze-python/commit/e995c536de4c6926fdc75252acbed8444704cf8e)
(2023-05-29), corroborated by reverse-engineering reports from 2021.[^4][^14]

### Wire behavior

- **Discovery/bootstrap:** use a Wyze cloud SDK to enumerate bulbs and obtain
  MAC, reported IP, model, and ENR. Reports note that the cloud-reported IP can
  be wrong, requiring ordinary router/DHCP lookup; no bulb-native discovery
  exchange is implemented.[^4][^14]
- **Transport:** HTTP POST to `http://<bulb-ip>:88/device_request`.
- **Outer schema:** `request: "set_status"`, `isSendQueue: 0`, and Base64 text
  in `characteristics`.
- **Inner schema:** compact JSON containing bulb MAC, index, millisecond
  timestamp, and a `plist` of property IDs and string values.
- **Commands:** `P3` power, `P1501` brightness, `P1502` color temperature, and
  `P1507` RGB hex.[^4]
- **Crypto:** PKCS#7-padded AES-CBC; ENR is used as both key and IV; ciphertext
  is Base64 encoded.[^4]
- **Events/responses:** no local subscription, state event, or response schema
  beyond HTTP completion is implemented.

Using one long-lived value as both AES key and IV, without an evidenced MAC,
does not provide modern authenticated encryption. The request also travels over
plain HTTP. ENR must be treated as a secret.

Coverage reports conflict slightly over BR30 during experimentation, but the
final report says Color and BR30 worked while white bulbs and plugs had no
compatible open port.[^14] Confidence is **medium for Color/BR30 on the tested
2021–2023 firmware**, and **low for current firmware** due to source age and no
maintained compatibility matrix.

## 4. Native RTSP

Two first-party histories must be separated:

- **Current stock firmware:** Wyze announced production RTSP integration on
  2026-02-02 for Cam v3 firmware `4.36.16.5654` and Cam Pan v3 firmware
  `4.50.16.5654`, enabled through app 3.9 or later.[^5] This is **high-confidence
  first-party coverage**, though endpoint authentication and SDP/media details
  were not independently inspected in this research.
- **Legacy special firmware:** Wyze's support article describes separate RTSP
  firmware for Cam v2, Cam v3, and original Cam Pan, states that files were
  removed while Wyze assessed the path forward, and says the branch was not
  maintained alongside stock firmware.[^6] This is historical native-device
  RTSP, but it should not be treated as a current secure installation path.

An RTSP endpoint generated by docker-wyze-bridge, Cryze, go2rtc, or custom
firmware is a third-party bridge API and must not be attributed to stock camera
firmware.

## 5. Boundaries and negative inventory

- **Wyze Sense v1:** local implementations speak USB HID to the Wyze Sense
  bridge and receive RF sensor events. This is useful cloud-free device
  evidence, but it is USB/RF, not native LAN.[^15]
- **Custom firmware:** wz_mini_hacks, Thingino, and similar projects can add
  RTSP/MQTT/offline behavior. They do not evidence stock Wyze LAN protocols.
- **Cloud wrappers:** repositories that call `api.wyzecam.com`, AWS IoT, or
  reverse-engineered mobile REST endpoints can cover many Wyze device classes
  while providing no device-LAN transport evidence.
- **Matter:** no shipping Wyze Matter endpoint or bridge was found. Wyze forum
  staff described evaluation rather than an announced product after Matter 1.5;
  this is not protocol coverage.[^16]
- **No native LAN implementation found:** plugs, plug outdoor, white bulb,
  light strips, switches, locks/keypads, thermostats/room sensors, robot
  vacuums, scales, sprinkler, garage controller, air purifier, and Sense v2
  hub. Record these as **unknown/no public reproducible evidence**, not
  “confirmed cloud-only.”

## 6. Consequences for a Wyze LAN adapter

1. Model protocol families explicitly: `tutk-hl`, `gutes`, `rtsp`, and
   `bulb-http-v1`; do not hide them behind one assumed wire schema.
2. Separate **cloud bootstrap** from **LAN session** capabilities. Cache only
   the minimum fields, encrypt them at rest, and never serialize ENR-bearing
   URIs into routine logs or diagnostics.
3. Key schemas by protocol, model, and firmware. Preserve raw/unknown parameter
   fields because command IDs and parameter meanings vary.
4. Advertise capabilities from observed handshakes and tested model data, not
   product-family names. “Camera” does not imply TUTK, intercom, events, or RTSP.
5. Treat semantic events as a distinct research ticket. None of the current
   native transports provides enough evidence for a general local detection
   event API.
6. For reproducibility, future packet captures should use synthetic/redacted
   fixture identifiers and locally generated test keys; do not collect user
   credentials, ENRs, access tokens, or real UIDs in repository assets.

## Sources

[^1]: AlexxIT/go2rtc, [Wyze integration documentation at `c245815e`](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/internal/wyze/README.md), 2026-07-13.
[^2]: AlexxIT/go2rtc, [native Wyze client at `c245815e`](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/pkg/wyze/client.go) and [cloud bootstrap source](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/pkg/wyze/cloud.go), 2026-07-13.
[^3]: carTloyal123/cryze, [architecture](https://github.com/carTloyal123/cryze/blob/64210b5bb180a218a279f48ab3b0233ac6198e02/docs/architecture.md) and [README](https://github.com/carTloyal123/cryze/blob/64210b5bb180a218a279f48ab3b0233ac6198e02/README.md), 2026-05-24.
[^4]: dgmltn/wyze-python, [`app.py` at `e995c536`](https://github.com/dgmltn/wyze-python/blob/e995c536de4c6926fdc75252acbed8444704cf8e/app.py), 2023-05-29.
[^5]: Wyze, [“Wyze Firmware Updates - 2/2/2026”](https://forums.wyze.com/t/wyze-firmware-updates-2-2-2026/340669/1), posted by WyzeJasonJ, 2026-02-02.
[^6]: Wyze Support, [“Wyze Cam RTSP”](https://support.wyze.com/hc/en-us/articles/360026245231-Wyze-Cam-RTSP), retrieved 2026-08-11.
[^7]: mrlt8/docker-wyze-bridge, [`tutk_protocol.py` at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzecam/tutk/tutk_protocol.py), 2024-09-30.
[^8]: mrlt8/docker-wyze-bridge, [README and support matrix at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/README.md), 2024-09-30; [network connection modes](https://github.com/mrlt8/docker-wyze-bridge/wiki/Network-Connection-Modes), 2023-03-09.
[^9]: AlexxIT/go2rtc, [TUTK DTLS key derivation at `c245815e`](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/pkg/tutk/dtls/auth.go), 2026-07-13.
[^10]: AlexxIT/go2rtc, [custom DTLS cipher suite at `c245815e`](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/pkg/tutk/dtls/cipher.go), 2026-07-13.
[^11]: mrlt8/docker-wyze-bridge, [camera command mapping at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzebridge/wyze_commands.py), 2024-09-30; [command behavior and cloud-backed exceptions](https://github.com/mrlt8/docker-wyze-bridge/wiki/Camera-Commands).
[^12]: CISA, [ICSA-21-229-01: ThroughTek Kalay P2P SDK](https://www.cisa.gov/news-events/ics-advisories/icsa-21-229-01), 2021-08-17.
[^13]: CISA, [ICSA-21-166-01: ThroughTek P2P SDK](https://www.cisa.gov/news-events/ics-advisories/icsa-21-166-01), 2021-06-15.
[^14]: Wyze Forum, [“Wyze Local API - Encoding Changes”](https://forums.wyze.com/t/wyze-local-api-encoding-changes/206479), 2021-11.
[^15]: raetha/wyzesense2mqtt, [README](https://github.com/raetha/wyzesense2mqtt), source last pushed 2026-07-29.
[^16]: Wyze Forum, [“Support Matter protocol” staff update](https://forums.wyze.com/t/support-matter-protocol/186879/121), retrieved 2026-08-11.
