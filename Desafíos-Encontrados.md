# Desafíos Encontrados

Durante el desarrollo se identificaron los siguientes inconvenientes:

## Conflicto de Pools DHCP

Existían múltiples configuraciones DHCP para la misma red, lo cual generaba conflictos en la asignación del DNS.

## Configuración Incorrecta del DNS

Inicialmente el servidor DNS apuntaba a 8.8.8.8, lo que impedía la resolución interna del dominio.

## Rutas Estáticas Incorrectas

Fue necesario ajustar las rutas estáticas para garantizar la comunicación bidireccional.

## Validación en Modo Simulación

Se utilizó el modo simulación para analizar el flujo de paquetes DNS y HTTP.