# DJI O4 Pro as receiver and video link on a TBS Chupito with INAV OSD and Goggles 3

I’m montifly. On my TBS Lucid H7 Wing Mini (LH7M), the O4 Pro carries video and delivers DJI FPV Remote Controller 3 inputs to INAV 10.0.0 RC2 (f1cd5c6f, Configurator 10 RC1).

- Control uses UART1 with Serial RX and SBUS_FAST. I selected SBUS Fast in Goggles 3 too.
- INAV sends MSP DisplayPort over UART3 with DJI_NATIVE. I used the INAV font and HD canvas in the goggles and saw a 53 × 20 grid.
- CH6 selects ALT 1, normal or OSD OFF. USER1 remains assigned across 900–2100 µs to PINIO1 for video power. Losing power to this unit could also mean losing control.

Has anyone checked how USER1 behaves during a receiver reconnect on this board? I’d appreciate a safe bench test that distinguishes a missing overlay from an O4 restart.

I’m also testing throttle-cut NAV COURSE HOLD + SOARING (±3°) in ANGLE. High CH8 requests NAV CRUISE + TERRAIN AGL HOLD and blocks the glide request. With the prop removed, disarmed and without a GPS fix, LC7 changed 1 → 0 → 1 while CH12 stayed at 1000 µs. Only ANGLE was observed.

Would you change the CH8 interlock if cruise is requested but navigation is unavailable? Flight transitions, motor response, RTH and terrain clearance remain unverified. Earlier flight statistics are background only.

— montifly
