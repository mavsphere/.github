# MavSphere

**Shared remote control of real vehicles — live video, interlocked authority, browser-based.**

MavSphere is a platform for shared remote access to physical vehicles over the internet.
Operators share their rovers, boats, aircraft, or model railway layouts with remote drivers anywhere in the world, with live WebRTC video, server-enforced control authority,
and automatic safety failsafe.

The platform has two verticals. The railway side lets model railway operators share
their layouts with remote drivers — controlling DCC trains in real time from a browser,
with full block interlocking and signal supervision. The MAV side supports
ArduPilot/MAVLink vehicles: rovers, boats, and aircraft, with live telemetry, GPS
overlay, and payload controls.

The platform is live at **[mavsphere.com](https://mavsphere.com)**.

---

## Use cases

The platform is built around one idea: if you have something interesting to drive,
inspect, or show — you should be able to share that experience with anyone, anywhere,
safely and on your terms.

**Aircraft observation and guided inspection** — share a live flight or aerial inspection with remote viewers in real time. Full telemetry overlay, GPS track, and onboard video are available to invited guests without requiring control permissions. Operators retain full authority; guests observe and communicate. Suitable for client inspections, club demonstrations, or sharing the experience of a flight without handing over the controls.

**FPV and aircraft video** — a video receiver connected by HDMI to a capture device on the agent machine can stream FPV goggles output directly through the platform, with telemetry
via SiK radio feeding the UI overlay. This works for fixed-wing, multirotor, and
anything else with a compatible video downlink — including setups where mobile data
on-board handles the full link.

**Remote inspection** — operator drives, client watches in real time. A rover or
drone inspecting a roof, structure, crop field, or pipeline lets the client see
exactly what the operator sees without being on site. Inspection-as-a-service over
a standard browser, no specialist software required.

**Site and venue exploration** — a ground vehicle with a good camera can let a
potential customer explore a venue, golf course, or outdoor space before visiting.
The operator controls access, session length, and who can see the feed.

**Rovers and ground vehicles** — share an off-road vehicle on a private course, a
site-exploration buggy, or a fun driving experience. Operators with an interesting
environment can offer paid or invited sessions to remote drivers.

**Boats** — share a scale boat on a lake or pond. Guests drive, you supervise. Works
well for clubs wanting to offer remote participation.

**Model railways** — share your layout with remote drivers worldwide. Guests take
control of a train directly from their browser with live onboard video. You stay in
supervision. Block interlocking prevents collisions. RFID identifies trains at sensors
automatically.

**Private sharing and closed groups** — invite specific people by account. Share
with colleagues, club members, or friends. Guests can be granted view-only or full
control depending on what you choose. A subscription is required to participate, keeping
sessions private and accountable.

**Supervised demonstration** — retain control yourself while invited guests watch
live with full video and telemetry. Show off a layout to a potential buyer, demo a
vehicle to a client, or present to an audience without handing over the controls.

**Public pay-per-minute** — operators can make vehicles publicly available at a
set per-minute rate. Any subscriber can queue for control. Session billing is handled
by the platform.

---

## Architecture

```
Browser  ──(WebRTC video)──►  Janus SFU  ◄──(RTP)──  Layout / MAV Agent
Browser  ──(STOMP/WS)──────►  Backend   ◄──(STOMP)── Layout / MAV Agent
                                                              │
                                                 DCC-EX (serial/TCP)
                                                 ESP32 nodes (MQTT)
                                                 MAVLink (serial/UDP)
```

The session and control authority architecture — including seamless handover between
operators across the course of a single hardware session — is the subject of a UK
patent priority application.

---

## Repositories

The hardware-side components that run on your own equipment are fully open source
under the MIT licence. The platform backend and UI are proprietary and closed source.

| Repository | Language | Description |
|---|---|---|
| [mavsphere-layout-agent](https://github.com/mavsphere/mavsphere-layout-agent) | Go | Edge agent — runs on a Raspberry Pi, bridges to DCC-EX and ESP32 sensor nodes |
| [mavsphere-layout-simulator](https://github.com/mavsphere/mavsphere-layout-simulator) | Go | Physics simulator — develop and test without real hardware |
| [mavsphere-sensor-node](https://github.com/mavsphere/mavsphere-sensor-node) | C++ / PlatformIO | ESP32 firmware — block occupancy, RFID train identification, signal outputs |
| [mavsphere-mav-agent](https://github.com/mavsphere/mavsphere-mav-agent) | Go | MAV edge agent — ArduPilot/MAVLink support for drones, rovers, and boats |

All four repositories are MIT licensed. The backend and UI source are not publicly
available; commercial licensing and partnership enquiries are welcome at
hello@mavsphere.com.

> **Note on the simulator:** it is the recommended starting point for development and
> lets you run the full platform without physical hardware. It is early-stage — useful
> for integration work but not suitable for safety or performance validation.

---

## Hosted instance

Both the railway and MAV platforms are currently **invite-only** at
[mavsphere.com](https://mavsphere.com). Open registration for the railway platform
is planned as capacity and stability allow. MAV access is invite-only by design.

The hosted instance runs on a single server with one Janus WebRTC gateway, sized for
a modest number of simultaneous users. Expect video latency in the range of 200–400ms
depending on location and network conditions. Model railway control tolerates this
well; MAV control works best on lower-latency connections.

Geographic access restrictions apply to MAV endpoints only, reflecting insurance and regulatory considerations for remotely-piloted vehicles. Railway layouts are accessible globally.

To request access: **hello@mavsphere.com**

---

## Contributing

Pull requests to the MIT repositories are welcome. Please open an issue first before starting significant work — review capacity is limited and it avoids effort being wasted on something that cannot be merged.

UI and platform suggestions are welcome even though the backend and UI are not
publicly available — open an issue on the most relevant public repo or email
hello@mavsphere.com. Good ideas are considered regardless of where they come from.

Operators with specific feature requirements are welcome to get in touch. Collaborative
development under an appropriate agreement is possible for the right fit.

See [KNOWN_ISSUES.md](https://github.com/mavsphere/.github/blob/main/KNOWN_ISSUES.md)
for an honest account of current technical debt and planned improvements.

---

## Contact

- Access requests and general enquiries: hello@mavsphere.com
- Security issues: security@mavsphere.com
- Commercial licensing and partnership: hello@mavsphere.com

---

## About this project

MavSphere started with an interest in ArduPilot and the experience of remote FPV flight — and a frustration that sharing that experience safely over the internet wasn't possible without running into BVLOS regulations. The original idea was that an aircraft owner could make a vehicle available online; once in guided mode, web users could take over and hand back control seamlessly, with the local pilot always retaining priority. It turned out regulations don't allow that, however safe the architecture. Rovers, boats, and model railways offered a more accessible proving ground — legally safe, technically interesting, and genuine use cases in their own right. Aircraft features are fully implemented in the platform; making a vehicle publicly available is simply gated behind operator permissions, reflecting the insurance and regulatory reality rather than a technical limitation. The long-term ambition remains intact.

The platform was developed using AI as a productivity tool throughout — architecture decisions, hardware integration, production operation, and testing were all hands-on, but AI assistance was used extensively in writing code. I am not a professional software developer and this is an honest account of that process.

I am not native to the open source world and if anything here goes against expected norms, I genuinely welcome being told. Feedback and suggestions are genuinely welcome — please open
an issue or get in touch directly.

*Developed and maintained by [Mavsphere Limited](https://mavsphere.com), registered
in England and Wales.*
