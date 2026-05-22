---
{"dg-publish":true,"permalink":"/ia/strudel-estructuras/","dg-note-properties":{}}
---

Es correcto. **[[Investigacion y Pruebas/Strudel\|Strudel]]** es el motor de **TidalCycles** portado a JavaScript; hereda casi toda su lógica de patrones, pero añade la flexibilidad de la web (como la integración directa de sintetizadores y el uso de archivos locales).

Y no, **no solo sirve para música basada en loops**. Aunque el paradigma de Tidal es cíclico por naturaleza, Strudel permite romper esa "jaula" de muchas formas.

Aquí tienes tres aproximaciones para salir del loop eterno:

---

### 1. Composición por Secciones (Secuencialidad)

Para responder a tu pregunta sobre encadenar secciones con diferentes tempos o longitudes, usamos la función `seq`. A diferencia de `stack` (que pone capas una encima de otra), `seq` pone una **detrás** de otra.

Si quieres que una sección dure más que otra o tenga ritmos distintos, simplemente defines sus propios ciclos.

```JavaScript
// Composición por secciones: Intro -> Verso -> Outro
seq(
  s("bd hh").rep(4), // Intro: 4 repeticiones
  s("bd [sd sd] bd sd").slow(2), // Verso: Más lento
  s("~ cp").iter(4) // Outro: Un patrón que rota
)
```

### 2. Composición Generativa (Música Algorítmica)

En lugar de loops fijos, puedes crear sistemas que "deciden" qué tocar en cada momento. Esto es música que nunca se repite exactamente igual, ideal para ambient o música contemporánea.

Utilizamos funciones de azar como `choose` o `weighted`:



```JavaScript
// Música que cambia cada ciclo de forma impredecible
s("superpiano")
  .n(choose([0, 3, 7, 12, -5])) // Elige una nota al azar de una escala
  .gain(rand.range(0.3, 0.8))   // Volumen variable
  .room(1)
  .slow(choose([1, 2, 4]))      // La velocidad de la nota cambia
```

### 3. Aproximación por "Eventos" (No-cíclica)

Puedes usar Strudel para disparar sonidos basados en condiciones de tiempo absoluto o funciones lógicas (`if`, `when`, `every`), haciendo que un sonido ocurra solo una vez en un intervalo muy largo, rompiendo la sensación de repetición.


```JavaScript
// Un sonido que solo ocurre cada 16 ciclos
s("long_ambient_sample")
  .mask("<1 0!15>") 
  .speed(0.5)
```

---

### Sobre los diferentes Tempos y Longitudes

Para gestionar secciones con **tempos distintos** o **longitudes asimétricas**, Strudel ofrece varias herramientas:

- **`slow(n)` / `fast(n)`**: Estiran o encogen el tiempo de una sección específica dentro de un `seq`.
    
- **`step`**: Permite escribir música más parecida a un secuenciador clásico (step sequencer), donde la longitud depende del número de pasos y no del "ciclo" maestro.
    
- **`time` y `ur`**: (Inspirado en Tidal) Permiten organizar bloques de código en una línea de tiempo global, casi como un DAW (Ableton, Logic), pero escrito en texto.
    

---

### El concepto de "Un-looping"

Lo más potente es que puedes usar el comando `once` para disparar algo una sola vez, o usar funciones de transformación como `chunk` o `scramble` que desordenan el loop original hasta que es irreconocible, transformando un ritmo cuadrado en una textura caótica.

¿Te interesaría ver cómo estructurar una canción completa de 3 minutos usando `seq` y diferentes "escenas"?