# integracion-esp32-homeassistant-thingspeak
integracion de esp32, esphome home assitant y thingspeak mediante http post

Integración ESP32, ESPHome, Home Assistant y ThingSpeak

1. Descripción del proyecto

Este proyecto consiste en la implementación de un sistema IoT para monitorear un sensor de lluvia mediante un ESP32. Se utiliza ESPHome para la comunicación con el dispositivo, Home Assistant para recibir y gestionar los datos, y ThingSpeak para almacenar y visualizar la información mediante gráficas.

2. Objetivo

Integrar un dispositivo ESP32 con Home Assistant y ThingSpeak para transmitir, registrar y visualizar los datos del sensor de lluvia mediante el protocolo HTTP POST.

3. Tecnologías utilizadas

* ESP32: microcontrolador encargado de recibir la señal del sensor.
* ESPHome: permite configurar y comunicar el ESP32 con Home Assistant.
* Home Assistant: recibe el estado del sensor y ejecuta la automatización.
* HTTP POST: método utilizado para enviar los datos.
* ThingSpeak: plataforma IoT utilizada para almacenar y visualizar los registros.

4. Funcionamiento del sistema

1. El sensor de lluvia detecta la presencia o ausencia de agua.
2. El ESP32 procesa la señal mediante ESPHome.
3. Home Assistant recibe el estado del sensor.
4. Una automatización ejecuta el comando REST para enviar los datos.
5. ThingSpeak recibe y almacena la información.
6. Los datos pueden consultarse mediante gráficas e historial.

5. Configuración de ThingSpeak

* Nombre del canal: Sensor de Lluvia IoT.
* Channel ID: 3610154.
* Field 1: Estado del sensor de lluvia.
* Método de envío: HTTP POST.

6. Estructura del repositorio

* esphome/: configuración del ESP32.
* home_assistant/: archivos de configuración, comando REST y evidencias.
* THINGSPEAK/: configuración del canal, gráficas e historial de datos.

7. Seguridad

Las claves de escritura de ThingSpeak no se incluyen en este repositorio público. Para utilizar la integración se debe configurar la clave correspondiente de forma privada.

8. Evidencias

En las carpetas del repositorio se incluyen capturas de la operación del sensor, la automatización de Home Assistant, la respuesta HTTP 200 y la visualización de los datos en ThingSpeak.

9. Resultado

Se logró establecer la comunicación entre el ESP32, ESPHome, Home Assistant y ThingSpeak, permitiendo enviar y almacenar los datos del sensor de lluvia para su posterior visualización.
