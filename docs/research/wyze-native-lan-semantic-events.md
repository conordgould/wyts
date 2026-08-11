# Native Wyze LAN semantic events

Research date: 2026-08-11  
Originating ticket: [wyts#16](https://github.com/conordgould/wyts/issues/16)  
Starting point: [native LAN protocol inventory at `7e4addbf`](https://github.com/conordgould/wyts/blob/7e4addbfb2f38cd6a50afdc8144f528b0999be7a/docs/research/wyze-native-lan-protocols-and-device-coverage.md)

## Question and definitions

Which current stock Wyze devices expose reproducible motion, person, sound,
doorbell, alarm, state-change, battery/accessory, or other semantic events over
a native LAN protocol?

This note uses:

- **native device push** for an unsolicited message emitted by stock device
  firmware to a LAN client;
- **native device poll** for semantic state read directly from stock firmware
  over the LAN, even when returned in response to a client request;
- **cloud** for Wyze REST, AWS IoT, mobile push, or other internet service
  surfaces;
- **bridge-derived** for events synthesized by docker-wyze-bridge, go2rtc,
  Cryze, Home Assistant, or another intermediary;
- **inference** for motion, person, sound, or object classification computed
  from media frames by a third party; and
- **configuration** for detection enablement, sensitivity, zones, tagging,
  tracking, siren control, and similar settings. A setting is not evidence that
  the corresponding detection result is available.

Confidence labels:

- **High** — current pinned source implements the wire behavior and names tested
  models/firmware, or first-party material defines the surface.
- **Medium** — executable source exists but is stale, model coverage is broad
  rather than tested, or a proprietary library remains in the path.
- **Low** — firmware extraction, issue report, or suggestive field name without
  a pinned model-and-firmware reproduction.

## Verdict

**No current, reproducible native Wyze LAN semantic push API was found.** The
maintained native TUTK/IOTC, Gwell/GUTES, and stock RTSP evidence exposes media,
session state, and request/response controls, but no implemented unsolicited
motion, person, sound, smoke/CO, doorbell-ring, package, accessory, or device
state-change subscription.[^1][^2][^3][^4]

There is one reproducible but **legacy-only poll surface**: older TUTK camera
firmware can temporarily start its built-in Boa HTTP server, after which a LAN
client can poll the SD card's `/alarm/` directory and interpret a newly named
JPEG as motion. This is indirect file-arrival detection, not an alarm packet.
It requires an SD card and a live LAN TUTK session, and the maintained
implementation and its documentation say Boa was disabled or removed from
modern firmware.[^5][^6]

TUTK also has a small native polling surface for camera settings and status,
outdoor-camera battery-usage counters, siren state, and an untyped accessory
JSON response. These are command responses, not change notifications. They do
not provide person, sound, ring, or alarm detections, and most lack a current
model-plus-firmware test matrix.[^7][^8]

## Evidence matrix

| Surface | Native push | Native poll | What is actually evidenced | Coverage, freshness, confidence |
|---|---:|---:|---|---|
| TUTK/IOTC `HL` control channel | No semantic push found | Yes, shallow status/configuration | Authentication, media channel control, camera parameter reads, siren state, battery-usage counters, accessory JSON | Current media client tested in 2026; broader controls last maintained 2024. High for absence from maintained implementations; medium for negative protocol claim.[^1][^2][^7] |
| Legacy camera Boa HTTP | No | Yes | Poll `/alarm/` on the camera SD card; a new JPEG filename is mapped to motion | Cam v2/v3 firmware reports from 2022–2023, with mixed reproduction. Not current. Medium for mechanism, low for exact last-good firmware.[^5][^6][^9] |
| Gwell/GUTES | No semantic push found | No semantic poll implemented | Direct LAN H.264 after signaling; current callbacks consume video and leave user-data callbacks as logging stubs | Video Doorbell Pro at a pinned 2026 commit. Medium because proprietary SDK libraries remain.[^3][^10] |
| Stock/legacy RTSP | No | No | RTP media session only; no Wyze event or ONVIF event implementation evidenced | Current stock Cam v3/Pan v3 versions announced in 2026; older special RTSP branch is stale. High for documented media purpose, medium for negative event claim.[^11] |
| Bulb Color/BR30 local HTTP | No | No semantic state response evidenced | Encrypted `set_status` requests and HTTP completion | 2021–2023 firmware evidence only. Medium for commands, high that the implementation has no event listener.[^12] |
| Wyze Sense v1 USB bridge | Yes, but not LAN | N/A | RF sensor state, battery, and signal delivered through a USB HID dongle | Maintained implementation, but explicitly outside native LAN scope.[^13] |
| Sense Hub v2 and remaining catalog | None found | None found | Public clients use Wyze backend services; no reproducible stock LAN event protocol | Unknown, not proof of impossibility. Low-to-medium negative evidence.[^14] |

## 1. TUTK/IOTC cameras

### Current clients expose media and matched responses

The strongest current native implementation is go2rtc at
[`c245815e`](https://github.com/AlexxIT/go2rtc/commit/c245815e75e2a5fd60b4290f12bfc04e55a984d3)
(2026-07-13). Its Wyze client defines only authentication (`10000`–`10003`),
media-channel control (`10010`/`10011`), and resolution controls
(`10052`/`10053`, `10056`/`10057`). `ReadPacket` receives AV media frames.
Control requests use `WriteAndWaitIOCtrl` with a matcher for the expected
response code; no semantic event decoder or subscription is present.[^1]

The broader docker-wyze-bridge implementation at
[`bf893749`](https://github.com/mrlt8/docker-wyze-bridge/commit/bf893749b748f142199c9bce14fac44f8a661d6e)
(2024-09-30, still its default-branch head on the research date) continuously
calls `avRecvIOCtrl`, decodes every `HL` header, and routes the payload to a
queue keyed by command code. Consumers create a future by sending a command and
waiting on that command's expected response queue. The listener is technically
capable of observing an unknown unsolicited code, but the maintained source
contains no subscription, handler, or tested command code for a Wyze semantic
event. A generic receive primitive is not evidence that cameras emit semantic
events.[^2]

Current direct-client tests cover Cam v4 `4.52.9.4188` and `4.52.9.5332`,
Cam v3 `4.36.14.3497`, Cam v2 `4.9.9.3006`, and Video Doorbell v2
`4.51.3.4992`. None gains a semantic event API in the implementation.[^15]

### Detection and alarm names are mostly configuration

The older command catalog contains:

- `K10200GetMotionAlarm` — returns whether motion alarms are enabled (and parses
  but discards a sensitivity byte);
- `K10202SetMotionAlarm` and `K10206SetMotionAlarm` — configure enablement;
- `K10290`/`K10292` — get/set motion tagging, the green box overlay;
- `K11020`/`K11022` — get/set pan-camera motion tracking; and
- `K10630`/`K10632` — set/get the camera siren and alarm-light actuator state.

These names do not report a detected motion, tracked person, recognized sound,
or triggered alarm. The bridge documentation separately labels its `motion`
topic as requiring `MOTION_API`, while `motion_detection`, `motion_tagging`,
`motion_tracking`, and `alarm` are controls/status.[^7][^16]

`K10020` can poll a numbered parameter map. Reverse engineering assigns names
such as `MASwitch`, `AASwitch`, `pir_alarm_switch`, `floodPIRDetection`, and
`garageDoorState` to some indices. The first group is configuration. The latter
names are interesting research leads, but no pinned source demonstrates a
changing detection/door state for a named model and firmware, and indices above
the common range vary by firmware. They remain **low-confidence candidates**,
not supported event capabilities.[^17]

### Native semantic/status polls that do exist

The reproducible pollable subset is narrow:

- `K10020` returns camera parameters, including settings and operational
  details such as SD-card presence. It is broad across the TUTK model database
  but firmware-dependent.
- `K10632` returns current siren/alarm-flash actuator state.
- `K10448` returns JSON battery-use counters labelled `last_charge`,
  `live_streaming`, `events_uploaded`, `events_filtered`, and `sd_recordings`.
  The command matrix assigns `10448/10449` only to `WVOD1` and `WVODB1` at
  protocol version 28. The event counts are cumulative usage telemetry, not
  event records or a live battery percentage.
- `K10720` parses arbitrary accessory JSON, but the pinned model command matrix
  does not assign it to a model or firmware. Treat it as low-confidence until a
  fixture is captured.

These surfaces can support occasional reconciliation polling. They cannot
support a generic event bus, and polling a sleeping Outdoor Cam merely to
inspect counters can materially increase battery use.[^7][^8][^18]

### Legacy Boa motion polling

On firmware that still contains Boa, the sequence is:

1. Establish a LAN-mode TUTK session and confirm an SD card in `cameraInfo`.
2. Send `K10148StartBoa` when TCP port 80 is closed.
3. Poll `http://DEVICE_IP/cgi-bin/hello.cgi?name=/alarm/`.
4. Select the newest dated directory and JPEG.
5. Fetch `/SDPath/alarm/DATE/FILE.jpg`.
6. Compare the filename with the previous poll; a new filename becomes the
   bridge's MQTT/webhook `motion` event.

The event is therefore **bridge-derived from a native file poll**. It has no
person/sound/ring subtype, can miss or coalesce activity according to recording
behavior and polling interval, and is available to any LAN peer while Boa is
running because the implementation uses no HTTP authentication.[^5][^6]

The supported-command database lists `K10148/K10149` for protocol 18 on many
TUTK models, but that catalog is a capability guess and does not establish that
modern firmware still contains the server. Reports place removal around March
2022. Cam v3 `4.36.8.26` and Cam v2 `4.9.8.1002` were proposed as late versions,
but the Cam v3 report includes a failed reproduction. Record both exact
versions as **low-confidence historical bounds**, not recommended or current
targets.[^9]

## 2. Gwell/GUTES cameras

Cryze at
[`64210b5b`](https://github.com/carTloyal123/cryze/commit/64210b5bb180a218a279f48ab3b0233ac6198e02)
(2026-05-24) provides current Video Doorbell Pro evidence. Its implemented
GUTES frame types cover discovery, certification, relay/session setup, and
`MTP_DATA`; the architecture states that the deliverable carries direct-LAN
H.264 after signaling.[^3]

The SDK callback layer implements video decoding/output. Audio is empty;
AV-header and user-data callbacks only log their first calls; generic callback
slots log opaque arguments. Neither the bridge nor relay maps any payload to
doorbell press, motion, person, sound, battery, or accessory semantics. The
presence of a callback called `recv_user_data` is only a future reverse-
engineering seam.[^10]

Cryze-created RTSP, WebRTC, and HLS endpoints are bridge outputs. Its fully
offline mode also intercepts and replaces the device's expected Mars signaling
service. Neither is a native event surface.

## 3. RTSP and media-analysis boundaries

Wyze's 2026 stock RTSP announcement covers Cam v3 firmware `4.36.16.5654` and
Cam Pan v3 `4.50.16.5654`. The first-party description is a local media
integration; no ONVIF profile, metadata track, or event service is specified.
The older special RTSP branch for Cam v2, Cam v3, and original Cam Pan is
delisted and no longer developed alongside stock firmware.[^11]

Motion or person entities produced by Frigate, Scrypted, go2rtc filters, an NVR,
or custom H.264 analysis are **video-analysis inference**. They may be fully
local and useful, but they do not show that Wyze firmware emitted the semantic
event. The same applies to a bridge that republishes an inferred result over
MQTT, REST, WebSocket, or HomeKit.

## 4. Cloud and bridge-derived surfaces

docker-wyze-bridge's current-looking `motion` MQTT/REST/webhook feature is not a
LAN camera event. `WyzeEvents` periodically invokes `self.api.get_events`,
deduplicates `event_id`, and maps a recent cloud event to local bridge state.
Its documentation explicitly says it uses the Wyze Web API and does not require
an active camera connection.[^19]

The boundary is independently clear in the maintained wyze-sdk at
[`1677fd0c`](https://github.com/shauntarves/wyze-sdk/commit/1677fd0ccdf3b39c71f3465ec560b55798d4bef4)
(2026-07-23). Motion, sound, smoke, and CO helpers all call
`https://api.wyzecam.com/app/v2/device/get_event_list` with account tokens,
device MACs, time bounds, and event-value filters. That is cloud event-feed
polling, not device LAN polling or push.[^20]

Likewise:

- a local MQTT topic emitted by docker-wyze-bridge is a bridge API;
- Wyze mobile FCM/APNs or AWS IoT messages are cloud push;
- `run_action`, property endpoints, and notification toggles are cloud
  commands;
- a fetched thumbnail or clip is a cloud event artifact; and
- a ring/motion event exposed by Home Assistant is not native unless its source
  can be traced to a device-LAN packet rather than one of the above.

## 5. Other device families

No new reproducible native LAN semantic surface was found for plugs, white
bulbs, light strips, switches, locks/keypads, thermostats/room sensors,
vacuums, scales, sprinkler, garage controller, air purifier, or Sense Hub v2.
Their reverse-engineered integrations use Wyze backend services. This is an
evidence gap, not proof that every firmware image lacks a local listener.[^14]

Wyze Sense v1 and v2 sensors can produce local motion/contact/leak/climate,
battery, and signal events when paired to a Wyze Sense **USB** bridge (including
unsupported hub-firmware experiments). That is RF-to-USB HID, not LAN, and
should remain a separate adapter family.[^13]

## Consequences for a LAN adapter

1. Advertise `semanticPush: false` for all currently evidenced native Wyze LAN
   protocol families.
2. Model TUTK status reads as explicit, capability-probed polls, not events.
   Keep settings (`motionDetectionEnabled`) separate from observations
   (`motionDetected`).
3. Do not target Boa for a current adapter. If retained as a legacy experiment,
   gate it by exact model/firmware, LAN mode, SD-card presence, and explicit
   opt-in; label output `legacy-file-poll-motion`.
4. Treat cloud feed events, bridge MQTT, and media inference as separate event
   providers with provenance attached to every observation.
5. Do not wake battery cameras for routine semantic polling. `K10448` usage
   counters are insufficient benefit and do not include live event records.
6. Preserve an unknown-IOCTRL diagnostic path with redacted synthetic fixtures.
   A future packet capture could falsify this negative finding, especially for
   doorbell button presses or newer parameter IDs, without changing the public
   event model prematurely.

## Highest-value follow-up experiments

These require owned test hardware but no repository credentials:

1. On the five firmware-pinned go2rtc models, record only `HL` command IDs and
   payload lengths while triggering motion, sound, siren, and a doorbell press.
   Compare idle and triggered sessions; redact all auth payloads and identifiers.
2. Probe `K10020` indices `102`–`132` on a garage-controller/floodlight model
   before and after a physical state change. Publish only synthetic normalized
   fixtures.
3. Instrument Cryze's `recv_user_data`, AV-header, and opaque callback slots on
   Video Doorbell Pro during a button press. Do not infer semantics from a
   callback name; require repeatable payload changes.
4. Confirm Boa's last working model/firmware only in an isolated lab. Do not
   recommend downgrade firmware as a production integration path.

## Sources

[^1]: AlexxIT/go2rtc, [native Wyze client at `c245815e`](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/pkg/wyze/client.go), 2026-07-13.
[^2]: mrlt8/docker-wyze-bridge, [`TutkIOCtrlMux` receive-and-response routing at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzecam/tutk/tutk_ioctl_mux.py), 2024-09-30.
[^3]: carTloyal123/cryze, [GUTES architecture at `64210b5b`](https://github.com/carTloyal123/cryze/blob/64210b5bb180a218a279f48ab3b0233ac6198e02/docs/architecture.md), 2026-05-24.
[^4]: Wyze, [“Wyze Firmware Updates - 2/2/2026”](https://forums.wyze.com/t/wyze-firmware-updates-2-2-2026/340669/1), 2026-02-02; Wyze Support, [legacy RTSP firmware scope](https://support.wyze.com/hc/en-us/articles/360026245231-Wyze-Cam-RTSP), retrieved 2026-08-11.
[^5]: mrlt8/docker-wyze-bridge, [Boa polling implementation at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzebridge/wyze_control.py), especially `pull_last_image`, `boa_control`, and `motion_alarm`, 2024-09-30.
[^6]: mrlt8/docker-wyze-bridge wiki, [Boa HTTP Server](https://github.com/mrlt8/docker-wyze-bridge/wiki/Boa-HTTP-Server), wiki head `69638437268fc3c86f54fcd111e5eb0b537d1c56`, retrieved 2026-08-11.
[^7]: mrlt8/docker-wyze-bridge, [TUTK command implementations at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzecam/tutk/tutk_protocol.py), 2024-09-30.
[^8]: mrlt8/docker-wyze-bridge, [model/protocol command matrix at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzecam/tutk/device_config.json), 2024-09-30.
[^9]: mrlt8/docker-wyze-bridge issue [#478, “BOA Server not starting”](https://github.com/mrlt8/docker-wyze-bridge/issues/478), firmware reports from 2022-06 through 2023-01; issue [#672](https://github.com/mrlt8/docker-wyze-bridge/issues/672), removal timeline report, 2023-01.
[^10]: carTloyal123/cryze, [SDK callbacks at `64210b5b`](https://github.com/carTloyal123/cryze/blob/64210b5bb180a218a279f48ab3b0233ac6198e02/src/bridge/callbacks.cpp) and [AV-link setup](https://github.com/carTloyal123/cryze/blob/64210b5bb180a218a279f48ab3b0233ac6198e02/src/bridge/main.cpp), 2026-05-24.
[^11]: Wyze, [2026 production RTSP announcement](https://forums.wyze.com/t/wyze-firmware-updates-2-2-2026/340669/1), 2026-02-02; Wyze Support, [legacy RTSP article](https://support.wyze.com/hc/en-us/articles/360026245231-Wyze-Cam-RTSP), retrieved 2026-08-11.
[^12]: dgmltn/wyze-python, [Bulb Color/BR30 local HTTP implementation at `e995c536`](https://github.com/dgmltn/wyze-python/blob/e995c536de4c6926fdc75252acbed8444704cf8e/app.py), 2023-05-29.
[^13]: raetha/wyzesense2mqtt, [USB bridge protocol and supported sensor events](https://github.com/raetha/wyzesense2mqtt), retrieved 2026-08-11.
[^14]: conordgould/wyts, [negative catalog inventory at `7e4addbf`](https://github.com/conordgould/wyts/blob/7e4addbfb2f38cd6a50afdc8144f528b0999be7a/docs/research/wyze-native-lan-protocols-and-device-coverage.md#5-boundaries-and-negative-inventory), 2026-08-11.
[^15]: AlexxIT/go2rtc, [tested Wyze models and firmware at `c245815e`](https://github.com/AlexxIT/go2rtc/blob/c245815e75e2a5fd60b4290f12bfc04e55a984d3/internal/wyze/README.md), 2026-07-13.
[^16]: mrlt8/docker-wyze-bridge wiki, [Camera Commands](https://github.com/mrlt8/docker-wyze-bridge/wiki/Camera-Commands) and [Camera Motion](https://github.com/mrlt8/docker-wyze-bridge/wiki/Camera-Motion), retrieved 2026-08-11.
[^17]: mrlt8/docker-wyze-bridge issue [#825, extracted `K10020` parameter names](https://github.com/mrlt8/docker-wyze-bridge/issues/825), 2023-05-03.
[^18]: mrlt8/docker-wyze-bridge issue [#264, Outdoor Cam wake/stream battery behavior](https://github.com/mrlt8/docker-wyze-bridge/issues/264), 2022-02 through 2022-06.
[^19]: mrlt8/docker-wyze-bridge, [cloud event polling at `bf893749`](https://github.com/mrlt8/docker-wyze-bridge/blob/bf893749b748f142199c9bce14fac44f8a661d6e/app/wyzebridge/wyze_events.py), 2024-09-30.
[^20]: shauntarves/wyze-sdk, [event client](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/api/events.py) and [`api.wyzecam.com` event-feed implementation](https://github.com/shauntarves/wyze-sdk/blob/1677fd0ccdf3b39c71f3465ec560b55798d4bef4/wyze_sdk/service/api_service.py), 2026-07-23.
