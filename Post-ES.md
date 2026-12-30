# DJI O4 Pro como receptor y enlace de vídeo en la TBS Chupito con OSD de INAV y Goggles 3

Soy montifly. En mi TBS Lucid H7 Wing Mini (LH7M), la O4 Pro transmite el vídeo y entrega las órdenes del DJI FPV Remote Controller 3 a INAV 10.0.0 RC2 (f1cd5c6f, Configurator 10 RC1).

- Para el mando uso UART1 con Serial RX y SBUS_FAST. También seleccioné SBUS Fast en las Goggles 3.
- INAV envía MSP DisplayPort por UART3 con DJI_NATIVE. Con fuente INAV y lienzo HD en las gafas observé una cuadrícula de 53 × 20.
- CH6 selecciona ALT 1, normal u OSD OFF. USER1 sigue asignado de 900 a 2100 µs a PINIO1 para alimentar el vídeo. Si la unidad pierde alimentación, también podría perder el mando.

¿Alguien ha comprobado cómo responde USER1 al reconectar el receptor en esta placa? Me interesa una prueba segura de banco que distinga la desaparición del OSD de un reinicio de la O4.

También estoy probando NAV COURSE HOLD + SOARING (±3°) al cortar gas en ANGLE. CH8 alto solicita NAV CRUISE + TERRAIN AGL HOLD y bloquea la solicitud de planeo. Sin hélice, desarmado y sin posición GPS válida, LC7 cambió de 1 a 0 y volvió a 1. CH12 permaneció a 1000 µs. Solo observé ANGLE.

¿Cambiaríais el bloqueo por CH8 si se solicita crucero sin navegación disponible? Falta validar en vuelo las transiciones, la respuesta del motor, el RTH y la separación del terreno. Las estadísticas anteriores solo sirven de referencia.

— montifly
