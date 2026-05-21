---
{"dg-publish":true,"permalink":"/control-gestual-musical/","dg-note-properties":{}}
---


# 📑 Manual de Uso y Documentación Técnica

## Proyecto Didáctico: Control Gestual Musical (micro:bit + p5.js + Tone.js)

Este entorno de desarrollo permite a los alumnos crear instrumentos musicales electrónicos y proyectos de arte generativo visual. Utiliza los sensores de movimiento y tacto de la tarjeta **BBC micro:bit** para manipular síntesis de sonido en tiempo real dentro del navegador.

## 1. Arquitectura de Archivos

El proyecto se divide estrictamente en dos capas para separar la infraestructura técnica de la experiencia creativa:

```
 ┌──────────────────────────────────────┐
 │           funciones.js               │ ──> Controla el Puerto Serie (Web Serial)
 │   (Librería Base - NO SE MODIFICA)   │     Limpia y organiza los datos en "sensors"
 └──────────────────────────────────────┘
                    │  (Actualiza datos constantemente)
                    ▼
 ┌──────────────────────────────────────┐
 │             sketch.js                │ ──> Espacio de experimentación del alumno
 │    (Lienzo Creativo - EXPERIMENTAL)  │     Crea el sonido, gráficos y asigna sensores
 └──────────────────────────────────────┘
```

### El motor de comunicación (`funciones.js`)

Este archivo actúa como una librería cerrada. Su función principal es escuchar el puerto serie a una velocidad de **115200 baudios**, acumular los fragmentos de texto en un buffer para evitar datos cortados y procesar las lecturas mediante la función corregida:

JavaScript

```
line.split(";").forEach(function(mesajeDeCambio){
    const [microbit, key, valStr] = mesajeDeCambio.split(':');
    sensors[microbit][key] = parseInt(valStr);
});
```

> **Ventaja Pedagógica:** Al delegar esta lógica a `funciones.js`, los alumnos no necesitan entender la complejidad de los flujos asíncronos (`async/await`) ni la decodificación de streams de texto para poder usar la micro:bit.

## 2. El Protocolo de Mensajes (Serial)

Para que la librería entienda a la micro:bit, la tarjeta debe enviar por su puerto serie ráfagas de texto plano que terminen siempre con un salto de línea (`\n`).

### Formato de Línea Múltiple:

Plaintext

```
m1:ax:-120;m1:ay:450;m1:az:-900;m1:ba:0\n
```

- **Separador de datos:** El punto y coma (`;`) permite enviar varios sensores a la vez en un solo instante.
    
- **Estructura interna:** `tarjeta:sensor:valor` (ej. `m1:ax:500` significa: _Microbit 1, Acelerómetro X, valor 500_).
    

## 3. Explicación del Ejemplo Base: "Acid Techno" (`sketch.js`)

El código de ejemplo proporcionado genera una estética **Acid Techno**, un género de música electrónica caracterizado por una línea de bajo repetitiva y un filtro que se abre y se cierra de forma agresiva e hipnótica.

### A. Inicialización del Sonido y Elementos de Tone.js

En la función `setup()`, el código construye la siguiente cadena de audio:

1. **`Tone.MonoSynth` (El Sintetizador):** Configurado con una onda de tipo **diente de sierra (sawtooth)**. Esta onda es muy rica en armónicos, lo que la hace perfecta para ser esculpida por un filtro.
    
2. **`Tone.Filter` (El Filtro):** Un filtro de paso bajo (lowpass). Bloquea las frecuencias agudas y solo deja pasar las graves. Está conectado directamente a la `SALIDA` general.
    
3. **`Tone.Transport` (El Secuenciador):** Funciona como un reloj de batería. Tiene un array de notas (Bajo) `["C2", "C2", "C3", "Eb2", "G2", "F2"]` que se repite infinitamente cada semicorchea (`16n`).
    

### B. Mapeo y Control Gestual (El bucle `draw()`)

Cuando el usuario activa el sonido, la función `draw()` (que se ejecuta unas 60 veces por segundo) lee constantemente la micro:bit:

- **Modulación del Filtro (Eje Y):**
    
    JavaScript
    
    ```
    control.cut = mapLog(sensors.m1.ay, -1000, 1000, 200, 3000);
    filter.frequency.rampTo(control.cut, 0.05);
    ```
    
    Al inclinar la micro:bit hacia adelante o hacia atrás (`ay`), cambiamos la frecuencia de corte del filtro. Si sube a 3000 Hz, el sonido se vuelve brillante y agresivo; si baja a 200 Hz, se vuelve oscuro y sordo. Se usa **`mapLog`** porque el oído humano percibe las frecuencias musicales de forma logarítmica; esto hace que la transición se sienta suave y natural en lugar de abrupta.
    
- **Control del Tempo / Velocidad (Eje X):**
    

JavaScript

```
    control.tempo = map(sensors.m1.ax, -1000, 1000, 80, 200);
    Tone.Transport.bpm.value = control.tempo;
```
Al inclinar la tarjeta hacia los lados (`ax`), modificamos directamente las pulsaciones por minuto (BPM) del tema, acelerando o frenando el ritmo de forma lineal entre 80 y 200 BPM.

### C. Retroalimentación Visual (Animación)
La pantalla de p5.js no está estática; funciona como un osciloscopio o panel de control:
*   **El círculo central:** Dibuja una elipse cuyo tamaño está ligado a `control.cut / 10`. Visualmente, el círculo "se expande" al mismo tiempo que el sonido se vuelve más brillante, creando una sinestesia perfecta.
*   **Monitor de sensores:** En la parte inferior, tres pequeños círculos se mueven horizontalmente mostrando de forma gráfica la inclinación exacta de los ejes X, Y y Z de la tarjeta.
*   **Monitor de volumen:** Una pequeña esfera en el borde derecho sube y baja mostrando el volumen actual (`control.vol`).

### D. Interacción Humana y Seguridad del Navegador
*   **`setupControl()`**: Crea automáticamente el botón físico en la pantalla para iniciar la conexión con la micro:bit.
*   **`mousePressed()`**: Los navegadores modernos prohíben que una web emita sonido sin que el usuario interactúe primero. Al hacer clic en cualquier parte del lienzo, se ejecuta `Tone.start()` para dar permiso de audio y arrancar/pausar el secuenciador.

---

## 4. Diccionario de Datos para el Alumno

Los alumnos tienen acceso total a estas dos estructuras de datos globales para diseñar sus proyectos en `sketch.js`:

### Variables de Entrada (`sensors.m1`)
| Sensor | Variable en código | Rango Común | Aplicación Sugerida |
| :--- | :--- | :--- | :--- |
| **Acelerómetro X** | `sensors.m1.ax` | -1024 a 1024 | Cambiar velocidad, balance estéreo (Pan), notas. |
| **Acelerómetro Y** | `sensors.m1.ay` | -1024 a 1024 | Modificar filtros, distorsión, efectos. |
| **Acelerómetro Z** | `sensors.m1.az` | -1024 a 1024 | Intensidad, efectos de vibrato. |
| **Botón A** | `sensors.m1.ba` | 0 (suelto) o 1 (pulsado) | Disparar un sonido (platillo, bombo), cambiar de escala. |
| **Botón B** | `sensors.m1.bb` | 0 (suelto) o 1 (pulsado) | Cambiar el tipo de onda, encender/apagar efectos. |
| **Sensor de Luz** | `sensors.m1.lg` | 0 a 255 | Modificar el volumen según la luz ambiental. |
| **Pin Táctil 2** | `sensors.m1.p2` | 0 (suelto) o 1 (pulsado) | Activador de efectos alternativos. |

> ℹ️ *Nota:* Los pines `p0` y `p1` están reservados de forma interna en `funciones.js` para subir y bajar el volumen maestro del sistema a través de la variable `control.vol`.

---

## 5. Manual de Laboratorio: ¿Cómo empezar a experimentar?

Para que un alumno cree su propia propuesta musical y artística, debe seguir esta plantilla base en su `sketch.js`:

1.  **Definir su instrumento en `setup()`**: Puede cambiar el tipo de oscilador (ej. `"sine"`, `"square"`, `"triangle"`) o añadir efectos como `Tone.Distortion` o `Tone.Delay`.
2.  **Leer y Mapear en `draw()`**: 
    *   Si quiere controlar algo visual o de velocidad: usar `map()`.
    *   Si quiere controlar frecuencias de notas o filtros de audio: usar `mapLog()`.
3.  **Aplicar los cambios con suavidad**: En audio digital, cambiar un parámetro de golpe causa un "click" o chasquido molesto. Se debe usar siempre el método `.rampTo(nuevoValor, tiempoDeTransicion)` de Tone.js para que el cambio de sonido sea fluido.
```

https://gemini.google.com/app/8a77d2d008b73640