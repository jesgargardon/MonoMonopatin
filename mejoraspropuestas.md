# Mejoras propuestas para Mono Monopatín

Este documento reúne propuestas para un posible taller independiente de revisión, refactorización y ampliación del juego. Estas actividades no forman parte del uso de Mono Monopatín como ejemplo de referencia para el trabajo final de la asignatura.

El objetivo de este taller opcional sería practicar la mejora de un programa existente mediante cambios razonados en su diseño orientado a objetos.

## Propuesta de actividades

### 1. Explorar y explicar

Ejecuta el juego, juega una partida y revisa el código.

- Dibuja un diagrama de clases con las relaciones que encuentres.
- Localiza un ejemplo de herencia y otro de composición.
- Explica qué objetos reciben una referencia a `Juego` y qué datos utilizan de ella.
- Sigue el recorrido de una moneda desde su creación hasta su recogida.
- Explica por qué se actualiza el estado antes de dibujarlo.

### 2. Corregir y encapsular

Trabaja sobre estos comportamientos de la versión inicial:

- **Reinicio de partida:** el botón Play recupera la vida y elimina las bolas, pero conserva otros datos de la partida anterior. Define qué significa empezar una partida nueva e implementa un reinicio coherente.
- **Marcador inicial:** la vida y las monedas solo se dibujan después de recoger la primera moneda. Haz que ambos valores estén visibles desde el inicio.
- **Gestión de la vida:** sustituye las modificaciones directas de `vida` por métodos que expresen acciones del juego y mantengan el valor dentro de sus límites.
- **Constantes:** identifica valores como velocidades, daño o número de monedas y dales nombres que expliquen su significado.

Antes de cada cambio, describe el comportamiento esperado y cómo comprobarás que se cumple.

### 3. Refactorizar con criterio

Busca código compartido entre las entidades: carga de imágenes, animación, posición o movimiento. Propón una solución con herencia, composición o métodos auxiliares y justifica tu elección.

No es obligatorio crear una clase base para todos los objetos. Valora si la abstracción representa una relación clara y si simplifica las futuras modificaciones.

### 4. Ampliar el juego

Implementa una o varias mejoras:

- Un objeto que permita recuperar vida.
- Un nuevo obstáculo con comportamiento y daño propios.
- Estados explícitos de inicio, partida, pausa, victoria y derrota.
- Dificultad progresiva mediante niveles o tiempo de juego.
- Un marcador numérico y una pantalla con el resultado final.
- Un gestor de recursos que evite cargar repetidamente las mismas imágenes y sonidos.

Para cada mejora, explica qué clases cambian, qué responsabilidad asume cada una y cómo has comprobado el resultado.

## Entrega sugerida para este taller

- El código actualizado con un historial de commits comprensible.
- Un diagrama de clases que refleje el diseño final.
- Una breve explicación de las decisiones de diseño y de los conceptos de POO aplicados.
- Instrucciones para ejecutar la solución si han cambiado.
- Las comprobaciones realizadas y las limitaciones conocidas.

Se valorará la claridad de las responsabilidades, la corrección del comportamiento, la legibilidad y la justificación de las decisiones. El número de clases, por sí solo, no determina la calidad del diseño.

