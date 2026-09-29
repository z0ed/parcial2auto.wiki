Validación

## 8.1 Simulación (CODESYS + HMI)

Condiciones: modo simulación de CODESYS, `PT_FRUIT = 1 s`, `PT_BOX = 3 s`, `FRUITS_PER_BOX = 5`, `BOX_TARGET = 3`.

| # | Prueba | Acción | Resultado esperado | Resultado |
|---|---|---|---|---|
| 1 | Ciclo normal | START | M1 y luz verde encendidas; `C_FRUIT` sube hasta 5; M2 se enciende 3 s; `C_BOX` +1; se repite | Cumple |
| 2 | Pausa (HMI) | STOP durante el llenado | Todo se detiene; los contadores se conservan; START continúa | Cumple |
| 3 | Pausa (física) | `STOP_PB` = FALSE | Igual que la prueba 2 | Cumple |
| 4 | Emergencia (HMI) | E-STOP | Todo apagado, luz roja; START bloqueado; RESET no funciona con E-STOP activo | Cumple |
| 5 | Recuperación | Liberar E-STOP + RESET + START | Luz roja se apaga; continúa sin perder `C_BOX` | Cumple |
| 6 | Emergencia (física) | `ESTOP` = FALSE | Igual que la prueba 4 | [completar] |
| 7 | RESET en marcha | RESET con la máquina andando | No tiene efecto | [completar] |
| 8 | Meta cumplida | Dejar completar 3 cajas | `DONE`, todo detenido; START bloqueado; RESET reinicia `C_BOX` | Cumple |
| 9 | STOP en cambio de caja | STOP y START durante M2 | M2 reanuda; el temporizador de cambio de caja reinicia su conteo | [completar] |

> Adjunten capturas o fragmentos del video como evidencia de cada prueba.

### Errores encontrados y corregidos durante la validación

| Error observado | Causa | Corrección |
|---|---|---|
| 90 errores de compilación (`se esperaba ';'`) | Los títulos de los networks se escribieron en el campo de *etiqueta* (label), que CODESYS compila | Se borraron las etiquetas y se usaron títulos/comentarios de network |
| El bloque DIV del network 24 no se ejecutaba | La entrada EN no estaba conectada al riel de potencia | Se rehízo el network copiando uno correcto |
| Banda 1 y banda 2 encendidas al mismo tiempo | El network 20 usaba `FILLING` en lugar de `CHANGING` | Se corrigió el contacto a `CHANGING` |
| La luz roja no encendía con E-STOP | El botón E-STOP del HMI estaba asociado a otra variable | Se configuró *Toggle* → `HMI_ESTOP` |
| Error interno de CODESYS (NullReferenceException) al compilar | Información de compilación desactualizada | *Compilar → Limpiar todo* y descarga completa |

**Comportamiento conocido:** si se presiona STOP durante el cambio de caja, al reanudar el temporizador de cambio de caja vuelve a contar desde cero (TON se reinicia al perder la entrada). En la versión con sensores esto no ocurre, porque el cambio de caja termina cuando el sensor IR detecta la caja.

## 8.2 Prototipo físico (OpenPLC)

| # | Prueba | Resultado esperado | Resultado |
|---|---|---|---|
| 1 | Ciclo normal con fruta real | El sensor IR cuenta cada mandarina; al llegar a N, cambio de caja hasta que el sensor IR detecta la caja nueva | [completar] |
| 2 | START sin caja | La banda 1 no arranca (enclavamiento `BOX_DET`) | [completar] |
| 3 | E-STOP físico | Todo se detiene, luz roja; al soltar sigue en falla; rearme con RESET | [completar] |
| 4 | STOP físico | Pausa; START continúa | [completar] |
| 5 | Sin fruta durante 15 s | Luz roja (anomalía por vigilancia) | [completar] |
| 6 | Caja atascada (no llega en 10 s) | Luz roja (anomalía por vigilancia) | [completar] |
