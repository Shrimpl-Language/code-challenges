# Shrimpl Advent of Code 2025

7 días de mini APIs, datos curiosos y rompecabezas en Shrimpl.

Este folleto describe la **parte de puzles** del Shrimpl Advent of Code 2025. Se asume que estás ejecutando el archivo oficial de Advent:

```bash
shrimpl --file app.shr run
# o
shr run
```

Luego abre el Shrimpl API Studio en tu navegador:

```text
http://localhost:3000/__shrimpl/ui
```

Cada día está implementado como uno o más endpoints HTTP. Resuelves los retos:

1. Llamando los endpoints desde el API Studio.
2. Leyendo y analizando las respuestas.
3. Modificando el código en Shrimpl para añadir funciones o calcular nuevas respuestas.

---

## Día 1 – Detective del CSV

**Endpoint**

* `GET /day1/stats`

**Tema**
Eres un detective de datos investigando un CSV misterioso con estaturas y pesos.

**Qué hace el código inicial**

* Carga un CSV remoto con `df_from_csv`.
* Devuelve las primeras 10 filas como JSON de dataframe usando `df_head`.

**Tareas**

1. Llama a `/day1/stats` en el UI y observa la tabla JSON.
2. Anota los nombres de columna exactamente como aparecen.
3. Extiende el código:

   * Crea `/day1/just-hw` que devuelva solo las columnas de estatura y peso.
   * Crea `/day1/summary` que devuelva un objeto JSON con:

     * estatura promedio,
     * peso promedio,
     * número de filas.
4. **Reto**: añade un parámetro de consulta `?min_height=` a `/day1/summary` para que solo se incluyan filas con estatura ≥ `min_height` en el cálculo.

---

## Día 2 – Pronosticando el Precio del Camarón (Regresión Lineal)

**Endpoints**

* `GET /day2/predict/:day`
* `GET /day2/residuals`

**Tema**
Un modelo de ML muy sencillo predice el “precio” del camarón en los días 1–5.

**Qué hace el código inicial**

* Define los vectores `xs()` (días) y `ys()` (precios).
* Entrena un modelo con `linreg_fit(xs(), ys())`.
* `/day2/predict/:day` devuelve `linreg_predict(model(), day)`.
* `/day2/residuals` recorre los días 1–5 y reporta el **residuo máximo** (el mayor error absoluto).

**Tareas**

1. Llama a `/day2/predict/1` … `/day2/predict/5` y compara las predicciones con los valores reales:

   * Día 1 → 4
   * Día 2 → 7
   * Día 3 → 9
   * Día 4 → 13
   * Día 5 → 16
2. Verifica que `/day2/residuals` coincide con el mayor error absoluto que calculaste a mano.
3. Extiende el código:

   * Añade `/day2/predict-range?start=...&end=...` que devuelva un objeto **JSON** con las predicciones para cada día entero en el intervalo `[start, end]`.
4. **Reto**: define un segundo conjunto de entrenamiento (por ejemplo, otra curva de precios) y un segundo modelo. Expón ese modelo como `/day2/predict-alt/:day` y compara cuál ajusta mejor los 5 puntos originales.

---

## Día 3 – Mensaje Perdido (Longitud y Transformación)

**Endpoint**

* `GET /day3/decode?msg=...`

**Tema**
Los mensajes llegan con ruido. Antes de leerlos, los clasificas y transformas.

**Qué hace el código inicial**

* Usa `len(msg)` para clasificar el mensaje como `"tiny"`, `"short"`, `"medium"` o `"long"`.
* Devuelve una cadena similar a:

  `"Decoded (short): HELLO SHRIMPL"`

**Tareas**

1. Prueba varios mensajes:

   * `/day3/decode?msg=hi`
   * `/day3/decode?msg=He110Shrimpl`
   * `/day3/decode?msg=Este+es+un+mensaje+un+poco+mas+largo`
2. Observa cuándo aparece cada etiqueta (tiny / short / medium / long).
3. Cambia el comportamiento:

   * Para mensajes `tiny`, devuelve el texto en **minúsculas**.
   * Para `short` y `medium`, devuelve el texto en **mayúsculas**.
   * Para `long`, ignora el contenido original y devuelve siempre `"TOO LONG"`.
4. **Reto**: añade un parámetro `mode` (por ejemplo `plain`, `shout`, `secret`) y combina `mode` con la longitud para decidir cómo transformar el mensaje.

---

## Día 4 – Búsqueda del Tesoro en APIs (HTTP + JSON)

**Endpoint**

* `GET /day4/hunt`

**Tema**
Llamas a una API externa en JSON y utilizas el cuerpo como mapa del tesoro.

**Qué hace el código inicial**

* Usa `http_get_json("https://jsonplaceholder.typicode.com/todos/1")`.
* Devuelve el JSON completo de ese *todo*.

**Tareas**

1. Llama a `/day4/hunt` y estudia la respuesta JSON.
2. A partir del JSON, anota:

   * `userId`,
   * `id`,
   * `title`,
   * si el *todo* está completado.
3. Añade un nuevo endpoint `/day4/title` que devuelva **solo** el título como texto plano.
4. **Reto**: crea `/day4/todo/:id` que llame a `https://jsonplaceholder.typicode.com/todos/:id` y devuelva el cuerpo JSON, usando el parámetro de ruta `:id`.

---

## Día 5 – Gravedad de Vectores (Producto Punto)

**Endpoint**

* `GET /day5/gravity?ax=...&ay=...&bx=...&by=...`

**Tema**
Dos vectores en 2D se atraen, se repelen o son neutros según el signo de su producto punto.

**Qué hace el código inicial**

* Construye los vectores `A = (ax, ay)` y `B = (bx, by)` con `vec`.
* Calcula `tensor_dot(A, B)`.
* Devuelve:

  * `"Repulsion: <valor>"` si el producto es < 0.
  * `"Neutral"` si es == 0.
  * `"Attraction: <valor>"` si es > 0.

**Tareas**

1. Prueba estas llamadas (predice la respuesta antes de ejecutarlas):

   * `/day5/gravity?ax=1&ay=0&bx=1&by=0`
   * `/day5/gravity?ax=1&ay=0&bx=-1&by=0`
   * `/day5/gravity?ax=1&ay=1&bx=-1&by=1`
2. Relaciona el signo del producto punto con el ángulo entre los vectores.
3. Añade `/day5/magnitude?ax=...&ay=...` que devuelva la longitud del vector A.
4. **Reto**: añade `/day5/cosine?ax=...&ay=...&bx=...&by=...` que devuelva el coseno del ángulo entre A y B usando `cos θ = dot(A,B) / (|A| * |B|)`.

---

## Día 6 – Ritual de Ordenamiento (3 Números)

**Endpoint**

* `GET /day6/ritual?a=...&b=...&c=...`

**Tema**
Debes colocar tres runas (números) en orden no decreciente usando solo comparaciones y condicionales.

**Qué hace el código inicial**

* Convierte `a`, `b`, `c` a números.
* Usa condicionales `if` / `elif` para construir una cadena como `"Sorted: 1<=2<=5"`.

**Tareas**

1. Prueba el endpoint con distintas combinaciones:

   * `/day6/ritual?a=3&b=1&c=2`
   * `/day6/ritual?a=5&b=5&c=1`
   * `/day6/ritual?a=-1&b=10&c=0`
2. Verifica que el resultado siempre esté en orden no decreciente.
3. Añade `/day6/median?a=...&b=...&c=...` que devuelva solo el **valor medio**.
4. **Reto**: crea `/day6/explain?a=...&b=...&c=...` que devuelva una frase corta explicando cómo se ordenaron los tres valores (por ejemplo, "primero comparamos a y b, luego...").

---

## Día 7 – Laberinto Tensorial (Recorrido en la Cuadrícula)

**Endpoint**

* `GET /day7/maze`

**Tema**
Un camarón camina cuatro pasos en una cuadrícula siguiendo un patrón fijo.

**Qué hace el código inicial**

* Define las direcciones de paso `dx(i)` y `dy(i)` para `i = 0..3`.
* Comienza en `(0, 0)` y camina recursivamente cuatro pasos.
* Devuelve:

  * `"Returned to origin"` si termina en `(0,0)`,
  * o la coordenada final `"(x,y)"` en caso contrario.

**Tareas**

1. Llama a `/day7/maze` y anota la coordenada final.
2. Leyendo `dx(i)` y `dy(i)` en el código, reconstruye el camino completo (las 5 posiciones desde el inicio hasta el final).
3. Cambia el laberinto para que el camarón siga dando 4 pasos pero termine en otra posición distinta. Ajusta el mensaje si ya no regresa al origen.
4. **Reto**: añade `/day7/describe` que devuelva una línea de texto por cada paso (por ejemplo, "Paso 1: derecha", "Paso 2: arriba", ...). Puede ser una sola cadena larga o un pequeño objeto JSON.
