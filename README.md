# Simulación de una Red de Sensores IoT para la Prevención de Incendios Forestales

## Introducción y Contexto
Debido al incremento de la temperatura global y los riesgos asociados en entornos naturales, se ha propuesto a la Secretaría Distrital de Medio Ambiente un sistema de monitoreo basado en el Internet de las Cosas (IoT). El objetivo principal es la prevención de incendios forestales en los cerros orientales de la ciudad, una zona de alta vulnerabilidad ambiental.

Este proyecto consiste en una red inalámbrica de sensores (WSN) diseñada para monitorear cambios bruscos de temperatura. En caso de detectarse una anomalía, el sistema permite alertar de manera oportuna a las estaciones de bomberos más cercanas, específicamente a la estación de La Candelaria. Para validar el diseño antes de su despliegue físico, se ha desarrollado este entorno de simulación en CupCarbon.

## Descripción del Piloto
La simulación se centra en un piloto ubicado en los cerros orientales. La arquitectura del sistema incluye:
* **Nodos Sensores:** Se han desplegado 25 nodos (8 iniciales y 17 adicionales para ampliar la cobertura) distribuidos uniformemente en el terreno y ubicados en las copas de los árboles.
* **Nodo Base:** Ubicado estratégicamente en el edificio GA de la Universidad, actúa como receptor de la información y puente de comunicación con la estación de bomberos.
* **Propósito:** Comparar el rendimiento y comportamiento del sistema bajo tres protocolos de comunicación distintos: **Zigbee, WiFi y LoRa**.

## Lógica de Operación y Scripts
El sistema implementa una lógica de control mediante scripts GSC (CupCarbon) para gestionar el consumo energético y el flujo de datos.

### Funcionamiento del Nodo Sensor
Cada nodo sensor realiza transmisiones de datos cada 10 milisegundos. La simulación está programada para finalizar si se cumplen 1000 transmisiones por nodo o si el primer nodo agota su batería (nivel crítico < 5%).

La lógica principal incluye:
- Incremento y monitoreo de iteraciones.
- Verificación del estado de la batería (`battery bat`).
- Envío de un mensaje de "alerta crítica" con coordenadas geográficas en caso de batería baja.
- Propagación de la orden de parada (`stop`) a los nodos vecinos.

### Funcionamiento del Nodo Base
El nodo base permanece a la escucha de mensajes provenientes de la red. Si recibe una señal de tipo "crítico", imprime la ubicación exacta del sensor descargado (latitud y longitud) y emite una orden global de detención para finalizar la simulación de manera ordenada.

## Parámetros de Simulación
- **Frecuencia de envío:** 10 ms.
- **Límite de transmisiones:** 1000 mensajes.
- **Umbral de batería:** 5% para estado crítico.
- **Topología:** Nodos estáticos con cobertura ampliada.

Este ejercicio académico busca determinar qué protocolo de comunicación ofrece un equilibrio óptimo entre el alcance de la red y la eficiencia energética para la protección de los cerros.
