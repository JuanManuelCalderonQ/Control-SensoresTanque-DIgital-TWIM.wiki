# Wiki Técnica: Gemelo Digital para Control y Monitoreo Remoto de Tanque de Agua

Esta wiki documenta de forma exhaustiva las fases de diseño, implementación y validación experimental del Gemelo Digital (*Digital Twin*) desarrollado para la supervisión y control de nivel de un tanque de almacenamiento industrial. El sistema integra una arquitectura de convergencia IT/OT basada en CODESYS, un nodo Edge con Arduino UNO R4 WiFi y la plataforma IoT Ubidots.

---

# 1. Fase de Diseño del Gemelo Digital

## 1.1. Arquitectura General del Sistema

El gemelo digital implementa una arquitectura híbrida de convergencia IT/OT (*Information Technology / Operational Technology*), permitiendo la supervisión y el control en tiempo real entre el entorno de automatización industrial y una plataforma en la nube:

### 1.2. Arquitectura de Integración IT/OT

El flujo de datos se diseñó bajo una topología desacoplada en tres capas funcionales:

```text
 ┌────────────────────────────────────────────────────────────────┐
 │                      CAPA IT / SUPERVISIÓN                     │
 │      Plataforma Cloud: Ubidots (Dispositivo: tanque-codesys)   │
 │         - Panel HMI: Control Tanque Agua                       │
 │         - Protocolo: MQTT sobre TCP/IP                         │
 └──────────────────────────────▲─────────────────────────────────┘
                                │ JSON Telemetry / Subscriptions
                                ▼
 ┌────────────────────────────────────────────────────────────────┐
 │                     CAPA EDGE / GATEWAY                        │
 │           Microcontrolador: Arduino UNO R4 WiFi                │
 │         - Cliente MQTT (PubSubClient)                          │
 │         - Servidor Modbus TCP (Puerto 502)                     │
 │         - Traducción de registros y buffers de memoria         │
 └──────────────────────────────▲─────────────────────────────────┘
                                │ Modbus TCP (Polled Registers)
                                ▼
 ┌────────────────────────────────────────────────────────────────┐
 │                  CAPA OT / CONTROL Y SIMULACIÓN                │
 │                     Entorno: CODESYS SoftPLC                   │
 │         - Maestro Modbus TCP                                   │
 │         - Modelo dinámico del Gemelo Digital (Tanque 0 a 3)    │
 │         - Lógica de control de bombeo, enclavamientos y alarmas│
 └────────────────────────────────────────────────────────────────┘
<html>
<body>
<!--StartFragment--><h3><span>1.3. Esquema de Direccionamiento y Diccionario de Datos</span></h3><p><span>Se estableció una correspondencia unívoca entre las memorias industriales de CODESYS, los registros Modbus expuestos por el Arduino y los tópicos de publicación/suscripción en Ubidots:</span></p><div><div>
Variable | Tipo de Dato | Rango | Registro Modbus TCP | Sentido de Datos | Tópico / Clave MQTT (Ubidots) | Función en el Sistema
-- | -- | -- | -- | -- | -- | --
control_iot | BOOL | 0 ó 1 | Holding Register 40001 (bit 0) | Ubidots → Arduino → CODESYS | .../tanque-codesys/control_iot | Marcha/Parada remota del ciclo de llenado
nivel_tanque | REAL / INT | 0.00 a 3.00 | Holding Register 40002 (Escalado × 100) | CODESYS → Arduino → Ubidots | .../tanque-codesys/nivel-de-agua-en-tanque | Variable de proceso calculada por el gemelo
alarma | BOOL | 0 (Normal), 1 (Alarma) | Input Register 30001 | CODESYS → Arduino → Ubidots | .../tanque-codesys/alarma | Detección de sobrellenado (h ≥ 3.00) o fallo
setpoint_nivel | INT | 0, 1, 2, 3 | Holding Register 40003 | Ubidots → Arduino → CODESYS | .../tanque-codesys/setpoint_nivel | Nivel objetivo de regulación

</div></div><!--EndFragment-->
</body>
</html>
