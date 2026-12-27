# InsideDungeons

**Inside Dungeons** es un videojuego desarrollado como proyecto de fin de curso por Manuel Pérez García durante el curso 2022-2023.

El proyecto está construido con Unity y ofrece exploración, combate, gestión de inventario y partidas multijugador mediante Photon. Incluye una interfaz principal, escenas de juego y sistemas preparados para crear salas y conectar jugadores.

## Requisitos

- Unity Hub.
- Unity Editor 2020.3.27f1.
- Conexión a Internet para las funciones multijugador.
- Una configuración válida de Photon para utilizar los servicios de red.

## Instalación

1. Clona el repositorio:

   ```bash
   git clone https://github.com/Diabolo-kun/InsideDungeons.git
   ```

2. Abre Unity Hub y selecciona **Añadir proyecto**.
3. Selecciona la carpeta `Inside Dungeons` que contiene el directorio `Assets`.
4. Utiliza Unity 2020.3.27f1 para abrir el proyecto.

## Uso

1. Abre la escena `Assets/Scenes/MenuStart.unity`.
2. Ejecuta el proyecto con el botón **Play** de Unity.
3. Desde el menú principal puedes crear o buscar una partida.
4. También puedes abrir `Assets/Scenes/Game.unity` o `Assets/Scenes/Escenario.unity` para probar los escenarios directamente desde el editor.

Para utilizar el modo multijugador, configura las credenciales de Photon correspondientes en los ajustes del proyecto antes de ejecutar la aplicación.

## Estructura del proyecto

- `Inside Dungeons/Assets/Scenes`: escenas principales del menú y del juego.
- `Inside Dungeons/Assets/Scripts/JugadorShadow`: movimiento, cámara y comportamiento del personaje.
- `Inside Dungeons/Assets/Scripts/Inventario`: objetos, estadísticas y gestión del inventario.
- `Inside Dungeons/Assets/Scripts/RoomConect`: conexión, salas y administración de jugadores.
- `Inside Dungeons/Assets/Scripts/RoomControl`: comportamiento de habitaciones, enemigos y activadores.
- `Inside Dungeons/Assets/Photon`: integración y bibliotecas de Photon.
- `Inside Dungeons/ProjectSettings`: configuración del proyecto y versión del motor.

## Créditos

Desarrollo de Manuel Pérez García.
