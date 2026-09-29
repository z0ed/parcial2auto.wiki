 HMI en CODESYS (Visualización)

Objeto de visualización: `HMI_Empaque`, en la misma aplicación que `PLC_PRG`. Se ejecuta en línea sobre la simulación de CODESYS.

> Inserten aquí capturas del HMI en tres momentos: detenido, llenando caja y en falla.
> `![HMI llenando](imagenes/hmi_llenando.png)`

## Elementos y variables asociadas

### Panel de operador

| Elemento | Tipo | Configuración | Variable |
|---|---|---|---|
| START | Botón | Entrada → Tap (momentáneo) | `PLC_PRG.HMI_START` |
| STOP | Botón | Entrada → Tap | `PLC_PRG.HMI_STOP` |
| RESET | Botón | Entrada → Tap | `PLC_PRG.HMI_RESET` |
| E-STOP | Botón rojo | Entrada → Toggle (enclavado, como el hongo real) | `PLC_PRG.HMI_ESTOP` |
| EN MARCHA | Lámpara verde | Variable | `PLC_PRG.H_GREEN` |
| FALLA | Lámpara roja | Variable | `PLC_PRG.H_RED` |

### Animación del proceso

| Elemento | Tipo | Configuración | Variable |
|---|---|---|---|
| Banda 1 | Rectángulo | Variables de color → Cambio de color (gris detenida / verde en marcha) | `PLC_PRG.M1_BELT1` |
| Banda 2 | Rectángulo | Cambio de color | `PLC_PRG.M2_BELT2` |
| Mandarina | Elipse naranja | Movimiento absoluto → X; Invisible durante el cambio de caja | `PLC_PRG.FRUIT_X`, `PLC_PRG.CHANGING` |
| Caja | Rectángulo café | Movimiento absoluto → X | `PLC_PRG.BOX_X` |

### Indicadores de actuadores, sensores y etapas

| Lámpara | Variable | Significado |
|---|---|---|
| Motor banda 1 | `PLC_PRG.M1_BELT1` | Actuador M1 encendido |
| Motor banda 2 | `PLC_PRG.M2_BELT2` | Actuador M2 encendido |
| Llenando caja | `PLC_PRG.FILLING` | Etapa activa |
| Cambiando caja | `PLC_PRG.CHANGING` | Etapa activa |
| Sensor virtual: caja llena | `PLC_PRG.C_FRUIT.Q` | Conteo de mandarinas completo |
| Meta cumplida | `PLC_PRG.DONE` | Se completaron las cajas del día |

### Contadores y título

| Elemento | Tipo | Texto | Variable |
|---|---|---|---|
| Título | Texto | `FRUVER 1A – LÍNEA DE EMPAQUE EXPORTACIÓN` | — |
| Contador de mandarinas | Texto | `Mandarinas en caja: %d` | `PLC_PRG.C_FRUIT.CV` |
| Contador de cajas | Texto | `Cajas completadas: %d` | `PLC_PRG.C_BOX.CV` |

## Criterios de diseño (ISA-101)

- Fondo neutro; el color se usa solo para indicar estados.
- Gris = detenido, verde = en marcha, rojo = falla (IEC 60073).
- El botón E-STOP es rojo y se diferencia de los demás, igual que el hongo físico.
- La animación se calcula en el LADDER (networks 23–26) a partir del tiempo transcurrido de los temporizadores, así que la pantalla refleja el estado real del programa.
