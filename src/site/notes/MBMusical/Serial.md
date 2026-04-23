---
{"dg-publish":true,"permalink":"/mb-musical/serial/","dg-note-properties":{}}
---

## Manejo del puerto serie a partir de microbit conectado al ordenador
```python
from microbit import *
accX=accelerometer.get_x()
accY=accelerometer.get_y()
accZ=accelerometer.get_z()

pausaBoton = 250
pausaAccel = 20
valorPausa = 0

def ajustaPausaMinima(min):
    global valorPausa
    valorPausa = max(valorPausa,min)
    # valorar eliminar esto y dejar pausa siempre tras mensajes
    # o mejorar para sincronizar con otras tarjetas 

def msg(sensor,valor):
    #print(f"{sensor}:{valor}")
    print("{}:{}".format(sensor, valor))
    # Ajusta pequeña pausa para evitar enviar 1000 mensajes por segundo
    ajustaPausaMinima(40)
    #sleep(50)


while True:
    valorPausa=0

    # Botones
    if button_a.is_pressed():
        msg("BTN_A",1)
        ajustaPausaMinima(pausaBoton)
    if button_b.is_pressed():
        msg("BTN_B",1)
        ajustaPausaMinima(pausaBoton)

    # Touch
    if pin_logo.is_touched():
        msg("tlogo",1)
        ajustaPausaMinima(pausaBoton)
    if pin0.is_touched():
        msg("tpin0",1)
        ajustaPausaMinima(pausaBoton)
    if pin1.is_touched():
        msg("tpin1",1)
        ajustaPausaMinima(pausaBoton)
    if pin2.is_touched():
        msg("tpin2",1)
        ajustaPausaMinima(pausaBoton)
"""    
    # Acelerómetro # de momento lo comentamos para iniciar fácil
    taccX=accelerometer.get_x()
    if (taccX!= accX):
        accX= taccX
        msg("accX",accX)
        # no necesitamos pausa ya que va implicita en funcion msg

    taccY=accelerometer.get_y()
    if (taccY!= accY):
        accY= taccY
        msg("accY",accY)

    taccZ=accelerometer.get_z()
    if (taccZ!= accZ):
        accZ= taccZ
        msg("accZ",accZ)
"""        
    sleep(valorPausa) # la pausa se realiza aqui realmente

```

## Recepción en el navegador Chrome de los mensajes


Este el el código que comprueba la llegada de los mensajes al navegador chrome o Chromium

De momento probamos abriendo la consola del desarrollador con **f12** y seleccionando la **consola**.

> [!Important]
> Chrome , por seguridad, no deja pegar directamente en la consola, por lo que hay que escribir antes "allow pasting" y después ya podrémos pegar el codigo.

se verá algo así :
![](https://i.imgur.com/IzqYuj3.png)

Este es el código a pegar en la consola del desarrollador

```javascript
// --- ESTADO GLOBAL ---
let port = null;
let reader = null;
let isConnected = false;
window.mb = { btnA: 0 };

// --- CREACIÓN DE INTERFAZ (Botones) ---
const connectBtn = document.createElement("button");
connectBtn.innerText = "🔌 Conectar micro:bit";
connectBtn.style.cssText = "position:fixed; top:10px; right:10px; z-index:9999; padding:15px; font-size:16px; background:#e64980; color:white; border:none; border-radius:8px; cursor:pointer;";
document.body.appendChild(connectBtn);

const disconnectBtn = document.createElement("button");
disconnectBtn.innerText = "❌ Desconectar";
disconnectBtn.style.cssText = "position:fixed; top:70px; right:10px; z-index:9999; padding:15px; font-size:16px; background:#868e96; color:white; border:none; border-radius:8px; cursor:pointer; display:none;";
document.body.appendChild(disconnectBtn);

// --- LÓGICA DE LECTURA ---
async function readLoop() {
  const decoder = new TextDecoderStream();
  const readableStreamClosed = port.readable.pipeTo(decoder.writable);
  reader = decoder.readable.getReader();

  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      if (value) {
        // 1. IMPRIMIR TODO EN BRUTO ANTES DE PARSEAR
        const lines = value.trim().split('\n');
        for (let i = 0; i < lines.length; i++) {
            console.log(`[SERIAL RAW] -> "${lines[i]}"`);
        }

        // 2. PARSEAR Y ACTUALIZAR VARIABLES
        lines.forEach(line => {
          const [id, val] = line.split(':');
          if (id && val !== undefined) {
            window.mb[id] = parseFloat(val);
            
            // 3. DETECTAR EL EVENTO
            if (id === 'BTN_A' && parseFloat(val) === 1) {
              console.log("%c⚡ ¡BOTÓN A PULSADO EN LA MICROBIT!", "color: #ffd43b; font-weight: bold; font-size: 14px;");
            }
          }
        });
      }
    }
  } catch (error) {
    console.error("Error leyendo el puerto:", error);
  } finally {
    reader.releaseLock();
  }
}

// --- CONEXIÓN ---
connectBtn.onclick = async () => {
  if (isConnected) {
    console.warn("⚠️ Ya hay una conexión abierta.");
    return;
  }
  try {
    port = await navigator.serial.requestPort();
    await port.open({ baudRate: 115200 });
    isConnected = true;
    
    console.log("%c🔥 ¡micro:bit conectada por USB!", "color: #51cf66; font-weight: bold; font-size: 14px;");
    connectBtn.style.display = "none";
    disconnectBtn.style.display = "block";
    
    await readLoop(); // Iniciamos la escucha
  } catch (err) {
    console.error("❌ Error al conectar:", err);
  }
};

// --- DESCONEXIÓN SEGURA ---
disconnectBtn.onclick = async () => {
  if (!isConnected) return;
  
  try {
    if (reader) {
      await reader.cancel(); // Esto rompe el bucle readLoop
    }
    if (port) {
      await port.close();
    }
  } catch (err) {
    console.error("Error al cerrar:", err);
  }

  isConnected = false;
  port = null;
  reader = null;
  
  console.log("%c🔌 micro:bit desconectada correctamente.", "color: #868e96; font-weight: bold;");
  disconnectBtn.style.display = "none";
  connectBtn.style.display = "block";
};
```
Verás los mensajes al pulsar/tocar pulsadores y sensores. 
> [!important]
> Para que funcione al tocar los pines 0 , 1 y 2 es necesario tocar, con la otra mano el GND



> [!warning]
> En algunos versiones de chrome es necesario dar permisos para acceder al puerto escribiendo en la terminal `sudo chmod a+rw /dev/ttyA*`
> 

## Recepción en [[Strudel\|Strudel]]