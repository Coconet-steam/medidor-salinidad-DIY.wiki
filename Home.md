Instrucciones de Montaje
Estas son las instrucciones detalladas para montar el dispositivo:

1. Materiales Necesarios
CQRobot TDS Sensor Module………………………………$5,17 
PCBE…………………………………………………………………………………….$1,09
Temperature Sensor……………………………………………….$6,53
Force Sensor Pressure Sensor………………………$5,44
Waterproof Bag for Phones………………………………$2,18
DuPont Cables…………………………………………………………….$1,09
Total: $21,75

2. Instalación del Software
2.1 Instalar Arduino IDE
Descargar e instalar Arduino IDE desde:
👉 https://www.arduino.cc/en/software

Abrir Arduino y configurar la Placa ESP32:

Ir a Archivo → Preferencias

En "Gestor de URLs adicionales de tarjetas", añadir:


https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
Luego ir a Herramientas → Placa → Gestor de tarjetas y buscar ESP32.

Instalar el paquete de ESP32.

2.2 Instalar Librerías Necesarias
Abrir Arduino IDE y en la pestaña Herramientas → Administrar bibliotecas, instalar:

OneWire

DallasTemperature

WiFi

ThingSpeak

También se pueden instalar con este código en la consola de Arduino:


#include <OneWire.h>
#include <DallasTemperature.h>
#include <WiFi.h>
#include <ThingSpeak.h>

2.3 Descargar el Código desde GitHub

Ir a la página de código de este repositorio de GitHub.  

Hacer clic en Code → Download ZIP.

Extraer el archivo ZIP en una carpeta.

Abrir el archivo .ino con Arduino IDE.

Subirlo a la placa ESP32.

3. Montaje del Circuito
Esquema conexión
4. Cargar el Código en el ESP32
Conectar el ESP32 al PC por USB.

En Arduino IDE, ir a Herramientas → Puerto y seleccionar el ESP32.

Hacer clic en Subir.

5. Configurar ThingSpeak
Crear una cuenta en ThingSpeak:
👉 https://thingspeak.com/

Crear un nuevo canal.

En "Campos", agregar:

Campo 1: FSR

Campo 2: TDS

Campo 3: Conductividad

Campo 4: Temperatura

Copiar la Write API Key y Channel ID y pegar en el código.

Tiene que quedar similar a este LINK PUBLICO NUESTRO DE THINSPEAK

6. Probar el Dispositivo
Abrir Monitor Serie en Arduino IDE (9600 baudios).

Observar las mediciones en la consola.

Ir a ThingSpeak y verificar que los datos están llegando.