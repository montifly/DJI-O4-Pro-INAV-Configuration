**MONTIFLY　 /　 TBS CHUPITO**

# DJI O4 Pro as the RC receiver and video link with INAV OSD

TBS Lucid H7 Wing Mini · LH7M  
INAV 10.0.0 RC2 · f1cd5c6f · Configurator 10 RC1

[← INAV](EN.md)　[ES](DJI-ES.md)

## UART · TBS Lucid H7 Wing Mini

| Port | INAV | Device / Dispositivo |
|---|---|---|
| USB VCP | MSP · 115200 | PC |
| UART1 | Serial RX · SBUS_FAST | DJI O4 Pro · RX |
| UART2 | — | Unused / Libre |
| UART3 | MSP DisplayPort · 115200 | DJI O4 Pro · OSD |
| UART4 | — | Unused / Libre |
| UART5 | — | Absent from dump / No figura en el volcado |
| UART6 | UBLOX · AUTO | GPS |
| UART7 | ESC Sensor · Listen only | RPM + °C |
| UART8 | — | Unused / Libre |

```text
DJI FPV Remote Controller 3
            ↓
        O4 Pro ────────────────→ Goggles 3
         │  ↑                    INAV / HD / SBUS Fast
    SBUS │  │ MSP DisplayPort
         ↓  │
      UART1 UART3
    ┌──────────────┐
    │  LH7M · INAV │
    └──────────────┘
      UART6 UART7
         ↑  ↑
       GPS  ESC
```

| INAV | Settings / Ajustes |
|---|---|
| Serial RX | AETR · Inverted OFF · Half Duplex AUTO · SBUS Sync Interval 3000 |
| OSD | DJI_NATIVE · 53 × 20 |
| GPS | Auto Config ON · Auto Baud ON · max 230400 |
| ESC | Listen Only ON · DSHOT300 · 14 poles / polos |

## 01　Three signals, one air unit

On my Chupito the O4 Pro sends pilot inputs to INAV and video to Goggles 3. The flight controller supplies the OSD data. A live picture alone cannot confirm that pilot inputs are reaching INAV.

### A　Control

DJI FPV Remote Controller 3 → O4 Pro → SBUS Fast → **UART1 · Serial RX · SBUS_FAST**

### B　Video

Camera → O4 Pro → DJI Goggles 3

### C　On-screen data

INAV → **UART3 · MSP DisplayPort · DJI_NATIVE** → O4 Pro → Goggles 3

Observed canvas size was 53 × 20 characters. UART6 receives u-blox GPS data. UART7 listens for ESC telemetry. RPM and temperature were observed on the bench.

Functional diagram. Disconnect power and verify voltage, polarity, ground, signals and connector order for your board revision. Wire colours alone cannot identify pins. Remove the propeller, connect the antennas and cool the O4 during bench checks.

---

x

## 02　Goggles 3 settings

The pilot identified three key settings. Recheck all three after restoring the equipment.

### SBUS Fast

Select this protocol in the goggles to match SBUS_FAST on UART1. With the wing disarmed, verify axes, direction, throttle and switches in the Receiver tab.

### INAV font · HD canvas

Select the INAV font for symbols and HD canvas for layout. Centre CH6, check all four edges and verify that a live value updates.

### CH6 · µs

900–1125 → ALT 1　 /　1500 → normal　 /　1875–2100 → OSD OFF

Upper limits are exclusive. USER1 spans 900–2100 and maps to PINIO1 (47) for video power on this build. OSD OFF hides the overlay. Cutting O4 power can also remove control. Verify your board’s electrical function before changing USER1.

---

x

## 03　Bench troubleshooting

### Live video but no channel movement

Check controller linking, Fast SBUS at both ends, Serial RX on UART1 and the SBUS wire. If channels respond on the wrong axes, check the AETR map.

### Control and video work but the overlay is missing

Centre CH6. Check enabled elements in the normal layout, UART3, MSP DisplayPort and DJI_NATIVE. For wrong glyphs or clipping, check font and canvas.

### Video and control disappear together

Stop the test. Check shared power, temperature, connector and USER1 during startup and reconnection. For video loss alone, inspect the camera and video link. Verify link-loss behaviour separately before flight. Actual RTH remains unverified.

### [Test sheet](DJI-check.csv) · [Glide and cruise](EN.md)

[DJI](https://www.dji.com/support/product/o4-air-unit) lists the goggles and controller, requires SBUS and names Betaflight. [TBS](https://www.team-blacksheep.com/product/tbs-chupito-set) recommends O4 for video and Crossfire for radio. This INAV setup is an independent build report.