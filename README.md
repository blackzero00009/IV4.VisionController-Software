# IV4 Vision Controller

Windows desktop application for operating and monitoring a **KEYENCE IV4 series vision sensor** over TCP/IP — live OCR results, image inspection records, EIN gap tracking, and automatic retest/reset logic.

**Vision System by Nakayoshi India Pvt. Ltd.**

| | |
|---|---|
| Version | 1.0.0 |
| Build | .NET 8, WPF, Windows x64 |
| Status | Requires the .NET 8 **Desktop** Runtime to run (see Installation) |

---

## Requirements

- **Windows 10 or Windows 11, 64-bit** (Windows 7/8 are not supported by .NET 8).
- **.NET 8 Desktop Runtime (x64)** — free, ~120 MB, from Microsoft: <https://dotnet.microsoft.com/download/dotnet/8.0>
  Choose *Runtime: .NET Desktop Runtime → Windows x64*.
- A **KEYENCE IV4 controller** reachable on the same network, with its TCP command port open.
- A folder where the camera saves its result images and TXT records (local or shared/network path).

---

## Installation

1. Download `IV4.VisionController-V1.0.0.zip`.
2. **Extract the archive** — do not run the `.exe` from inside the ZIP. All four files must stay together in one folder:
   ```
   IV4.VisionController.exe                  ← launch this
   IV4.VisionController.dll                  ← application code (do not delete)
   IV4.VisionController.deps.json
   IV4.VisionController.runtimeconfig.json
   ```
3. Double-click `IV4.VisionController.exe`.
   On first launch Windows SmartScreen may say the app is from an unknown publisher — this is normal for an unsigned build. Choose **More info → Run anyway**, or ask your IT team to allow it.

The application needs no installer, no registry changes and no admin rights for normal use.

---

## Getting connected

Open **Setting** and enter the camera details, then press **Connection Test**:

| Field | Meaning |
|---|---|
| Camera IP / Port | IV4 controller address and TCP command port |
| Camera ID | Identifier shown in the header of results |
| Image / TXT folders | Where the camera writes pictures and result records |
| Default / Bypass / Retest programs | The measurement program numbers the camera switches between |
| OCR tool / Rotor tool | Which inspection tools the automatic logic judges |

Use **Disconnect** to release the socket. The controller reconnects on its own and re-arms automatic receive (`OF,01` / `OE,1`) whenever the network drops and returns.

---

## The application pages

### Auto
The live monitoring screen. Shows the current program, the live OCR string coming from the camera, the OCR read back from the newest saved image filename, the tool statuses from the latest TXT record, the previous OCR identity, and a preview of the latest captured image.

- **Enable Auto Receive** — start/stop listening for camera results.
- **Reset Logic** — clear the current retest state so old evidence cannot trigger another retest.

### EIN Search
Find a capture by its file name across a date range.

- **Search Exact** — the exact EIN/filename.
- **Similar ≥80%** — near matches (useful when OCR mis-reads one or two characters).
- Dates are inclusive From/To; each result shows its image preview.

### Result
Review captured results filtered by outcome: **Search All**, **OCR Tool OK**, **OCR Tool NG**, **Rotor Miss**, **Rotor Tool NG**. Judgments are read from the TXT records and matched against the image OCR identity.

### EIN Record
Reports the continuity of your production numbering over a date range — the consecutive OCR/EIN ranges found, and **Find EIN Gaps** lists any missing numbers so dropped records are easy to spot.

### Setting
Connection, folder and program configuration (described above), the manual program **Switch** controls, **Send Command** for direct camera commands, **Read Prog.** to confirm the program currently loaded in the camera, the OCR/Rotor tool selection, **Save Setting**, and the application log.

### About
Build/version information, licence activation, and **Run Every time** to start the controller automatically when Windows signs in.

---

## Where your data lives

Settings and runtime state are stored per Windows user, in a location the older version of this software also used — so upgrading keeps your configuration:

```
%LOCALAPPDATA%\IV4_Controller\config.json
%LOCALAPPDATA%\IV4_Controller\automatic_retest_state.json
```

Inspection images and TXT records stay in the folders you configure in **Setting**; the application does not move or rewrite them.

---

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| "To run this application you must install .NET" / window flashes closed | The .NET 8 **Desktop** Runtime (x64) is missing — install it from the link above. |
| SmartScreen blocks the app | Unsigned build: **More info → Run anyway**. |
| Connection Test fails | Wrong IP/port, PC and camera on different subnets/VLANs, or Windows Firewall blocking outbound TCP. Ping the camera first. |
| Live OCR stays empty | **Enable Auto Receive** is off, the camera is not in a program that outputs results, or the image/TXT folder path is wrong/unreachable. |
| Images do not appear | The camera is writing to a different folder than the one configured, or the share needs credentials. |
| Retest does not trigger | Confirm the Default / Retest program numbers and the OCR/Rotor tool numbers in **Setting** match the camera's actual configuration. |
| Settings page refuses to open | Settings are locked; unlock access is handled by your administrator. |

---

## Release notes — version 1.0.0

- Live Camera panel shows the OCR value only; the RT header fields are no longer mixed into the displayed text.
- Handles both 8-digit and 6-digit (`YYMMDD`) camera image filename date formats.
- Program switching recovers reliably when the camera is slow to accept a `PW` command, including pre-check and verification of the loaded program.
- New manual command card on **Setting** for sending a raw command to the camera and reading the reply.
- Guarded, immediate shutdown: closing the window cancels background loops and closes the camera socket without waiting on long folder scans.
- Buttons, navigation and the vendor footer were restyled for a consistent, readable interface.

---

## Support

For setup, licensing, or on-site commissioning, contact **Nakayoshi India Pvt. Ltd.** When reporting an issue, include the application log from **Setting**, the version shown on **About**, and the camera IP and program numbers in use.
