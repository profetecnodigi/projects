---
{"dg-publish":true,"permalink":"/proceso-didactico/","dg-note-properties":{}}
---

Tienes toda la razón. Ir directo a las dos tarjetas sin asentar las bases es la receta perfecta para que los alumnos se saturen. El enfoque progresivo es el secreto del éxito en el aula.

Lo mejor de tu estrategia es que **el paso 1 (cable) y el paso 2 (radio) comparten exactamente el mismo código en p5.js**. Para el ordenador, los datos entran igual por el puerto serie; lo único que cambia es si vienen por el hilo del cable o volando por el aire a través de la micro:bit receptora. Esto es un triunfo didáctico, porque el alumno no tiene que rediseñar su obra artística para hacerla inalámbrica.

Aquí tienes el **Manual Didáctico del Proyecto**, estructurado para el profesor, detallando las áreas de competencia y el viaje paso a paso con los estudiantes.

# 📘 Manual Didáctico: Expresión Corporal, Música y Arte Digital

Este proyecto plantea un enfoque **STEAM** (Ciencia, Tecnología, Ingeniería, Arte y Matemáticas) donde el cuerpo del alumno se convierte en el generador de datos que dan vida a un lienzo virtual y a un entorno sonoro.

## 🧠 1. Áreas de Conocimiento y Competencias

Al desarrollar este proyecto, los alumnos no solo aprenden a programar; conectan conceptos abstractos de múltiples disciplinas en un producto tangible y emocionante:

- **Pensamiento Computacional e Ingeniería:** Comprensión de sistemas distribuidos (emisor-receptor), flujo de datos asíncronos, gestión de buffers, condicionales y estructuras de datos (objetos clave-valor).
    
- **Física y Geometría:** Comprensión tridimensional del espacio mediante los ejes del acelerómetro ($X, Y, Z$). Trabajo con vectores dinámicos, gravedad y traslación de coordenadas cartesianas en pantalla.
    
- **Música y Acústica:** Introducción a la síntesis de sonido (tipos de onda, envolventes), manipulación de frecuencias (filtros de paso bajo) y la diferencia entre la percepción humana del sonido (escala logarítmica) y los cambios visuales (escala lineal).
    
- **Arte Digital y Expresión Corporal (Sinestesia):** Diseño de interfaces abstractas. Exploración de la sinestesia: cómo un movimiento corporal se traduce simultáneamente en una respuesta visual (forma/color) y una respuesta auditiva (timbre/tono).
    

## 🚀 2. Proceso de Trabajo en el Aula (Ruta Progresiva)

Para asegurar que ningún alumno se quede atrás, el proyecto se divide en fases consecutivas de complejidad incremental.

**1.Fase 0: El Laboratorio Virtual (Sin Hardware):**Sesión 1.

Antes de conectar la micro:bit, los alumnos experimentan en p5.js usando el ratón (`mouseX` y `mouseY`). Mapean la posición del cursor para abrir el filtro del sintetizador y cambiar el tamaño de una forma geométrica básica. **Objetivo:** Comprender el concepto de "mapeo" y familiarizarse con el motor de audio de Tone.js sin la distracción del hardware.

**2.Fase 1: El Lazo Físico (Conexión por Cable):**Sesión 2 y 3.

Introducimos una sola tarjeta micro:bit conectada por cable USB. Los alumnos cargan el script Python, abren la consola serie de p5.js y ven cómo los movimientos de su mano se transforman en texto plano. Luego, sustituyen `mouseX` por `sensors.m1.ax`. **Objetivo:** Lograr el control gestual directo. Si el sonido falla, el alumno sabe que el problema está en el cable o en el código, aislando las variables.

**3.Fase 2: Corte de Cables (El Puente de Radio):**Sesión 4.

¡Llega la magia! Se introduce una segunda tarjeta micro:bit que se conecta al ordenador (actúa como Antena Receptora). La tarjeta original se desconecta del cable y se alimenta con una batería portapilas (actúa como Emisora). **Objetivo:** Experimentar la libertad de movimiento. Al comprobar que el sketch de p5.js funciona exactamente igual sin tocar una sola línea de código, los alumnos entienden el poder de los protocolos de comunicación estándar.

## 🛠️ 3. Guía de Ejecución Paso a Paso: De la Teoría a la Práctica

### Paso 1: Configuración de la única tarjeta (Fase 1 - Cable)

El alumno programa su tarjeta con el archivo `microbitControl.py`. En esta fase, la configuración de la radio no afecta. Al conectar la tarjeta por USB al ordenador y pulsar el botón **🔌 CONECTAR MICROBIT**, el navegador lee directamente los datos del cable.

> **Reto Didáctico Inicial:** Pide a los alumnos que inclinen la tarjeta a la izquierda y derecha. Verán cómo los números de `sensors.m1.ax` cambian de valores negativos a positivos. Su primer ejercicio será usar la función `map()` para que al inclinar la tarjeta a la derecha, un círculo se mueva a la derecha de la pantalla.

### Paso 2: La Transición Inalámbrica (Fase 2 - Radio de 1 canal)

Cuando el proyecto por cable funciona perfectamente, pasamos a la fase inalámbrica utilizando dos tarjetas en total por alumno (o por pareja):

1. **Tarjeta Emisora (En la mano del alumno):** Mantiene el mismo código `microbitControl.py`. Se le desconecta del ordenador y se le conecta la batería externa. Al moverse, emite ráfagas de radio en el `group=23`.
    
2. **Tarjeta Receptora (La Antena en el PC):** Se conecta por cable USB al ordenador. Su único trabajo es escuchar el espacio radioeléctrico en el mismo grupo y reenviar lo que oiga al puerto serie del PC.
    

Como el formato del mensaje que llega al navegador sigue siendo estrictamente `m1:sensor:valor`, **el proyecto de p5.js (`funciones.js` y `sketch.js`) no se modifica en absoluto**.

## 👩‍🏫 4. Consejos Pedagógicos para el Profesor

- **Gestión del aula (Ruido de Radio):** En un aula con muchos alumnos, si todos usan el mismo canal de radio (`group=23`), los datos se mezclarán y el proyecto se volverá caótico. Es vital asignar a cada pareja o alumno un grupo de radio único (ej. Pareja 1: `group=1`, Pareja 2: `group=2`, etc.) tanto en la emisora como en la receptora.
    
- **La regla de la suavidad de audio:** Explica a tus alumnos que los sensores tienen ruido físico (pequeñas variaciones constantes). Si asignan la aceleración directamente a una nota musical, sonará un chasquido desagradable. Deben aprender a usar siempre `.rampTo()` en Tone.js para que el sonido "viaje" suavemente de un valor a otro.
    
- **Fomento de la creatividad:** Una vez superadas las fases técnicas, dales libertad. Unos alumnos querrán crear un ambiente de meditación (sonidos suaves, colores lentos), mientras que otros preferirán crear una base de música de videojuegos de 8 bits activada con los botones.