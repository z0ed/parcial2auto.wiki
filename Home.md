# Automatización de la línea de empaque de mandarinas – Fruver 1A S.A.

**Segundo Examen Parcial – Automatización y Control de Procesos / Internet Industrial de las Cosas**
Universidad de La Sabana – 2026-2

| Integrante | Rol principal |
|---|---|
| [Nombre 1] | [ver página *Roles y contribuciones*] |
| [Nombre 2] | [ver página *Roles y contribuciones*] |

## Resumen

Fruver 1A S.A. quiere aumentar su producción de mandarinas con calidad de exportación a **100 cajas diarias de 50 mandarinas** (5.000 mandarinas/día). Este proyecto automatiza la línea de empaque con un PLC, sensores y actuadores:

- **Clasificación por tamaño:** mecánica y pasiva, con un canal de rieles divergentes. Las mandarinas pequeñas caen primero (consumo local) y las grandes ruedan hasta el final (exportación).
- **Banda 1:** lleva las mandarinas de exportación hasta la caja.
- **Banda 2:** retira la caja llena y posiciona una caja vacía.
- **Panel de operador:** START, STOP, RESET y parada de emergencia (hongo), más luces piloto de *en marcha* y *falla*.

La solución se desarrolló en dos niveles, como pide el enunciado:

| Nivel | Herramienta | Enfoque de control |
|---|---|---|
| Simulación + HMI | CODESYS V3.5 (LADDER + Visualización) | Controlado por **tiempo** |
| Prototipo físico | OpenPLC sobre Arduino (LADDER) | Controlado por **sensores** |

## Contenido de la Wiki

1. [Descripción del proceso y requisitos](01-Descripcion-y-requisitos)
2. [Restricciones de diseño y estándares aplicados](02-Restricciones-y-estandares)
3. [Diseño: secuencia y diagrama de actividades](03-Diseno-y-diagrama-de-actividades)
4. [Definición de variables](04-Definicion-de-variables)
5. [Programación LADDER en CODESYS](05-Programacion-LADDER-CODESYS)
6. [HMI en CODESYS](06-HMI-CODESYS)
7. [Prototipo físico con OpenPLC y circuito eléctrico](07-Prototipo-OpenPLC-y-circuito)
8. [Validación](08-Validacion)
9. [Video demostrativo](09-Video)
10. [Roles y contribuciones](10-Roles-y-contribuciones)
11. [Uso de herramientas de Inteligencia Artificial](11-Uso-de-IA)
