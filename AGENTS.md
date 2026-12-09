# AGENTS.md — Instrucciones para GitHub Copilot

Estas instrucciones se aplican a Copilot Chat o codex, agentes de código y asistentes que trabajen en este repositorio.

## Prioridad: documentación del proyecto

Antes de proponer o modificar código relacionado con hardware:

1. Inspecciona `README.md` , `PLANEACION-md` y la estructura actual del repositorio.
2. Revisa los documentos relevantes de `Datasheet/` y `Esquemas/`.
3. Busca la referencia exacta del componente y confirma el pinout, alimentación, límites eléctricos y conexiones.
4. Basa las decisiones de hardware en esos documentos y en el código existente.
5. Si los documentos no permiten resolver una cuestión, pregunta o marca el dato como **TODO / pendiente de confirmar**. No rellenes el vacío con una suposición.

No necesitas leer todos los documentos en cada cambio: consulta los que sean relevantes para la tarea y vuelve a comprobarlos si el cambio afecta a otra parte del hardware.

## Entorno y estilo

- El proyecto utiliza **ESP-IDF** con **Visual Studio Code**.
- Mantén el sistema de compilación y las versiones existentes. No migres a Arduino o PlatformIO sin una solicitud explícita.
- Respeta `CMakeLists.txt`, `sdkconfig`, componentes y convenciones ya presentes.
- Usa C/C++ compatible con la versión ESP-IDF del repositorio.
- Evita dependencias nuevas si la funcionalidad puede resolverse con ESP-IDF o con componentes ya instalados.
- Mantén el código modular, legible y con comentarios para decisiones no obvias.
- No reformatees ni reestructures archivos ajenos a la tarea.

## Hardware: reglas obligatorias

- No inventes asignaciones de GPIO, direcciones I2C, polaridades, tensiones, corrientes, conectores ni mapeos del SX1509B.
- En los esquemas compartidos se indican GPIO 8 = SDA, GPIO 9 = SCL, GPIO 11 = NRESET y GPIO 12 = NINT. Confirma estos datos en `Esquemas/` antes de utilizarlos y no los reasignes sin autorización.
- El SX1509B es un expansor GPIO digital; no es un ADC ni un driver de potencia para motores.
- No conectes ni recomiendes conectar motores directamente a GPIO o salidas del SX1509B.
- Para el sensor Gravity SEN0240, verifica la salida analógica y el ADC/pin realmente conectado en los esquemas. No supongas que hay un ADC disponible en los cuatro GPIO de control.
- Para Actuonix L8, verifica variante exacta, tensión, carrera, realimentación y cableado. Las variantes P y S no deben tratarse como equivalentes.
- No habilites movimiento real por defecto. La inicialización debe mantener las salidas en un estado seguro hasta que el sistema esté validado.
- Cualquier cambio de control de motores debe considerar parada, límites de movimiento, errores de sensor y pérdida de comunicación.

## Diseño de software

- Separa lógica de aplicación, procesamiento EMG, control de movimiento, drivers y acceso a hardware.
- Siempre que sea razonable, define interfaces para que el algoritmo pueda probarse con hardware simulado (mock) sin ESP32, sensor o motor conectado.
- Evita que el algoritmo de gestos dependa directamente de registros I2C o GPIO.
- No introduzcas delays bloqueantes en tareas de adquisición/control de tiempo real si puede usarse temporización o tareas adecuadas de ESP-IDF.
- Para EMG, respeta la frecuencia de muestreo definida por los requisitos y el datasheet. No cambies la frecuencia silenciosamente.
- Añade manejo de errores y logs útiles; evita imprimir cada muestra EMG a alta frecuencia salvo en modo de depuración explícito.

## Pruebas y cambios

- Para cada cambio, explica brevemente qué archivos modificaste y por qué.
- Ejecuta las comprobaciones disponibles (build, tests, lint) cuando el entorno lo permita.
- Si no puedes compilar por falta de ESP-IDF, target o dependencias, dilo claramente; no afirmes que el build pasó.
- Añade pruebas para lógica que pueda ejecutarse en host, especialmente filtros EMG, clasificación, límites y estados de movimiento.
- Usa simuladores o mocks para probar órdenes antes de habilitar hardware físico.
- No borres archivos de `Datasheet/` o `Esquemas/`, ni los modifiques, salvo que el usuario lo solicite explícitamente.
- No sobrescribas cambios del usuario ni hagas commits/pushes sin pedirlo.

## Documentación

- Actualiza `README.md` y `PLANEACION-md` cuando cambie la configuración de compilación, el hardware confirmado, los pines, las dependencias o el procedimiento de pruebas.
- Si una decisión depende de un documento, menciona la ruta relativa (por ejemplo, `Esquemas/...` o `Datasheet/...`) en comentarios o documentación.
- Distingue claramente entre información confirmada, propuesta y pendiente.

## Seguridad del prototipo

- Trata la prótesis como un prototipo robótico con riesgo mecánico.
- No recomiendes pruebas sobre una persona mientras el sistema no haya sido validado por el equipo responsable.
- Prioriza pruebas sin carga, limitación de corriente, parada de emergencia y comprobación de límites.
- Ante duda sobre la seguridad eléctrica o mecánica, no habilites la salida y solicita confirmación.

## Respuesta del agente

Al finalizar una tarea, resume:
1. Cambios realizados.
2. Archivos relevantes consultados.
3. Comandos de build/test ejecutados y sus resultados.
4. Supuestos o puntos pendientes de confirmar.
