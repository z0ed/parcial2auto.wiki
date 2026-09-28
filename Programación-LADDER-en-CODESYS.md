# 5. Programación LADDER en CODESYS (control por tiempo)

Programa: `PLC_PRG` en lenguaje LD (IEC 61131-3), ejecutado por la `MainTask` cíclica. Los networks se ejecutan en orden, de arriba hacia abajo, en cada ciclo de scan.

Notación: `[ X ]` contacto NA · `[/X]` contacto NC · `( X )` bobina · `(S X)` bobina Set · `(R X)` bobina Reset.

> Inserten aquí una captura de cada bloque de networks: `![N1-N5](imagenes/ladder_n1_n5.png)`

## Bloque A – Comandos y seguridad

| N | Lógica | Explicación |
|---|---|---|
| 1 | `[ESTOP] [/HMI_ESTOP] → (SAFETY_OK)` | Cadena de seguridad. `ESTOP` es NC: vale TRUE sin presionar |
| 2 | `[START_PB] OR [HMI_START] → (START_CMD)` | Unifica START físico y del HMI |
| 3 | `[/STOP_PB] OR [HMI_STOP] → (STOP_CMD)` | `STOP_PB` es NC: presionado = FALSE, por eso el contacto negado |
| 4 | `([RESET_PB] OR [HMI_RESET]) [/RUN] → (RESET_CMD)` | RESET solo tiene efecto con la máquina detenida |
| 5 | `[RESET_CMD] [DONE] → (DAY_RESET)` | Reinicio del día solo si se cumplió la meta (un E-STOP no borra el conteo) |

## Bloque B – Fallas y marcha

| N | Lógica | Explicación |
|---|---|---|
| 6 | `[/SAFETY_OK] → (S FAULT)` | Emergencia: la falla queda enclavada |
| 7 | `[RESET_CMD] [SAFETY_OK] → (R FAULT)` | La falla solo se reconoce con el hongo liberado |
| 8 | `[DAY_RESET] → (R DONE)` | Borra la meta cumplida |
| 9 | `[START_CMD] [/STOP_CMD] [/FAULT] [/DONE] → (S RUN)` | Arranque, bloqueado si hay falla, meta cumplida o STOP presionado |
| 10 | `[RUN] [/FILLING] [/CHANGING] → (S FILLING)` | En el primer arranque se entra a la etapa de llenado |
| 11 | `[STOP_CMD] OR [FAULT] OR [DONE] → (R RUN)` | Parada / pausa |

## Bloque C – Secuencia controlada por tiempo

| N | Lógica | Explicación |
|---|---|---|
| 12 | `[RUN] [FILLING] [/T_FEED.Q] → T_FEED (TON, PT := PT_FRUIT)` | Temporizador que se reinicia solo: genera un pulso de un scan cada `PT_FRUIT` = "llegó una mandarina" |
| 13 | `C_FRUIT (CTU): CU := T_FEED.Q, RESET := T_BOX.Q, PV := FRUITS_PER_BOX` | Cuenta mandarinas; se reinicia al terminar el cambio de caja |
| 14 | `[C_FRUIT.Q] [FILLING] → (R FILLING), (S CHANGING)` | Caja llena: pasa a cambio de caja |
| 15 | `[RUN] [CHANGING] → T_BOX (TON, PT := PT_BOX)` | Tiempo de cambio de caja |
| 16 | `[T_BOX.Q] → (R CHANGING), (S FILLING)` | Caja cambiada: vuelve a llenado |
| 17 | `C_BOX (CTU): CU := T_BOX.Q, RESET := DAY_RESET, PV := BOX_TARGET` | Cuenta cajas completadas |
| 18 | `[C_BOX.Q] → (S DONE)` | Meta diaria cumplida |

## Bloque D – Salidas

| N | Lógica | Explicación |
|---|---|---|
| 19 | `[RUN] [FILLING] → (M1_BELT1)` | Banda 1 |
| 20 | `[RUN] [CHANGING] → (M2_BELT2)` | Banda 2 |
| 21 | `[RUN] → (H_GREEN)` | Luz verde: en marcha |
| 22 | `[FAULT] → (H_RED)` | Luz roja: falla |

## Bloque E – Animación del HMI

| N | Lógica | Explicación |
|---|---|---|
| 23 | `TIME_TO_INT(T_FEED.ET) → FRUIT_MS` | Tiempo transcurrido de la mandarina en ms |
| 24 | `DIV(FRUIT_MS, 10) → FRUIT_X` | Posición de la mandarina en pantalla |
| 25 | `TIME_TO_INT(T_BOX.ET) → BOX_MS` | Tiempo transcurrido del cambio de caja en ms |
| 26 | `DIV(BOX_MS, 10) → BOX_X` | Posición de la caja en pantalla |

## Decisiones de diseño relevantes

- **Pulso de un scan (N12–N13):** cuando `T_FEED` termina, `Q` es TRUE durante un solo ciclo. En el siguiente, el contacto `[/T_FEED.Q]` abre la entrada, el temporizador se reinicia y vuelve a contar. Así `C_FRUIT` suma exactamente 1 por mandarina.
- **Orden de los networks (N13 con N16):** `C_FRUIT` se reinicia con `T_BOX.Q`, que sigue en TRUE al inicio del scan siguiente. El conteo queda en 0 antes de que N14 lo evalúe, lo que evita transiciones dobles.
- **Bobinas Set/Reset:** los estados se mantienen aunque desaparezca la condición que los activó (enclavamiento), y una pausa conserva la etapa.
- **Contactos NC en STOP y E-STOP:** un cable roto se interpreta igual que un pulsador presionado (falla segura).
- **Toda la lógica, incluida la animación del HMI, está en LADDER**, como exige el enunciado.
