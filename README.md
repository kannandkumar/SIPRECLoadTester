# SIPREC Load Tester — Usage

Command-line tool that simulates a SIPREC recording client (SRC). For every call it sends a SIPREC INVITE to the recording server (SRS) and then streams two separate RTP audio legs (caller and callee) for the configured duration, before hanging up with BYE.

## Quick start

Requires the .NET 10 runtime on this machine, unless the tool was published self-contained. Keep the executable, its DLLs and the `audio` folder together.

```powershell
.\SipRecLoadTester.exe --host 192.168.12.104 --port 5070
```

This runs 100 calls, 10 at a time, starting 2 calls per second, 30 seconds each. Only `--host` is normally needed; every other option has a default.

To list all options:

```powershell
.\SipRecLoadTester.exe --help
```

## Options

Options accept `--name value` or `--name=value`. Short forms are shown where available.

### SRS and SIP

| Option | Default | Description |
|---|---|---|
| `--host`, `-H <ip\|name>` | `127.0.0.1` | SRS signaling host |
| `--port`, `-p <port>` | `5060` | SRS signaling port |
| `--media-address`, `-m <ip>` | auto | IP the SRS uses to reach this machine: placed in the SDP `c=` line and the SIP Contact and Via headers. By default it is the local IP the system uses to reach `--host`. Set it explicitly when this machine is behind NAT. |
| `--local-sip-address <ip>` | `0.0.0.0` | Local address to bind the SIP socket |
| `--transport`, `-t <UDP\|TCP>` | `UDP` | SIP signaling transport. With TCP, each call opens its own connection to the SRS, used for its INVITE, ACK and BYE, and closes it after the BYE. RTP audio is always sent over UDP. |
| `--tcp` | | Shortcut for `--transport TCP` |
| `--from-user <user>` | `src` | User part of the From URI |
| `--to-user <user>` | `srs` | User part of the To and request URI |
| `--domain <domain>` | same as `--host` | Domain of the From and To URIs |
| `--request-timeout <sec>` | `8` | Seconds to wait for a SIP final response |

### Load profile

| Option | Default | Description |
|---|---|---|
| `--calls`, `-n <count>` | `100` | Total number of calls to attempt |
| `--concurrent`, `-c <count>` | `10` | Maximum number of calls active at the same time |
| `--cps`, `-r <rate>` | `2` | Call start rate, in calls per second (decimals allowed, e.g. `0.5`) |
| `--duration`, `-d <sec>` | `30` | Seconds of audio per call before BYE |

### Media

| Option | Default | Description |
|---|---|---|
| `--caller-audio <file.wav>` | `audio/caller.wav` | Audio for the caller leg |
| `--callee-audio <file.wav>` | `audio/callee.wav` | Audio for the callee leg |
| `--ptime <10\|20\|30>` | `20` | RTP packet size in milliseconds |
| `--rtp-port-start <port>` | `30000` | First local RTP port. Each concurrent call uses two ports, 4 numbers apart. |
| `--no-loop` | off | Play each WAV file once, then send silence, instead of looping it |

### Output

| Option | Default | Description |
|---|---|---|
| `--log`, `-l <file>` | off | Write every SIP message sent and received, plus call events, to this file |
| `--help`, `-h` | | Show the option list |

## Examples

Smoke test: one call of 10 seconds, with a SIP log:

```powershell
.\SipRecLoadTester.exe -H 192.168.12.104 -p 5070 -n 1 -d 10 --log smoke.log
```

Sustained load: 50 calls, 10 concurrent, 2 calls per second, 60 seconds each:

```powershell
.\SipRecLoadTester.exe -H 192.168.12.104 -p 5070 -n 50 -c 10 -r 2 -d 60
```

Behind NAT, with an explicit media address and custom SIP users:

```powershell
.\SipRecLoadTester.exe -H srs.example.local -p 5060 -m 203.0.113.25 --from-user agent01 --to-user recorder
```

SIP over TCP:

```powershell
.\SipRecLoadTester.exe -H 192.168.12.104 -p 5060 --tcp -n 20 -c 5
```

Custom audio files, played once:

```powershell
.\SipRecLoadTester.exe -H 192.168.12.104 --caller-audio C:\audio\agent.wav --callee-audio C:\audio\customer.wav --no-loop
```

## The live monitor

While the test runs, the console shows a single screen that refreshes twice a second:

```
 SIPREC Load Tester   ● RUNNING   00:00:11
 ─────────────────────────────────────────────────────────────
 Target    192.168.12.104:5070 (UDP)    Media 192.168.12.108 (auto)
 Profile   40 calls · 6 concurrent · 3 cps · 30s each
 Log       C:\tests\run.log

 Started   [████████████████░░░░░░░░░░░░░░]  22 / 40  (55%)
 Active    [██████████████████████████████]  6 / 6

 Calls     established 17     completed 11     failed 5
 Quality   success 68.8%   setup avg 59 ms  max 96 ms
 Rate      1.85 calls/s    RTP 6,484 packets  (581 pkt/s)

 Recent events
   15:45:57  Call 3: INVITE rejected: 486 Busy Here
 ─────────────────────────────────────────────────────────────
 Ctrl+C stop and hang up all calls
```

| Field | Meaning |
|---|---|
| Status | `RUNNING`, `STOPPING` (after Ctrl+C, hanging up), `COMPLETED` or `STOPPED` |
| Started | Calls started so far out of `--calls` |
| Active | Calls in progress out of `--concurrent` |
| Established | Calls answered with 200 OK |
| Completed | Calls that ended with a successful BYE |
| Failed | Calls rejected, timed out, or whose BYE was not accepted |
| Success | Completed ÷ (completed + failed) |
| Setup avg / max | Time from INVITE to 200 OK |
| Rate | Call starts and RTP packets per second over the last 5 seconds; on the final screen, averages for the whole run |
| Recent events | The latest rejections, failures and stop actions; errors are shown in red |

SIP messages are not shown on screen. Use `--log <file>` to capture them.

When the output is redirected (for example `> result.txt`, or in a CI pipeline), the live screen is replaced by events and a status line printed every 5 seconds.

## Log file

With `--log <file>`, the tool writes to the file:

- every SIP message sent and received, with timestamp, call number and remote address;
- every event shown in the monitor (`EVENT` or `ERROR`), including the final summary.

The file is overwritten at the start of each run and written as the test progresses, so it can be followed live:

```powershell
Get-Content .\run.log -Wait
```

## Stopping a test

- **Ctrl+C once:** no new calls are started. Every active call stops its audio and is hung up with BYE. Calls still waiting for an answer are hung up as soon as they are answered. The tool exits when all calls have ended.
- **Ctrl+C twice:** quit immediately, without hanging up. Calls may stay open on the SRS until it times them out.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | All calls completed successfully |
| `1` | Invalid command-line arguments (an error message explains which) |
| `2` | The test ran, but one or more calls failed |

## Audio files

- WAV, PCM 16-bit, mono or stereo, any sample rate (converted to 8 kHz PCMU).
- The default files are in the `audio` folder next to the executable. Relative paths are looked up in the current folder first, then next to the executable.
- Use clearly different audio for the two legs, so the recorded streams can be told apart.

## Network requirements

- SIP over UDP: outbound UDP to the SRS SIP port, and inbound UDP to this machine's SIP socket (a random port chosen per call) for responses.
- SIP over TCP: outbound TCP connections to the SRS SIP port. Responses come back on the same connection.
- Outbound UDP to the RTP ports the SRS offers in its answer.
- The local RTP range `--rtp-port-start` to `--rtp-port-start + --concurrent × 4` must be free. It must stay below 65535.

## Limitations

- SIP over UDP or TCP, IPv4 only. No TLS, no authentication, no SRTP.
- With TCP, the tool does not listen for incoming connections, so the SRS must send any requests for a call over that call's existing connection.
- Audio is sent as PCMU (G.711 µ-law) only.
- The SRS answer must accept both audio streams, in the same order as offered, at a single connection address.
- Calls still waiting for an answer are not cancelled with SIP CANCEL; they are hung up with BYE once answered.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Every call fails with no response | Wrong `--host`/`--port`, the SRS is not running, or a firewall blocks UDP |
| `TCP connect to … failed` or `timed out` | The SRS is not listening for TCP on that port, or a firewall blocks it. Check that the SRS has SIP over TCP enabled. |
| `SRS closed the TCP connection` | The SRS dropped the connection, often because of a connection limit or idle timeout; check the SRS logs |
| `INVITE rejected: 4xx/5xx` in events | The SRS refused the call; check the reason phrase and the `--log` file |
| Calls established but no recording audio | `--media-address` is not reachable from the SRS (NAT or wrong interface), or RTP is blocked |
| `Only one usage of each socket address` | Another program is using ports in the RTP range; change `--rtp-port-start` |
| `WAV file not found` | Check `--caller-audio` / `--callee-audio`, or that the `audio` folder is next to the executable |
