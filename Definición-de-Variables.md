 Definición de variables

Atributos: **Entrada**, **Salida**, **Relé interno**, **Tiempo**, **Contador** (y *Parámetro* para constantes de configuración).

## Entradas

| Nombre | Atributo | Tipo | Descripción |
|---|---|---|---|
| `START_PB` | Entrada | BOOL | Pulsador verde de arranque, contacto NA |
| `STOP_PB` | Entrada | BOOL | Pulsador de parada con lógica **NC** (TRUE = no presionado) |
| `ESTOP` | Entrada | BOOL | Parada de emergencia con lógica **NC** (TRUE = no presionado) |
| `RESET_PB` | Entrada | BOOL | Pulsador de rearme, contacto NA |
| `HMI_START` | Entrada (HMI) | BOOL | Botón START del HMI (momentáneo) |
| `HMI_STOP` | Entrada (HMI) | BOOL | Botón STOP del HMI (momentáneo) |
| `HMI_ESTOP` | Entrada (HMI) | BOOL | Botón E-STOP del HMI (enclavado, como el hongo real) |
| `HMI_RESET` | Entrada (HMI) | BOOL | Botón RESET del HMI (momentáneo) |
| `S_FRUIT` | Entrada | BOOL | *(Solo prototipo)* Sensor IR a la salida de la banda 1 |
| `S_BOX` | Entrada | BOOL | *(Solo prototipo)* Sensor IR de caja (FC-51), activo en bajo |
| `BOX_DET` | Relé interno | BOOL | *(Solo prototipo)* Caja en posición (`S_BOX` invertido) |

## Salidas

| Nombre | Atributo | Tipo | Descripción |
|---|---|---|---|
| `M1_BELT1` | Salida | BOOL | Motor de la banda 1 (mandarinas) |
| `M2_BELT2` | Salida | BOOL | Motor de la banda 2 (cajas) |
| `H_GREEN` | Salida | BOOL | Luz piloto verde: proceso en marcha |
| `H_RED` | Salida | BOOL | Luz piloto roja: falla / anomalía |

## Relés internos

| Nombre | Atributo | Tipo | Descripción |
|---|---|---|---|
| `SAFETY_OK` | Relé interno | BOOL | Cadena de seguridad correcta (E-STOP físico y HMI liberados) |
| `START_CMD` | Relé interno | BOOL | Comando START (físico OR HMI) |
| `STOP_CMD` | Relé interno | BOOL | Comando STOP (físico OR HMI) |
| `RESET_CMD` | Relé interno | BOOL | Comando RESET, válido solo con la máquina detenida |
| `DAY_RESET` | Relé interno | BOOL | RESET con meta cumplida: reinicia el conteo del día |
| `RUN` | Relé interno | BOOL | Proceso en marcha |
| `FILLING` | Relé interno | BOOL | Etapa: llenando caja |
| `CHANGING` | Relé interno | BOOL | Etapa: cambiando caja |
| `FAULT` | Relé interno | BOOL | Falla enclavada |
| `DONE` | Relé interno | BOOL | Meta diaria cumplida |
| `FRUIT_MS`, `BOX_MS` | Relé interno | INT | Tiempo transcurrido de `T_FEED` / `T_BOX` en ms (animación del HMI) |
| `FRUIT_X`, `BOX_X` | Relé interno | INT | Posición en pantalla de la mandarina / caja (animación del HMI) |

## Temporizadores

| Nombre | Atributo | Tipo | Descripción |
|---|---|---|---|
| `T_FEED` | Tiempo | TON | Simula la llegada de una mandarina cada `PT_FRUIT` (se reinicia solo) |
| `T_BOX` | Tiempo | TON | Tiempo de cambio de caja (`PT_BOX`) |

## Contadores

| Nombre | Atributo | Tipo | Descripción |
|---|---|---|---|
| `C_FRUIT` | Contador | CTU | Mandarinas en la caja actual (PV = `FRUITS_PER_BOX`) |
| `C_BOX` | Contador | CTU | Cajas completadas en el día (PV = `BOX_TARGET`) |

## Parámetros

| Nombre | Tipo | Valor demo | Valor diseño | Descripción |
|---|---|---|---|---|
| `PT_FRUIT` | TIME | T#1S | T#5.7S | Tiempo entre mandarinas |
| `PT_BOX` | TIME | T#3S | según la banda | Tiempo de cambio de caja |
| `FRUITS_PER_BOX` | WORD | 5 | 50 | Mandarinas por caja |
| `BOX_TARGET` | WORD | 3 | 100 | Cajas por día |

## Declaración en CODESYS

```
PROGRAM PLC_PRG
VAR
    START_PB    : BOOL;
    STOP_PB     : BOOL := TRUE;
    ESTOP       : BOOL := TRUE;
    RESET_PB    : BOOL;
    HMI_START, HMI_STOP, HMI_ESTOP, HMI_RESET : BOOL;
    M1_BELT1, M2_BELT2, H_GREEN, H_RED : BOOL;
    SAFETY_OK, START_CMD, STOP_CMD, RESET_CMD, DAY_RESET : BOOL;
    RUN, FILLING, CHANGING, FAULT, DONE : BOOL;
    T_FEED, T_BOX   : TON;
    C_FRUIT, C_BOX  : CTU;
    PT_FRUIT        : TIME := T#1S;
    PT_BOX          : TIME := T#3S;
    FRUITS_PER_BOX  : WORD := 5;
    BOX_TARGET      : WORD := 3;
    FRUIT_MS, FRUIT_X, BOX_MS, BOX_X : INT;
END_VAR
```
