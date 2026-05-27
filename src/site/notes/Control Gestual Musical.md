---
{"dg-publish":true,"permalink":"/control-gestual-musical/","dg-note-properties":{}}
---


# 📑 Manual de Uso y Documentación Técnica

## Proyecto Didáctico: Control Gestual Musical (micro:bit + p5.js + Tone.js)

Este entorno de desarrollo permite a los alumnos crear instrumentos musicales electrónicos y proyectos de arte generativo visual. Utiliza los sensores de movimiento y tacto de la tarjeta **BBC micro:bit** para manipular síntesis de sonido en tiempo real dentro del navegador.

## 1. El Protocolo de Mensajes (Serial)

Para que la librería entienda a la micro:bit, la tarjeta debe enviar por su puerto serie ráfagas de texto plano que terminen siempre con un salto de línea (`\n`).

### Formato de Línea Múltiple:

```
m1:ax:-120;m1:ay:450;m1:az:-900;m1:ba:0\n
```

- **Separador de datos:** El punto y coma (`;`) permite enviar varios sensores a la vez en un solo instante.
    
- **Estructura interna:** `tarjeta:sensor:valor` (ej. `m1:ax:500` significa: _Microbit 1, Acelerómetro X, valor 500_).
    
### Código Python para MicroBit
```python

from microbit import *
import radio

# Configuración radio
radio.config(group=23, power=7) # Power 7 ayuda en clases grandes
radio.on()

DEVICE_ID = "m1" # Cada emisor cambia esto

# Estructura simplificada para ahorrar memoria
# sensor: [valor_anterior, diff_minimo]
sensors = {
    "ax": [0, 50],  # Acelerómetro X (subimos umbral a 50 para evitar ruido)
    "ay": [0, 50],
    "az": [0, 50],
    "ba": [0, 0],   # Botón A
    "bb": [0, 0],   # Botón B
    "lg": [0, 0],   # Logo
    "p0": [0, 0],   # Pin 0
    "p1": [0, 0],   # Pin 1
    "p2": [0, 0]    # Pin 2
}

def obtener_lectura(key):
    if key == "ax": return accelerometer.get_x()
    if key == "ay": return accelerometer.get_y()
    if key == "az": return accelerometer.get_z()
    if key == "ba": return 1 if button_a.is_pressed() else 0
    if key == "bb": return 1 if button_b.is_pressed() else 0
    if key == "lg": return 1 if pin_logo.is_touched() else 0
    if key == "p0": return 1 if pin0.is_touched() else 0
    if key == "p1": return 1 if pin1.is_touched() else 0
    if key == "p2": return 1 if pin2.is_touched() else 0
    return 0

while True:
    cambios = []
    
    for k in sensors:
        actual = obtener_lectura(k)
        anterior = sensors[k][0]
        umbral = sensors[k][1]
        
        # Verificamos si hay cambio significativo
        if abs(actual - anterior) > umbral:
            sensors[k][0] = actual # Actualizamos estado
            # Formato ultra-corto: id:sensor:valor
            cambios.append("{}:{}:{}".format(DEVICE_ID, k, actual))
    
    # Enviamos todos los cambios en un solo mensaje separados por ';'
    if cambios:
        msg = ";".join(cambios)
        radio.send(msg)
        print(msg) # Para depurar por USB
        
    sleep(80) # Equilibrio entre latencia y saturación de radio
```

## 2. Arquitectura de Archivos P5js

El proyecto se divide estrictamente en dos capas para separar la infraestructura técnica de la experiencia creativa:

```
 ┌──────────────────────────────────────┐
 │           funciones.js               │ ──> Controla el Puerto (Web erial)
 │   (Librería Base - NO SE MODIFICA)   │     Organiza los datos en "sensors"
 └──────────────────────────────────────┘
                    │  (Actualiza datos constantemente)
                    ▼
 ┌──────────────────────────────────────┐
 │             sketch.js                │ ──> Experimentación del alumno
 │    (Lienzo Creativo - EXPERIMENTAL)  │     Crea el sonido, gráficos y asigna 
 └──────────────────────────────────────┘     sensores 
```

### El motor de comunicación (`funciones.js`)

Este archivo actúa como una librería cerrada. Su función principal es escuchar el puerto serie a una velocidad de **115200 baudios**, acumular los fragmentos de texto en un buffer para evitar datos cortados y procesar las lecturas. Ver los comentarios para mas detalles :

```javascript
// Algunas funciones reutilizables, y quizás algun setup de microbit
// https://projects-bay-iota.vercel.app/



// en general la función map "mapea" linealmente un valor dentro de un rango
// a otro rango.
// En música necesitamos muchas veces convertir en una escala logarítmica
// para manejar parámetros como la intensidad del sonido o la afinación
function mapLog(vin, minIn, maxIn, minOut, maxOut) {
  // normaliza vin a [0,1]
  let t = (vin - minIn) / (maxIn - minIn);
  t = Math.max(0, Math.min(1, t));
  // evita log(0)
  const eps = 1e-12;
  // interpola en espacio logarítmico
  let logMin = Math.log(minOut + eps);
  let logMax = Math.log(maxOut + eps);
  return Math.exp(logMin + (logMax - logMin) * t);
}


// estructura de datos para valores de los sensores
// aloja hasta dos tarjetas microbit m1 y m2
let sensors = { m1: // microbit 1
               {ba:0,bb:0,  // botones 
                lg:0,p0:0,p1:0,p2:0, // touch
                ax:0,ay:0,az:0},  //acelerometro

                m2: // microbit 2
               {ba:0,bb:0,  // botones 
                lg:0,p0:0,p1:0,p2:0, // touch
                ax:0,ay:0,az:0},  //acelerometro
              }
// estructura de datos para valores de control
// los valores de los sensores se taducirán a valores de control              
let control = { vol: 0.5 };




/////////////////////////////////////////////////
// Interfaz Microbit: un botón que conecta con la microbit
//////////////////////////////////////////////

let btn = 0;
function setupControl(){
  btn = createButton('🔌 CONECTAR MICROBIT');
  btn.position(20, 20);
  btn.mousePressed(initSerial);
}

async function initSerial() {
  try {
    // 1. Obtenemos los puertos que ya tienen permiso concedido
    const ports = await navigator.serial.getPorts();
    
    if (ports.length > 0) {
      // Si hay puertos disponibles, tomamos el primero
      port = ports[0];
      console.log("Reconectado automáticamente al puerto existente.");
    } else {
      // 2. Si no hay puertos previos, lanzamos el selector manual
      console.log("No hay puertos previos. Requiriendo selección del usuario...");
      port = await navigator.serial.requestPort();
    }

    // 3. Abrimos el puerto (independientemente de cómo lo hayamos obtenido)
    await port.open({ baudRate: 115200 });
    btn.hide()
    // https://gemini.google.com/share/4163b3840ed4
    // quizas ocultar boton si ya tiene puerto abierto
    
    const decoder = new TextDecoderStream();
    port.readable.pipeTo(decoder.writable);
    reader = decoder.readable.getReader();
    
    leerDato(); 
  } catch (err) {
    console.error("Error Serial:", err);
  }
}

/////////////////
// Lectura de datos
// El protocolo de datos que hemos definido manda lineas de la forma
// m1:ax:-112;m1:ay:1012;m1:az:-344;m1:ba:1 
// donde m1 se refiere a la microbit 1, ax,ay,az son los indicadores de acelerómetro
// ba,b1 son las etiquetas de los botones a y b. Finalmente se manda el valor
//////////////

// VARIABLE acumulador de texto para poder dividir bien las líneas
let recibidoBuffer = "";

async function leerDato() {
  try {
    const { value, done } = await reader.read();
    if (done) return; 

    if (value) {
      // 1. Añadimos lo nuevo al buffer acumulado
      recibidoBuffer += value;

      // 2. Buscamos si hay saltos de línea en el buffer
      let lineas = recibidoBuffer.split("\n");

      // 3. El último elemento de 'lineas' podría estar incompleto.
      // Lo sacamos del array y lo volvemos a poner en el buffer para la próxima vez.
      recibidoBuffer = lineas.pop();

      // 4. Procesamos solo las líneas que sí estaban completas
      for (let l of lineas) {
        let limpia = l.trim();
        if (limpia !== "") {
          processLine(limpia);
        }
      }
    }
    setTimeout(leerDato, 1); 
  } catch (err) {
    console.error("Error leyendo:", err);
  }
}

// Módulo Tone de salida para control de volumen
// al modulo SALIDA conectaremos los elementos que queramos que suenen
const SALIDA = new Tone.Gain(0.8).toDestination();


function processLine(line) {
  // descomentar esta linea para ver los mensajes en la consola  
  console.log("linea:", line); 

  if (!line.includes(':')) return;
  
  line.split(";").forEach(function(mesajeDeCambio){
    //console.log(s)
     const [microbit,key, valStr] = mesajeDeCambio.split(':');
    // actualiza valor leido de los sensores
      sensors[microbit][key] = parseInt(valStr);
  })
      
  
  // Conversión de Sensores a Controles
  // Hay dos buenos sitios para convertir valores de sensores a controles
  // Aquí es buen sitio y también el loop del programa en la función draw

  // Control de Volumen con Pines Touch
  // en este ejemplo usamos los sensores de tacto p0 y p1 para subir y bajar el volumen
  // y lo situamos aquí ya que será siempre necesario
  if (sensors.m1.p0 === 1) {
    control.vol = min(control.vol + 0.05, 1);
    SALIDA.gain.rampTo(control.vol, 0.05); // Microbit-> Volumen Cambio Suave
  }
  if (sensors.m1.p1 === 1) {
    control.vol = max(control.vol - 0.05, 0);
    SALIDA.gain.rampTo(control.vol, 0.05); // Microbit-> Volumen Cambio Suave
  }

}

```


> **Ventaja Pedagógica:** Al delegar esta lógica a `funciones.js`, los alumnos no necesitan entender la complejidad de los flujos asíncronos (`async/await`) ni la decodificación de streams de texto para poder usar la micro:bit.

## 3. El motor de sonido: Tone.js

Para una mayor versatilidad y capacidad creativa musical, empleamos la librería Tone.js  (https://tonejs.github.io/). Para conocer sus posibilidades consultar su documentación en
https://tonejs.github.io/docs/

### 4. Ejemplo base  "Acid Techno" (`sketch.js`)

Veamos este ejemplo de sketch.js
```javascript


// Variables globales
let synth, filter, loop;

// valores de los controles para mapear
control = { vol: 0.5 , cut: 100, tempo: 100};


function setup() {
  setupControl();
  createCanvas(400, 400);
  
  // 1. Configuración de sonido Acid Techno
  filter = new Tone.Filter(200, "lowpass").connect(SALIDA);
  synth = new Tone.MonoSynth({
    oscillator: { type: "sawtooth" },
    envelope: { attack: 0.1, release: 0.4, sustain: 0.1, decay: 0.2 }
  }).connect(filter);

  // 2. Un patrón de notas (Bassline)
  const pattern = ["C2", "C2", "C3", "Eb2", "G2", "F2"];
  let i = 0;

  Tone.Transport.scheduleRepeat((time) => {
    let note = pattern[i % pattern.length];
    synth.triggerAttackRelease(note, "16n", time);
    i++;
  }, "16n");

  Tone.Transport.bpm.value = 125; // Tempo Techno
}

function draw() {
  background(0);
  if (Tone.Transport.state === "started") {
    // Simulamos control: para probar inicialmente usamos ratón
    
    // loop Draw (animación) de SONIDO: Control del sonido en tiempo real
    
    // frecuencia de corte del filtro cut
    // control.cut = mapLog(mouseX, 0, width, 200, 3000); // Ejemplo con ratón
    control.cut = mapLog(sensors.m1.ay, -1000, 1000, 200, 3000);
    filter.frequency.rampTo(control.cut, 0.05);    
    
    
    // Tempo
    control.tempo = map(sensors.m1.ax,-1000, 1000, 80, 200)    
    Tone.Transport.bpm.value = control.tempo; // Tempo    
    //Tone.Transport.bpm.value = map(mouseY,0, height, 80, 200); // Ejemplo con ratón
    
    
    // Recuerda que el volumen ya se controla en processLine
    
    // loop Draw (animación) VISUAL
    // en este caso algo muy muy sencillo
    
    stroke(0, 255, 0);
    noFill();
    ellipse(width/2, height/2, control.cut/10);
    
    
    //visualizando acelerómetro
    cx=map(sensors.m1.ax,-1000, 1000, 0, 400)
    ellipse(cx,300,10,10)
    cy=map(sensors.m1.ay,-1000, 1000, 0, 400)
    ellipse(cy,330,10,10)
    cz=map(sensors.m1.az,-1000, 1000, 0, 400)
    ellipse(cz,360,10,10)
    
    // visualizando volumen
    ellipse(380,map(control.vol,0,1,400,0),8,8)
    //ellipse(380,map(control.vol,0,1,400,0),8,8)
    
    
    
  } else // si el sonido no está activo
  
  {
    fill(255);
    textAlign(CENTER);
    text("Haz CLIC para activar el SONIDO", width/2, height/2);
  }
}

// ACTIVA SONIDO CON RATON
function mousePressed() {
  // Iniciar audio y el reloj de transporte
  Tone.start();
  if (Tone.Transport.state === "started") {
    Tone.Transport.stop();
  } else {
    Tone.Transport.start();
  }
}
```

### Explicación del Ejemplo Base:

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

## 5. Diccionario de Datos para el Alumno

Los alumnos tienen acceso total a estas dos estructuras de datos globales para diseñar sus proyectos en `sketch.js`:

### Variables de Entrada (`sensors.m1`)
| Sensor | Variable en código | Rango Común | Ejemplo de Aplicación  |
| :--- | :--- | :--- | :--- |
| **Acelerómetro X** | `sensors.m1.ax` | -1024 a 1024 | Cambiar velocidad, balance estéreo (Pan), notas. |
| **Acelerómetro Y** | `sensors.m1.ay` | -1024 a 1024 | Modificar filtros, distorsión, efectos. |
| **Acelerómetro Z** | `sensors.m1.az` | -1024 a 1024 | Intensidad, efectos de vibrato. |
| **Botón A** | `sensors.m1.ba` | 0 (suelto) o 1 (pulsado) | Disparar un sonido, cambiar de escala. |
| **Botón B** | `sensors.m1.bb` | 0 (suelto) o 1 (pulsado) | Cambiar el tipo de onda, encender/apagar efectos. saltar al siguiente patrón de secuencia |
| **Logo táctil** | `sensors.m1.lg` | 0  | Boton adicional, por wjwmplo disparar sonidos. |
| **Pines táctiles 0, 1 y 2** | `sensors.m1.p0`, `sensors.m1.p1`, `sensors.m1.p2` | 0 (suelto) o 1 (pulsado) | Activador de efectos alternativos. |

> ℹ️ *Nota:* Los pines `p0` y `p1` están reservados de forma interna en `funciones.js` para subir y bajar el volumen maestro del sistema a través de la variable `control.vol`.

---

## 6. Manual de Laboratorio: ¿Cómo empezar a experimentar?

Para que un alumno cree su propia propuesta musical y artística, debe seguir esta plantilla base en su `sketch.js`:

1.  **Definir su instrumento en `setup()`**: Puede cambiar el tipo de oscilador (ej. `"sine"`, `"square"`, `"triangle"`) o añadir efectos como `Tone.Distortion` o `Tone.Delay`.
2.  **Leer y Mapear en `draw()`**: 
    *   Si quiere controlar algo visual o de velocidad: usar `map()`.
    *   Si quiere controlar frecuencias de notas o filtros de audio: usar `mapLog()`.
3.  **Aplicar los cambios con suavidad**: En audio digital, cambiar un parámetro de golpe causa un "click" o chasquido molesto. Se debe usar siempre el método `.rampTo(nuevoValor, tiempoDeTransicion)` de Tone.js para que el cambio de sonido sea fluido.


## 7. 🛠️ Asistencia con Inteligencia Artificial 

Este proyecto es una excelente oportunidad para trabajar junto a una IA (como Gemini, Kimi o DeepSeek). La IA no debe escribir el código por ti, sino actuar como un **asistente de programación** que te ayuda a resolver dudas, optimizar funciones o sugerir nuevas ideas musicales.

### Estrategias para obtener mejores resultados:

1. **Contexto primero:** Cuando pidas ayuda, facilita siempre el contexto técnico.
   > *Ejemplo de prompt:* "Estoy usando Tone.js con un sistema de control gestual basado en micro:bit. Mi `sketch.js` tiene un `Tone.Synth` y quiero mapear el sensor de aceleración X al parámetro `cutoff` de un filtro `Tone.Filter`. ¿Cómo implemento esto usando `rampTo` para que sea suave?"

2. **Debugging asistido:** Si algo no suena o ves errores en la consola (F12 > Console), no pidas "que lo arregle". Pide que te explique el error.
   > *Ejemplo de prompt:* "Me aparece este error en la consola: [PEGAR ERROR]. ¿Qué significa y qué parte de mi código podría estar causando el conflicto?"

3. **Exploración creativa:** Si quieres innovar, usa la IA para idear variantes del instrumento.
   > *Ejemplo de prompt:* "Tengo este código básico de sintetizador. Propón 3 configuraciones de efectos diferentes (reverb, delay, distortion) que podrían sonar bien si asigno los sensores de inclinación de la micro:bit a sus parámetros."

### Ética y Aprendizaje
* **Entiende lo que pegas:** Si la IA te proporciona un bloque de código, asegúrate de leerlo y entender qué hace cada línea. Si no lo entiendes, pregúntale: "¿Puedes explicarme esta parte del código paso a paso?".
* **Documenta tus cambios:** Cada vez que la IA te ayude a implementar una funcionalidad nueva, añade un comentario en tu `sketch.js` explicando qué hace y por qué decidiste usar esa aproximación.

## 8. Prueba la IA para generar sketch.js


### Prompt de ejemplo:
Para iniciar la conversación con la IA, puedes usar este prompt para darla el contexto:

```
A continuación vamos a trabajar en el proyecto cuyos detalles están en:
https://github.com/profetecnodigi/projects/blob/main/src/site/notes/Control%20Gestual%20Musical.md

Lee el documento del enlace y confirma que tienes todo el contexto para generar nuevos sketch.js creativos controlados por microbit. Las propuestas deben ser muy interactivas y hacer uso de los sensores descritos, teniendo en cuenta que el acelerómetro y los botones son los más accesibles Algunos sketchs pueden enfocarse en composiciones musicales interactivas con animaciones visuales. Otros sketchs pueden ser juegos, pero sin olvidar las capacidaddes de sonido de Tone.js y la completa interacción con el sonido

Completa tu contexto leyendo la documentación de Tone.js en https://tonejs.github.io/docs/

Una vez que me confirmes que tienes todo el contexto te describiré con detalle como quiero que sea la musica y animación o videojuego. No olvides ayudarme a que sea yo quien decida

```

## 9. Referencias

1. Este documento está accesible en la URL: https://github.com/profetecnodigi/projects/blob/main/src/site/notes/Control%20Gestual%20Musical.md . Puede usarse este enlace como contexto para trabajar con IA (ver prompt de inicio sugerido más arriba)
2.  Documentación de Tone.js: https://tonejs.github.io/docs/
3. Proyecto base P5js con la librería completa, para usar como punto de partida: https://editor.p5js.org/profetecno.jesus/sketches/bu1PeiO0A. Aquí encontrarás la versión más actualizada del código
4. 