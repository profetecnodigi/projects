---
{"dg-publish":true,"permalink":"/ia/strudel-ejemplo-01/","dg-note-properties":{}}
---


Ejemplo con análisis

```
note("[c eb g <f bb>](3,8,<0 1>)".sub(12))
.s("<sawtooth>/64")
.lpf(sine.range(300,2000).slow(16))
.lpa(0.005)
.lpd(perlin.range(.02,.2))
.lps(perlin.range(0,.5).slow(3))
.lpq(sine.range(2,10).slow(32))
.release(.5)
.lpenv(perlin.range(1,8).slow(2))
.ftype('24db')
.room(1)
.juxBy(.5,rev)
.sometimes(add(note(12)))
.stack(s("bd*2").bank('RolandTR909'))
.gain(.5).fast(2)
```


Este es un ejemplo excelente de una línea de bajo de estilo **Acid Techno** o **IDM**. Lo que hace que este código sea especial es que no solo define notas, sino que define cómo el "sintetizador" (el filtro, específicamente) evoluciona de forma orgánica y casi impredecible.

Aquí tienes el desglose paso a paso:

---

### 1. La Melodía y el Ritmo

`note("[c eb g <f bb>](3,8,<0 1>)".sub(12))`

- **`[c eb g <f bb>]`**: Define las notas (Do, Mib, Sol y una alternancia entre Fa y Sib).
    
- **`(3,8,<0 1>)`**: Es un **ritmo euclidiano**. Intenta distribuir 3 golpes en 8 espacios de forma equitativa. El `<0 1>` hace que el patrón "rote" o se desplace un lugar cada ciclo, evitando que sea aburrido.
    
- **`.sub(12)`**: Resta 12 semitonos. Básicamente, baja la melodía una octava para que suene como un bajo profundo.
    

### 2. El Oscilador (Sonido Base)

`.s("<sawtooth>/64")`

- Usa una onda de **diente de sierra** (`sawtooth`), que es rica en armónicos (el sonido clásico "zumbante" del techno).
    
- **`/64`**: Estira la forma de onda para que sea muy larga, lo que a veces ayuda a que el motor de audio trate el oscilador de forma más continua en lugar de disparar un "sample" corto.
    

### 3. El Filtro Dinámico (El "Alma" del Sonido)

Aquí es donde ocurre la magia del movimiento:

- **`.lpf(...)`**: El **Low Pass Filter** corta las frecuencias agudas. El `sine.range(300, 2000).slow(16)` hace que el filtro se abra y cierre lentamente a lo largo de **16 ciclos**.
    
- **`.lpa`, `.lpd`, `.lps`**: Son el **Ataque, Decaimiento y Sostenido** del filtro.
    
    - El ataque es instantáneo (`0.005`).
        
    - El decaimiento y el sostenido usan **`perlin`**, lo que significa que cada nota tiene una "articulación" ligeramente diferente, como si un humano estuviera moviendo las perillas al azar pero suavemente.
        
- **`.lpq(...)`**: Controla la **Resonancia** (ese sonido "chirriante"). Se mueve lentamente entre 2 y 10.
    
- **`.lpenv(...)`**: Es la "envoltura" del filtro. Controla cuánta fuerza tiene el movimiento del filtro sobre cada nota.
    

### 4. Personalidad y Espacio

- **`.ftype('24db')`**: Define la pendiente del filtro. Una de 24dB es más agresiva y "cremosa", típica de sintetizadores clásicos como el Moog o el TB-303.
    
- **`.room(1)`**: Envía el sonido a una reverberación masiva. `1` es el máximo, creando una sensación de catedral o almacén vacío.
    
- **`.juxBy(.5, rev)`**: (Juxtapose) Abre el campo estéreo. En un oído suena la secuencia normal y en el otro suena invertida (`rev`), creando un efecto de anchura espacial increíble.
    
- **`.sometimes(add(note(12)))`**: Añade una pizca de caos. Aleatoriamente, algunas notas saltarán una octava hacia arriba.
    

### 5. La Capa de Percusión y Control Final

- **`.stack(s("bd*2").bank('RolandTR909'))`**: Encima de todo el bajo, añade un bombo (`bd`) que golpea dos veces por ciclo usando los sonidos de la mítica caja de ritmos **909**.
    
- **`.gain(.5)`**: Baja el volumen general al 50% para evitar que el sonido distorsione (clipping).
    
- **`.fast(2)`**: Al final de todo, duplica la velocidad de toda la estructura.
    

---

### Resumen del flujo de señal

1. **Generas una idea rítmica** euclidiana.
    
2. **La procesas** como si tuvieras un sintetizador analógico con filtros que se mueven solos mediante osciladores de baja frecuencia (LFOs).
    
3. **La expandes** en el espacio estéreo y le añades ambiente.
    
4. **Le pones un ritmo** base y aceleras todo el conjunto.
    

Es un código muy robusto porque delega gran parte de la "expresividad" al ruido Perlin y a los senos lentos, lo que hace que la partitura **nunca suene exactamente igual** en dos momentos distintos.
