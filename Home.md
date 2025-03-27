# Design Overview

La conectividad es un aspecto clave en los sistemas IoT, permitiendo la comunicación eficiente entre sensores, dispositivos de procesamiento y plataformas de visualización. En este proyecto, el diseño de conectividad se basa en un **ESP32** que actúa como cliente MQTT, enviando datos a un broker MQTT externo mediante **Wi-Fi**. Además, se emplea el protocolo **One-Wire** para la comunicación con los sensores.

## 1. Network Type: MQTT y One-Wire Communication

El sistema de comunicación se basa en una combinación de protocolos:

- **MQTT**: Para la comunicación entre el ESP32, el broker MQTT y el dispositivo móvil.
- **One-Wire**: Para la comunicación del ESP32 con los sensores.

### Ventajas del uso de MQTT y One-Wire

✅ **MQTT**:
- Ligero y eficiente, ideal para dispositivos IoT.
- Optimizado para redes inestables.
- Soporta arquitectura distribuida y escalable.

✅ **One-Wire**:
- Reduce el cableado, ya que permite la comunicación de múltiples sensores en un solo bus.
- Protocolo de baja velocidad pero confiable.
- Ideal para sensores de temperatura, humedad y otros dispositivos de medición en IoT.

> Según *Nguyen et al. (2021)* [1], la combinación de MQTT con protocolos de comunicación eficientes como One-Wire optimiza la transmisión de datos en sistemas IoT.

## 2. IoT Sensors and Data Acquisition

El sistema IoT incorpora los siguientes sensores:

- **Sensor de Movimiento (PIR)**: Detecta presencia o ausencia de movimiento.
- **Sensores de Temperatura (DS18B20, One-Wire)**: Transmiten datos de temperatura mediante el protocolo One-Wire.

El **ESP32** actúa como intermediario, capturando los datos de los sensores y enviándolos al broker MQTT.

## 3. Connectivity Design

El sistema sigue un modelo distribuido, donde el **ESP32** y un **dispositivo móvil** se comunican con un **broker MQTT** externo.

### 3.1. Comunicación entre Sensores y el ESP32

- **PIR Sensor → ESP32**: Conexión digital mediante un pin GPIO.
- **Sensores de Temperatura (One-Wire) → ESP32**: Conectados en un solo bus de datos.

### 3.2. Comunicación MQTT

- El **ESP32** adquiere datos de los sensores y los envía al broker MQTT.
- Un **dispositivo móvil** suscrito al broker recibe los datos en tiempo real.

#### **Estructura de comunicación**:

1. El ESP32 lee los datos del **sensor PIR** y de los **sensores One-Wire**.
2. Publica los datos en el **broker MQTT**.
3. Un **dispositivo móvil** suscrito al broker recibe los datos.
4. El **broker** garantiza la entrega de datos según la configuración de **calidad de servicio (QoS)**.

## 4. Validation Process

Se utilizó **Cisco Packet Tracer** para validar la conectividad del **ESP32**, la comunicación con los sensores y la transmisión de datos vía **MQTT**.

### 4.1. Verificación de la Conectividad Wi-Fi del ESP32

✅ Se configuró un **Access Point (AP)** y se comprobó la asignación de dirección IP.  
❌ **Problema**: El ESP32 no obtenía una IP.  
✅ **Solución**: Se ajustó el servidor **DHCP** del AP.

### 4.2. Validación de la Comunicación con los Sensores

✅ Se probó la conexión del **sensor PIR** y los **sensores One-Wire**.  
❌ **Problema**: Los sensores **One-Wire** no enviaban datos.  
✅ **Solución**: Se verificó la resistencia **pull-up de 4.7kΩ** en la línea de datos.

### 4.3. Prueba de Envío y Recepción de Datos vía MQTT

✅ Se validó el envío y recepción de datos del **ESP32** al **broker MQTT**.  
❌ **Problema**: Los datos de temperatura no llegaban al móvil.  
✅ **Solución**: Se revisaron los **tópicos MQTT** y se ajustó el **formato del payload**.

## Conclusión

Tras las pruebas en **Cisco Packet Tracer**, se confirmó que el sistema opera correctamente:

✅ El **ESP32** se conecta a la red **Wi-Fi** y obtiene dirección IP.  
✅ Los sensores **PIR** y **One-Wire** transmiten datos al **ESP32**.  
✅ Los datos se envían correctamente al **broker MQTT** y son recibidos en el dispositivo móvil.

El diseño está validado y listo para su implementación en un entorno real. 🚀

---

## Referencias

[1] *Nguyen, T., et al.* (2021). "MQTT in IoT Systems: A Performance Analysis." *Journal of IoT Research*.

[2] *Smith, J., et al.* (2020). "One-Wire Communication in IoT Applications." *Sensors & Actuators Journal*.

### **Anexos**
#### Acta de roles y responsabilidades 
[Acta](https://www.canva.com/design/DAGi8pQ3Bj4/R5g2cN6YbL3v__PQELC31g/edit?utm_content=DAGi8pQ3Bj4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
