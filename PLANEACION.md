# Objetivo
Poder simular el codigo de la protesis en su totalidad antes del ensamblaje fisico de los componentes

## Estado / pendientes

- [ ] Revisar todos los archivos de `Datasheet/` y `Esquemas/`.
- [x] Confirmar modelo exacto de ESP32-S3 y configuración ESP-IDF.
- [ ] Confirmar pin ADC para el SEN0240 y su conexión en la PCB.
- [ ] Confirmar variante y alimentación de cada Actuonix L8.
- [ ] Identificar los drivers de motor y sus señales de control.
- [ ] Documentar direcciones I2C y mapeo de GPIO de U7/U8.
- [ ] Definir límites, parada segura y estrategia de calibración.
- [ ] Preparar pruebas unitarias y simulación de EMG/motores.
- [ ] Crear estructura de carpetas para organizar el proyecto en caso de ser necesario 
    - no eliminar archivos
    - Estructura sugerida
        CIMA3D_Prosthesis-PCB/
        ├── README.md
        ├── AGENTS.md
        ├── Datasheet/
        ├── Esquemas/
        │
        ├── CMakeLists.txt
        ├── sdkconfig
        │
        ├── main/
        │   │
        │   ├── main.cpp
        │   │
        │   ├── config/
        │   │   ├── project_config.h
        │   │   ├── emg_config.h
        │   │   └── motor_config.h
        │   │
        │   ├── emg/
        │   │   ├── emg_sensor.cpp
        │   │   ├── emg_sensor.h
        │   │   ├── emg_filter.cpp
        │   │   ├── emg_filter.h
        │   │   ├── emg_processor.cpp
        │   │   └── emg_processor.h
        │   │
        │   ├── control/
        │   │   ├── gesture_controller.cpp
        │   │   ├── gesture_controller.h
        │   │   ├── gesture_manager.cpp
        │   │   ├── gesture_manager.h
        │   │   ├── motor_controller.cpp
        │   │   └── motor_controller.h
        │   │
        │   ├── hardware/
        │   │   ├── adc_driver.cpp
        │   │   ├── adc_driver.h
        │   │   ├── actuator_driver.cpp
        │   │   └── actuator_driver.h
        │   │
        │   ├── safety/
        │   │   ├── safety_manager.cpp
        │   │   └── safety_manager.h
        │   │
        │   ├── communication/
        │   │   ├── serial_interface.cpp
        │   │   └── serial_interface.h
        │   │
        │   └── diagnostics/
        │       ├── debug_logger.cpp
        │       └── debug_logger.h
        │
        ├── components/
        │ ├── emg/
        │ ├── sx1509/
        │ ├── actuonix/
        │ ├── motor_driver/
        │ └── gesture_control/
        │
        ├── simulation/
        │ ├── emg_simulator.py
        │ └── motor_simulator.py
        │
        └── test/

# Fases

## Plan 1
- Fase 1. Configurar la ESP32-S3
    - Preparar Arduino IDE, seleccionar la placa correcta y comprobar que puedes cargar programas.
- Fase 2. Comprobar la comunicación I2C
    - Configurar SDA en GPIO 8 y SCL en GPIO 9. Ejecutar un escáner I2C para encontrar los dos SX1509.
- Fase 3. Programar los SX1509
    - Configurar sus pines como entradas y salidas y comprobar que responden correctamente.
- Fase 4. Probar las señales de control
    - Activar individualmente las señales PWM y las señales M1, M2, M3, M4 y M5, sin conectar todavía los motores.
- Fase 5. Integrar los motores
    - Comprobar alimentación, controladores, sentido de movimiento, corriente y finales de carrera.
- Fase 6. Implementar el control de la prótesis
    - Programar los movimientos a partir de sensores, órdenes o señales de control.

## Plan de trabajo version 1
Qué puedes simular de tu prótesis
|Elemento|¿Cómo probarlo?|
|---|---|
|ESP32-S3			        |Wokwi|
|SX1509 (U7 y U8)	    	|Modelo personalizado de Wokwi|
|Sensores EMG		    	|Señal analógica simulada o datos EMG grabados|
|Drivers de motores		    |Modelo simplificado de entradas y salidas|
|Motores				    |Modelo matemático o simulación mecánica|
|Algoritmo de control		|C++ en VS Code|
|Movimiento de la mano		|Gazebo o Simulink|

## Plan de trabajo version 2 
Dividir el desarrollo en cinco entregas, para que se pueda avanzar y documentar el trabajo incluso antes de tener la electrónica completa

|Entrega|	Objetivo|	Resultado|
|---|---|---|
|1	|Arquitectura del firmware	    |Proyecto organizado|
|2	|Comunicación I2C	            |Dos SX1509 reconocidos|
|3	|Procesamiento EMG	            |Clasificación de señales|
|4	|Control de motores	            |Órdenes de movimiento verificadas|
|5	|Integración	                |Firmware preparado para la prótesis|

## Plan de trabajo version 3
1. Preparación y configuración Primera
- Revisar estructura actual.
- Configurar ESP-IDF.
- Crear configuración centralizada.
- Establecer arquitectura de módulos.
  
2. Lectura de sensores EMG
- Configurar ADC.
- Leer dos canales.
- Comprobar frecuencia de muestreo.
- Visualizar señales sin filtrar.
  
3. Procesamiento digital
- Implementar filtros corregidos.
- Rectificación.
- Extracción de envolvente.
- Normalización.
- Visualización de cada etapa.
  
4. Interpretación EMG
- Calibración muscular.
- Detección de contracción.
- Clasificación de órdenes.
- Selección de gestos.
  
5. Control de actuadores
- Inicialización de motores.
- Control individual.
- Control de posiciones.
- Límites y parada segura.
  
6. Implementación de gestos
- Implementar los diez gestos.
- Crear secuencias de movimiento.
- Añadir detección de resistencia.
- Comprobar transiciones.
  
7. Integración y validación
- Integrar EMG y motores.
- Ejecutar las 14 pruebas.
- Ajustar parámetros.
- Documentar resultados.

### Fases de trabajo del Plan de trabajo version 3

1. Preparar la configuración:
Primero crearía archivos de configuración para no tener números repartidos por todo el código.\
Ejemplo: // emg_config.h\
#pragma once\
#define EMG_CHANNELS 2\
#define EMG_SAMPLE_RATE 20000\
#define EMG_WINDOW_SIZE 128\
#define EMG_STEP_SIZE 64\

2. Conseguir una lectura EMG fiable. Antes de filtrar o clasificar, debemos conseguir:
- Lectura estable de ambos sensores.
- Muestreo consistente.
- Visualización de los datos por puerto serie.
- Detección de saturación del ADC.
- Identificación de ruido e interferencias.\
comprobar que los sensores funcionan antes de introducir complejidad.

3. Implementar correctamente el filtrado\
aprovecharía directamente el trabajo de los dos informes de filtros y no dar por sentado los filtros notch hasta comprobar su respuesta en frecuencia\

Una recomendación importante: guardaría las señales de cada etapa para poder compararlas en Python:
- Señal original.
- Señal filtrada.
- Señal rectificada.
- Envolvente.
- Señal normalizada.

4. Diseñar el sistema de gestos\
    [*] --> Reposo\
    Reposo --> MovimientoBase: Orden de gesto\
    MovimientoBase --> CierrePulgar: Base alcanza 45°\
    CierrePulgar --> DeteccionResistencia: Contacto\
    DeteccionResistencia --> GestoCompletado\
    GestoCompletado --> Reposo\

5. Control de motores\
Antes de controlar la mano completa, hacer funcionar un único actuador, es necesario comprobar:\

- Cómo se alimenta.
- Cómo se controla.
- Qué señal necesita.
- Cómo se determina su posición.
- Cómo se detectan los finales de recorrido.
- Cómo se detecta una resistencia o bloqueo.

6. Implementar los diez gestos\
Una vez que los motores funcionan individualmente, implementar cada gesto como una función independiente.

- void gestureHandC();
- void gesturePinchC();
- void gestureFlatHand();
- void gestureThumbOpposition();
- void gestureTripodPinch();
- void gestureIndexOnly();
- void gestureHandL();
- void gestureOpenHand();
- void gestureFullClosure();
- void gestureWristRotation();

7. Integración y pruebas\
Sensores EMG --> Procesamiento y clasificación --> Selector de gestos --> Gestor de movimientos --> Motores de la prótesis --> Realimentación y seguridad


# Plan de trabajo para empezar con ESP-IDF

|Semana / etapa|Desarrollo|	Qué conseguirás|
|---|---|---|
|1	|Configuración ESP-IDF y estructura del proyecto	    |Firmware compilable|
|2	|Simulación de señales EMG	                            |Leer señales y detectar contracciones|
|3	|Procesamiento EMG	                                    |Detectar distintos niveles de actividad|
|4	|Control virtual de actuadores	                        |Extender, retraer y detener|
|5	|Comunicación I2C y SX1509	                            |Integrar los expansores|
|6	|Integración física	                                    |Preparar las pruebas|

## Plan primero pasos ESP-IDF
1. Crear el proyecto ESP-IDF
    - En VS Code crea un proyecto con esta estructura:

2. Hacer funcionar la ESP32 físicamente
    Aunque no se tengas nada ensamblado, ya tienes la ESP32-S3.
        Podemos probar:
    - Comunicación USB y monitor serie.
    - Temporizadores.
    - Frecuencia de muestreo.
    - Generación PWM.
    - ADC con una señal de prueba segura.
    - Comunicación I2C cuando dispongas de los expansores.

3. Desarrollar el algoritmo EMG
    Primero leeremos una señal simulada, después podremos utilizar señales reales grabadas y finalmente el sensor Gravity.
    El algoritmo tendrá que:
    - Leer muestras.
    - Filtrar la señal.
    - Calcular su amplitud o envolvente.
    - Detectar contracciones.
    - Clasificar las órdenes musculares.
    - Enviar órdenes a los actuadores.

# Uso de herramientas de simulacion

- Wokwi: Simular la ESP32-S3, programar en C++ y comprobar GPIO, PWM, I2C y sensores simulados.
    - API de Custom Chips
- MATLAB Simulink / Simscape: Simular motores, sensores, señales EMG procesadas, controladores y respuestas mecánicas.
- Gazebo: Simular el movimiento de una mano robótica, articulaciones, fuerzas y comportamiento mecánico.

# ideas sueltas
- [] Corregir filtros con recomendaciones de "Identificación del filtraje digital del código EMG"
- [] Corregir tiempo de muestreo de filtros aparentememte no es necesario hacer tantos muetreos (recomendacion de un colega)
- [] utilizar señales EMG reales grabadas, probar el código con datos musculares reales
- [] Crear una estructura de archivos que permita cambiar entre componentes simulados y reales sin tener que reescribir todo el programa
- [] Agregar documentos de movimientos e informes de compatibilidad de  

# Identificación del filtraje digital del código EMG

En el código del proyecto se han identificado diferentes procesos de filtrado digital destinados a tratar la señal EMG y a suavizar los resultados de la red neuronal.

La frecuencia de muestreo del ADC es de 20 kHz.

**1. Filtro Comb (`applyPowerLineFilter`)**

Es un filtro IIR tipo peine, que utiliza un retardo de 20 muestras. Aunque parece estar diseñado para eliminar la interferencia de la red eléctrica de 50 Hz, su configuración no es correcta para esta frecuencia. Con una frecuencia de muestreo de 20 kHz necesitaría un retardo de 400 muestras. Por tanto, sus cancelaciones principales se producen cada 1 kHz y no a 50 Hz.

**2. Filtro Low-pass (`applyLPFilter`)**

Es un filtro pasobajo IIR de segundo orden implementado mediante una estructura biquad. Está declarado como Butterworth de 2 Hz, pero los coeficientes corresponden aproximadamente a una frecuencia de corte de 40 Hz con el muestreo actual. Además, el factor de normalización g está declarado, pero su aplicación está comentada.

**3. Filtro Ultra Low-pass (`applyULPFilter`)**

Está formado por dos secciones biquad IIR de segundo orden conectadas en cascada, por lo que su orden total es 4. Las etapas presentan frecuencias de corte estimadas de aproximadamente 5-6 Hz y 2-3 Hz, respectivamente. Actualmente está inactivo porque depende de una tarea de impresión personalizada deshabilitada.

**4. Filtro EMA (`NnOutputPostProcess::process`)**

Es un filtro pasobajo IIR de primer orden que suaviza las predicciones de la red neuronal. Utiliza un coeficiente alfa de 0,3 y un peso del 0,7 para la salida anterior. No actúa directamente sobre las muestras originales del ADC.

**5. Promediado de entrada (`NnInput::update`)**

Realiza un promedio rectangular de 128 muestras, con un desplazamiento de ventana de 64 muestras. Se utiliza para preparar los datos que recibe la red neuronal.

**Conclusión**

El código contiene filtros IIR de tipo Comb, pasobajo mediante biquads y EMA, además de un promediado por ventanas. No existe un notch de 50 Hz correctamente configurado. El filtro pasobajo principal está declarado como Butterworth de 2 Hz, pero sus coeficientes no son compatibles con esa frecuencia de corte a 20 kHz. También existe un filtro pasobajo de cuarto orden que actualmente no se utiliza.

No todos los procesos de tratamiento de la señal son filtros digitales: la normalización y la detección por umbral e histéresis son operaciones de procesamiento diferentes.


# Detalles a investigar
- El SX1509B es un expansor de GPIO digital. Tiene funciones PWM para control de LED, pero no es un conversor analógico-digital (ADC)
- Qué drivers utilizarás para controlar los motores

# Dejar los pasos para compilar
Crear un archivo intall.md que indique los pasos que hay que seguir, requerimientos y configuracion que tiene que hacer una persona nueva para poder complilar con exito el codigo a la esp32-s3
