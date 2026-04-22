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
    
    # Acelerómetro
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
        
    sleep(valorPausa) # la pausa se realiza aqui realmente

```

## Recepción en el navegador Chrome de los mensajes

## Recepción en [[Strudel\|Strudel]]