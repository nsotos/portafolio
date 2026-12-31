[← Proyectos](../README.md)

# POKIBU · Sincronización de emuladores en red

**Rust · Tokio · Lua · BizHawk · TCP/TLS**

Conecté dos instancias de BizHawk para que pudieran compartir posiciones y eventos mientras cada una ejecutaba una partida independiente de Pokémon. La comunicación pasa por un cliente en Rust por cada emulador y un servidor central que distribuye los mensajes.

## Del emulador a la red

1. **Puente en Lua.** El script de BizHawk intercambia datos con el cliente por un socket TCP local. El adaptador traduce los datos de memoria del juego a un formato común con el mapa, las coordenadas y la dirección del personaje.
2. **Cliente en Rust.** Envía las actualizaciones al servidor y recibe las de los demás participantes. La conexión de red usa TCP con TLS 1.3.
3. **Servidor de retransmisión.** Organiza los clientes en salas de hasta cuatro usuarios. Envía las posiciones a la sala y dirige los eventos de cada pareja a sus participantes.

```mermaid
flowchart LR
    A["BizHawk · Lua"] <-->|TCP local| B["Cliente Rust"]
    B <-->|TCP / TLS| C["Servidor relay"]
    C <-->|TCP / TLS| D["Cliente Rust"]
    D <-->|TCP local| E["BizHawk · Lua"]
```

## Protocolo y recuperación

El protocolo usa mensajes JSON con una cabecera que indica el tamaño y el tipo de cada mensaje. Esto permite identificar dónde termina un mensaje y empieza el siguiente dentro del flujo TCP.

Implementé la reconexión automática del cliente. Al recuperar la sesión, el cliente reutiliza la credencial guardada y conserva los eventos pendientes. Si el servidor rechaza la recuperación, informa al usuario antes de iniciar otra sesión.

También desarrollé un motor de aleatorización que genera partidas reproducibles a partir de una semilla. Esta función permite que los participantes tengan contenidos distintos y sigan compartiendo el mapa.

## Estado del proyecto

Validé la sincronización con dos instancias de BizHawk. Las salas de cuatro participantes se probaron con clientes simulados. Los combates cooperativos remotos siguen en desarrollo.

[← Todos los proyectos](../README.md) · [Chocobito →](../chocobito/README.md)
