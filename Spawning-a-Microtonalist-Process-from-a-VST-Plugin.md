# Spawning a Microtonalist Process from a VST Plugin

Brainstormed with Claude by Anthropic.

## Architecture Summary & Ticket Reference

---

## Overview

A VST plugin (C++) spawns a Java child process on load and communicates with it over a local TCP socket. Regular MIDI events are sent as length-prefixed raw bytes. Custom control and state messages are sent as MIDI SysEx messages containing ASCII JSON payloads — keeping everything on one protocol with no extra encoding layer.

---

## Architecture

```
DAW
 └── VST Plugin (C++)
      ├── Spawns Java process on plugin load
      ├── Sends MIDI events  ──►  Java (TCP socket)
      ├── Receives MIDI      ◄──  Java (TCP socket)
      └── Sends/receives SysEx JSON for control messages
```

---

## Process Lifecycle

- **Spawn:** Java is launched on plugin load (never on the audio thread). The assigned TCP port is passed as a CLI argument.
- **Shutdown:** The Java process is killed when the plugin unloads. Use a RAII guard / destructor in C++ to ensure cleanup. Guard against orphaned processes on DAW crash with a heartbeat or watchdog.
- **Startup latency:** JVM startup takes ~200–500ms. Show a "connecting..." state in the plugin UI. Consider GraalVM `native-image` for near-instant startup.
- **Port assignment:** Bind to port 0 and let the OS pick a free port, then pass it to Java as a CLI argument.

---

## IPC Transport: Local TCP Socket

Plain TCP over `127.0.0.1` is used for all communication. RTP MIDI was considered but rejected — it adds unnecessary session negotiation overhead and provides no benefit when both ends are private.

| Concern | Detail |
|---|---|
| Protocol | TCP over 127.0.0.1 |
| MIDI data | Raw MIDI bytes, framed with 1-byte length prefix |
| Control / state | SysEx messages containing ASCII JSON |
| Audio thread rule | Never block — use a lock-free queue to bridge to sender thread |

---

## Real-Time Safety

The VST audio thread must never block on I/O. All socket work happens on a dedicated sender/receiver thread:

```
Audio thread  -->  lock-free queue  -->  sender thread  -->  socket  -->  Java
```

Recommended queue: `moodycamel::ConcurrentQueue` or JUCE's `AbstractFifo`.

---

## MIDI Message Framing

TCP is a stream — messages must be explicitly framed. Use a 1-byte length prefix followed by the raw MIDI bytes. This handles standard MIDI (1–3 bytes) and SysEx uniformly.

```
[ length (1 byte) ][ MIDI data (N bytes) ]
```

---

## SysEx Control Messages

Custom messages are sent as MIDI SysEx, avoiding a separate control socket and keeping all IPC on one channel.

### Frame Format

```
F0  7D  <msg-type>  <JSON bytes...>  F7
 |   |       |             |          |
Start  Non-commercial  Type byte  JSON payload  End
```

- `0xF0` / `0xF7` — standard SysEx start / end bytes
- `0x7D` — MIDI-reserved manufacturer ID for non-commercial / development use
- `msg-type` — 1 byte (`0x01`–`0x7F`) identifying the message kind
- Payload — ASCII JSON; all bytes are `<=0x7F` so no encoding is needed

### Why ASCII JSON Works Without Encoding

All standard ASCII characters fall in the range `0x00`–`0x7F`, which is exactly the safe range for SysEx payload bytes. JSON will never produce `0x7F` (DEL), the one value to avoid. No Base64 or 8-to-7 encoding is required.

### Message Types

| Type byte | Name | Direction & purpose |
|---|---|---|
| `0x01` | SAVE_DATA | Java → VST: persist this state blob |
| `0x02` | LOAD_REQUEST | VST → Java: here is restored state on reload |
| `0x03` | STATUS | Either direction: heartbeat / state sync |
| `0x04` | LOG | Java → VST: debug / log messages |

---

## VST State Save / Load

`getStateInformation()` can be called by the DAW at any time, so no IPC round-trip should happen inside it.

- **Saving:** Java proactively sends a `SAVE_DATA` SysEx whenever its state changes meaningfully. The VST caches the JSON blob in memory. When the DAW calls `getStateInformation()`, the VST serializes the cached blob immediately with no IPC needed.
- **Loading:** `setStateInformation()` fires on reload. The VST caches the restored blob. Once the Java process is ready and connected, the VST sends a `LOAD_REQUEST` SysEx with the blob. Java deserializes and restores its state.

---

## Recommended Tooling

| Concern | Recommendation |
|---|---|
| VST framework | JUCE — cross-platform sockets, child process, MidiMessage API |
| Lock-free queue | `moodycamel::ConcurrentQueue` |
| C++ JSON | `nlohmann/json` |
| Java JSON | Jackson `ObjectMapper` |
| Java MIDI parsing | `javax.sound.midi` |
| Fast Java startup | GraalVM `native-image` (optional) |
| Debugging | Log all SysEx as hex + decoded JSON on both ends during dev |
