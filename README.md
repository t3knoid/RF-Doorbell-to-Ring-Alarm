# RF Doorbell to Ring Alarm

This project connects a 433 MHz wireless doorbell to Ring Alarm. A 433 MHz relay receiver learns the doorbell button. When the button is pressed, the receiver's relay opens a modified Ring Alarm Contact Sensor. Ring logs an "open" event, which can trigger an Alexa routine or other automation.

The doorbell chime works as before. Nothing is wired into the chime, and no part of the build connects to 120 V.

![Wiring diagram](docs/01-wiring-diagram.png)

## Overview

- **Input:** SECRUI F152 wireless doorbell button (433.92 MHz).
- **Receiver:** QIACHIP 1-channel 433 MHz relay receiver, 12 V DC, set to time-delay mode.
- **Output:** Ring Alarm Contact Sensor (2nd Gen) with leads soldered across its reed switch.
- **Result:** Each button press rings the chime and makes the Ring sensor report open, then closed after 2-3 seconds.

## How it works

The Ring Contact Sensor contains a reed switch (RS1). A magnet near the sensor closes RS1 and the sensor reports "closed". Without the magnet, RS1 is open and the sensor reports "open".

In this build there is no magnet. The relay's normally closed (NC) contact is wired across RS1:

| State | Relay | NC contact | Ring reports |
| --- | --- | --- | --- |
| Idle | Off | Closed (shorts RS1) | Closed |
| Doorbell pressed | On | Open | Open |
| After the delay (2-3 s) | Off | Closed | Closed |

The relay contacts are isolated from the receiver's 12 V supply. The sensor sees only a dry contact opening and closing.

The NC contact is used instead of NO so that the sensor reads "closed" when idle and "open" on a press. With NO, the Ring app would show the sensor as open at all times.

## Requirements and limitations

- The receiver must be able to learn the doorbell button. Buttons that use rolling codes or an unsupported encoding will not pair. Test this first (Step 1) before modifying the sensor.
- Opening and soldering the sensor voids its warranty.
- Opening the sensor case trips its tamper switch. Disarm Ring Alarm first.
- Power the receiver from a listed 12 V adapter. Do not draw power from inside the chime.

## Parts

| Qty | Part | Notes |
| --- | --- | --- |
| 1 | SECRUI wireless doorbell, M5373 chime + F152 button | Plug-in 120 V chime, 433.92 MHz button |
| 1 | [QIACHIP 433 MHz 1-channel relay receiver, 12 V DC](https://www.amazon.com/dp/B07D7WSCGL) | Kit includes the receiver and two 2-button remotes. Terminals: NC, COM, NO, +V, −V |
| 1 | Ring Alarm Contact Sensor (2nd Gen) | Model 5AT3S2, 2× CR2032 |
| 1 | 12 V DC adapter, 500 mA or more | Barrel-to-screw-terminal pigtail, or bare leads |
| 1 | 2-pin 5.08 mm screw terminal | Disconnect point for the sensor leads |
| - | Wire | 26-30 AWG for the sensor leads; 22-24 AWG two-conductor cable from receiver to sensor |
| - | VHB or double-sided foam tape | For mounting the receiver case |

Tools: soldering iron with a fine tip, small flat screwdriver, multimeter (continuity), small drill or pin vise with a 2-3 mm bit, heat-shrink tubing, and a short jumper wire.

![The receiver board in its case](docs/02-receiver-board.jpg)

## Build

### Step 1: Confirm the button pairs

1. Connect the 12 V adapter to **+V** and **−V** and plug it in.
2. Press the receiver's learning button once. The indicator LED lights.
3. Press the F152 doorbell button. The LED flashes when the code is learned.
4. Press the doorbell button again. The relay clicks.

If the receiver does not respond, the button is not compatible with this receiver.

### Step 2: Set time-delay mode

A doorbell button sends a short burst. In momentary mode the relay may release before Ring registers the change. In toggle or latching mode the sensor stays open until the next press. Time-delay mode holds the relay for a few seconds, then releases it.

1. Clear the code learned in Step 1, using the procedure in the receiver's manual.
2. Follow the manual's time-delay mode procedure, then pair the F152 button again.
3. Press the doorbell button. The relay clicks on and releases after a few seconds.

<!-- TODO: add the exact press sequence and delay setting from the receiver manual -->

![Receiver manual: modes and technical data](docs/04-receiver-manual.jpg)

### Step 3: Modify the Ring sensor

1. Slide the sensor off its bracket and remove both CR2032 batteries.
2. Pry the battery cover plate off the flat side with a small screwdriver, working around the edge.
3. Lift out the board and locate the **RS1** reed switch. **SW3** is the tamper switch; do not modify it.
4. Reinstall the batteries. With no magnet nearby, touch a jumper across the two RS1 pads. The Ring app should show **closed**, then **open** when the jumper is removed. Remove the batteries.
5. Drill a 2-3 mm hole in the shell for the leads, placed so the wires do not press on the board.
6. Solder two 26-30 AWG leads to the RS1 pads and cover them with heat-shrink. Polarity does not matter.
7. Route the leads through the hole and terminate them in the 2-pin screw terminal.
8. Reassemble the sensor and reinstall the batteries.

### Step 4: Wire

| From | To |
| --- | --- |
| 12 V adapter + | Receiver **+V** |
| 12 V adapter − | Receiver **−V** |
| Receiver **COM** | Sensor terminal, either side |
| Receiver **NC** | Sensor terminal, other side |
| Receiver **NO** | Not connected |

With the relay idle, the sensor reads **closed**.

### Step 5: Mount

- Plug the M5373 chime into the outlet.
- Attach the receiver case to the side of the chime, or next to it, with VHB tape.
- Plug the 12 V adapter into the same outlet. Use a 2-to-1 outlet splitter if the chime blocks the second socket.
- Keep the receiver's antenna extended and away from the sensor and the adapter.

Single-plug alternative: a pass-through outlet with a USB port and a 5 V USB to 12 V step-up cable with the barrel end removed. The receiver's current draw is low enough for a step-up cable. A USB-C PD trigger cable works only if the port supports 12 V PD.

![Receiver case](docs/03-receiver-case.jpg)

### Step 6: Configure Ring and Alexa

1. Add the sensor in the Ring app and give it a name, for example **Apartment Doorbell**.
2. In **Modes**, disable monitoring for this sensor in Home and Away. Otherwise a doorbell press while armed triggers the alarm.
3. In the Alexa app, create a routine: **When** Apartment Doorbell **opens**, **Alexa says** "Someone is at the apartment door" on the selected devices.
4. Press the doorbell button. Confirm that the chime rings, Ring logs open then closed, and Alexa makes the announcement.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Relay never clicks | 12 V present on +V/−V; receiver paired; button battery |
| Relay clicks but Ring shows nothing | Continuity from COM/NC to the RS1 pads; leads on the correct pads; sensor batteries |
| Ring stays "open" | Leads on NO instead of NC, or receiver in toggle/latching mode |
| Ring misses quick presses | Receiver still in momentary mode; set time-delay mode |
| Works up close, not from the door | Antenna position; metal near the receiver; test the button at its final location before mounting |

## Repository layout

```text
.
├── README.md
└── docs
    ├── 01-wiring-diagram.png
    ├── 01-wiring-diagram.svg
    ├── 02-receiver-board.jpg
    ├── 03-receiver-case.jpg
    └── 04-receiver-manual.jpg
```
