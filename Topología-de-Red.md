# Topología de Red

## Descripción General

La arquitectura implementada corresponde a una topología jerárquica tipo estrella extendida, compuesta por tres dominios principales:

1. Red doméstica (estrella)
2. Red WAN (enlaces punto a punto)
3. Centro de datos (estrella)

## Justificación

Esta estructura permite:

- Escalabilidad
- Modularidad
- Separación lógica de funciones
- Mejor organización del tráfico de red

## Diagrama de la Topología

![Topología de Red](https://github.com/user-attachments/assets/aa06695e-6f53-40af-b449-eb90137ef71e)

## Análisis de la Topología

En la red doméstica se implementa una topología en estrella, donde el router doméstico actúa como nodo central.  
En la red WAN se utilizan enlaces punto a punto entre routers.  
En el centro de datos se implementa una topología en estrella donde el router conecta con un switch, permitiendo la escalabilidad hacia múltiples servidores.