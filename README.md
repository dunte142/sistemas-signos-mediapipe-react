# Sistema de signos de representación geométrica, cinética y reactiva

Sitio interactivo de varias páginas que se navega con la mano, sin mouse ni teclado. La cámara web detecta la mano en el navegador y la punta del dedo índice funciona como cursor: al mantenerlo sobre un recuadro, este se va "cargando" y, al completarse, abre la página correspondiente.

## Qué incluye

- **`index.html`**: el menú principal ("Hub de Sistemas"). Muestra una grilla de 9 recuadros animados, uno por concepto, dibujados en un canvas de 1280×720.
- **Una página por concepto**, cada una con su propia animación: `memoria`, `herencia`, `caducidad`, `identidad`, `empatia`, `colaboracion`, `incertidumbre`, `ansiedad` y `expectativa`. Todas usan también la cámara y tienen un acceso para volver al menú.

## Cómo funciona la navegación

1. El navegador pide permiso para usar la cámara web.
2. MediaPipe Hand Landmarker detecta una mano y sigue la punta del dedo índice, con suavizado para que el cursor no tiemble.
3. Al mantener el cursor sobre un recuadro, se dibuja un borde que se va completando. Cuando se llena, se carga esa página. Si el cursor sale, la carga baja de a poco.

## Tecnologías

- React 18 (JSX, hooks) cargado desde CDN y compilado en el navegador con Babel, sin proceso de build
- MediaPipe Tasks Vision (Hand Landmarker), con GPU y alternativa en CPU
- Canvas 2D para las animaciones
- HTML y CSS

## Cómo verlo

Necesita conexión a internet, porque carga React, Babel, MediaPipe y el modelo de la mano desde CDN, y una cámara web.

La cámara solo funciona desde `localhost` o `https`, así que no alcanza con abrir el archivo directo. Dos opciones:

- Publicarlo con GitHub Pages (Settings → Pages) y abrir la URL.
- Correr un servidor local en la carpeta del proyecto, por ejemplo `python -m http.server 8000`, y abrir `http://localhost:8000`.

## Estado

Es una pieza experimental: está pensada para usarse en una pantalla grande con buena luz y una sola mano frente a la cámara (el detector está configurado para una mano).
