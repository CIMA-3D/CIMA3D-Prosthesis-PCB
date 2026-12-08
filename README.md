# CIMA3D Prosthesis Firmware

Firmware en desarrollo para la prótesis robótica CIMA3D basada en ESP32-S3.

> **Estado del proyecto:** desarrollo en paralelo con el diseño y ensamblaje físico. La electrónica completa todavía no está disponible para pruebas integradas. Los detalles que no estén confirmados por los esquemas, datasheets o documentación del proyecto deben tratarse como pendientes, no como hechos.

Este repositorio contiene el codigio central del proyecto CIMA3D para el desarrollo de una prótesis mioeléctrica modular.
Es el codigo creado para la prótesis que contiene una PCB diseñada por el equipo de CIMA3D a lo largo del 2025 al 2027

## Objetivos

- Desarrollar el firmware de forma incremental con ESP-IDF.
- Preparar una arquitectura que permita probar lógica y algoritmos antes de disponer de todo el hardware.
- Separar adquisición EMG, comunicación con expansores, control de actuadores y lógica de movimientos.
- Mantener trazabilidad entre el código y la documentación electrónica.

## Entorno de desarrollo

- **IDE:** Visual Studio Code.
- **Framework:** ESP-IDF.
- **Target:** ESP32-S3-N16R8. Confirmar el modelo exacto de módulo/placa y configuración del proyecto antes de fijar opciones de compilación.
- **Lenguaje:** C/C++ compatible con ESP-IDF.
- **Control de versiones:** Git; respetar las ramas y convenciones existentes en el repositorio del equipo.

No migrar a PlatformIO ni cambiar el framework sin una razón técnica y sin mantener reproducible el entorno ESP-IDF actual.

## Documentación del hardware

El proyecto contiene dos carpetas de referencia:

- `Datasheet/`: datasheets de sensores, actuadores, drivers, expansores y otros componentes.
- `Esquemas/`: esquemas eléctricos y documentación de conexiones de la PCB.

Antes de implementar o modificar un driver de hardware:

1. Buscar la referencia exacta del componente en estas carpetas.
2. Leer las secciones de alimentación, pinout, interfaces, límites eléctricos y funcionamiento.
3. Confirmar la conexión en los esquemas.
4. Si falta información o hay contradicciones, dejar constancia y pedir aclaración. No inventar conexiones.

Los documentos pueden estar incompletos o actualizarse a medida que avanza el proyecto. Usar siempre la versión más reciente disponible en el repositorio.

## Hardware conocido hasta ahora

Los siguientes datos provienen de los documentos compartidos durante la planificación; deben verificarse contra todos los archivos del repositorio:

### ESP32-S3 y comunicación

En el esquema compartido se identifican estas señales:

| GPIO ESP32-S3 | Señal del esquema | Uso indicado |
|---|---|---|
| GPIO 8 | SDA | Bus I2C |
| GPIO 9 | SCL | Bus I2C |
| GPIO 11 | NRESET | Reset de los expansores |
| GPIO 12 | NINT | Interrupción |

**No reasignar estos GPIO sin revisar los esquemas.** Tampoco asumir que son las únicas señales disponibles en toda la placa: confirmar la hoja completa y las restricciones del equipo.

### Expansores GPIO

En los esquemas compartidos aparecen dos expansores `SX1509B` (U7 y U8), conectados al bus I2C. El mapeo de cada pin del expansor a señales del sistema debe extraerse de los esquemas completos y documentarse antes de programar salidas.

El SX1509B es un expansor GPIO digital; no debe tratarse como ADC ni como etapa de potencia para motores.

### Sensor EMG

Sensor conocido: **Gravity Analog EMG de DFRobot/OYMotion, SEN0240**.

Según el datasheet compartido:
- Alimentación: 3,3–5,5 V.
- Salida analógica: 0–3,0 V, con referencia aproximada de 1,5 V.
- Banda efectiva indicada: 20–500 Hz.
- Se recomienda muestrear a más de 1 kHz y utilizar ADC de más de 8 bits.

Confirmar en `Datasheet/` la versión exacta y en `Esquemas/` dónde se conecta la salida analógica. No asumir un GPIO ADC ni conectar la salida a SDA, SCL, NRESET o NINT. Verificar que la tensión de entrada esté dentro de los límites del ADC utilizado.

### Actuadores lineales

Actuador conocido: **familia Actuonix L8**. La variante exacta (por ejemplo, L8-P o L8-S), tensión, carrera y relación de reducción todavía deben confirmarse a partir de la etiqueta del actuador y los documentos del proyecto.

No asumir que todos los L8 tienen el mismo cableado o realimentación:
- La variante con potenciómetro puede ofrecer señal analógica de posición.
- La variante con finales de carrera utiliza una configuración diferente.

El actuador debe controlarse mediante un driver/puente H apropiado. Nunca alimentarlo directamente desde un GPIO, el ESP32-S3 o el SX1509B. Confirmar driver, tensión, corriente de arranque/bloqueo, protección y ciclo de trabajo antes de habilitar movimiento.

## Arquitectura de software propuesta

Mantener separadas las capas:

1. **Aplicación:** secuencia de funcionamiento y estados de la prótesis.
2. **Procesamiento EMG:** muestreo, filtrado, características y detección/clasificación.
3. **Control de movimiento:** órdenes de posición/velocidad, límites y parada.
4. **Drivers:** ESP-IDF ADC, I2C, SX1509B y driver de motor.
5. **Abstracción de hardware (HAL):** interfaces que permitan usar implementaciones reales o simuladas.
6. **Pruebas:** unitarias y de integración, sin requerir actuadores conectados.

La arquitectura es una propuesta inicial. No crear módulos, asignaciones de pines ni controladores específicos hasta revisar el código existente y la documentación del repositorio.

## Desarrollo y pruebas por etapas

1. Compilar un proyecto mínimo ESP-IDF para la ESP32-S3.
2. Verificar logs por USB/serial.
3. Implementar y probar la comunicación I2C.
4. Confirmar las direcciones y el mapeo de ambos SX1509B.
5. Desarrollar adquisición EMG con datos simulados y después con el sensor.
6. Implementar control de actuadores con un mock que registre órdenes, sin energizar motores.
7. Validar driver y alimentación en banco con limitación de corriente y sin prótesis puesta.
8. Integrar sensores, controladores y mecánica de forma gradual.

## Seguridad

- No realizar pruebas de movimiento con la prótesis puesta hasta que el equipo responsable haya validado límites, par/fuerza, parada de emergencia y comportamiento ante fallos.
- Iniciar pruebas de actuadores sin carga, con alimentación adecuada y limitación de corriente.
- Incorporar estado seguro al arrancar, al perder comunicación y ante errores de sensor.
- No confiar únicamente en software para evitar topes mecánicos; revisar límites físicos y protecciones del driver.
- No presentar el prototipo como dispositivo médico ni utilizarlo para diagnóstico o tratamiento.

## Estado / pendientes

- [ ] Revisar todos los archivos de `Datasheet/` y `Esquemas/`.
- [ ] Confirmar modelo exacto de ESP32-S3 y configuración ESP-IDF.
- [ ] Confirmar pin ADC para el SEN0240 y su conexión en la PCB.
- [ ] Confirmar variante y alimentación de cada Actuonix L8.
- [ ] Identificar los drivers de motor y sus señales de control.
- [ ] Documentar direcciones I2C y mapeo de GPIO de U7/U8.
- [ ] Definir límites, parada segura y estrategia de calibración.
- [ ] Preparar pruebas unitarias y simulación de EMG/motores.


## Separacion de codigo
Este repositorio contiene un nuevo enfoque de trabajo, se ha separado en codigo en 3 repositorios, las anteriores verciones del codigo para las anteriores verciones de la protesis:

**Codigo para primera protesis en placa de topos**
**[CIMA3D-Prosthesis](https://github.com/CIMA-3D/CIMA3D-Prosthesis.git)**


los otros proyecto que tenemos es la misma protesis mecanicamente pero no utiliza una PCB sino una placa de topos, esta tiene una arquitectura de electronica diferente y por eso decidimos separ el proyecto en 2 repositorios


## Documentacion 
La mayor parte de documentacion del este proyecto esta en otro repositorio 

**[Documentacion general](https://github.com/CIMA-3D/Documentacion_general.git)**

Se realizo de este modo para poder mantener un buen flujo de verciones del codigo

## Flujo de trabajo
- codigo listo para compilar *-main
- Desarrollo, Integración y test en *-develop