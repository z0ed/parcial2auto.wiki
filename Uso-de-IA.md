Uso de herramientas de Inteligencia Artificial

Utilizamos la IA como una herramienta de ideación y de resolución de problemas. Consideramos únicas las ventajas que proporciona la capacidad de investigacion de la IA acerca de problemas endogenos y particualares a nuestro contexto,  mirando la documentación de diferentes softwares. También coincidimos como grupo, de que el uso de la IA de de una manera moderada e inteligente contribuye a la formación sobre el rol que tendremos como ingenieros del futuro. 

## 1) Herramienta consultada

- **Claude** (Anthropic), a través de la aplicación Claude (modo Cowork).

Resumen de las consultas realizadas, en orden:

Lista de hardware compatible para el prototipo (motores DC, sensores, relés, placa para OpenPLC); comparación entre Arduino Uno, Arduino Mega y ESP32.
Flujo de acciones del programa.
Guía paso a paso para dibujar los networks en CODESYS, compilar y simular.
Resolución de errores de compilación y de simulación (etiquetas de network, bloques EN/ENO, contacto incorrecto en el network 20, botón E-STOP mal asociado, error interno de CODESYS).
 Estrucutra de la Wiki

## 3) Cómo se validaron las respuestas y cómo se aplicaron

- **Compilación:** cada cambio sugerido se compiló en CODESYS (F11) hasta obtener 0 errores.
- **Pruebas en simulación:** la lógica se validó con las pruebas de la página *Validación*, observando las variables en línea (ventana Supervisar) y en el HMI.
- **Correcciones a sugerencias de la IA:** no todas las respuestas fueron correctas a la primera. Por ejemplo:
  - La IA sugirió usar `T_FEED.Q` como indicador de sensor en el HMI; al probarlo, el equipo entendió que es un pulso de un solo ciclo y no se ve en pantalla, así que se reemplazó por `C_FRUIT.Q`.
  - La forma de construir los bloques de animación (networks 23–26) se cambió durante el desarrollo para simplificarla.
- **Fuentes externas:** [documentación de CODESYS / OpenPLC / apuntes de clase consultados para verificar].
- **Decisiones propias del equipo:**  Ejemplo : Clasificación mecánica por tamaño, distribución de la pantalla, montaje físico].
- **Comprensión:** ambos integrantes pueden explicar cada network, la secuencia y el cableado sin apoyo de la IA.
