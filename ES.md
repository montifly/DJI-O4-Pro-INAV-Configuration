**MONTIFLY　 /　 TBS CHUPITO　 ·　 0.1**

# Planeo automático y crucero sobre el terreno

INAV 10.0.0 RC2 · f1cd5c6f · LH7M  
Integración y pruebas de banco · montifly　 [English](EN.md)[DJI O4 Pro como receptor y vídeo con OSD de INAV →](DJI-ES.md)

## 01　Qué se ha comprobado

Propuesta independiente para revisión. Ala desarmada, hélice retirada, batería 3S y sin posición GPS válida. No se han validado en vuelo el cambio de modos, el control del motor, el RTH ni la separación del terreno.

El objetivo es poder soltar gas en ANGLE para planear sin perder la trayectoria y reservar un botón para solicitar crucero con seguimiento del relieve. La integración usa funciones existentes de INAV.

TBS Lucid H7 Wing Mini, configurador 10 RC1, DJI O4 Pro, Goggles 3 y DJI FPV Remote Controller 3. GPS u-blox, DPS310, sin magnetómetro, pitot virtual. Un motor DSHOT300 y dos elevones. Para próximos vuelos se prevén la hélice R37 y baterías 4S de 2200 o 2300 mAh.

### CH8 y permiso de planeo · 39 s

Con CH5 y gas a 1000 µs y CH7 a 1500, CH8 se mantuvo alto entre dos pulsaciones. LC7 pasó de 1 a 0 y volvió a 1. CH12 siguió en 1000 µs porque el ala estaba desarmada. El único modo de vuelo observado fue ANGLE. La gráfica une cambios registrados, con tiempos redondeados al segundo.

## 02　Mando y prioridades

| Entrada | Rango en µs | Función solicitada |
| --- | --- | --- |
| AETR | CH1–4 | Alabeo, cabeceo, gas, guiñada. En la lógica interna el gas es RC4. |
| CH5 | 900–1150 / 1300–1675 / 1875–2100 | ANGLE / HORIZON / MANUAL |
| CH5 | 1900–2100 | SERVO AUTOTRIM |
| CH6 | 900–1125 / 1875–2100 | OSD ALT 1 / OSD OFF · USER1 900–2100 |
| CH7 | 1900–2100 | NAV RTH + BEEPER |
| CH8 | 1900–2100 | NAV CRUISE + TERRAIN AGL HOLD |
| CH9 | 1900–2100 | ARM |
| CH12 | 1725–1775 | NAV COURSE HOLD + SOARING |

El extremo superior de cada rango AUX está excluido. Comprueba los canales reales de tu receptor, incluidos los estados de arranque, reconexión y pérdida de señal. CH12 se sobrescribe internamente. USER1 está asociado a PINIO1. Revisa la alimentación del vídeo antes de modificarlo.

CH8 alto solicita crucero desde ANGLE o HORIZON. El crucero fuerza la estabilización ANGLE. MANUAL impide entrar en crucero, pero la solicitud persiste mientras CH8 siga alto. Desactiva CH8 antes de cambiar de modo o salir de RTH. El bloqueo del planeo depende del botón incluso si el GPS impide entrar en crucero.

El failsafe está configurado como RTH. CH7 no tiene retardo añadido. El lanzamiento asistido y AIRMODE permanecen habilitados. No se ha probado la recuperación real tras una pérdida de enlace.

## 03　Lógica de planeo y control de altura

| Línea | Condición o acción |
| --- | --- |
| 0–1 | 990 ≤ RC4 ≤ 1009 µs |
| 2–3 | 900 ≤ CH5 < 1100 µs |
| 4 | CH7 < 1900 µs |
| 5–6 | Excluir lanzamiento, failsafe y RTH. |
| 7 | CH8 < 1900 µs |
| 8 | CH12 a 1000 µs por defecto. |
| 9 | Requiere LC7, armado y ANGLE activo. |
| 10 | Si LC9 se cumple, CH12 pasa a 1750 µs. |

Al recuperar gas, la solicitud desaparece. El umbral de planeo difiere de min_check (1100 µs). Verifica la transición de motor por separado. SOARING solicita parada del motor y permite ±3° de cabeceo con los sticks centrados. Hace falta navegación válida y COURSE HOLD efectivo. No hay garantía de que se active al mover el mando.

En crucero, el alabeo permite cambiar la trayectoria. Al centrarlo, INAV espera la nivelación para fijar el nuevo curso. El seguimiento del terreno requiere crucero 3D y datos válidos. El modelo del terreno no incorpora de forma fiable árboles, edificios ni tendidos.

50 m es el mínimo de referencia. Al capturar a 50 m o menos, el objetivo inicial es 60 m. Por encima se captura la altura AGL actual. El alcance configurado de 1000 m se limita por la caché, la velocidad y un horizonte de 35 s. Ni el ascenso ni el margen real están garantizados.

## 04　Blackbox anterior a los cambios

36 tramos de al menos cinco segundos en tres registros. Medianas por tramo, con descenso positivo. Los 18 tramos ANGLE proceden del mismo registro. Las velocidades son GPS, no velocidades del aire.

| Modo | n | s | Cabeceo ° | km/h | Descenso m/s |
| --- | --- | --- | --- | --- | --- |
| ANGLE | 18 | 9.16 | -0.04 | 25.02 | 1.57 |
| HORIZON | 18 | 9.30 | -0.50 | 54.55 | 1.23 |

### Descenso mediano · m/s

ANGLE → 1.57

HORIZON → 1.23

### Energía por distancia GPS · Wh/km

R37 → 1.19

6×4.5 → 1.49

Cuatro registros con la original, uno parcial, y tres con la bipala. Energía integrada de tensión y corriente dividida por distancia GPS acumulada en cada grupo. Los conjuntos de consumo y planeo son distintos.

Los perfiles de vuelo, las baterías y el viento no se controlaron. Estos datos no permiten atribuir causalidad a la hélice ni evaluar el nuevo planeo. Las órdenes de los servos no son sus centros guardados.

Datos adjuntos · bench.csv, baseline-glides.csv y baseline-power.csv. Los identificadores son locales a cada tabla.

## 05　Adaptación, pruebas y recuperación

### 1 · Copia y compatibilidad

Exporta version, status, dump all y diff all antes de modificar nada. Conserva el firmware y la tarjeta originales. Compara los índices AUX y LC, salidas, sentidos, centros, alimentación, armado y failsafe. Los cuatro extractos comentados forman una referencia interdependiente. No los ejecutes como un script.

### 2 · Equipo y mapas

UART1 SBUS Fast, UART3 MSP DisplayPort, UART6 GPS y UART7 ESC solo escucha. DJI_NATIVE, lienzo HD y fuente INAV en gafas. Se observaron RPM y temperatura en banco. Verificar los polos del motor propio antes de interpretar RPM. El contador I²C mostró 50 errores. Investigar si aumenta y comprobar los sensores.

Para esta revisión usa la guía Terrain del mismo commit y una tarjeta de repuesto FAT32 con partición de hasta 4 GB. Genera archivos TER propios para todos los grados que atraviese la ruta y sus márgenes. Copia a la raíz, vuelve a montar y verifica hashes. Se comprobaron seis archivos locales de malla de 30 m. Con GPS válido confirma en suelo conocido que AGL sea coherente.

### 3 · Autotrim y pruebas

FW_AUTOTRIM continuo desactivado. En este montaje MANUAL selecciona SERVO AUTOTRIM. Impide armar en esa posición. En vuelo puede promediar maniobras durante unos dos segundos y cambiar los centros. Salir antes de desarmar descarta el ajuste pendiente. Revisar esta asociación antes de replicarla.

Sin hélice y desarmado, repetir gas mínimo, cambios de CH5, CH7 y CH8 y retorno de LC7. No forzar armado ni simular fallo de radio en vuelo. Si hay dudas, volver a la copia propia con la misma versión, reiniciar y comparar el volcado y mandos.

## 06　Validación pendiente y fuentes

Separar ensayos antes de combinar funciones. Usar simulación para fallos, entrada y salida de RTH, datos inválidos y cambios de prioridad. Para pruebas reales utilizar un área autorizada, despejada, con margen suficiente y un piloto preparado para recuperar el control.

| Fase | Qué registrar o revisar |
| --- | --- |
| A · R37 | Referencia sin asistencia de planeo. Vuelos comparables, pasadas recíprocas, batería, masa, viento y velocidad. |
| B · SOARING | Confirmar modos efectivos, cabeceo, integral, elevones, descenso y recuperación del motor. |
| C · CRUISE | Revisar el crucero por separado en simulación. En la configuración actual CH8 solicita también terreno. |
| D · AGL | Contrastar AGL estimada con referencia independiente. Registrar objetivo, mínimo, calidad del mapa y ascenso disponible. |
| E · TRIM | Comparar centros guardados antes y después, separados de las órdenes de servo. Cambiar una sola variable. |

Interrumpir ante modo inesperado, oscilaciones, pérdida de navegación o respuesta anómala del motor. Una celda sin datos en flight-review.csv se marca como desconocida. Revisar canales disponibles en Blackbox antes de cada ensayo.

### Fuentes de la revisión f1cd5c6f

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

[Terrain.md](https://github.com/iNavFlight/inav/blob/f1cd5c6f/docs/Terrain.md) · [TBS Chupito](https://www.team-blacksheep.com/product/tbs-chupito-set)La guía de mapas describe una implementación anterior para OSD. Para la lógica de control se consultó el código de esta compilación. Sin aval oficial de TBS o INAV.

## 07　Extractos de revisión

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

Solo referencia. Verificar índices y dependencias antes de adaptar.

### 02-cruise

```
aux 12 53 3 1900 2100
aux 13 70 3 1900 2100
set nav_cruise_lock_on_level = ON
set terrain_enabled = ON
set terrain_nav_min_agl = 5000
set terrain_nav_lookahead = 1000
```

Solo referencia. Verificar índices y dependencias antes de adaptar.

## 08　Extractos de revisión

### 03-trim

```
feature -FW_AUTOTRIM
aux 7 37 0 1900 2100
```

Solo referencia. Verificar índices y dependencias antes de adaptar.

### 04-esc

```
serial 6 262144 115200 115200 0 115200
set motor_poles = 14
set osd_video_system = DJI_NATIVE
set esc_sensor_listen_only = ON
```

Solo referencia. Verificar índices y dependencias antes de adaptar.