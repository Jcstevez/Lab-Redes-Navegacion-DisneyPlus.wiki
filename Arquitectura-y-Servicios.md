# Arquitectura y Servicios

## Arquitectura Implementada

La solución se divide en tres capas principales:

- Red doméstica (LAN/WLAN)
- Red WAN (ISP/Cloud)
- Centro de Datos

## Servicios Implementados

### DHCP

Configurado en el router doméstico para asignar direcciones IP dinámicamente.

### DNS

Configurado en el servidor DISNEY-SRV para resolver el dominio:

www.disneyplus.com → 10.10.10.100

### HTTP

Servicio web habilitado en el servidor DISNEY-SRV para permitir el acceso vía navegador.

### Enrutamiento Estático

Se configuraron rutas estáticas para permitir la comunicación bidireccional entre las redes.

### Seguridad Inalámbrica

Se implementó autenticación WPA2-PSK en el Access Point.