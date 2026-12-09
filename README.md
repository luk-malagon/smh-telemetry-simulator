# SMH Telemetry Simulator

**Demo de portafolio con información limitada.**

Un tablero para observar cómo un flujo de telemetría se convierte en mensajes JSON y cómo se comporta la recepción cuando cambia una señal o se interrumpe la entrega.

## Cómo probarlo

Descarga o clona el repositorio y abre [index.html](./index.html) en un navegador. El visor funciona localmente y se ejecuta con HTML, CSS y JavaScript.

1. Elige **Estable** y pulsa **Enviar una muestra**. El inspector muestra el JSON y el estado de entrega.
2. Elige **Deriva gradual** e **Iniciar flujo**. Observa cómo se separan las señales en la gráfica.
3. Cambia a **Pérdida intermitente** e inicia el flujo de nuevo. Cada cuarta entrega se interrumpe y el contador registra el evento.

## Implementación y alcance

El visor genera dos señales de ejemplo, actualiza una serie temporal en Canvas y representa el envío de un mensaje a un receptor local. La ruta que aparece en el inspector ilustra el intercambio HTTP dentro de la demo.

## Ampliación propuesta para la maestría

Comparar un método de detección de anomalías sobre ventanas temporales con alertas por umbral. Medir el retraso de detección y las falsas alarmas en corridas reservadas.
