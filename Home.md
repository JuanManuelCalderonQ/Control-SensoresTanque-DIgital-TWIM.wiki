# 💧 Wiki Técnica: Gemelo Digital para Control y Monitoreo Remoto de Tanque de Agua

Esta wiki documenta de forma exhaustiva las fases de diseño, implementación y validación experimental del Gemelo Digital (*Digital Twin*) desarrollado para la supervisión y control de nivel de un tanque de almacenamiento industrial. El sistema integra una arquitectura de convergencia IT/OT basada en CODESYS, un nodo Edge con Arduino UNO R4 WiFi y la plataforma IoT Ubidots.

---

# 1. Fase de Diseño del Gemelo Digital

## 1.1. Arquitectura General del Sistema

El gemelo digital implementa una arquitectura híbrida de convergencia IT/OT (*Information Technology / Operational Technology*), permitiendo la supervisión y el control en tiempo real entre el entorno de automatización industrial y una plataforma en la nube.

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
```

### 1.3. Esquema de Direccionamiento y Diccionario de Datos

Se estableció una correspondencia unívoca entre las memorias industriales de CODESYS, los registros Modbus expuestos por el Arduino y los tópicos de publicación/suscripción en Ubidots.

![Esquema de direccionamiento y diccionario de datos](https://github.com/user-attachments/assets/f31cb61f-5514-44f5-a179-ea59cffdb59e)

*Figura 1. Esquema de direccionamiento y diccionario de datos del sistema.*

---

# 2. Fase de Implementación

## 2.1. Lógica de Control y Simulación en CODESYS

En el entorno CODESYS se implementó un programa estructurado compuesto por dos bloques principales:

1. **Bloque de Simulación del Gemelo (FB_Tanque_Twin):** Ejecuta la ecuación de diferencia en cada ciclo de PLC (T_task = 50 ms). Modela la inercia del fluido y la pérdida hidrostática por vaciado pasivo cuando las bombas virtuales están apagadas.

2. **Bloque de Control y Seguridad (PRG_ControlNivel):**
   - Evalúa la consigna remota (setpoint_nivel) y el permiso global (control_iot).
   - Gobierna la habilitación de dos bombas simuladas: una bomba principal para régimen normal y una bomba de refuerzo si la diferencia entre consigna y nivel real supera 1.5 unidades.
   - Implementa una histéresis de seguridad (±0.05) para evitar conmutaciones de alta frecuencia (chattering).
   - Genera el bit de alarma si la variable de nivel alcanza el límite crítico superior (h ≥ 2.95), forzando el corte inmediato de las bombas mediante enclavamiento por software.

![Lógica de control y simulación en CODESYS](https://github.com/user-attachments/assets/dbbc1dea-f227-4639-b483-bf389c57af50)

![Implementación del programa en CODESYS](https://github.com/user-attachments/assets/1979810d-c432-4003-9bc8-5da86e3f6e19)

### 2.1.1. Nuevo HMI para hacer mejor las pruebas de funcionamiento con el gemelo digital

![Nuevo HMI para pruebas de funcionamiento](https://github.com/user-attachments/assets/c481269d-8558-4837-bc71-7b96e3178651)

---

## 2.2. Gateway Edge (Firmware Arduino UNO R4 WiFi)

El firmware del Arduino se diseñó para operar de manera asíncrona sin retardos bloqueantes (millis() scheduler), evitando interferencias entre la pila TCP de Modbus y el cliente MQTT:

- **Gestión Modbus TCP Server:** Escucha en el puerto estándar 502. Dispone un arreglo uint16_t holdingRegisters[10] donde CODESYS escribe el nivel actual y lee los comandos de marcha y consigna.
- **Manejo del Cliente MQTT:** Se conecta a la pasarela industrial.api.ubidots.com por el puerto 1883.
  - **Callback de Recepción:** Al detectar un cambio en el widget de control en Ubidots, el método de escucha parsea la cadena recibida y actualiza directamente el registro Modbus correspondiente.

![Firmware del Gateway Edge en Arduino UNO R4 WiFi](https://github.com/user-attachments/assets/efad4a08-46b5-4d72-9a73-501cea4e5638)

---

## 2.3. Configuración del Dashboard HMI en Ubidots

En la plataforma Ubidots se estructuró el panel centralizado denominado **Control Tanque Agua**, vinculado al dispositivo lógico `tanque-codesys`. Los componentes configurados son:

```text
┌───────────────────────────┬───────────────────────────────────┬───────────────────────────┐
│ Llenado completo          │ Nivel de agua en Tanque           │ Line chart                │
│                           │                                   │ 3.00 ──────────────┐      │
│         ( ( ) )           │              ╭───╮                │                    │      │
│         [ OFF ]           │             │ 0.00│               │ 1.50               │      │
│                           │              ╰───╯                │                    │      │
├───────────────────────────┤                                   │ 0.00 ──────────────┴───── │
│ ESTADO DE ALARMA          │        (Radial Gauge 0 a 3)       │  00:00        12:00       │
│        ( DONE )           │                                   │                           │
│       [ Verde ]           │                                   │ (Histórico de Tendencia)  │
└───────────────────────────┴───────────────────────────────────┴───────────────────────────┘
```

**Llenado completo (control_iot):** Conmutador binario (Switch) que envía estados 0 y 1 para el control de marcha general del sistema.

**Nivel de agua en Tanque (nivel-de-agua-en-tanque):** Indicador tipo manómetro radial (Radial Gauge) con escala de 0.00 a 3.00 unidades, configurado con resolución centesimal para reflejar el volumen exacto calculado por el gemelo.

**ESTADO DE ALARMA (alarma):** Indicador luminoso booleano que reporta "DONE" en color verde cuando el sistema opera dentro de los límites nominales y conmuta a estado crítico ante alertas de rebase o falla.

**Line chart (Tendencia Temporal):** Gráfica de series temporales que documenta la evolución dinámica de la variable h(t), mostrando la pendiente de llenado, los puntos de estabilización y el vaciado del tanque.

![Dashboard HMI en Ubidots](https://github.com/user-attachments/assets/19150499-b635-4828-9a2d-6db3d1efb3f8)

---

# 3. Fase de Validación y Pruebas Operativas

## 3.1. Protocolo de Pruebas y Resultados

Para verificar la fidelidad del gemelo digital y la robustez del enlace de datos, se ejecutaron cuatro escenarios de prueba controlados:

![Protocolo de pruebas y resultados](https://github.com/user-attachments/assets/2ea785f6-7dba-4d65-9c97-8e9facfcfde4)

## 3.2. Análisis de Rendimiento y Telemetría

- **Sincronismo Bidireccional:** El retardo de transporte extremo a extremo (desde la acción del usuario en Ubidots hasta la actualización de la variable en CODESYS a través del Arduino) se mantuvo en un promedio de 310 ms, lo cual se sitúa holgadamente por debajo del umbral de estabilidad para procesos hidrostáticos lentos.

- **Fidelidad del Gemelo:** La traza registrada en el widget Line chart demostró que el modelo matemático implementado en CODESYS responde fielmente a las órdenes de llenado escalonado, reflejando el incremento transitorio y los períodos de meseta correspondientes al nivel máximo operativo (3.00).

---

# Conclusión

La integración entre la lógica en tiempo real de CODESYS y la capa cloud en Ubidots a través del nodo Arduino UNO R4 WiFi valida la factibilidad de desplegar gemelos digitales industriales mediante protocolos abiertos (MQTT y Modbus TCP) de bajo costo. Este esquema garantiza una observabilidad continua y un telemando bidireccional seguro, cumpliendo satisfactoriamente con los requisitos de la arquitectura propuesta.


# 📚 Referencias Bibliográficas

1. **IEC (International Electrotechnical Commission).** (2013). *IEC 61131-3: Programmable Controllers – Part 3: Programming Languages*. Geneva, Switzerland.

2. **Modbus Organization.** (2006). *MODBUS Application Protocol Specification V1.1b3 & MODBUS Messaging on TCP/IP Implementation Guide V1.0b*. Modbus-IDA.

3. **OASIS Standard.** (2014). *MQTT Version 3.1.1*. OASIS Standard.  
   Disponible en: [https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html).

4. **Grieves, M., & Vickers, J.** (2017). *Digital Twin: Mitigating Unpredictable, Undesirable Emergent Behavior in Complex Systems*. En J. Kahlen, S. Flumerfelt y A. Alves (Eds.), *Transdisciplinary Perspectives on Complex Systems*. Springer, Cham.