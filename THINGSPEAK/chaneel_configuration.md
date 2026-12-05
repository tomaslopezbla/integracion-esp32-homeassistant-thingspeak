# Configuración del canal ThingSpeak

## Información general

- Nombre del canal: Sensor de Lluvia IoT
- Channel ID: 3610154
- Plataforma: ThingSpeak
- Protocolo de comunicación: HTTP POST

## Configuración de Fields

| Campo | Variable |
|---|---|
| Field 1 | Estado del sensor de lluvia |

## Funcionamiento

Home Assistant recibe el estado del sensor de lluvia conectado al ESP32 mediante ESPHome.

Posteriormente, Home Assistant envía el dato a ThingSpeak mediante una solicitud HTTP POST.

ThingSpeak almacena los registros recibidos y permite visualizar su comportamiento mediante gráficas e historial de datos.

## Seguridad

La Write API Key no se publica en este repositorio.
