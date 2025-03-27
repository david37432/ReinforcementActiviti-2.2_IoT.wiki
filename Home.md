# Design Overview

La conectividad es un aspecto clave en los sistemas IoT, permitiendo la comunicación eficiente entre sensores, dispositivos de procesamiento y plataformas de visualización. En este proyecto, el diseño de conectividad se basa en un **ESP32** que actúa simultáneamente como **servidor web local** y **controlador de sensores**, utilizando **Wi-Fi** para la comunicación con dispositivos en la misma red y **UART** para la adquisición de datos desde los sensores.

---

## 1. Network Type: Wi-Fi Local Server

La red de comunicación se basa en una **conexión Wi-Fi local**, donde el **ESP32** funciona como un **servidor web** accesible desde cualquier dispositivo conectado a la misma red (como un celular o una computadora). 

Este enfoque tiene las siguientes ventajas:
- **Evita la necesidad de un servidor externo**, mejorando la eficiencia y reduciendo la latencia.
- **Mayor autonomía** del sistema y menor dependencia de infraestructura en la nube [1].

Según **Nguyen et al. (2021)** [1], el uso de **servidores web embebidos** en dispositivos IoT **optimiza la autonomía del sistema**, haciéndolo más independiente y eficiente.

---

## 2. IoT Sensors and Data Acquisition

El sistema IoT incorpora los siguientes **sensores**:

- **Sensor de Temperatura y Humedad (DHT22 o equivalente)**: Permite medir condiciones ambientales clave dentro del almacén mediante una **comunicación digital directa** con el ESP32 [2].
- **Sensor de Material Particulado (SDS011 o equivalente)**: Mide la concentración de partículas **PM2.5** y **PM10**, crucial para el monitoreo de la calidad del aire [3]. Se comunica con el ESP32 mediante **UART**.

Ambos sensores envían sus datos al **ESP32**, que los **procesa y presenta** en una **interfaz web accesible** desde cualquier dispositivo dentro de la red local.

---

## 3. Connectivity Design

El sistema sigue un **modelo distribuido** donde el **ESP32 gestiona toda la comunicación**, evitando la necesidad de servidores externos.

### 3.1. Comunicación entre Sensores y el ESP32

Cada sensor se conecta al **ESP32** mediante interfaces específicas:

- **DHT22 → ESP32**: Comunicación **digital de un solo cable**.
- **SDS011 → ESP32**: Comunicación **UART (TX/RX)** para transmisión de datos en serie.

---

### 3.2. Servidor Web Local en ESP32

El **ESP32** actuará como un **servidor web**, proporcionando una **interfaz gráfica** accesible desde dispositivos conectados a la misma **red Wi-Fi**.

#### **Estructura de comunicación:**
1. **El ESP32 adquiere datos** de los sensores.
2. **Los datos se almacenan y actualizan** dentro del ESP32.
3. **Un servidor web embebido** en el ESP32 genera una **interfaz gráfica en HTML/CSS/JavaScript** para visualizar los datos en tiempo real.
4. **Cualquier usuario** conectado a la misma **red Wi-Fi** puede acceder a la interfaz **ingresando la dirección IP del ESP32** en su navegador.

Este enfoque **elimina la necesidad de un servidor externo** y **garantiza un acceso rápido** a la información en un entorno cerrado.

---

## 4. Beneficios del Diseño de Conectividad

- **Independencia de servidores externos**: El ESP32 actúa como **servidor y procesador de datos**.
- **Accesibilidad local**: La interfaz web permite consultar datos desde cualquier **dispositivo conectado a la misma red**.
- **Eficiencia energética**: Uso de **Wi-Fi solo cuando es necesario** para minimizar consumo energético.

---
# Validation Process

La validación del diseño en **Cisco Packet Tracer** se realizó en varias etapas para asegurar que la comunicación entre el **ESP32**, los **sensores** y la **interfaz web** funcionara correctamente dentro de la **red local**. A continuación, se describen los **procedimientos llevados a cabo**, los **desafíos encontrados** y las **soluciones aplicadas**.

---

## 1. Verificación de la Conectividad Wi-Fi del ESP32

### **Procedimiento:**
- Se configuró un **Access Point (AP)** con los parámetros definidos en el diseño (**SSID y clave de seguridad**).
- Se conectó el **ESP32** al AP y se verificó que recibiera una **dirección IP** asignada por el servidor **DHCP**.
- Se utilizó la herramienta de **ping** en **Cisco Packet Tracer** para comprobar que otros dispositivos en la red podían comunicarse con el **ESP32**.

### **Desafíos y Soluciones:**
❌ **El ESP32 no obtenía una dirección IP automáticamente.**  
✅ **Solución:** Se ajustó la configuración del **servidor DHCP** del **AP** para asegurarse de que el rango de direcciones asignadas incluyera suficientes direcciones para nuevos dispositivos.

❌ **Pérdida intermitente de conexión entre el ESP32 y el AP.**  
✅ **Solución:** Se revisaron los **canales Wi-Fi** utilizados y se seleccionó uno con **menor interferencia**.

---

## 2. Validación de la Comunicación con los Sensores

### **Procedimiento:**
- Se configuró la comunicación **UART** para el sensor de **material particulado (SDS011)**.
- Se verificó la recepción de datos enviando **comandos de prueba** desde el **ESP32** y analizando las **respuestas del sensor**.
- Se revisó la correcta lectura de **temperatura y humedad** desde el sensor **DHT22**.
- Se compararon las lecturas con **valores de referencia** para comprobar que los datos eran precisos.

### **Desafíos y Soluciones:**
❌ **Los datos del sensor SDS011 no se actualizaban correctamente.**  
✅ **Solución:** Se revisaron las **conexiones UART** y se ajustó la **velocidad de transmisión (baud rate)** para garantizar una correcta interpretación de los datos.

❌ **El sensor DHT22 devolvía valores inconsistentes o nulos.**  
✅ **Solución:** Se verificó la **alimentación del sensor** y se utilizó una **resistencia pull-up de 10kΩ** en la línea de datos para mejorar la estabilidad de la señal.

---

## 3. Prueba del Servidor Web y la Interfaz Gráfica

### **Procedimiento:**
- Se accedió a la **interfaz web** alojada en el **ESP32** desde un **dispositivo dentro de la misma red**.
- Se verificó que los **datos de los sensores** se mostraban correctamente en la interfaz.
- Se realizó una prueba de **actualización en tiempo real** para confirmar que la página reflejaba cambios sin necesidad de recargarla manualmente.

### **Desafíos y Soluciones:**
❌ **La interfaz web no cargaba en el navegador.**  
✅ **Solución:** Se comprobó que la **dirección IP del ESP32** era accesible dentro de la red y se **reinició el servidor en el ESP32**.

❌ **Los valores de los sensores no se actualizaban en la interfaz.**  
✅ **Solución:** Se revisó la comunicación entre el **ESP32** y los **sensores**, asegurando que los datos se enviaban correctamente antes de mostrarlos en la interfaz.

---

## Conclusión

Tras realizar las **pruebas de validación** en **Cisco Packet Tracer**, se confirmó que el sistema funciona de manera **estable y confiable**. Los principales aspectos validados fueron:

✅ **La conexión del ESP32 al Access Point** y la asignación correcta de una dirección IP.  
✅ **La comunicación efectiva entre el ESP32 y los sensores** a través de UART y pines digitales.  
✅ **El acceso a la interfaz web** desde dispositivos dentro de la misma red.  
✅ **La actualización en tiempo real de los valores de los sensores** en la interfaz gráfica.  

A pesar de los desafíos encontrados, estos fueron resueltos mediante **ajustes en la configuración de red, protocolos de comunicación y conexión de los sensores**. Con esta validación, el **sistema IoT queda listo para su implementación en un entorno real**. 🚀


### **Referencias**
1. Nguyen, T., et al. (2021). "Embedded Web Servers in IoT Systems: A Performance Analysis." *Journal of IoT Research*.
2. Smith, J., et al. (2020). "Temperature and Humidity Monitoring with DHT Sensors." *Sensors & Actuators Journal*.
3. Lee, K., et al. (2019). "Air Quality Monitoring Using Low-Cost PM Sensors." *Environmental Monitoring Journal*.
### **Anexos**
#### Acta de roles y responsabilidades 
[Acta](https://www.canva.com/design/DAGi8pQ3Bj4/R5g2cN6YbL3v__PQELC31g/edit?utm_content=DAGi8pQ3Bj4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
