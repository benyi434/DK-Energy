# DK Energy - Powerbank Solar 18650

Proyecto Integrador 7mo Año Electrónica  
IPET 250 Dr. Juan Bialet MassE  
**Benjamin Rincon - Leandro Merense**

---

## Descripción

El **DK Energy** es un powerbank solar inteligente diseñado para cargar dispositivos móviles usando energía solar. El sistema consta de:

- **Panel solar** (5V ~2W) para recoger energía
- **Diodo Schottky** (1N5822) para evitar descarga nocturna
- **Controlador TP4056** para carga segura de batería 18650
- **Batería 18650** (3.7V, 1600mAh)
- **Convertidor MT3608** para subir el voltaje a 5.0V
- **Microcontrolador PIC16F887** para monitoreo y control
- **Display LCD 16x2** para mostrar el estado
- **Puerto USB-A** para cargar dispositivos

---

## Arquitectura del Sistema

```
Panel Solar 5V
    |
    |--> Diodo Schottky 1N5822 (protección)
    |
    v
TP4056 Charger
    |
    v
Batería 18650 (3.7V, 1600mAh)
    |
    v
MT3608 Boost (3.7V -> 5.0V)
    |
    v
USB-A (carga móvil)
```

---

## Componentes

| Componente | Modelo | Función |
|------------|--------|---------|
| Panel Solar | 5V 2W | Fuente de energía |
| Diodo Schottky | 1N5822 | Protección de polarización |
| Cargador | TP4056 | Carga de Li-ion |
| Batería | 18650 1600mAh | Almacenamiento |
| Boost Converter | MT3608 | Paso de 3.7V a 5V |
| Microcontrolador | PIC16F887 | Control y monitoreo |
| Display | LCD 16x2 | Visualización |
| Puerto | USB-A | Carga de dispositivos |

---

## Herramientas de Diseño

- **KiCad** para esquemático y PCB
- **Proteus** para simulación
- **PICKit** para programación

---

## Estructura de Carpetas

```
DK-Energy/
├── esquematico/
│   └── KiCad/
│       ├── DK_Energy.kicad_sch     # Esquemático
│       ├── DK_Energy.kicad_pcb     # PCB
│       └── DK_Energy.kicad_pro     # Proyecto KiCad
├── pcb/
│   └── gerber/                     # Salidas de fabricación
├── docs/
│   ├── manual/                     # Manual de usuario
│   └── componentes/                # Fichas técnicas
├── fabricacion/
│   └── gerber/                     # Salidas de fabricación
├── firmware/
│   └── proteus/                    # Firmware para PIC
├── simulacion/
│   ├── kicad/                      # Simulación en KiCad
│   └── proteus/                    # Simulación en Proteus
├── imagenes/                       # Imágenes del proyecto
├── scripts/                        # Scripts de automatización
├── Datsheets/                      # Datos técnicos
└── LICENSE
```

---

## Referencias

Los siguientes repositorios fueron estudiados como referencia:

1. **adityabalul/Solar-Mobile-Charging-Using-Embedded-System** - Carga solar con Arduino Nano
2. **thombo45/Basic-Solar-Phone-Charger** - Cargador solar básico
3. **curiouselectric/Solar_Charger** - KiCad PCB para carga solar
4. **Srinivasa-3-Ramanujan/solar-liion-charger-pcb** - PCB KiCad para Li-ion
5. **kelvinzigah/18650-Cell-Charger** - Cargador 18650 en KiCad
6. **MB-Shihab-Aaqil-Ahamed/Simple-Solar-Battery-Charger** - Cargador solar simple

---

## Licencia

Copyright (c) 2026 Benjamin Rincon - Leandro Merense  
Este proyecto es for intracurricular. No se permite su uso comercial sin autorización.
