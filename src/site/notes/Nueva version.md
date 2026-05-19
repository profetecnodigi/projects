---
{"dg-publish":true,"permalink":"/nueva-version/","dg-note-properties":{}}
---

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

https://gemini.google.com/app/1155019f5d0f9f74
```javascript
function processLine(line) {
  // Ejemplo de línea: "mb01:ax:450;mb01:ba:1"
  console.log("Datos recibidos:", line);

  let mensajes = line.split(';'); // Separamos si hay varios cambios a la vez

  for (let m of mensajes) {
    let partes = m.split(':');
    if (partes.length < 3) continue;

    let id = partes[0];      // "mb01"
    let sensor = partes[1];  // "ax"
    let valor = parseInt(partes[2]);

    // Lógica musical rápida
    if (id === "mb01") {
      if (sensor === "ax") {
        // Controlar frecuencia con acelerómetro X
        let freq = map(valor, -1024, 1024, 100, 4000);
        filter.frequency.rampTo(freq, 0.1);
      }
      if (sensor === "p0" && valor === 1) {
        // Subir volumen con Pin 0
        vol = min(vol + 0.1, 1);
      }
    }
  }
}

```