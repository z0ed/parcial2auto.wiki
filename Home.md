Automatización de la línea de empaque de mandarinas – Fruver 1A S.A.
Segundo Examen Parcial – Automatización y Control de Procesos / Internet Industrial de las Cosas
Universidad de La Sabana – 2026-2
Integrante	Rol principal
[Nombre 1]	[ver página Roles y contribuciones]
[Nombre 2]	[ver página Roles y contribuciones]
Resumen
Fruver 1A S.A. quiere aumentar su producción de mandarinas con calidad de exportación a 100 cajas diarias de 50 mandarinas (5.000 mandarinas/día). Este proyecto automatiza la línea de empaque con un PLC, sensores y actuadores:
Clasificación por tamaño: mecánica y pasiva, con un canal de rieles divergentes. Las mandarinas pequeñas caen primero (consumo local) y las grandes ruedan hasta el final (exportación).
Banda 1: lleva las mandarinas de exportación hasta la caja.
Banda 2: retira la caja llena y posiciona una caja vacía.
Panel de operador: START, STOP, RESET y parada de emergencia (hongo), más luces piloto de en marcha y falla.
La solución se desarrolló en dos niveles, como pide el enunciado:
Nivel	Herramienta	Enfoque de control
Simulación + HMI	CODESYS V3.5 (LADDER + Visualización)	Controlado por tiempo
Prototipo físico	OpenPLC sobre Arduino (LADDER)	Controlado por sensores
Contenido de la Wiki
Descripción del proceso y requisitos
Restricciones de diseño y estándares aplicados
Diseño: secuencia y diagrama de actividades
Definición de variables
Programación LADDER en CODESYS
HMI en CODESYS
Prototipo físico con OpenPLC y circuito eléctrico
Validación
Video demostrativo
Roles y contribuciones
Uso de herramientas de Inteligencia Artificial