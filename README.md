# DJI O4 Pro + INAV · TBS Chupito

**[English guide](DJI-EN.md) · [Guía en español](DJI-ES.md) · [INAV Discussion #12412](https://github.com/iNavFlight/inav/discussions/12412)**

## DJI O4 Pro receiver, video and OSD setup

I use a DJI FPV Remote Controller 3 and Goggles 3 with a TBS Lucid H7 Wing Mini (LH7M). The O4 Pro handles both control and video. INAV generates the overlay.

| Signal | INAV 10.0.0 RC2 · f1cd5c6f | Goggles 3 |
|---|---|---|
| Control | UART1 · Serial RX · SBUS_FAST | SBUS Fast |
| OSD | UART3 · MSP DisplayPort · DJI_NATIVE | INAV font · HD canvas |
| Video | O4 Pro camera link | Check live picture |

**Check control separately.** Removing O4 power can also interrupt pilot inputs. The [wiring overview and troubleshooting guide](DJI-EN.md) describes signal paths for this build. Verify the pinout for your board revision. Remove the propeller for bench tests.

[Glide and terrain cruise experiments](EN.md) · [Bench checklist](DJI-check.csv) · [Community post](Post-EN.md)

The new mode logic was checked disarmed without GPS fix. Flight validation is pending. Earlier flight data are for context only.

## Configuración DJI O4 Pro en INAV como receptor, vídeo y OSD

En mi TBS Chupito uso la O4 Pro con el DJI FPV Remote Controller 3 y las Goggles 3. La TBS Lucid H7 Wing Mini recibe el mando por UART1 y envía el OSD por UART3.

| Señal | Ajustes en INAV | Ajustes en las Goggles 3 |
|---|---|---|
| Mando | UART1 · Serial RX · SBUS_FAST | SBUS Fast |
| OSD | UART3 · MSP DisplayPort · DJI_NATIVE | Fuente INAV · lienzo HD |
| Vídeo | Enlace de cámara O4 Pro | Comprobar imagen en directo |

**Comprueba el mando por separado.** Cortar la alimentación de la O4 también puede interrumpir el mando. La [guía de puertos UART y diagnóstico](DJI-ES.md) muestra las señales de este montaje. Verifica los pines de tu revisión de placa y retira la hélice para las pruebas de banco.

[Planeo y crucero sobre el terreno](ES.md) · [Hoja de banco](DJI-check.csv) · [Texto para la comunidad](Post-ES.md)

La nueva lógica se comprobó en banco sin armar y sin posición GPS válida. La validación en vuelo sigue pendiente. Los datos anteriores solo sirven de referencia.

## Files / Archivos

- HTML · Download and open locally for charts / Descarga y abre en el navegador para ver las gráficas.
- [01](01-glide.md) · [02](02-cruise.md) · [03](03-trim.md) · [04](04-esc.md) · Review only. Do not paste into a controller / Solo para revisión. No pegar en la placa.
- [Bench / Banco](bench.csv) · [Glides / Planeos](baseline-glides.csv) · [Energy / Consumo](baseline-power.csv) · [Blank flight worksheet / Plantilla de vuelo](flight-review.csv). Keep individual trim values private / Mantén privados los centros individuales.

Independent build by [montifly](https://github.com/montifly) · [DJI](https://www.dji.com/support/product/o4-air-unit) · [TBS](https://www.team-blacksheep.com/product/tbs-chupito-set)
