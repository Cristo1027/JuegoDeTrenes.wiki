
![tren](https://github.com/user-attachments/assets/8af178cf-773f-409d-9015-146096784ed5)
# Wiki del Proyecto

## Estructura del Código

La estructura del código se organiza en varias clases que interactúan entre sí para crear el juego. A continuación se detallan las principales clases y sus responsabilidades:

### 1. Clases Principales

- **Juego**
  - Controla la lógica del juego, incluyendo la inicialización, el turno de los jugadores y la verificación del estado del juego.
  
- **Jugador**
  - Representa a un jugador en el juego, maneja su mano de cartas, puntos y vagones.

- **Carta**
  - Representa una carta en el juego, incluyendo su color y nombre.

- **Tablero**
  - Maneja los trayectos disponibles en el juego y su estado (ocupado o libre).

- **Trayecto**
  - Representa un trayecto entre dos ciudades, incluyendo su color, longitud y quién lo ocupa.

### 2. Clases de Visualización

- **JuegoVisual**
  - Maneja la interfaz gráfica del juego, incluyendo la visualización de cartas y botones.

- **TableroVisual**
  - Se encarga de dibujar el tablero y los trayectos en la ventana gráfica.

- **CartasVisuales**
  - Maneja la visualización de las cartas en la interfaz gráfica.

### 3. Clases de Utilidades

- **Utilidades**
  - Contiene funciones auxiliares, como la obtención de colores en formato ANSI.


