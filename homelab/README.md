[← Proyectos](../README.md)

# Homelab · Infraestructura y automatización en Linux

**Ubuntu · systemd · Bash · cron · TypeScript · Fastify · React**

Mantengo una infraestructura doméstica para alojar aplicaciones, servidores de juegos, almacenamiento y servicios de red. Desarrollé un panel web y una API para consultar el estado de los servidores y administrar sus servicios a distancia.

## Panel web y API

El panel en React y Chocobito usan la misma API HTTP, desarrollada en TypeScript con Fastify. La API separa las consultas públicas de las operaciones de administración. Valida la sesión del panel o la credencial del bot antes de ejecutar acciones protegidas.

Un proveedor para Ubuntu consulta systemd y lee los datos de estado de los servidores. El panel muestra la disponibilidad, los usuarios conectados y el historial de actividad. Desde la interfaz de administración se pueden modificar ajustes, reiniciar servicios y solicitar respaldos.

```mermaid
flowchart LR
    A["Panel React"] --> B["API Fastify"]
    C["Chocobito"] --> B
    B --> D["Estado de servicios y recursos"]
    B --> E["systemd y scripts Bash"]
    E --> F["Servidores en Ubuntu"]
```

## Operación y mantenimiento

- **Servicios.** Uso systemd para gestionar los procesos que ejecutan el panel, el bot y los servidores. Reviso sus registros para diagnosticar fallos.
- **Automatización.** Programé tareas con Bash y cron para crear respaldos locales, subir copias a Google Drive y ejecutar mantenimiento periódico.
- **Red y almacenamiento.** Uso AdGuard Home para filtrar consultas DNS y un NAS para compartir archivos en la red local. Los túneles de Playit permiten el acceso remoto a los servidores de juegos.

[← Chocobito](../chocobito/README.md) · [Todos los proyectos](../README.md)
