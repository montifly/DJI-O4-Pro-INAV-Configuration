**MONTIFLY　 /　 TBS CHUPITO**

# DJI O4 Pro como receptor y vídeo con OSD de INAV

TBS Lucid H7 Wing Mini · LH7M  
INAV 10.0.0 RC2 · f1cd5c6f · Configurator 10 RC1

[← INAV](ES.md)　[EN](DJI-EN.md)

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

## 01　Tres señales, una unidad aérea

En mi Chupito la O4 Pro entrega los canales de mando a INAV y transmite la imagen a las Goggles 3. La controladora genera los datos del OSD. Ver vídeo por sí solo no confirma que lleguen las órdenes del piloto.

### A　Mando

DJI FPV Remote Controller 3 → O4 Pro → SBUS Fast → **UART1 · Serial RX · SBUS_FAST**

### B　Vídeo

Cámara → O4 Pro → DJI Goggles 3

### C　Datos en pantalla

INAV → **UART3 · MSP DisplayPort · DJI_NATIVE** → O4 Pro → Goggles 3

Lienzo observado de 53 × 20 caracteres. UART6 recibe el GPS u-blox. UART7 escucha la telemetría del ESC. En banco se observaron RPM y temperatura.

Esquema funcional. Antes de conectar, corta la alimentación y verifica en la documentación de tu revisión la tensión, polaridad, masa, señales y orden del conector. No deduzcas los pines por el color del cable. Retira la hélice, conecta las antenas y refrigera la O4 durante las pruebas.

---

x

## 02　Ajustes en las Goggles 3

El piloto identifica tres ajustes clave. Tras restaurar el equipo, vuelve a comprobar los tres.

### SBUS Fast

Selecciona este protocolo en las gafas para que coincida con SBUS_FAST en UART1. En Receptor comprueba ejes, sentido, gas y auxiliares con el ala desarmada.

### Fuente INAV · Lienzo HD

Selecciona la fuente INAV para los símbolos y el lienzo HD para la distribución. Con CH6 centrado, comprueba los cuatro bordes y un dato que cambie en directo.

### CH6 · µs

900–1125 → ALT 1　 /　1500 → normal　 /　1875–2100 → OSD OFF

Límites superiores excluidos. USER1 abarca 900–2100 y está asociado a PINIO1 (47) para la alimentación de vídeo en este montaje. OSD OFF oculta la información. Cortar la alimentación de la O4 también puede dejarte sin mando. Verifica la función eléctrica de tu placa antes de modificar USER1.

---

x

## 03　Diagnóstico en banco

### Hay imagen pero los canales no se mueven

Revisa el enlace del mando, SBUS Fast en ambos extremos, Serial RX en UART1 y la línea SBUS. Si los canales se mueven pero están cruzados, comprueba el mapa AETR.

### Hay mando e imagen pero falta el OSD

Centra CH6. Comprueba elementos activos en el diseño normal, UART3, MSP DisplayPort y DJI_NATIVE. Si aparecen símbolos erróneos o recortes, revisa la fuente y el lienzo.

### Desaparecen imagen y mando

Detén la prueba. Revisa alimentación común, temperatura, conector y USER1 durante el arranque y la reconexión. Si solo falla la imagen, revisa cámara y enlace de vídeo. Antes de volar comprueba por separado la respuesta a pérdida de enlace. El RTH real sigue pendiente.

### [Hoja de pruebas](DJI-check.csv) · [Planeo y crucero](ES.md)

[DJI](https://www.dji.com/support/product/o4-air-unit) enumera las gafas y el mando, exige SBUS y cita Betaflight. [TBS](https://www.team-blacksheep.com/product/tbs-chupito-set) recomienda O4 para vídeo y Crossfire para radio. La integración con INAV es una experiencia independiente.