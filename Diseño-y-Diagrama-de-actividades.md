 Diseño: secuencia y diagrama de actividades

# 3. Diseño: secuencia y diagrama de actividades

## Estados del proceso

| Estado | Variable | Qué ocurre |
|---|---|---|
| En marcha | `RUN` | Habilita las salidas |
| Llenando caja | `FILLING` | Banda 1 encendida, se cuentan mandarinas |
| Cambiando caja | `CHANGING` | Banda 2 encendida, se retira la caja llena y llega una vacía |
| Falla | `FAULT` | Todo detenido, luz roja; requiere RESET |
| Meta cumplida | `DONE` | Todo detenido al completar las cajas del día; requiere RESET |

Una vez iniciado el proceso, siempre está activa exactamente una etapa (`FILLING` o `CHANGING`). La etapa se conserva durante una pausa (STOP) o una emergencia, para continuar donde iba.

## Flujo de acciones

1. **Arranque:** START (físico o HMI) sin falla ni meta cumplida → `RUN = 1`, `FILLING = 1`, luz verde, banda 1.
2. **Llenado:** cada `PT_FRUIT` llega una mandarina y `C_FRUIT` suma 1. En el prototipo, cada flanco del sensor IR suma 1.
3. **Caja llena:** `C_FRUIT` = 50 → `FILLING = 0`, `CHANGING = 1`; se apaga la banda 1 y se enciende la banda 2.
4. **Cambio de caja:** después de `PT_BOX` (o cuando el sensor IR de caja detecta la caja nueva) → `CHANGING = 0`, `FILLING = 1`, `C_FRUIT = 0`, `C_BOX + 1`.
5. **Meta diaria:** `C_BOX` = 100 → `DONE = 1`, se detiene todo. RESET reinicia el conteo del día.
6. **STOP:** pausa; se conservan etapa y contadores. START reanuda.
7. **E-STOP:** falla enclavada, todo apagado, luz roja. Para salir: liberar el hongo + RESET, y luego START.

## Diagrama de actividades

```mermaid
flowchart TD
    A([Encendido: todo apagado]) --> B{START y sin falla?}
    B -- No --> B
    B -- Sí --> C[RUN=1, FILLING=1<br/>Luz verde ON, M1 ON]
    C --> D[T_FEED cuenta PT_FRUIT<br/>o sensor IR detecta mandarina]
    D --> E[C_FRUIT + 1]
    E --> F{C_FRUIT = 50?}
    F -- No --> D
    F -- Sí --> G[FILLING=0, CHANGING=1<br/>M1 OFF, M2 ON]
    G --> H[T_BOX cuenta PT_BOX<br/>o sensor IR detecta caja]
    H --> I[C_FRUIT = 0, C_BOX + 1<br/>M2 OFF]
    I --> J{C_BOX = 100?}
    J -- No --> C
    J -- Sí --> K[DONE=1, RUN=0<br/>todo OFF]
    K --> L{RESET?}
    L -- Sí --> B

    X[/E-STOP presionado/] -.-> Y[FAULT=1, RUN=0<br/>todo OFF, luz roja ON]
    Y -.-> Z{Hongo liberado + RESET?}
    Z -. Sí .-> B
    S[/STOP presionado/] -.-> P[RUN=0: pausa<br/>se conservan estado y conteo]
    P -.-> B
```

## Diferencias entre las dos versiones

| Paso | CODESYS (control por tiempo) | OpenPLC (control por sensores) |
|---|---|---|
| Llegada de mandarina | Temporizador `T_FEED` | Sensor IR + `R_TRIG` |
| Caja en posición | Temporizador `T_BOX` | Sensor IR de caja + flanco ascendente |
| Fallas | Parada de emergencia | Parada de emergencia + vigilancia: no llega fruta en 15 s, no llega caja en 10 s |
| Enclavamiento de caja | Condición inicial de operación | Banda 1 solo se mueve si el sensor IR de caja detecta la caja |

