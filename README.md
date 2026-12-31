# Nicolás Soto

Desarrollo de software · Chile

Desarrollo software en Rust y TypeScript. Trabajo con aplicaciones en red, procesamiento de audio y automatización de servicios en Linux.

## [POKIBU · Sincronización de emuladores en red](pokibu/README.md)

Conecté dos instancias de BizHawk a través de clientes en Rust y un servidor de retransmisión. Un puente en Lua comunica cada emulador con su cliente por TCP local. Los clientes intercambian posiciones y eventos a través del servidor mediante TCP con TLS.

**Rust · Tokio · Lua · BizHawk · TCP/TLS**

## [Chocobito · Procesamiento de voz y reproducción de audio](chocobito/README.md)

Desarrollé un bot de Discord que reproduce música y administra servicios del homelab. Recibe el audio de cada participante por separado, identifica quién lo llamó con Vosk y transcribe la orden con Whisper. El reconocimiento se ejecuta localmente en Ubuntu.

**TypeScript · Node.js · Discord.js · Vosk · Whisper · FFmpeg**

## [Homelab · Infraestructura y automatización en Linux](homelab/README.md)

Administro servicios de red, almacenamiento y aplicaciones en Ubuntu. Desarrollé una API en Fastify que conecta el panel web en React y el bot de Discord con los servicios de Linux. Automatizo los respaldos y el mantenimiento con Bash y cron.

**Ubuntu · systemd · Bash · cron · TypeScript · Fastify · React**

[Perfil de GitHub](https://github.com/nsotos)
