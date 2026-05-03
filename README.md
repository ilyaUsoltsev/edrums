# Piezo Sensor → Teensy 4.1 → USB MIDI

A small experiment turning a piezo sensor into a USB MIDI trigger using a Teensy 4.1 and Logic Pro.

The goal was to hit a piezo pad and send a MIDI note to the computer with low latency.

---

## What I Built

```text
Piezo sensor → Teensy 4.1 analog input → USB MIDI → Logic Pro
```

The Teensy reads voltage spikes from a piezo sensor. When the spike is above a calibrated threshold, the Teensy sends a MIDI note over USB.

---

## Hardware

### Components

- Teensy 4.1
- Piezo sensor / piezo disc
- Breadboard
- Jumper wires
- 1MΩ resistor
- USB data cable
- Computer with Logic Pro

---

## Wiring

The piezo is connected to an analog input pin and ground.

```text
Piezo +  → Teensy A0
Piezo -  → Teensy GND
1MΩ resistor between A0 and GND
```

Diagram:

```text
          Teensy 4.1

          A0 o───────┬──── Piezo +
                     │
                   [ 1MΩ ]
                     │
         GND o───────┴──── Piezo -
```

The resistor is connected in parallel with the piezo. It stabilizes the signal and prevents the analog input from floating.

---

## Important Hardware Lesson

Breadboard connections were a major source of instability.

The signal changed a lot depending on how solid the connections were. The piezo is very sensitive, so shaky wiring can look like a code problem even when the code is fine.

Main takeaway:

> If the sensor signal looks strange, check the wiring before changing the code.

For a more reliable version, soldering the piezo wires or using better connectors would be better than relying on a breadboard.

---

## Teensy / Arduino IDE Setup

Install Teensy support in Arduino IDE:

1. Open Arduino IDE settings.
2. Add this Boards Manager URL:

```text
https://www.pjrc.com/teensy/package_teensy_index.json
```

1. Open Boards Manager.
2. Search for `Teensy`.
3. Install `Teensy by PJRC`.
4. Select:

```text
Board: Teensy 4.1
USB Type: Serial + MIDI
```

`Serial + MIDI` is useful during development because it allows both:

- Serial debug output
- MIDI output to Logic Pro

For final playing, `MIDI` mode can also be used.

---

## Debugging the Piezo Signal

Before sending MIDI, I first checked the raw analog signal using Serial Plotter / Serial Monitor.

A simple debug sketch:

```cpp
const int piezoPin = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int value = analogRead(piezoPin);
  Serial.println(value);
  delay(2);
}
```

This helped identify the noise floor and the approximate hit values.

---

## Threshold Calibration

The final working threshold was around:

```cpp
const int threshold = 130;
```

This value was found experimentally.

Important lesson:

> Threshold is not theoretical. It must be measured from the real sensor, wiring, and environment.

Too low:

- random noise triggers MIDI notes

Too high:

- soft hits are missed

---

## Current Working Code

```cpp
const int piezoPin = A0;
const int threshold = 130;

const int midiNote = 60;     // C4
const int midiChannel = 1;

void setup() {
  Serial.begin(9600);
  delay(1000);
  Serial.println("MIDI PIEZO STARTED");
}

void loop() {
  int value = analogRead(piezoPin);

  if (value > threshold) {
    int velocity = map(value, threshold, 400, 100, 127);
    velocity = constrain(velocity, 30, 127);

    Serial.print("MIDI HIT: ");
    Serial.print(value);
    Serial.print(" velocity=");
    Serial.println(velocity);

    usbMIDI.sendNoteOn(midiNote, velocity, midiChannel);
    delay(10);
    usbMIDI.sendNoteOff(midiNote, 0, midiChannel);

    delay(10);
  }

  while (usbMIDI.read()) {}
}
```

---

## Velocity Mapping

This line converts the piezo hit strength into MIDI velocity:

```cpp
int velocity = map(value, threshold, 400, 100, 127);
```

Meaning:

```text
analog value 130 → MIDI velocity 100
analog value 400 → MIDI velocity 127
```

This makes the MIDI output louder and more playable, because the raw piezo values were not always very high.

Then this line keeps velocity inside a safe MIDI range:

```cpp
velocity = constrain(velocity, 30, 127);
```

MIDI velocity should stay between `1` and `127`.

---

## Logic Pro Setup

1. Open Logic Pro.
2. Create a Software Instrument track.
3. Load an instrument, for example:
   - Drum Kit
   - Piano
   - Drum Machine Designer

4. Make sure Logic sees `Teensy MIDI` as a MIDI input.
5. Arm the track or enable input monitoring.
6. Tap the piezo.

---

## Latency Lesson

At first, latency was around 160 ms.

The cause was Bluetooth audio.

Switching from Bluetooth headphones to built-in speakers made the response feel instant.

Important lesson:

> MIDI latency was not the main problem. Audio output latency was.

Recommended Logic settings:

```text
I/O Buffer Size: 32 or 64
Low Latency Mode: On
Audio output: wired headphones, speakers, or audio interface
Avoid: Bluetooth headphones
```

---

## What Worked

- Teensy 4.1 was recognized as a USB MIDI device.
- Logic Pro detected `Teensy MIDI`.
- Piezo hits triggered MIDI notes.
- Threshold around `130` gave usable triggering.
- Bluetooth was the main cause of latency.

---

## What Was Difficult

- Breadboard connections were unstable.
- USB modes were confusing at first:
  - `Serial`
  - `MIDI`
  - `Serial + MIDI`

- Threshold calibration required testing.
- Low threshold values caused noise triggers.
- MIDI debugging is harder in MIDI-only mode because Serial output is unavailable.

---

## Main Learning Summary

This project showed that building a sensor-based MIDI controller is not just about code.

The most important parts were:

1. Stable physical wiring
2. Measuring the raw signal first
3. Choosing a threshold based on real data
4. Mapping sensor values to MIDI velocity
5. Separating hardware problems from software problems
6. Avoiding Bluetooth audio for low-latency playing

One-sentence summary:

> I built a piezo-to-MIDI controller and learned that real-world hardware projects require calibration, stable connections, and careful debugging across both electronics and software.

---

## Possible Next Improvements

- Solder the piezo wires for better stability.
- Add peak detection for better velocity response.
- Replace `delay()` with non-blocking timing.
- Add multiple piezo pads.
- Map different pads to different MIDI notes.
- Build a small enclosure or drum-pad surface.

---

## Future Improved Trigger Logic

A more advanced version could scan for the peak value after the first trigger. This would make velocity more accurate:

```cpp
// Future idea: capture peak after threshold crossing
// This should improve velocity response and reduce missed hits.
```
