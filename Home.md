# Design Overview

## 1. Arquitectura de Conectividad

El sistema implementa una arquitectura IoT basada en:

- **ESP32** como dispositivo sensor/controlador principal.
- **Protocolo MQTT** para comunicación inalámbrica.
- **Broker externo** como punto central de comunicación.
- **Protocolo One-Wire** para conexión con sensores.

---

## 2. Protocolos Clave

| **Protocolo**  | **Aplicación**                 | **Beneficios**                           |
|---------------|--------------------------------|------------------------------------------|
| **One-Wire**  | Conexión ESP32-sensores       | - Reducción de cables  <br> - Bajo consumo energético |
| **MQTT**      | Comunicación Wi-Fi            | - Bajo ancho de banda  <br> - Ideal para IoT |
| **Wi-Fi (802.11n)** | Transporte de datos       | - Alta compatibilidad <br> - Rango adecuado |

---

## 3. Sustitución de Componentes en Packet Tracer

Debido a limitaciones de la plataforma:

- **Sensor de partículas (SDS011)** → Reemplazado por **sensor PIR**.
- **Comunicación One-Wire** → Simulada mediante **señales digitales**.
- **Broker MQTT** → Simulado con **servidor HTTP**.

---

# Validation Process

## 1. Configuración Inicial

- **Asignación de IPs estáticas:**
  - **Broker:** `192.168.25.2`
  - **ESP32:** `192.168.25.1`
- **Conexión mediante home gateway.**
- **Autenticación automática configurada para:**
  - Generación de credenciales persistentes en el broker.
  - Reconexión automática de clientes después de cortes de energía.

---

## 2. Pruebas Realizadas

### **Pruebas de autenticación:**
- ✅ Verificación de generación automática de usuario/contraseña en el broker.
- ✅ Comprobación de reconexión automática con credenciales persistentes.
- ✅ Simulación de cortes de energía y recuperación de conexión.

### **Comunicación One-Wire simulada:**
- ✅ Verificación de lectura estable de sensores.
- ✅ Adaptación de valores digitales a mediciones simuladas.

### **Flujo MQTT:**
- 📡 Publicación de datos desde **ESP32**.
- 🔄 Recepción en **broker simulado**.
- 📱 Visualización en **cliente móvil**.

---

## 3. Desafíos y Soluciones

| **Desafío**                              | **Solución Implementada**                                 |
|-----------------------------------------|--------------------------------------------------------|
| **Generación de credenciales persistentes** | Configuración de autenticación automática en broker simulado |
| **Reconexión automática post-cortes**   | Implementación de mecanismo de persistencia de credenciales |
| **Falta de soporte nativo para One-Wire** | Emulación mediante pines digitales |
| **Ausencia de broker MQTT integrado**   | Uso de servidor HTTP como simulador |
| **Limitación en tipos de sensores**     | Adaptación de **sensor PIR** para simular **SDS011** |

---

# Supporting References

1. **Dallas Semiconductor**, "1-Wire® Protocol Technical Guide", 2008.
2. **P. Jayaraman et al.**, "MQTT-Based Resource Discovery for IoT", *IEEE IoT Journal*, vol. 3, no. 6, 2016.
3. **IEEE Std 802.11n-2009**, "Wireless LAN Specifications".
4. **M. H. Ibrahim**, "Single-Bus Protocols for Low-Power Sensor Networks", *IEEE Sensors J.*, vol. 18, no. 5, 2018.
5. **OASIS Standard**, "MQTT Version 3.1.1", 2014 (*Sección 4 - Seguridad*).

---
# Anexos 
## Acta de Integrantes y responsabilidades 
[**Acta de Integrantes y Responsabilidades**](https://www.canva.com/design/DAGi8pQ3Bj4/R5g2cN6YbL3v__PQELC31g/edit?utm_content=DAGi8pQ3Bj4&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)
