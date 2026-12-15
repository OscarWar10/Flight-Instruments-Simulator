**Idioma:** 🇪🇸 Español | [🇺🇸 English](README_EN.md)

# Simulador para Monitorización en Tiempo Real de Parámetros de Vuelo.

Este proyecto se desarrolló como parte de mi TFG del Grado en Ingeniería de Computadores.

El objetivo principal del proyecto es diseñar e implementar un simulador que permita monitorizar parámetros de vuelo en tiempo real mediante la integración de sistemas embebidos, sensores, comunicación inalámbrica y visualización gráfica mediante aplicaciones.

El sistema consiste en una maqueta de avión equipada con un **Microcontrolador ESP32**, una **Unidad de Medida Inercial** IMU, un **Potenciómetro** y un **Joystick**. La ESP32 adquiere los datos de los sensores, los procesa y transmite la información de forma inalámbrica vía Wi-Fi usando el protocolo UDP a dos aplicaciones independientes

## 1. Hardware y Adquisición de Datos.
La maqueta incorpora el hardware encargado de obtener la información necesaria para el simulador.

La comunicación entre la ESP32 y la IMU se realiza mediante el protocolo I²C. Además, el potenciómetro proporciona entradas adicionales para la alimentación del Airspeed Indicator y Vertical Speed Indicator los cuales no se pueden alimentar mediante los datos capturados por la IMU. Por otro lado, el accionamiento de las superficies de control se realiza mediante el joystick tratando de simular el funcionamiento de un joystick o yoke de una aeronave real.

El siguiente circuito iría incorporado en el interior de la maqueta con la IMU colocada longitudinalmente a lo largo del fuselaje del avión.

<p align="center">
  <img width="500" src="/Simulator-FYP/Media/HW.png">
</p>

## 2. Simulador de Instrumentos de Vuelo - SIV.
Aplicación desarrollada en MATLAB/Simulink en la que se muestran los seis instrumentos de vuelo principales (Six Pack): Airspeed Indicator, Attitude Indicator, Altimeter, Heading Indicator, Vertical Speed Indicator y Turn Coordinator.

La orientación y los movimientos que se hagan sobre la maqueta y el potenciómetro se verán reflejados en la información presentada por estos instrumentos.

Los datos proporcionados por lo sensores no pueden ser utilizados en bruto por el simulador para alimentar los instrumentos. Es necesario realizar cálculos sobre ellos con el objetivo de obtener medidas como la actitud o el heading de la aeronave. Entre estos cálculos está la aplicación de trigonometría, integración temporal, filtros complementarios, calibración de sensores y suavizados del resultado.

<p align="center">
  <img width="500" src="/Simulator-FYP/Media/SIV.png">
</p>

## 3. Simulador de Superficies de Control - SSC.
Aplicación desarrollada en Python mediante PyQt que consiste en una UI inspirada en la página Flight Controls (F/CTL) del sistema ECAM de Airbus, donde se muestra en tiempo real la posición de las superficies de control: Ailerons, Elevators, Rudder y Spoilers.

El joystick controla el movimiento de las superficies, que se representa de forma dinámica en la UI.

La aplicación cuenta con un socket UDP para la recepción de los datos por parte de la ESP32. Además, realiza un preprocesado de los datos: eliminación de outliers, normalización, eliminación de zona muerta y, por último, fuera de este preprocesado, una actualización periódica de la UI mediante QTimer.

<p align="center">
  <img width="500" src="/Simulator-FYP/Media/SSC.png">
</p>

##

El proyecto demuestra la integración entre hardware y software para adquirir, procesar, transmitir y visualizar parámetros de vuelo en tiempo real.

### ***Tecnologías Usadas:***
- *Microcontrolador: ESP32-WROOM-32 38 pines.*
- *Sensores: Pololu AltIMU-10 v5 (acelerómetro, giroscopio, magnetómetro y barómetro), Potenciómetro y Joystick PS2*
- *Lenguajes de programación: Arduino, Python y MATLAB.*
- *Protocolos de comunicación: I²C y UDP.*
- *Procesamiento de señales: Filtro complementario, Calibración Hard-Iron sobre el magnetómetro, compensación por inclinación.*
