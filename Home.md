# Design Overview

## Connectivity Design

El diseño de conectividad para nuestra aplicación IoT se basa en una red **Wi-Fi**, seleccionada por su amplia disponibilidad, facilidad de implementación y compatibilidad con dispositivos IoT de bajo consumo. La red **Wi-Fi** permite la comunicación eficiente entre los sensores, el controlador principal y la plataforma de monitoreo, garantizando una transmisión de datos confiable y de baja latencia.

### Dispositivos IoT involucrados:
- **Sensor de lluvia**: Detecta la presencia de agua en el entorno y envía alertas cuando se superan umbrales críticos.
- **Sensor ultrasónico**: Mide distancias y se utiliza para detectar niveles de líquido o la proximidad de objetos.
- **ESP32 (Controlador IoT)**: Actúa como el nodo central de la red, gestionando la comunicación entre sensores y la nube.
- **Servidor MQTT**: Maneja la comunicación entre dispositivos utilizando el protocolo **MQTT**.
- **Cliente MQTT**: Dispositivos que suscriben o publican información en los temas definidos.

---

## Network Type

Se ha implementado una red **Wi-Fi de 2.4 GHz**, ideal para IoT debido a su amplio alcance y bajo consumo energético. Esta red conecta los dispositivos IoT con un **router**, permitiendo el acceso a **Internet** y a la infraestructura en la nube.

---

## Protocols Used

### **MQTT (Message Queuing Telemetry Transport)**
- Elegido por su **bajo consumo de ancho de banda** y su modelo de comunicación **publicador/suscriptor**, lo que optimiza la transmisión de datos en redes IoT.
- Se implementa con un **broker MQTT** que gestiona la comunicación entre dispositivos.

### **HTTP (Hypertext Transfer Protocol)**
- Utilizado para la configuración inicial y comunicación con plataformas web de monitoreo.

### **Wi-Fi (IEEE 802.11)**
- Proporciona la conectividad entre los dispositivos IoT y el **servidor MQTT** a través de la red local.

---

Este diseño garantiza una comunicación eficiente, optimizando el uso de los recursos de red y facilitando la integración con otros sistemas IoT.
