# Manual de Uso - DK Energy Powerbank Solar 18650

## Índice

1. Introducción
2. Componentes
3. Instalación
4. Funcionamiento
5. Mantenimiento
6. Seguridad

---

## 1. Introducción

El **DK Energy** es un powerbank solar inteligente diseñado para proporcionar energía de respaldo a dispositivos móviles. Utiliza energía solar para cargar una batería de litio (18650) y luego la entrega a través de un puerto USB-A.

---

## 2. Componentes

### Panel Solar
- Voltaje de salida: 5V aprox.
- Potencia: 2W
- Se conecta al diodo Schottky

### Cargador TP4056
- Controla la carga de la batería 18650
- Voltaje de carga: 4.2V
- Corriente de carga: 1A

### Batería 18650
- Voltaje: 3.7V
- Capacidad: 1600mAh
- Tecnología: Litio-Ion

### Boost Converter MT3608
- Convierte 3.7V a 5.0V
- Potencia de salida: 2A

### Microcontrolador PIC16F887
- Control de carga
- Monitoreo de batería
- Control del display

### Display LCD 16x2
- Muestra el estado de la batería
- Mensajes de estado

---

## 3. Instalación

### En el interior del case
1. Instalar el panel solar en la parte superior
2. Colocar la placa de control en el centro
3. Conectar la batería 18650
4. Conectar el boost converter
5. Conectar el display LCD

### Circuitos
1. Panel solar -> Diodo Schottky -> TP4056
2. TP4056 -> Batería 18650
3. Batería -> MT3608 -> USB-A
4. TP4056 -> MT3608 (para carga de batería)

---

## 4. Funcionamiento

### Encendido
1. Conectar el panel solar
2. Presionar el botón SW
3. Ver mensajes en el display

### Modos de Operación
- **Modo Carga:** El panel carga la batería
- **Modo Descarga:** La batería carga el móvil

### Display
- "SOLAR CHARGING" cuando recibe energía
- "BATTERY OK" cuando la batería está bien
- "LOW BATTERY" cuando la batería está baja
- "USB CHARGING" cuando carga el móvil

---

## 5. Mantenimiento

### Limpieza
- Limpiar el panel solar con un paño húmedo
- No usar productos abrasivos

### Cables
- Revisar cables periódicamente
- Asegurar conexiones

---

## 6. Seguridad

### Advertencias
- No exponer al sol directo si la batería está removida
- No mezclar celdas diferentes
- No usar si causa golpes
- Mantener fuera del alcance de niños

---

## Contacto

- **Benjamin Rincon:** benji434@gmail.com
- **Leandro Merense:** leandro@example.com

---

*Manual generado: 2026-12-01*
