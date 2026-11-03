<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>💧 Wiki Técnica: Gemelo Digital para Control y Monitoreo Remoto de Tanque de Agua</span></h1><blockquote><p><strong><span>Documentación técnica del proyecto</span></strong></p><p><span>Desarrollo, integración y validación experimental de un Gemelo Digital (</span><em><span>Digital Twin</span></em><span>) para la supervisión y el control de nivel de un tanque de almacenamiento industrial.</span></p><p><strong><span>Tecnologías:</span></strong><span> CODESYS · Arduino UNO R4 WiFi · MQTT · Modbus TCP · Ubidots.</span></p></blockquote><p><span>Esta wiki documenta de forma exhaustiva las fases de diseño, implementación y validación experimental del Gemelo Digital desarrollado para la supervisión y control de nivel de un tanque de almacenamiento industrial. El sistema integra una arquitectura de convergencia IT/OT basada en CODESYS, un nodo Edge con Arduino UNO R4 WiFi y la plataforma IoT Ubidots.</span></p><div><hr></div><h1><span>📑 Contenido</span></h1><ol start="1"><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#1-fase-de-dise%C3%B1o-del-gemelo-digital"><span>Fase de Diseño del Gemelo Digital</span></a></p><ul><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#11-arquitectura-general-del-sistema"><span>1.1. Arquitectura General del Sistema</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#12-arquitectura-de-integraci%C3%B3n-itot"><span>1.2. Arquitectura de Integración IT/OT</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#13-esquema-de-direccionamiento-y-diccionario-de-datos"><span>1.3. Esquema de Direccionamiento y Diccionario de Datos</span></a></p></li></ul></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#2-fase-de-implementaci%C3%B3n"><span>Fase de Implementación</span></a></p><ul><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#21-l%C3%B3gica-de-control-y-simulaci%C3%B3n-en-codesys"><span>2.1. Lógica de Control y Simulación en CODESYS</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#22-gateway-edge-firmware-arduino-uno-r4-wifi"><span>2.2. Gateway Edge: Arduino UNO R4 WiFi</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#23-configuraci%C3%B3n-del-dashboard-hmi-en-ubidots"><span>2.3. Dashboard HMI en Ubidots</span></a></p></li></ul></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#3-fase-de-validaci%C3%B3n-y-pruebas-operativas"><span>Fase de Validación y Pruebas Operativas</span></a></p><ul><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#31-protocolo-de-pruebas-y-resultados"><span>3.1. Protocolo de Pruebas y Resultados</span></a></p></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#32-an%C3%A1lisis-de-rendimiento-y-telemetr%C3%ADa"><span>3.2. Análisis de Rendimiento y Telemetría</span></a></p></li></ul></li><li><p><a href="https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#conclusi%C3%B3n"><span>Conclusión</span></a></p></li></ol><div><hr></div><h1><span>1. Fase de Diseño del Gemelo Digital</span></h1><h2><span>1.1. Arquitectura General del Sistema</span></h2><p><span>El gemelo digital implementa una arquitectura híbrida de convergencia IT/OT (</span><em><span>Information Technology / Operational Technology</span></em><span>), permitiendo la supervisión y el control en tiempo real entre el entorno de automatización industrial y una plataforma en la nube.</span></p><h2><span>1.2. Arquitectura de Integración IT/OT</span></h2><p><span>El flujo de datos se diseñó bajo una topología desacoplada en tres capas funcionales:</span></p><pre><code><span>┌────────────────────────────────────────────────────────────────┐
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
└────────────────────────────────────────────────────────────────┘</span></code></pre><h3><span>Descripción de las capas</span></h3>
Capa | Tecnología | Responsabilidad
-- | -- | --
IT / Supervisión | Ubidots | Visualización, monitoreo y telemando remoto mediante MQTT.
Edge / Gateway | Arduino UNO R4 WiFi | Comunicación entre Modbus TCP y MQTT, traducción de registros y gestión de datos.
OT / Control | CODESYS SoftPLC | Simulación del tanque, ejecución de la lógica de control y gestión de alarmas.

<h2><span>1.3. Esquema de Direccionamiento y Diccionario de Datos</span></h2><p><span>Se estableció una correspondencia unívoca entre las memorias industriales de CODESYS, los registros Modbus expuestos por el Arduino y los tópicos de publicación/suscripción en Ubidots.</span></p><p><span>&lt;figure&gt;<br>  &lt;img width="846" alt="Esquema de direccionamiento y diccionario de datos" src="</span><a href="https://github.com/user-attachments/assets/f31cb61f-5514-44f5-a179-ea59cffdb59e"><span>https://github.com/user-attachments/assets/f31cb61f-5514-44f5-a179-ea59cffdb59e</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 1.&lt;/b&gt; Esquema de direccionamiento y diccionario de datos del sistema.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><div><hr></div><h1><span>2. Fase de Implementación</span></h1><h2><span>2.1. Lógica de Control y Simulación en CODESYS</span></h2><p><span>En el entorno CODESYS se implementó un programa estructurado compuesto por dos bloques principales:</span></p><h3><span>Bloque 1. Simulación del Gemelo (</span><code><span>FB_Tanque_Twin</span></code><span>)</span></h3><p><span>Ejecuta la ecuación de diferencia en cada ciclo de PLC (T_task = 50 ms). Modela la inercia del fluido y la pérdida hidrostática por vaciado pasivo cuando las bombas virtuales están apagadas.</span></p><h3><span>Bloque 2. Control y Seguridad (</span><code><span>PRG_ControlNivel</span></code><span>)</span></h3><p><span>Este bloque se encarga de:</span></p><ul><li><p><span>Evaluar la consigna remota (</span><code><span>setpoint_nivel</span></code><span>) y el permiso global (</span><code><span>control_iot</span></code><span>).</span></p></li><li><p><span>Gobernar la habilitación de dos bombas simuladas: una bomba principal para régimen normal y una bomba de refuerzo si la diferencia entre consigna y nivel real supera 1.5 unidades.</span></p></li><li><p><span>Implementar una histéresis de seguridad (±0.05) para evitar conmutaciones de alta frecuencia (</span><em><span>chattering</span></em><span>).</span></p></li><li><p><span>Generar el bit de alarma si la variable de nivel alcanza el límite crítico superior (h ≥ 2.95), forzando el corte inmediato de las bombas mediante enclavamiento por software.</span></p></li></ul><h3><span>Evidencias de implementación en CODESYS</span></h3><p><span>&lt;figure&gt;<br>  &lt;img width="1298" alt="Implementación de la lógica de control en CODESYS" src="</span><a href="https://github.com/user-attachments/assets/dbbc1dea-f227-4639-b483-bf389c57af50"><span>https://github.com/user-attachments/assets/dbbc1dea-f227-4639-b483-bf389c57af50</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 2.&lt;/b&gt; Implementación de la lógica de control y simulación en CODESYS.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><p><span>&lt;figure&gt;<br>  &lt;img width="1312" alt="Configuración y programación del gemelo digital en CODESYS" src="</span><a href="https://github.com/user-attachments/assets/1979810d-c432-4003-9bc8-5da86e3f6e19"><span>https://github.com/user-attachments/assets/1979810d-c432-4003-9bc8-5da86e3f6e19</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 3.&lt;/b&gt; Configuración y programación del modelo virtual del tanque.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><h3><span>Nuevo HMI para pruebas de funcionamiento</span></h3><p><span>Se desarrolló un nuevo HMI para facilitar las pruebas de funcionamiento y la interacción con el gemelo digital.</span></p><p><span>&lt;figure&gt;<br>  &lt;img width="1040" alt="Nuevo HMI para pruebas del gemelo digital" src="</span><a href="https://github.com/user-attachments/assets/c481269d-8558-4837-bc71-7b96e3178651"><span>https://github.com/user-attachments/assets/c481269d-8558-4837-bc71-7b96e3178651</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 4.&lt;/b&gt; Nueva interfaz HMI para la supervisión y ejecución de pruebas del gemelo digital.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><div><hr></div><h2><span>2.2. Gateway Edge (Firmware Arduino UNO R4 WiFi)</span></h2><p><span>El firmware del Arduino se diseñó para operar de manera asíncrona sin retardos bloqueantes (</span><code><span>millis()</span></code><span> scheduler), evitando interferencias entre la pila TCP de Modbus y el cliente MQTT.</span></p><h3><span>Gestión Modbus TCP Server</span></h3><p><span>Escucha en el puerto estándar </span><code><span>502</span></code><span>. Dispone un arreglo </span><code><span>uint16_t holdingRegisters[10]</span></code><span> donde CODESYS escribe el nivel actual y lee los comandos de marcha y consigna.</span></p><h3><span>Manejo del Cliente MQTT</span></h3><p><span>Se conecta a la pasarela </span><code><span>industrial.api.ubidots.com</span></code><span> por el puerto </span><code><span>1883</span></code><span>.</span></p><ul><li><p><strong><span>Callback de Recepción:</span></strong><span> Al detectar un cambio en el widget de control en Ubidots, el método de escucha parsea la cadena recibida y actualiza directamente el registro Modbus correspondiente.</span></p></li></ul><h3><span>Evidencia de implementación en Arduino</span></h3><p><span>&lt;figure&gt;<br>  &lt;img width="1917" alt="Implementación del firmware del Arduino UNO R4 WiFi" src="</span><a href="https://github.com/user-attachments/assets/efad4a08-46b5-4d72-9a73-501cea4e5638"><span>https://github.com/user-attachments/assets/efad4a08-46b5-4d72-9a73-501cea4e5638</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 5.&lt;/b&gt; Implementación del firmware y la comunicación del Gateway Edge mediante Arduino UNO R4 WiFi.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><div><hr></div><h2><span>2.3. Configuración del Dashboard HMI en Ubidots</span></h2><p><span>En la plataforma Ubidots se estructuró el panel centralizado denominado </span><strong><span>Control Tanque Agua</span></strong><span>, vinculado al dispositivo lógico </span><code><span>tanque-codesys</span></code><span>.</span></p><h3><span>Distribución de los componentes del Dashboard</span></h3><pre><code><span>┌───────────────────────────┬───────────────────────────────────┬───────────────────────────┐
│ Llenado completo          │ Nivel de agua en Tanque           │ Line chart                │
│                           │                                   │ 3.00 ──────────────┐      │
│         ( ( ) )           │              ╭───╮                │                    │      │
│         [ OFF ]           │             │ 0.00│               │ 1.50               │      │
│                           │              ╰───╯                │                    │      │
├───────────────────────────┤                                   │ 0.00 ──────────────┴───── │
│ ESTADO DE ALARMA          │        (Radial Gauge 0 a 3)       │  00:00        12:00       │
│        ( DONE )           │                                   │                           │
│       [ Verde ]           │                                   │ (Histórico de Tendencia)  │
└───────────────────────────┴───────────────────────────────────┴───────────────────────────┘</span></code></pre><h3><span>Descripción de los widgets</span></h3><p><strong><span>1. Llenado completo (</span></strong><code><strong><span>control_iot</span></strong></code><strong><span>)</span></strong></p><p><span>Conmutador binario (</span><em><span>Switch</span></em><span>) que envía estados 0 y 1 para el control de marcha general del sistema.</span></p><p><strong><span>2. Nivel de agua en Tanque (</span></strong><code><strong><span>nivel-de-agua-en-tanque</span></strong></code><strong><span>)</span></strong></p><p><span>Indicador tipo manómetro radial (</span><em><span>Radial Gauge</span></em><span>) con escala de 0.00 a 3.00 unidades, configurado con resolución centesimal para reflejar el volumen exacto calculado por el gemelo.</span></p><p><strong><span>3. ESTADO DE ALARMA (</span></strong><code><strong><span>alarma</span></strong></code><strong><span>)</span></strong></p><p><span>Indicador luminoso booleano que reporta </span><code><span>"DONE"</span></code><span> en color verde cuando el sistema opera dentro de los límites nominales y conmuta a estado crítico ante alertas de rebase o falla.</span></p><p><strong><span>4. Line chart (Tendencia Temporal)</span></strong></p><p><span>Gráfica de series temporales que documenta la evolución dinámica de la variable h(t), mostrando la pendiente de llenado, los puntos de estabilización y el vaciado del tanque.</span></p><h3><span>Evidencia del Dashboard en Ubidots</span></h3><p><span>&lt;figure&gt;<br>  &lt;img width="1917" alt="Dashboard de monitoreo y control remoto en Ubidots" src="</span><a href="https://github.com/user-attachments/assets/19150499-b635-4828-9a2d-6db3d1efb3f8"><span>https://github.com/user-attachments/assets/19150499-b635-4828-9a2d-6db3d1efb3f8</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 6.&lt;/b&gt; Dashboard HMI Control Tanque Agua, con los widgets de control, nivel, alarma e histórico de tendencias.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><div><hr></div><h1><span>3. Fase de Validación y Pruebas Operativas</span></h1><h2><span>3.1. Protocolo de Pruebas y Resultados</span></h2><p><span>Para verificar la fidelidad del gemelo digital y la robustez del enlace de datos, se ejecutaron cuatro escenarios de prueba controlados.</span></p><h3><span>Evidencia de los resultados de las pruebas</span></h3><p><span>&lt;figure&gt;<br>  &lt;img width="1001" alt="Resultados de las pruebas operativas del gemelo digital" src="</span><a href="https://github.com/user-attachments/assets/2ea785f6-7dba-4d65-9c97-8e9facfcfde4"><span>https://github.com/user-attachments/assets/2ea785f6-7dba-4d65-9c97-8e9facfcfde4</span></a><span>"&gt;<br>  &lt;figcaption&gt;&lt;b&gt;Figura 7.&lt;/b&gt; Registro de los escenarios de prueba y resultados obtenidos durante la validación del sistema.&lt;/figcaption&gt;<br>&lt;/figure&gt;</span></p><h2><span>3.2. Análisis de Rendimiento y Telemetría</span></h2><h3><span>Sincronismo Bidireccional</span></h3><p><span>El retardo de transporte extremo a extremo (desde la acción del usuario en Ubidots hasta la actualización de la variable en CODESYS a través del Arduino) se mantuvo en un promedio de </span><strong><span>310 ms</span></strong><span>, lo cual se sitúa holgadamente por debajo del umbral de estabilidad para procesos hidrostáticos lentos.</span></p><h3><span>Fidelidad del Gemelo</span></h3><p><span>La traza registrada en el widget </span><em><span>Line chart</span></em><span> demostró que el modelo matemático implementado en CODESYS responde fielmente a las órdenes de llenado escalonado, reflejando el incremento transitorio y los períodos de meseta correspondientes al nivel máximo operativo (3.00).</span></p><div><hr></div><h1><span>Conclusión</span></h1><p><span>La integración entre la lógica en tiempo real de CODESYS y la capa cloud en Ubidots a través del nodo Arduino UNO R4 WiFi valida la factibilidad de desplegar gemelos digitales industriales mediante protocolos abiertos (MQTT y Modbus TCP) de bajo costo.</span></p><p><span>Este esquema garantiza una observabilidad continua y un telemando bidireccional seguro, cumpliendo satisfactoriamente con los requisitos de la arquitectura propuesta.</span></p><div><hr></div><p><span>&lt;p align="center"&gt;<br>  &lt;b&gt;Documentación técnica · Gemelo Digital de Tanque de Agua&lt;/b&gt;<br>  &lt;br&gt;<br>  CODESYS | Arduino UNO R4 WiFi | Ubidots<br>&lt;/p&gt;</span></p></body></html><!--EndFragment-->
</body>
</html># 💧 Wiki Técnica: Gemelo Digital para Control y Monitoreo Remoto de Tanque de Agua

> **Documentación técnica del proyecto**
>
> Desarrollo, integración y validación experimental de un Gemelo Digital (*Digital Twin*) para la supervisión y el control de nivel de un tanque de almacenamiento industrial.
>
> **Tecnologías:** CODESYS · Arduino UNO R4 WiFi · MQTT · Modbus TCP · Ubidots.

Esta wiki documenta de forma exhaustiva las fases de diseño, implementación y validación experimental del Gemelo Digital desarrollado para la supervisión y control de nivel de un tanque de almacenamiento industrial. El sistema integra una arquitectura de convergencia IT/OT basada en CODESYS, un nodo Edge con Arduino UNO R4 WiFi y la plataforma IoT Ubidots.

---

# 📑 Contenido

1. [[Fase de Diseño del Gemelo Digital](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#1-fase-de-dise%C3%B1o-del-gemelo-digital)](#1-fase-de-diseño-del-gemelo-digital)
   - [[1.1. Arquitectura General del Sistema](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#11-arquitectura-general-del-sistema)](#11-arquitectura-general-del-sistema)
   - [[1.2. Arquitectura de Integración IT/OT](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#12-arquitectura-de-integraci%C3%B3n-itot)](#12-arquitectura-de-integración-itot)
   - [[1.3. Esquema de Direccionamiento y Diccionario de Datos](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#13-esquema-de-direccionamiento-y-diccionario-de-datos)](#13-esquema-de-direccionamiento-y-diccionario-de-datos)
2. [[Fase de Implementación](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#2-fase-de-implementaci%C3%B3n)](#2-fase-de-implementación)
   - [[2.1. Lógica de Control y Simulación en CODESYS](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#21-l%C3%B3gica-de-control-y-simulaci%C3%B3n-en-codesys)](#21-lógica-de-control-y-simulación-en-codesys)
   - [[2.2. Gateway Edge: Arduino UNO R4 WiFi](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#22-gateway-edge-firmware-arduino-uno-r4-wifi)](#22-gateway-edge-firmware-arduino-uno-r4-wifi)
   - [[2.3. Dashboard HMI en Ubidots](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#23-configuraci%C3%B3n-del-dashboard-hmi-en-ubidots)](#23-configuración-del-dashboard-hmi-en-ubidots)
3. [[Fase de Validación y Pruebas Operativas](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#3-fase-de-validaci%C3%B3n-y-pruebas-operativas)](#3-fase-de-validación-y-pruebas-operativas)
   - [[3.1. Protocolo de Pruebas y Resultados](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#31-protocolo-de-pruebas-y-resultados)](#31-protocolo-de-pruebas-y-resultados)
   - [[3.2. Análisis de Rendimiento y Telemetría](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#32-an%C3%A1lisis-de-rendimiento-y-telemetr%C3%ADa)](#32-análisis-de-rendimiento-y-telemetría)
4. [[Conclusión](https://chatgpt.com/c/6ae964a5-ecb8-83e9-abd7-db50ce9eb942#conclusi%C3%B3n)](#conclusión)

---

# 1. Fase de Diseño del Gemelo Digital

## 1.1. Arquitectura General del Sistema

El gemelo digital implementa una arquitectura híbrida de convergencia IT/OT (*Information Technology / Operational Technology*), permitiendo la supervisión y el control en tiempo real entre el entorno de automatización industrial y una plataforma en la nube.

## 1.2. Arquitectura de Integración IT/OT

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

### Descripción de las capas

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| **IT / Supervisión** | Ubidots | Visualización, monitoreo y telemando remoto mediante MQTT. |
| **Edge / Gateway** | Arduino UNO R4 WiFi | Comunicación entre Modbus TCP y MQTT, traducción de registros y gestión de datos. |
| **OT / Control** | CODESYS SoftPLC | Simulación del tanque, ejecución de la lógica de control y gestión de alarmas. |

## 1.3. Esquema de Direccionamiento y Diccionario de Datos

Se estableció una correspondencia unívoca entre las memorias industriales de CODESYS, los registros Modbus expuestos por el Arduino y los tópicos de publicación/suscripción en Ubidots.

<figure>
  <img width="846" alt="Esquema de direccionamiento y diccionario de datos" src="https://github.com/user-attachments/assets/f31cb61f-5514-44f5-a179-ea59cffdb59e">
  <figcaption><b>Figura 1.</b> Esquema de direccionamiento y diccionario de datos del sistema.</figcaption>
</figure>

---

# 2. Fase de Implementación

## 2.1. Lógica de Control y Simulación en CODESYS

En el entorno CODESYS se implementó un programa estructurado compuesto por dos bloques principales:

### Bloque 1. Simulación del Gemelo (`FB_Tanque_Twin`)

Ejecuta la ecuación de diferencia en cada ciclo de PLC (T_task = 50 ms). Modela la inercia del fluido y la pérdida hidrostática por vaciado pasivo cuando las bombas virtuales están apagadas.

### Bloque 2. Control y Seguridad (`PRG_ControlNivel`)

Este bloque se encarga de:

- Evaluar la consigna remota (`setpoint_nivel`) y el permiso global (`control_iot`).
- Gobernar la habilitación de dos bombas simuladas: una bomba principal para régimen normal y una bomba de refuerzo si la diferencia entre consigna y nivel real supera 1.5 unidades.
- Implementar una histéresis de seguridad (±0.05) para evitar conmutaciones de alta frecuencia (*chattering*).
- Generar el bit de alarma si la variable de nivel alcanza el límite crítico superior (h ≥ 2.95), forzando el corte inmediato de las bombas mediante enclavamiento por software.

### Evidencias de implementación en CODESYS

<figure>
  <img width="1298" alt="Implementación de la lógica de control en CODESYS" src="https://github.com/user-attachments/assets/dbbc1dea-f227-4639-b483-bf389c57af50">
  <figcaption><b>Figura 2.</b> Implementación de la lógica de control y simulación en CODESYS.</figcaption>
</figure>

<figure>
  <img width="1312" alt="Configuración y programación del gemelo digital en CODESYS" src="https://github.com/user-attachments/assets/1979810d-c432-4003-9bc8-5da86e3f6e19">
  <figcaption><b>Figura 3.</b> Configuración y programación del modelo virtual del tanque.</figcaption>
</figure>

### Nuevo HMI para pruebas de funcionamiento

Se desarrolló un nuevo HMI para facilitar las pruebas de funcionamiento y la interacción con el gemelo digital.

<figure>
  <img width="1040" alt="Nuevo HMI para pruebas del gemelo digital" src="https://github.com/user-attachments/assets/c481269d-8558-4837-bc71-7b96e3178651">
  <figcaption><b>Figura 4.</b> Nueva interfaz HMI para la supervisión y ejecución de pruebas del gemelo digital.</figcaption>
</figure>

---

## 2.2. Gateway Edge (Firmware Arduino UNO R4 WiFi)

El firmware del Arduino se diseñó para operar de manera asíncrona sin retardos bloqueantes (`millis()` scheduler), evitando interferencias entre la pila TCP de Modbus y el cliente MQTT.

### Gestión Modbus TCP Server

Escucha en el puerto estándar `502`. Dispone un arreglo `uint16_t holdingRegisters[10]` donde CODESYS escribe el nivel actual y lee los comandos de marcha y consigna.

### Manejo del Cliente MQTT

Se conecta a la pasarela `industrial.api.ubidots.com` por el puerto `1883`.

- **Callback de Recepción:** Al detectar un cambio en el widget de control en Ubidots, el método de escucha parsea la cadena recibida y actualiza directamente el registro Modbus correspondiente.

### Evidencia de implementación en Arduino

<figure>
  <img width="1917" alt="Implementación del firmware del Arduino UNO R4 WiFi" src="https://github.com/user-attachments/assets/efad4a08-46b5-4d72-9a73-501cea4e5638">
  <figcaption><b>Figura 5.</b> Implementación del firmware y la comunicación del Gateway Edge mediante Arduino UNO R4 WiFi.</figcaption>
</figure>

---

## 2.3. Configuración del Dashboard HMI en Ubidots

En la plataforma Ubidots se estructuró el panel centralizado denominado **Control Tanque Agua**, vinculado al dispositivo lógico `tanque-codesys`.

### Distribución de los componentes del Dashboard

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

### Descripción de los widgets

**1. Llenado completo (`control_iot`)**

Conmutador binario (*Switch*) que envía estados 0 y 1 para el control de marcha general del sistema.

**2. Nivel de agua en Tanque (`nivel-de-agua-en-tanque`)**

Indicador tipo manómetro radial (*Radial Gauge*) con escala de 0.00 a 3.00 unidades, configurado con resolución centesimal para reflejar el volumen exacto calculado por el gemelo.

**3. ESTADO DE ALARMA (`alarma`)**

Indicador luminoso booleano que reporta `"DONE"` en color verde cuando el sistema opera dentro de los límites nominales y conmuta a estado crítico ante alertas de rebase o falla.

**4. Line chart (Tendencia Temporal)**

Gráfica de series temporales que documenta la evolución dinámica de la variable h(t), mostrando la pendiente de llenado, los puntos de estabilización y el vaciado del tanque.

### Evidencia del Dashboard en Ubidots

<figure>
  <img width="1917" alt="Dashboard de monitoreo y control remoto en Ubidots" src="https://github.com/user-attachments/assets/19150499-b635-4828-9a2d-6db3d1efb3f8">
  <figcaption><b>Figura 6.</b> Dashboard HMI Control Tanque Agua, con los widgets de control, nivel, alarma e histórico de tendencias.</figcaption>
</figure>

---

# 3. Fase de Validación y Pruebas Operativas

## 3.1. Protocolo de Pruebas y Resultados

Para verificar la fidelidad del gemelo digital y la robustez del enlace de datos, se ejecutaron cuatro escenarios de prueba controlados.

### Evidencia de los resultados de las pruebas

<figure>
  <img width="1001" alt="Resultados de las pruebas operativas del gemelo digital" src="https://github.com/user-attachments/assets/2ea785f6-7dba-4d65-9c97-8e9facfcfde4">
  <figcaption><b>Figura 7.</b> Registro de los escenarios de prueba y resultados obtenidos durante la validación del sistema.</figcaption>
</figure>

## 3.2. Análisis de Rendimiento y Telemetría

### Sincronismo Bidireccional

El retardo de transporte extremo a extremo (desde la acción del usuario en Ubidots hasta la actualización de la variable en CODESYS a través del Arduino) se mantuvo en un promedio de **310 ms**, lo cual se sitúa holgadamente por debajo del umbral de estabilidad para procesos hidrostáticos lentos.

### Fidelidad del Gemelo

La traza registrada en el widget *Line chart* demostró que el modelo matemático implementado en CODESYS responde fielmente a las órdenes de llenado escalonado, reflejando el incremento transitorio y los períodos de meseta correspondientes al nivel máximo operativo (3.00).

---

# Conclusión

La integración entre la lógica en tiempo real de CODESYS y la capa cloud en Ubidots a través del nodo Arduino UNO R4 WiFi valida la factibilidad de desplegar gemelos digitales industriales mediante protocolos abiertos (MQTT y Modbus TCP) de bajo costo.

Este esquema garantiza una observabilidad continua y un telemando bidireccional seguro, cumpliendo satisfactoriamente con los requisitos de la arquitectura propuesta.

---

<p align="center">
  <b>Documentación técnica · Gemelo Digital de Tanque de Agua</b>
  <br>
  CODESYS | Arduino UNO R4 WiFi | Ubidots
</p>

