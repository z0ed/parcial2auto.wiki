# 2. Restricciones de diseño y estándares aplicados

## Restricciones de diseño identificadas

| Tipo | Restricción | Consecuencia en el diseño |
|---|---|---|
| Tiempo | 4 días entre el enunciado y la entrega | Se reutiliza la misma estructura lógica en CODESYS y OpenPLC |
| Presupuesto | Componentes de bajo costo | Arduino como PLC, sensores IR FC-51, motores DC con caja reductora |
| Técnica | Sin sistema de visión artificial | Clasificación por tamaño mecánica (canal de rieles divergentes) |
| Técnica | El Arduino trabaja a 5 V y no puede alimentar cargas | Motores y luces de 12 V conmutados con módulo de relés; fuente de 12 V independiente con tierra común |
| Técnica | El enunciado exige control por **tiempo** en CODESYS y por **sensores** en OpenPLC | Dos versiones del mismo programa; solo cambian los disparadores de la secuencia |
| Técnica | CODESYS se ejecuta en modo simulación | Las entradas físicas se simulan desde el HMI |
| Escala | Prototipo a escala | En la demostración se usan 5 mandarinas/caja y 3 cajas/día; los valores de diseño (50 y 100) son parámetros |
| Seguridad | Una parada de emergencia no debe poder anularse por fallo de cableado | E-STOP y STOP con contacto NC (ver IEC 60204-1) |

## Cálculo de diseño (tiempos)

- Meta: 5.000 mandarinas/día.
- Jornada supuesta: 8 h = 28.800 s.
- Tiempo por mandarina: 28.800 s / 5.000 ≈ **5,76 s** (en la práctica debe ser menor para absorber los tiempos de cambio de caja).
- Tiempo de llenado de una caja: 50 × 5,76 s ≈ 4,8 min.

Valores usados en la simulación (escalados para la demostración): `PT_FRUIT = 1 s`, `PT_BOX = 3 s`, `FRUITS_PER_BOX = 5`, `BOX_TARGET = 3`.

## Estándares de ingeniería aplicados

| Estándar | Aplicación en el proyecto |
|---|---|
| **IEC 61131-3** | Lenguaje de programación LADDER (LD), bloques estándar TON, CTU, R_TRIG, TIME_TO_INT, DIV |
| **IEC 60204-1** (Seguridad de máquinas – Equipo eléctrico) | Parada de emergencia con contacto NC, rearme manual obligatorio (RESET) después de una emergencia |
| **ISO 13850** (Función de parada de emergencia) | Pulsador tipo hongo rojo sobre fondo amarillo, con enclavamiento mecánico y liberación por giro |
| **IEC 60073** (Codificación de indicadores) | Verde = en marcha / condición normal; rojo = falla / emergencia |
| **IEC 60617** | Símbolos del diagrama eléctrico |
| **ANSI/ISA-101** (HMI) | Pantalla con fondo neutro; el color se reserva para indicar estados (bandas grises detenidas, verdes en marcha) |
