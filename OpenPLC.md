# 7. Prototipo físico con OpenPLC y circuito eléctrico

> **Estado:** [completar con fotos, pines definitivos y capturas del programa en OpenPLC Editor].

## Hardware

| Cant. | Componente | Función |
|---|---|---|
| 1 | Arduino Mega 2560 con runtime OpenPLC | PLC |
| 1 | Fuente 12 V / 2–5 A | Alimentación de los motores (a través del L9110S) |
| 1 | Driver de motores L9110S (doble puente H, 2,5–12 V, 800 mA por canal) | Maneja los dos motores de 12 V a partir de las salidas del PLC |
| 2 | Motorreductor DC 12 V (JGA25-370, 60–100 RPM) | Bandas 1 y 2 |
| 2 | Sensor IR de obstáculos FC-51 | Sensor 1: mandarina que cae en la caja (`S_FRUIT`) · Sensor 2: caja en posición (`S_BOX`) |
| 4 | Pulsadores NA de 4 patas (táctiles) | START, STOP, E-STOP, RESET |
| 2 | LED verde y LED rojo (5 mm) + resistencias de 220 Ω | Luces piloto: en marcha / falla |
| — | Resistencias 10 kΩ, borneras, cables | Pull-down de entradas |

## Asignación de entradas y salidas

Mapa de pines de OpenPLC para Arduino Mega (definido en el HAL `mega_due.cpp` del OpenPLC Editor). Las entradas se configuran como `INPUT` sin pull-up interno, por eso cada entrada lleva una resistencia externa de 10 kΩ.

| Variable | Dirección OpenPLC | Pin Arduino Mega | Dispositivo |
|---|---|---|---|
| `START_PB` | %IX0.0 | 62 (A8) | Pulsador NA con pull-down |
| `STOP_PB` | %IX0.1 | 63 (A9) | Pulsador NA a GND con pull-up (lógica NC) |
| `ESTOP` | %IX0.2 | 64 (A10) | Pulsador NA a GND con pull-up (lógica NC) |
| `RESET_PB` | %IX0.3 | 65 (A11) | Pulsador NA con pull-down |
| `S_FRUIT` | %IX0.4 | 66 (A12) | Sensor IR 1 FC-51 – fruta (activo en bajo) |
| `S_BOX` | %IX0.5 | 67 (A13) | Sensor IR 2 FC-51 – caja (activo en bajo) |
| `M1_BELT1` | %QX0.0 | 14 | L9110S A-1A → MOTOR A (banda 1) |
| `M2_BELT2` | %QX0.1 | 15 | L9110S B-1A → MOTOR B (banda 2) |
| `H_GREEN` | %QX0.2 | 16 | 220 Ω → LED verde → GND |
| `H_RED` | %QX0.3 | 17 | 220 Ω → LED rojo → GND |

## Diagrama de conexiones

![Diagrama de conexiones](diagrama_conexiones.png)

> Suban la imagen `diagrama_conexiones.png` arrastrándola a esta página en el editor de GitHub; reemplace esta línea y la de arriba por el enlace que genera GitHub.

Criterios de conexión:

- **START y RESET (pull-down):** 5 V → pulsador → pin, con resistencia de 10 kΩ del pin a GND. Sin presionar = FALSE; presionado = TRUE.
- **STOP y E-STOP (pull-up, lógica NC):** 5 V → resistencia de 10 kΩ → pin, y el pulsador del pin a GND. Sin presionar = TRUE; presionado = FALSE. Así el programa es el mismo que con contactos NC. Limitación: si el cable se suelta, el pin sigue en TRUE (no es falla segura); con un hongo NC industrial sí lo sería.
- **Pulsadores de 4 patas:** usar dos patas en diagonal.
- **Sensores FC-51 (fruta y caja):** VCC y GND a los rieles, OUT directo al pin (sin resistencia). Salida activa en bajo; se invierte en el LADDER (`FRUIT_DET` y `BOX_DET`).
- **Motores (driver L9110S):** pin 14 → A-1A y pin 15 → B-1A; A-1B y B-1B a GND (un solo sentido de giro). VCC del driver a la fuente de 12 V (+) y GND del driver a la fuente (−) y al GND del Arduino. Bornera MOTOR A → motor de la banda 1; MOTOR B → motor de la banda 2. El driver soporta 800 mA continuos por canal.
- **Luces piloto:** pin → resistencia de 220 Ω → LED → GND.
- **Sensores:** alimentados con el 5 V del Arduino.
- **Tierra común** entre el Arduino, el L9110S y la fuente de 12 V.
- El Arduino **no** alimenta los motores: solo envía la señal de control al L9110S.

## Cambios del programa respecto a CODESYS (control por sensores)

| Parte | CODESYS | OpenPLC |
|---|---|---|
| Llegada de mandarina | `T_FEED` | Sensor IR `S_FRUIT` (invertido en `FRUIT_DET`) → CU de `C_FRUIT` |
| Caja en posición | `T_BOX` | Flanco ascendente de `BOX_DET` (sensor IR de caja) durante `CHANGING` |
| Enclavamiento | — | `M1_BELT1 = RUN AND FILLING AND BOX_DET` (la banda 1 no se mueve sin caja) |
| Vigilancia (anomalías) | — | TON de 15 s: sin mandarina durante FILLING → `FAULT`; TON de 10 s: sin caja durante CHANGING → `FAULT` |
| HMI | Visualización | Sin HMI; panel físico y monitoreo del runtime OpenPLC |

## Programa LADDER en OpenPLC (control por sensores)

POU `Empaque` (Program, LD), tarea cíclica de 20 ms. Los peldaños se ejecutan de arriba hacia abajo.

Notación: `[X]` contacto normal · `[/X]` contacto negado · `[↑X]` contacto de flanco ascendente · `(X)` bobina · `(S X)` Set · `(R X)` Reset.

```
── SEGURIDAD Y ACONDICIONAMIENTO DE SENSORES ─────────────────────────────
R1   [ESTOP]─────────────────────────────────────────────(SAFETY_OK)
R2   [/SAFETY_OK]────────────────────────────────────────(S FAULT)
R3   [/S_FRUIT]──────────────────────────────────────────(FRUIT_DET)     sensor fruta activo en bajo
R4   [/S_BOX]──────────────────────────────────────────(BOX_DET)         sensor caja activo en bajo

── COMANDOS Y FALLAS ──────────────────────────────────────────────────────
R5   [RESET_PB]──[/RUN]──────────────────────────────────(RESET_CMD)
R6   [RESET_CMD]──[DONE]─────────────────────────────────(DAY_RESET)
R7   [RESET_CMD]──[SAFETY_OK]────────────────────────────(R FAULT)
R8   [DAY_RESET]─────────────────────────────────────────(R DONE)

── MARCHA Y PARADA ────────────────────────────────────────────────────────
R9   [START_PB]──[STOP_PB]──[/FAULT]──[/DONE]────────────(S RUN)         STOP_PB normal = no presionado
R10  [RUN]──[/FILLING]──[/CHANGING]──[BOX_DET]─────────────(S FILLING)     arranque con caja
R11  [RUN]──[/FILLING]──[/CHANGING]──[/BOX_DET]────────────(S CHANGING)    arranque sin caja: traer una
R12  [/STOP_PB]──────────────────────────────────────────(R RUN)
R13  [FAULT]─────────────────────────────────────────────(R RUN)
R14  [DONE]──────────────────────────────────────────────(R RUN)

── SECUENCIA POR SENSORES ─────────────────────────────────────────────────
R15  [RUN]──[FILLING]──[FRUIT_DET]──CU┌─────────┐Q──────(BOX_FULL)
                        CHANGING───R  │ C_FRUIT │
                  FRUITS_PER_BOX───PV └── CTU ──┘
R16  [BOX_FULL]──[FILLING]───────────────────────────────(S CHANGING)
R17  [BOX_FULL]──[CHANGING]──────────────────────────────(R FILLING)     R16 y R17 en este orden
R18  [BOX_FULL]─────────────────────CU┌─────────┐Q──────(DAY_GOAL)
                       DAY_RESET───R  │  C_BOX  │
                      BOX_TARGET───PV └── CTU ──┘
R19  [DAY_GOAL]──────────────────────────────────────────(S DONE)
R20  [RUN]──[CHANGING]──[↑BOX_DET]─────────────────────────(BOX_ARRIVED)   flanco ascendente
R21  [BOX_ARRIVED]───────────────────────────────────────(R CHANGING)
R22  [BOX_ARRIVED]───────────────────────────────────────(S FILLING)

── VIGILANCIA (ANOMALÍAS) ─────────────────────────────────────────────────
R23  [RUN]──[FILLING]──[/FRUIT_DET]──IN┌──────────┐Q────(WD_FRUIT_ALARM)
                              T#15s──PT│ WD_FRUIT │
                                       └── TON ───┘
R24  [RUN]──[CHANGING]───────────────IN┌──────────┐Q────(WD_BOX_ALARM)
                              T#10s──PT│  WD_BOX  │
                                       └── TON ───┘
R25  [WD_FRUIT_ALARM]────────────────────────────────────(S FAULT)
R26  [WD_BOX_ALARM]──────────────────────────────────────(S FAULT)

── SALIDAS ────────────────────────────────────────────────────────────────
R27  [RUN]──[FILLING]──[BOX_DET]───────────────────────────(M1_BELT1)      banda 1 solo con caja
R28  [RUN]──[CHANGING]───────────────────────────────────(M2_BELT2)
R29  [RUN]───────────────────────────────────────────────(H_GREEN)
R30  [FAULT]─────────────────────────────────────────────(H_RED)
```

> Inserten capturas del programa en OpenPLC Editor.
<img width="537" height="642" alt="imagen" src="https://github.com/user-attachments/assets/413c70f8-c7e8-4e41-8fcc-878bd8c1ae81" />
