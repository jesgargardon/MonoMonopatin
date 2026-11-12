# Diseño UML de Mono Monopatín

Este documento representa la implementación actual de `codigo/`, como apoyo para estudiar el ejemplo de la asignatura. Los diagramas están escritos en Mermaid y se pueden visualizar directamente en GitHub.

## Diagrama de clases

Se muestran las siete clases del juego y la clase externa `pygame.sprite.Sprite`. Para facilitar la lectura se omiten algunos atributos auxiliares de dimensiones y presentación. Los nombres de los miembros corresponden al código; los tipos se han inferido, ya que la implementación no incluye anotaciones. El símbolo `+` indica miembros públicos. En las operaciones se omite el parámetro implícito `self`.

```mermaid
classDiagram
    direction TB

    class Sprite {
        <<externa: pygame.sprite>>
    }

    class Juego {
        +int pantalla_ancho
        +int pantalla_alto
        +Surface ventana
        +Clock clock
        +Sound cash
        +Sound pierdeVida
        +bool salir
        +bool activo
        +int numero_monedas
        +Jugador jugador
        +Group monedas
        +Group fogatas
        +Group bolas
        +Marcador marcador
        +Boton boton_play
        +__init__()
        +arrancarJuego()
        +gestionEventos()
        +actualizaciones(dt)
        +renderizacion()
    }

    class Jugador {
        +Surface image
        +Rect rect
        +list imagenes
        +int index
        +float t_acumulado
        +float t_fotograma
        +float x
        +float y
        +float velocidad_x
        +float velocidad_y
        +float aceleracion_y
        +bool ensuelo
        +bool salto
        +int vida
        +__init__(juego)
        +update(dt)
    }

    class Moneda {
        +Surface image
        +Rect rect
        +float x
        +float y
        +float velocidad
        +float incremento_velocidad
        +int n_monedas
        +int limite_y
        +__init__(juego, x, y)
        +update(dt)
    }

    class Fogata {
        +Surface image
        +Rect rect
        +list imagenes
        +int index
        +float t_acumulado
        +float t_fotograma
        +float x
        +float velocidad
        +__init__(juego, x)
        +update(dt)
    }

    class Bola {
        +Surface image
        +Rect rect
        +float x
        +float y
        +float velocidad_x
        +float velocidad_y
        +__init__(juego, x, y)
        +update(dt)
    }

    class Marcador {
        +Surface ventana
        +int num_monedas
        +Surface img_moneda
        +Surface img_jugador
        +Font fuente
        +__init__(juego)
        +update(monedas_capturadas)
        +render_marcador(vida)
    }

    class Boton {
        +Surface ventana
        +Rect ventana_rect
        +Rect rect
        +Surface label
        +Rect label_rect
        +Font fuente
        +tuple color
        +tuple color_texto
        +__init__(juego, texto)
        +render_boton()
        +pulsado(pos) bool
    }

    Sprite <|-- Jugador
    Sprite <|-- Moneda
    Sprite <|-- Fogata
    Sprite <|-- Bola

    Juego "1" *-- "1" Jugador : jugador
    Juego "1" *-- "1" Marcador : marcador
    Juego "1" *-- "1" Boton : boton_play
    Juego "1" *-- "0..*" Moneda : monedas, mediante Group
    Juego "1" *-- "0..*" Fogata : fogatas, mediante Group
    Juego "1" *-- "0..*" Bola : bolas, mediante Group

    Jugador ..> Juego : consulta en constructor
    Moneda ..> Juego : consulta en constructor
    Fogata ..> Juego : consulta en constructor
    Bola ..> Juego : consulta en constructor
    Marcador ..> Juego : obtiene ventana
    Boton ..> Juego : obtiene ventana
    Moneda ..> Jugador : consulta alto mediante juego
```

### Lectura de las relaciones

- **Herencia (`<|--`):** las cuatro entidades gráficas especializan `Sprite` y definen su propio método `update(dt)`.
- **Composición (`*--`):** `Juego` crea y gestiona sus entidades y elementos de interfaz. El diagrama expresa esa pertenencia dentro de la partida. Para las colecciones, la relación se muestra directamente con las entidades, aunque en el código se almacenen mediante `pygame.sprite.Group`.
- **Dependencia (`..>`):** los constructores reciben `juego` y consultan sus datos. Ninguna de estas clases conserva un atributo `self.juego`; `Boton` y `Marcador` sí conservan la referencia a la ventana compartida.
- **Multiplicidades:** existe un jugador, un marcador y un botón por instancia de `Juego`. Las colecciones pueden contener de cero a muchos elementos durante la partida. Al inicio se crean 50 monedas, dos fogatas y ninguna bola.

Los atributos `pa_ancho`, `pa_alto`, `ancho` y `alto`, omitidos en las entidades, guardan dimensiones de la pantalla y del sprite. En `Marcador` también se omiten las dimensiones de sus imágenes y en `Boton` las dimensiones del botón. Los tipos `Surface`, `Rect`, `Font`, `Clock`, `Sound` y `Group` pertenecen a Pygame.

## Diagrama de secuencia: un fotograma

Este diagrama resume el bucle principal. Las comprobaciones de colisiones se realizan desde `Juego` mediante funciones de Pygame. Las llamadas a los grupos se propagan a los métodos `update(dt)` de sus sprites.

```mermaid
sequenceDiagram
    participant J as juego:Juego
    participant C as clock:Clock
    participant P as Pygame
    participant U as jugador:Jugador
    participant M as monedas:Group
    participant R as marcador:Marcador
    participant F as fogatas:Group
    participant B as bolas:Group
    participant T as boton_play:Boton

    loop Mientras salir sea False
        J->>C: tick(60)
        C-->>J: milisegundos transcurridos
        Note over J: dt = milisegundos / 1000
        J->>J: gestionEventos()
        J->>P: event.get()
        P-->>J: eventos
        Note over J,U: Los eventos pueden cambiar velocidad_x y salto
        opt Evento de clic del ratón
            J->>T: pulsado(pos)
            T-->>J: bool
            Note over J: Si acierta, activa la partida y aplica el reinicio actual
        end
        opt activo es True
            J->>J: actualizaciones(dt)
            J->>U: update(dt)
            J->>M: update(dt)
            J->>P: spritecollide(jugador, monedas, True)
            P-->>J: monedas recogidas
            J->>R: update(numero de monedas recogidas)
            J->>F: update(dt)
            J->>P: spritecollide(jugador, fogatas, True)
            P-->>J: fogatas en colisión
            Note over J: Si hay colisión, resta 10 de vida y crea una fogata
            J->>B: update(dt)
            Note over J,B: Si recogió monedas, crea una bola y la añade al grupo
            J->>P: spritecollide(jugador, bolas, True)
            P-->>J: bolas en colisión
            Note over J: Si hay colisión, resta 2 de vida y crea una bola
            Note over J: Sin monedas o sin vida: activo = False y detiene la música
        end
        J->>J: renderizacion()
        J->>P: dibujar fondo y jugador
        J->>M: draw(ventana)
        J->>R: render_marcador(jugador.vida)
        opt activo es False
            J->>T: render_boton()
        end
        J->>F: draw(ventana)
        J->>B: draw(ventana)
        J->>P: display.flip()
    end
    J->>P: quit()
```

`spritecollide(..., True)` elimina del grupo los sprites detectados en la colisión. El daño se aplica una vez por comprobación con colisiones, aunque coincidan varios obstáculos en ese fotograma. El marcador recibe la vida como argumento al dibujarla; no mantiene una referencia al jugador.

## Correspondencia con los archivos

| Clase | Archivo |
| --- | --- |
| `Juego` | [main.py](../codigo/main.py) |
| `Jugador` | [jugador.py](../codigo/jugador.py) |
| `Moneda` | [moneda.py](../codigo/moneda.py) |
| `Fogata` | [fogata.py](../codigo/fogata.py) |
| `Bola` | [bola.py](../codigo/bola.py) |
| `Marcador` | [marcador.py](../codigo/marcador.py) |
| `Boton` | [boton.py](../codigo/boton.py) |
