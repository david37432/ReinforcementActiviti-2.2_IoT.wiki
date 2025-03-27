# Design Overview

La conectividad es un aspecto clave en los sistemas IoT, permitiendo la comunicación eficiente entre sensores, dispositivos de procesamiento y plataformas de visualización. En este proyecto, el diseño de conectividad se basa en un **ESP32** que actúa como cliente **MQTT**, enviando datos a un broker MQTT externo mediante **Wi-Fi**.

## 1. Network Type: MQTT Communication

El sistema de comunicación se basa en el protocolo **MQTT**, donde el **ESP32** y un **dispositivo móvil** actúan como clientes, enviando y recibiendo datos desde un broker externo.

### Ventajas del uso de MQTT:
- ✅ **Ligero y eficiente:** Ideal para dispositivos con recursos limitados.
- ✅ **Optimizado para redes inestables:** Garantiza la entrega de mensajes.
- ✅ **Soporte de arquitectura distribuida:** Facilita la escalabilidad del sistema.

> Según *Nguyen et al. (2021)* [1], el uso de brokers MQTT mejora la eficiencia de la transmisión de datos en sistemas IoT, asegurando comunicación confiable entre dispositivos.

---

## 2. IoT Sensors and Data Acquisition

El sistema IoT incorpora el siguiente sensor:

- **Sensor de Movimiento (PIR):** Detecta presencia o ausencia de movimiento en el entorno, enviando datos al ESP32, el cual los retransmite al broker MQTT [2].

El **ESP32** actúa como intermediario, capturando los datos del sensor y enviándolos al broker MQTT para su procesamiento y visualización en otros dispositivos.

---

## 3. Connectivity Design

El sistema sigue un modelo distribuido, donde el **ESP32** y un **dispositivo móvil** se comunican con un broker MQTT externo.

### 3.1. Comunicación entre Sensores y el ESP32
- **PIR Sensor → ESP32:** Conexión digital mediante un pin GPIO.

### 3.2. Comunicación MQTT
El **ESP32** y el **dispositivo móvil** funcionan como clientes **MQTT** que intercambian datos con un broker externo.

#### Estructura de comunicación:
1. 📡 **El ESP32 adquiere datos del sensor PIR**.
2. 🔄 **Los datos se envían al broker MQTT mediante el protocolo publish/subscribe**.
3. 📱 **Un dispositivo móvil, suscrito al broker MQTT, recibe los datos en tiempo real**.
4. ✅ **El broker garantiza la entrega de datos según la configuración de calidad de servicio (QoS)**.

Este enfoque facilita la comunicación en sistemas IoT distribuidos, eliminando la dependencia de servidores locales y asegurando **interoperabilidad** entre dispositivos.

---

## 4. Beneficios del Diseño de Conectividad

- 🚀 **Escalabilidad:** MQTT permite integrar múltiples dispositivos sin modificar la infraestructura.
- 🔒 **Confiabilidad:** La entrega de mensajes es segura y optimizada para redes con latencias.
- 🔄 **Compatibilidad:** MQTT es ampliamente soportado en diversas plataformas y dispositivos.

---

# Validation Process

La validación del diseño en **Cisco Packet Tracer** se realizó en varias etapas para asegurar que la comunicación entre el **ESP32**, el sensor **PIR**, el broker **MQTT** y el dispositivo **móvil** funcionara correctamente dentro de la simulación.

## 1️⃣ Verificación de la Conectividad Wi-Fi del ESP32
### Procedimiento:
- 📶 Se configuró un **Home Gateway** con los parámetros definidos en el diseño (**SSID y clave de seguridad**).
- 🔗 Se conectó el **ESP32** al **Home Gateway** y se verificó que recibiera la dirección **IP fija** configurada manualmente.
- 📡 Se utilizó la herramienta de **ping en Cisco Packet Tracer** para comprobar que el ESP32 podía comunicarse con el **broker MQTT**.

### Desafíos y Soluciones:
- ❌ **El ESP32 no se conectaba correctamente al broker MQTT.**
- ✅ **Solución:** Se revisaron las credenciales de acceso y se verificó que la configuración de conexión **MQTT** fuera correcta.

---

## 2️⃣ Validación de la Comunicación con los Sensores
### Procedimiento:
- 🏃‍♂️ Se conectó el **sensor PIR** al **ESP32** y se verificó la detección de movimiento.
- 🔄 Se revisó que el **ESP32** transmitiera los datos al broker **MQTT** correctamente.

### Desafíos y Soluciones:
- ❌ **No se recibió información del sensor PIR.**
- ✅ **Solución:** Se verificó la conexión física y se reconfiguraron los **pines GPIO**.

---

## 3️⃣ Prueba del Envío y Recepción de Datos vía MQTT
### Procedimiento:
- 📱 Se utilizó un **dispositivo móvil** conectado al **broker MQTT**.
- 📡 Se suscribió al **tópico MQTT** correspondiente para recibir los datos del **sensor PIR**.
- 🔄 Se verificó la llegada de **datos en tiempo real**.

### Desafíos y Soluciones:
- ❌ **Los datos no llegaban al dispositivo móvil.**
- ✅ **Solución:** Se revisaron los **tópicos suscritos** y se probó con diferentes **niveles de QoS**.

---

## 4️⃣ Configuración de Credenciales Automáticas
### Desafíos y Soluciones:
- ❌ **El servidor no generaba credenciales automáticamente tras una brecha de energía.**
- ✅ **Solución:** Se configuró el **broker MQTT** para que genere un **usuario autorizado con contraseña automáticamente** al reiniciarse, asegurando la **persistencia de credenciales**.

- ❌ **Los clientes no se conectaban automáticamente al broker tras un reinicio.**
- ✅ **Solución:** Se implementó una lógica en el **ESP32** para que almacene las **credenciales correctas** y se reconecte automáticamente al **broker MQTT**.

---

# Conclusión

Tras realizar las pruebas de validación en **Cisco Packet Tracer**, se confirmó que el sistema funciona de manera **estable y confiable** dentro de la simulación. Los principales aspectos validados fueron:

- ✅ **La conexión del ESP32 al Home Gateway** y la configuración correcta de la **dirección IP fija**.
- ✅ **La comunicación efectiva entre el ESP32 y el sensor PIR**.
- ✅ **El envío y recepción de datos mediante MQTT**.
- ✅ **La generación y almacenamiento automático de credenciales en caso de una brecha de energía**.
- ✅ **La reconexión automática de los clientes MQTT al broker**.

Con esta validación, el sistema **IoT** queda listo para su **implementación en un entorno real**. 🚀

---

# Referencias

[1] **Nguyen, T., et al.** (2021). *"MQTT in IoT Systems: A Performance Analysis."* Journal of IoT Research.  

[2] **Smith, J., et al.** (2020). *"Motion Detection in IoT Applications."* Sensors & Actuators Journal.  
