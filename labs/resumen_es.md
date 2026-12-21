# Resumen en español de cada laboratorio

Una fila por sesión: qué se hace y qué se entrega. La guía completa de cada
laboratorio está en inglés ([horario](../README.md#schedule)); los términos están en el
[glosario](../docs/glossary.md#términos-en-español). El DDR y el caso de negocio se
pueden escribir en español o en inglés.

| Sesión | Qué se hace | Qué se entrega |
|---|---|---|
| 0 | Un sistema IoT mínimo sobre Wi-Fi, dos veces: con HTTP y con MQTT, en cualquier tarjeta con Wi-Fi. Formar el equipo, elegir el proyecto y pedir las primeras partes. | Equipo, proyecto y partes pedidas; petición/respuesta frente a publicar/suscribir. |
| 1 | El radio 802.15.4: elegir el canal más limpio y medir RSSI y pérdida de paquetes contra la distancia, donde va a vivir el producto. **Punto de control 1:** revisión del kit. | ADR-001 (canal), la tabla de distancias y la separación entre nodos que los datos soportan. |
| 2 | Formar una malla Thread, leer las direcciones, medir el costo de un salto y el tiempo de recuperación. | ADR-002 (topología) y los roles Thread de los nodos del producto. |
| 3 | CoAP y CBOR: leer el sensor y mandar el actuador, con *Observe* y con un nodo que duerme. | ADR-003 y ADR-004 y los contratos de la API. |
| 4 | Sensores reales: cuándo se puede confiar en la lectura. **Punto de control 2:** revisión de diseño. | La auditoría de confiabilidad, primera pasada, y el diseño defendido con evidencia. |
| 5 | El enrutador de borde: la malla llega a Wi-Fi y a Internet, y se mide el costo de la frontera. | ADR-005 y el recorrido por las cuatro redes. |
| 6 | Seguridad: DTLS sobre el tráfico y el modelo de amenazas del comando del actuador. | ADR-006, STRIDE y la auditoría de confiabilidad, segunda pasada. |
| 7 | La flota en una pantalla: telemetría, puente y tablero. El nodo de batería reporta voltaje y corriente reales. **Punto de control 3:** verificación. | ADR-007, el presupuesto de batería medido y la comparación con el estimado del agente. |
| 8 | Integración: el sistema completo, con el estado seguro sobre el actuador real. | Los seis dominios y el patrón de sistema IoT en el DDR. |
| Final | **Punto de control 4:** entrega y aceptación. El sistema funcionando y luego la presentación. | El sistema etiquetado, el caso de negocio y la presentación. |
