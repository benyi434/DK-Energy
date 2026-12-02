# Fichas Técnicas de Componentes

## 1. Panel Solar
- **Modelo:** Panel 5V 2W (estimado)
- **Voltaje de salida:** ~5V (variará según la luz)
- **Corriente:** ~0.4A máximo

## 2. Diodo Schottky (1N5822)
- **Voltaje inverso:** 40V
- **Corriente continua:** 3A
- **Caída típica:** 0.3V a 1A

## 3. Controlador TP4056
- **Tipo:** Carga lineal de Li-ion monocel
- **Corriente de carga:** 1A (configurable)
- **Voltaje de carga:** 4.2V ±0.05V
- **Protección:** Sobre-corriente, sobre-temp, inversión

## 4. Batería 18650
- **Voltaje:** 3.7V (mínimo 3.0V, máximo 4.2V)
- **Capacidad:** 1600mAh (estimado)
- **Material:** Li-ion

## 5. MT3608 - Boost Converter
- **Entrada:** 2V a 24V
- **Salida:** 5.0V (2A configurable)
- **Eficiencia:** Hasta 93%

## 6. Microcontrolador PIC16F887
- **Pines:** 40
- **Voltaje:** 2.0V a 5.5V
- **Memoria:** 8KB Flash
- **Funciones:** ADC 8 canales, PWM, SPI/I2C

## 7. Display LCD 16x2
- **Tipo:** HD44780 compatible
- **Dimensiones:** 16 caracteres x 2 líneas

## 8. Puerto C de detección
- **Pines:** RC0-RC3
- **Función:** Detectar enchufe exterior
