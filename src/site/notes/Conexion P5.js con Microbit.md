---
{"dg-publish":true,"permalink":"/conexion-p5-js-con-microbit/","dg-note-properties":{}}
---

Primera conexion exitosa de microbit  https://editor.p5js.org/ (profetecno)

AHora tenemos una versión mas actualizada [[Nueva version 20 Mayo\|Nueva version 20 Mayo]]

La microbit tiene el codigo python de prueba que envia sensores botones y touch
[[Investigacion y Pruebas/Reto 01 Serial#Manejo del puerto serie a partir de microbit conectado al ordenador\|Reto 01 Serial#Manejo del puerto serie a partir de microbit conectado al ordenador]]

```javascript
let synth, filter, loop;
let vol = 0.5; 
let port, reader;
let sensors = { BTN_A: 0, BTN_B: 0, tlogo: 0 };

// VARIABLE CRÍTICA: El acumulador de texto
let recibidoBuffer = "";

function setup() {
  createCanvas(windowWidth, windowHeight);

  // Sonido Techno Acid
  filter = new Tone.Filter(1000, "lowpass").toDestination();
  synth = new Tone.MonoSynth({
    oscillator: { type: "sawtooth" },
    envelope: { attack: 0.02, release: 0.2 }
  }).connect(filter);

  loop = new Tone.Loop(time => {
    synth.triggerAttackRelease("C2", "16n", time);
  }, "8n").start(0);

  Tone.Transport.bpm.value = 125;

  let btn = createButton('🔌 CONECTAR MICRO:BIT');
  btn.position(20, 20);
  btn.mousePressed(initSerial);
}

function draw() {
  background(20, 20, 35);
  
  // Actualizar volumen
  let db = map(vol, 0, 1, -40, 0);
  Tone.Destination.volume.rampTo(db, 0.1);

  // Interfaz visual
  dibujarBoton("BTN_A", sensors.BTN_A, 30, 100);
  dibujarBoton("BTN_B", sensors.BTN_B, 120, 100);
  dibujarBoton("LOGO", sensors.tlogo, 210, 100);
  
  // Barra de volumen
  fill(255); textAlign(CENTER); text("VOLUMEN", width/2, height/2 - 40);
  stroke(255); noFill(); rect(width/2 - 100, height/2 - 20, 200, 40);
  noStroke(); fill(0, 200, 255); rect(width/2 - 100, height/2 - 20, vol * 200, 40);
  fill(255); text(floor(vol * 100) + "%", width/2, height/2 + 70);
}

function dibujarBoton(nombre, estado, x, y) {
  fill(estado ? "#00FF00" : "#444444");
  rect(x, y, 80, 35, 5);
  fill(255); textAlign(CENTER); textSize(14);
  text(nombre, x + 40, y + 22);
}

// ==================== SERIAL CON BUFFER (LÍNEAS COMPLETAS) ====================

async function initSerial() {
  try {
    port = await navigator.serial.requestPort();
    await port.open({ baudRate: 115200 });
    
    const decoder = new TextDecoderStream();
    port.readable.pipeTo(decoder.writable);
    reader = decoder.readable.getReader();
    
    leerDato(); 
  } catch (err) {
    console.error("Error Serial:", err);
  }
}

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

function processLine(line) {
  // Ahora "line" siempre vendrá entera: Ej "tlogo:1"
  console.log("linea:", line); 

  if (!line.includes(':')) return;

  const [key, valStr] = line.split(':');
  const keyClean = key.trim();
  const value = parseInt(valStr.trim());

  if (isNaN(value)) return;

  // Actualizar estados
  if (keyClean === 'BTN_A') sensors.BTN_A = value;
  if (keyClean === 'BTN_B') sensors.BTN_B = value;
  if (keyClean === 'tlogo') sensors.tlogo = value;
  console.log(sensors)

  // Control de Volumen con Pines Touch
  if (keyClean === 'tpin0' && value === 1) {
    vol = min(vol + 0.05, 1);
  }
  if (keyClean === 'tpin1' && value === 1) {
    vol = max(vol - 0.05, 0);
  }
}

function mousePressed() {
  if (Tone.context.state !== 'running') {
    Tone.start();
    Tone.Transport.start();
  }
}
```
Captura mostrando funcionamiento
![](https://i.imgur.com/YZrudFz.png)

### Lo  próximo

1. Limitar envió de muchos valores a la frecuencia de refresco de la pantalla que será nuestro control rate Kr
2. Minimizar envíos: solo los que hayan cambiado durante el Kr mandando el último valor
3. Enviar estado de no pulsación (por tanto)
4. Dibujar caja que pueda estar en una esquina mostrando el estado de los sensores