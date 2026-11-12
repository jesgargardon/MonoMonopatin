# 🛹 Mono Monopatín

Juego 2D desarrollado en **Python y Pygame**, utilizado como ejemplo de referencia en la asignatura de **Programación Orientada a Objetos de 2.º curso del Grado en Ingeniería Informática**.

Este proyecto permite estudiar cómo se organiza un videojuego mediante clases y objetos, comprender sus responsabilidades y observar cómo colaboran durante una partida. Después, cada estudiante deberá desarrollar su propio juego como trabajo final de la asignatura.

## El juego

Controlas a un mono sobre un monopatín que debe recoger monedas y esquivar fogatas y bolas de fuego.

- La partida comienza con **100 puntos de vida** y **50 monedas** por recoger.
- Chocar con una fogata resta **10 puntos de vida**; una bola de fuego resta **2**.
- Recoger monedas provoca la aparición de bolas de fuego.
- La partida termina cuando se recogen todas las monedas o la vida llega a cero.

### Controles

| Acción | Control |
| --- | --- |
| Iniciar o volver a jugar | Clic en **Play** |
| Moverse a la izquierda | Flecha izquierda |
| Moverse a la derecha | Flecha derecha |
| Saltar | Barra espaciadora |
| Salir | Cerrar la ventana |

En la implementación inicial, el desplazamiento horizontal solo se aplica mientras el personaje está en el suelo.

## Objetivos de aprendizaje

Al finalizar, deberías ser capaz de:

- Identificar clases, objetos, atributos, métodos y responsabilidades en un programa real.
- Explicar las relaciones de composición y colaboración entre objetos.
- Comprender la herencia de `pygame.sprite.Sprite` y el uso polimórfico de `update()`.
- Analizar la encapsulación y las dependencias entre clases.
- Reconocer la separación entre gestión de eventos, actualización del estado y representación gráfica.
- Trasladar los conceptos estudiados al diseño de un juego propio.
- Explicar y justificar las decisiones de diseño del proyecto propio.

## Requisitos

- **Python 3.13 o superior**.
- **Pygame 2.6.1 o superior**.
- Git, si vas a clonar el repositorio y trabajar con control de versiones.
- Un entorno de escritorio con pantalla y audio disponibles.

## Instalación y ejecución

Clona el repositorio desde su página de GitHub o descarga y descomprime su archivo ZIP. Después, abre una terminal en la carpeta del proyecto.

### Opción A: con uv

Si tienes `uv` instalado:

```bash
uv sync
uv run python codigo/main.py
```

### Opción B: con venv y pip

Crea un entorno virtual:

```bash
python -m venv .venv
```

Actívalo en función de tu terminal:

```powershell
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

```bash
# Linux / macOS
source .venv/bin/activate
```

Instala Pygame y ejecuta el juego:

```bash
python -m pip install "pygame>=2.6.1"
python codigo/main.py
```

**Ejecuta los comandos desde la raíz del repositorio**, porque las imágenes, fuentes y sonidos se cargan mediante rutas relativas a `recursos/`.

El punto de entrada del juego es `codigo/main.py`. El comando `monomonopatin` definido en la configuración del proyecto todavía ejecuta una función de ejemplo.

## Estructura del proyecto

```text
.
├── codigo/                 # Implementación del juego
│   ├── main.py             # Clase Juego y punto de entrada
│   ├── jugador.py          # Movimiento, salto, animación y vida
│   ├── moneda.py           # Monedas y su desplazamiento
│   ├── fogata.py           # Obstáculos animados del suelo
│   ├── bola.py             # Bolas de fuego
│   ├── marcador.py         # Representación de vida y monedas
│   └── boton.py            # Botón de inicio
├── recursos/               # Imágenes, sonidos, música y fuente
├── docs/                   # Material de apoyo sobre juegos y Pygame
├── src/monomonopatin/       # Paquete inicial, pendiente de integrar con el juego
├── pyproject.toml          # Configuración y dependencias
├── uv.lock                 # Versiones de dependencias para uv
├── mejoraspropuestas.md    # Propuestas para un posible taller adicional
└── README.md
```

## Guía de lectura del código

El [diseño UML del juego](docs/diseno-uml.md) incluye un diagrama de clases y un diagrama de secuencia del bucle principal, basados en la implementación actual.

Empieza por `codigo/main.py`. La clase `Juego` crea los objetos y coordina el bucle principal:

1. **Gestionar eventos:** leer el teclado, el ratón y el cierre de la ventana.
2. **Actualizar el estado:** mover objetos, avanzar animaciones, detectar colisiones y comprobar el fin de la partida.
3. **Renderizar:** dibujar el estado actual en pantalla.

El parámetro `dt` representa el tiempo transcurrido entre fotogramas, en segundos. Se utiliza para calcular desplazamientos en función del tiempo.

| Clase | Responsabilidad principal |
| --- | --- |
| `Juego` | Coordinar la partida, los eventos, las colisiones y el dibujo |
| `Jugador` | Mantener el estado y actualizar el movimiento del personaje |
| `Moneda` | Actualizar la posición de una moneda y recolocarla al salir de pantalla |
| `Fogata` | Actualizar el movimiento y la animación de una fogata |
| `Bola` | Actualizar la trayectoria de una bola de fuego |
| `Marcador` | Acumular monedas recogidas y representar el marcador |
| `Boton` | Dibujar un botón y detectar clics sobre él |

`Jugador`, `Moneda`, `Fogata` y `Bola` heredan de `pygame.sprite.Sprite`. Los grupos de sprites permiten actualizar sus integrantes mediante una misma operación, aunque cada clase implemente su propio comportamiento.

## Cómo utilizar este ejemplo

Ejecuta el juego, juega una partida y revisa el código siguiendo la guía anterior. Para orientar la lectura, puedes plantearte estas preguntas:

- ¿Qué responsabilidad tiene cada clase y qué estado mantiene cada objeto?
- ¿Dónde aparecen relaciones de herencia y de composición?
- ¿Qué objetos reciben una referencia a `Juego` y qué datos utilizan de ella?
- ¿Qué ocurre desde que se crea una moneda hasta que el jugador la recoge?
- ¿Cómo se coordinan los eventos, las actualizaciones y el dibujo de cada fotograma?
- ¿Cómo intervienen las colisiones en la vida del jugador y en el marcador?

Un diagrama de clases puede ayudarte a representar las relaciones que encuentres y a explicar el funcionamiento del programa.

## Trabajo final: tu propio juego

El trabajo final de la asignatura consiste en **diseñar y desarrollar un juego propio**, aplicando los conceptos de Programación Orientada a Objetos estudiados durante el curso.

Mono Monopatín sirve como referencia para comprender elementos habituales de un videojuego: el bucle principal, los personajes, los objetos, las colisiones, las animaciones y la interfaz. A partir de ese aprendizaje, cada estudiante deberá definir la idea, las reglas y el diseño de clases de su proyecto.

Como orientación para comenzar:

1. Define el objetivo del juego, sus reglas y las acciones del jugador.
2. Identifica las entidades y las responsabilidades que debe asumir cada clase.
3. Diseña las relaciones entre objetos y justifica el uso de herencia o composición cuando corresponda.
4. Implementa una primera versión jugable y comprueba su funcionamiento.
5. Documenta cómo ejecutar el juego y explica las decisiones de diseño adoptadas.

Los requisitos concretos, el alcance, el formato de entrega y los criterios de evaluación del trabajo final serán los establecidos por el docente en el enunciado de la asignatura.

## Material para un posible taller adicional

Las propuestas de corrección, refactorización y ampliación de este ejemplo se recogen en [mejoraspropuestas.md](mejoraspropuestas.md), para un posible taller independiente.

## Recursos y créditos

Según `recursos/Sources recursos.txt`, las imágenes se generaron con DALL·E y se retocaron posteriormente; los efectos de sonido proceden de Pixabay.

La procedencia y las condiciones de uso de la música y la fuente están pendientes de documentar.

## Licencia

El código fuente y este README se distribuyen bajo la [licencia MIT](LICENSE), que permite utilizarlos, modificarlos y redistribuirlos conservando el aviso de copyright y la licencia.

Los archivos de `recursos/` y los materiales de `docs/` quedan fuera de esta licencia y mantienen sus propias condiciones de uso. Antes de redistribuirlos, deben comprobarse sus permisos y atribuciones.
