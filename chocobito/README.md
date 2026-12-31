[← Proyectos](../README.md)

# Chocobito · Procesamiento de voz y reproducción de audio

**TypeScript · Node.js · Discord.js · Vosk · Whisper · FFmpeg**

Chocobito es un bot de Discord que permite escuchar música en grupo y administrar servidores desde el chat. Desarrollé la integración con los canales de voz para que los usuarios puedan dar órdenes mientras otras personas conversan.

## Reconocimiento de voz por participante

Discord entrega un flujo de audio por usuario. El bot decodifica los paquetes Opus y prepara el audio para los motores de reconocimiento.

Vosk detecta el nombre «Chocobito» y el bot le da prioridad al micrófono de esa persona. Whisper transcribe la frase en el servidor local. El bot interpreta el texto como una acción sobre la reproducción, por ejemplo buscar una canción o saltar a la siguiente.

```mermaid
flowchart LR
    A["Discord · Audio por usuario"] --> B["Vosk · Detección del nombre"]
    B --> C["Whisper · Transcripción"]
    C --> D["Interpretación de la orden"]
    D --> E["Control de reproducción"]
```

## Reproducción y radio

El bot resuelve solicitudes por texto o enlace y mantiene una cola independiente por servidor de Discord. FFmpeg convierte el audio a Opus para reproducirlo en el canal de voz. El modo radio usa el historial de reproducción para buscar temas relacionados y evitar repetir artistas consecutivamente.

## Integración con el homelab

El bot consulta la API de administración para mostrar el estado de los servidores, los usuarios conectados y el consumo de recursos. Antes de pedir un reinicio o un respaldo, comprueba los permisos del usuario en Discord.

El servicio se ejecuta con systemd en Ubuntu. El reconocimiento de voz también se procesa en el homelab.

[← POKIBU](../pokibu/README.md) · [Todos los proyectos](../README.md) · [Homelab →](../homelab/README.md)
