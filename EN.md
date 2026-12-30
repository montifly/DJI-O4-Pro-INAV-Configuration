**MONTIFLY　 /　 TBS CHUPITO　 ·　 0.1**

# Throttle-cut gliding and terrain cruise

INAV 10.0.0 RC2 · f1cd5c6f · LH7M  
Integration and bench tests · montifly　 [Español](ES.md)[DJI O4 Pro as the RC receiver and video link with INAV OSD →](DJI-EN.md)

## 01　What the bench test established

Independent work submitted for review. Disarmed wing, prop removed, 3S bench supply and no GPS fix. In-flight mode transitions, motor control, RTH and terrain clearance remain unverified.

The aim is to glide on throttle cut in ANGLE while maintaining course, with a separate button for terrain cruise. The integration uses existing INAV functions.

TBS Lucid H7 Wing Mini, Configurator 10 RC1, DJI O4 Pro, Goggles 3 and DJI FPV Remote Controller 3. u-blox GPS, DPS310, no compass, virtual pitot. One DSHOT300 motor and two elevons. Planned flight hardware includes the R37 prop and 2200 or 2300 mAh 4S packs.

### CH8 and glide permission · 39 s

With CH5 and throttle at 1000 µs and CH7 at 1500, CH8 stayed high between two presses. LC7 went from 1 to 0 and back to 1. CH12 stayed at 1000 µs because the wing was disarmed. ANGLE was the only flight mode observed. The chart connects recorded transitions at one-second timestamp precision.

## 02　Radio and mode priorities

| Input | Range in µs | Requested function |
| --- | --- | --- |
| AETR | CH1–4 | Roll, pitch, throttle, yaw. Internal logic reads throttle as RC4. |
| CH5 | 900–1150 / 1300–1675 / 1875–2100 | ANGLE / HORIZON / MANUAL |
| CH5 | 1900–2100 | SERVO AUTOTRIM |
| CH6 | 900–1125 / 1875–2100 | OSD ALT 1 / OSD OFF · USER1 900–2100 |
| CH7 | 1900–2100 | NAV RTH + BEEPER |
| CH8 | 1900–2100 | NAV CRUISE + TERRAIN AGL HOLD |
| CH9 | 1900–2100 | ARM |
| CH12 | 1725–1775 | NAV COURSE HOLD + SOARING |

AUX ranges exclude the upper endpoint. Check actual receiver channels at startup, reconnection and signal loss. CH12 is overridden internally. USER1 maps to PINIO1. Check video power before changing it.

High CH8 requests cruise from ANGLE or HORIZON. Cruise requires ANGLE stabilization. MANUAL blocks cruise entry, but the request persists while CH8 stays high. Clear CH8 before switching modes or leaving RTH. The button inhibits glide even if GPS prevents cruise entry.

Failsafe is set to RTH. CH7 has no added delay. Assisted launch and AIRMODE remain enabled. Actual link-loss recovery is untested.

## 03　Glide logic and altitude control

| Line | Gate or action |
| --- | --- |
| 0–1 | 990 ≤ RC4 ≤ 1009 µs |
| 2–3 | 900 ≤ CH5 < 1100 µs |
| 4 | CH7 < 1900 µs |
| 5–6 | Exclude launch, failsafe and RTH. |
| 7 | CH8 < 1900 µs |
| 8 | Default CH12 to 1000 µs. |
| 9 | Requires LC7, armed and ANGLE active. |
| 10 | If LC9 passes, override CH12 to 1750 µs. |

Raising throttle clears the request. The glide threshold differs from min_check (1100 µs). Check motor recovery separately. SOARING requests motor stop and a ±3° pitch deadband with centered sticks. Valid navigation and effective COURSE HOLD are required. A switch request does not prove engagement.

Roll input changes course during cruise. When centered, INAV waits for roll-out before locking course. Terrain following requires 3D cruise and valid data. Terrain elevation cannot reliably account for trees, buildings or wires.

50 m is the configured floor. At or below 50 m, the initial target is 60 m. Above the floor, current AGL is captured. Speed, cache and a 35 s horizon limit the 1000 m scan. Climb performance and actual clearance are not guaranteed.

## 04　Blackbox before the changes

36 segments of at least five seconds across three logs. Segment medians, positive sink. All 18 ANGLE segments come from one log. Speeds are GPS ground speeds.

| Mode | n | s | Pitch ° | km/h | Sink m/s |
| --- | --- | --- | --- | --- | --- |
| ANGLE | 18 | 9.16 | -0.04 | 25.02 | 1.57 |
| HORIZON | 18 | 9.30 | -0.50 | 54.55 | 1.23 |

### Median sink · m/s

ANGLE → 1.57

HORIZON → 1.23

### Energy per GPS distance · Wh/km

R37 → 1.19

6×4.5 → 1.49

Four stock prop logs, one partial, and three two-blade logs. Integrated voltage × current over time divided by total GPS distance per group. The energy and glide datasets are separate.

Flight profiles, packs and wind were uncontrolled. These data cannot isolate a prop effect or evaluate the new glide logic. Servo commands are distinct from stored centers.

Included data · bench.csv, baseline-glides.csv and baseline-power.csv. Identifiers are local to each table.

## 05　Adaptation, tests and rollback

### 1 · Backup and compatibility

Export version, status, dump all and diff all before making changes. Retain the original firmware and card. Compare AUX and LC indices, outputs, directions, centers, power, arming and failsafe. The four annotated excerpts are interdependent references. Do not execute them as a script.

### 2 · Equipment and maps

UART1 SBUS Fast, UART3 MSP DisplayPort, UART6 GPS and UART7 listen-only ESC. DJI_NATIVE, HD canvas and INAV font in goggles. RPM and temperature appeared on the bench. Verify your own motor pole count before trusting RPM. The I²C counter showed 50 errors. Investigate any increase and check sensors.

For this build follow the matching Terrain guide and use a spare FAT32 card with a partition up to 4 GB. Generate your own TER files for all degree tiles along the route and margins. Copy to root, remount and check hashes. Six local 30 m grid files were verified. With valid GPS check AGL on known ground.

### 3 · Trim and tests

Continuous FW_AUTOTRIM off. MANUAL selects SERVO AUTOTRIM here. This inhibits arming in that position. In flight it may average maneuver inputs over roughly two seconds and change centers. Leaving before disarming discards pending trim. Review this coupling before replicating it.

Disarmed with prop removed, repeat throttle cut, CH5, CH7 and CH8 transitions and LC7 recovery. Never bypass arming checks or induce radio loss in flight. If uncertain, restore your own matching backup, reboot and compare the dump and controls.

## 06　Validation plan and sources

Test features separately before combining. Use simulation for failures, RTH transitions, invalid data and priority changes. Any real tests require an authorized clear site, ample margins and a pilot ready to recover control.

| Phase | What to log or check |
| --- | --- |
| A · R37 | Baseline without glide assist. Matched flights, reciprocal legs, pack, mass, wind and speed. |
| B · SOARING | Confirm actual modes, pitch, I-term, elevons, sink and motor recovery. |
| C · CRUISE | Review cruise separately in simulation. CH8 currently requests terrain as well. |
| D · AGL | Compare estimated AGL against independent data. Record target, minimum, map health and climb authority. |
| E · TRIM | Compare stored centers before and after, separate from servo commands. Change one variable at a time. |

Abort on unexpected modes, oscillation, navigation loss or abnormal motor response. Mark unavailable flight-review.csv fields as unknown. Check Blackbox field availability before each test.

### Build f1cd5c6f references

* [fc/rc_modes.c#L239-L250](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/fc/rc_modes.c#L239-L250)
* [fc/fc_core.c#L344-L349](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/fc/fc_core.c#L344-L349)
* [navigation/navigation.c#L6165-L6169](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/navigation/navigation.c#L6165-L6169)
* [navigation/navigation.c#L6250-L6299](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/navigation/navigation.c#L6250-L6299)
* [terrain/terrain_nav_hold.c#L102-L140](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/terrain/terrain_nav_hold.c#L102-L140)
* [terrain/terrain_nav_hold_core.c#L255-L265](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/terrain/terrain_nav_hold_core.c#L255-L265)
* [terrain/terrain_nav_hold_core.h](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/terrain/terrain_nav_hold_core.h)
* [flight/servos.c#L895-L999](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/flight/servos.c#L895-L999)
* [programming/logic_condition.h](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/programming/logic_condition.h)
* [fc/settings.yaml#L4907-L4919](https://github.com/iNavFlight/inav/blob/f1cd5c6f/src/main/fc/settings.yaml#L4907-L4919)

[Terrain.md](https://github.com/iNavFlight/inav/blob/f1cd5c6f/docs/Terrain.md) · [TBS Chupito](https://www.team-blacksheep.com/product/tbs-chupito-set)The map guide describes an earlier OSD implementation. Control behavior was checked against this build’s code. No TBS or INAV endorsement.

## 07　Review excerpts

### 01-glide

```
aux 4 45 7 1725 1775
aux 6 56 7 1725 1775
logic 0 1 -1 2 1 4 0 989 0
logic 1 1 0 3 1 4 0 1010 0
logic 2 1 1 2 1 5 0 899 0
logic 3 1 2 3 1 5 0 1100 0
logic 4 1 3 3 1 7 0 1900 0
logic 5 1 4 11 2 18 2 24 0
logic 6 1 5 11 3 2 3 0 0
logic 7 1 6 3 1 8 0 1900 0
logic 8 1 -1 38 0 12 0 1000 0
logic 9 1 7 7 2 17 3 6 0
logic 10 1 9 38 0 12 0 1750 0
set nav_fw_soaring_motor_stop = ON
set nav_fw_soaring_pitch_deadband = 3
```

Reference only. Check indices and dependencies before adapting.

### 02-cruise

```
aux 12 53 3 1900 2100
aux 13 70 3 1900 2100
set nav_cruise_lock_on_level = ON
set terrain_enabled = ON
set terrain_nav_min_agl = 5000
set terrain_nav_lookahead = 1000
```

Reference only. Check indices and dependencies before adapting.

## 08　Review excerpts

### 03-trim

```
feature -FW_AUTOTRIM
aux 7 37 0 1900 2100
```

Reference only. Check indices and dependencies before adapting.

### 04-esc

```
serial 6 262144 115200 115200 0 115200
set motor_poles = 14
set osd_video_system = DJI_NATIVE
set esc_sensor_listen_only = ON
```

Reference only. Check indices and dependencies before adapting.