<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Wiki Técnica: Gemelo Digital para Control y Monitoreo Remoto de Tanque de Agua</span></h1><p><span>Esta documentación técnica sintetiza las fases de diseño, implementación y validación del gemelo digital desarrollado para el sistema de control de nivel de un tanque de almacenamiento.</span></p><div><hr></div><h2><span>1. Fase de Diseño del Gemelo Digital</span></h2><h3><span>1.1. Arquitectura General del Sistema</span></h3><p><span>El gemelo digital implementa una arquitectura híbrida de convergencia IT/OT (</span><em><span>Information Technology / Operational Technology</span></em><span>), permitiendo la supervisión y el control en tiempo real entre el entorno de automatización industrial y una plataforma en la nube:</span></p><p><strong><span>Diagrama de arquitectura:</span></strong></p><pre><code><span>             [ Plataforma Cloud IoT ]
                      Ubidots
                         ▲
                         │
              MQTT (Tópicos Pub/Sub vía Wi-Fi)
                         │
                         ▼
                [ Nodo Edge / Gateway ]
                  Arduino UNO R4 WiFi
                         ▲
                         │
              Modbus TCP (Servidor / Red Local Wi-Fi)
                         │
                         ▼
              [ Controlador / Modelo Virtual ]
                 CODESYS PLC
             (Lógica de Control + Gemelo Digital)</span></code></pre><ol start="1"><li><p><strong><span>Capa de Control Local y Gemelo Digital (OT - CODESYS):</span></strong><span> Modela el comportamiento dinámico del volumen de agua en el tanque (niveles discretos del 0 al 3), ejecuta los lazos lógicos de llenado, vaciado e interbloqueos de seguridad, y expone los datos como un dispositivo Modbus TCP.</span></p></li><li><p><strong><span>Capa de Enlace / Edge Gateway (Arduino UNO R4 WiFi):</span></strong><span> Funge como nodo concentrador que traduce bidireccionalmente los registros industriales de Modbus TCP a paquetes ligeros de telemetría IoT vía MQTT.</span></p></li><li><p><strong><span>Capa de Supervisión y Telemando (IT - Ubidots):</span></strong><span> Aloja la interfaz Hombre-Máquina (HMI) en la nube para la visualización remota de variables analógicas, estado de alarmas y envío de consignas de operación.</span></p></li></ol><h3><span>1.2. Mapeo de Variables y Protocolos de Comunicación</span></h3><p><span>Para asegurar la coherencia en el flujo de datos, se definió la siguiente tabla de intercambio de información entre las tres capas:</span></p>
Variable | Tipo de Dato | Función | Mapeo Modbus TCP (CODESYS ↔ Arduino) | Tópico / Clave MQTT (Arduino ↔ Ubidots)
-- | -- | -- | -- | --
control_iot | Booleano / Entero | Habilitación de llenado / Marcha | Registro Holding / Coil | control_iot (Switch ON/OFF)
nivel_tanque | Numérico (0.0 a 3.0) | Nivel actual del tanque simulado | Registro Holding (Lectura) | nivel-de-agua-en-tanque (Radial Gauge)
alarma | Booleano / String | Estado de seguridad / Sobrellenado | Registro Input / Holding | alarma (Indicador luminoso)
nivel_setpoint | Numérico (0 a 3) | Consigna de nivel deseada | Registro Holding (Escritura) | setpoint_nivel (Slider remoto)

<h3><span>3.1. Evaluación del Comportamiento en Tiempo Real</span></h3><ul><li><p><strong><span>Sincronismo Bidireccional:</span></strong><span> Se verificó que las órdenes enviadas desde el botón </span><code><span>control_iot</span></code><span> en Ubidots son recibidas por el broker MQTT, transferidas a través de los registros del Arduino e interpretadas por la rutina de CODESYS con una latencia inferior a 500 ms.</span></p></li><li><p><strong><span>Integridad del Gemelo Digital:</span></strong><span> El gráfico de línea (</span><em><span>Line Chart</span></em><span>) confirmó que la rampa de llenado del modelo virtual se mantiene continua y sin pérdidas de paquetes, validando la fidelidad de la simulación frente al protocolo de comunicación de planta.</span></p></li></ul></body></html><!--EndFragment-->
</body>
</html>