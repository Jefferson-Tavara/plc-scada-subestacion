# Control y supervisión SCADA de una bahía de subestación eléctrica (PLC S7-1200 + WinCC)

Sistema de control automatizado para las maniobras de energización y desenergización de una bahía de transformación, con **interbloqueos lógicos de seguridad** programados en un PLC Siemens S7-1200 y una **interfaz SCADA** desarrollada en WinCC, comunicados por PROFINET.

El objetivo del proyecto es impedir, desde la lógica del controlador, que un operador ejecute maniobras prohibidas que pondrían en riesgo al personal y a los equipos de patio.

![Interfaz SCADA del sistema](docs/capturas/05_interfaz_scada_wincc.png)

---

## El problema

En una subestación eléctrica, el orden de las maniobras no es opcional: es una condición de seguridad.

- El **seccionador (S1)** aísla mecánicamente el circuito, pero solo puede operarse **sin carga**. Maniobrarlo con corriente circulando genera un arco eléctrico.
- El **interruptor de potencia (I1)** sí puede establecer e interrumpir corriente, incluso en condiciones de cortocircuito.

De ahí se derivan dos secuencias obligatorias:

| Maniobra | Secuencia correcta | Riesgo si se invierte |
|---|---|---|
| Energizar | Cerrar S1 → luego cerrar I1 | Arco eléctrico al cerrar el seccionador bajo carga |
| Desenergizar | Abrir I1 → luego abrir S1 | Apertura del seccionador con corriente circulando |

El sistema implementa esta filosofía de *interlocking* directamente en el PLC, de modo que la protección no depende de que el operador recuerde el procedimiento.

---

## Arquitectura

| Componente | Elemento utilizado |
|---|---|
| Controlador | SIMATIC S7-1200, CPU 1214C DC/DC/DC |
| Interfaz de supervisión | SIMATIC Comfort Panel TP1500 (15") |
| Comunicación | PROFINET (PN/IE), conexión HMI nativa |
| Entorno de desarrollo | TIA Portal V17 |
| Lenguaje de control | Ladder (KOP), bloque Main [OB1] |
| Simulación | PLCSIM y WinCC Runtime |

![Configuración de dispositivos](docs/capturas/01_configuracion_dispositivos.png)

---

## Lógica de control implementada

La programación se organizó en cuatro segmentos independientes para facilitar el diagnóstico:

**Segmento 1 — Control del seccionador S1.** Enclavamiento por bobinas SET/RESET. Como condición de seguridad, se colocó un contacto **normalmente cerrado** de `I1_Cerrado` en serie con los comandos: si el interruptor de potencia está conduciendo, se bloquea cualquier transición del seccionador.

**Segmento 2 — Control del interruptor I1.** El cierre (SET) exige la activación previa del contacto normalmente abierto `S1_Cerrado`. La apertura (RESET) se programó de forma directa y prioritaria, para permitir el disparo inmediato ante una emergencia.

**Segmentos 3 y 4 — Supervisión de secuencia y señalización.** Detectan los comandos fuera de orden y activan la alarma correspondiente en el SCADA.

Las marcas de comando (`%M20.0` a `%M20.3`) se parametrizaron con las funciones **SetBit al pulsar / ResetBit al soltar**, de modo que actúen como pulsadores momentáneos y no queden enclavadas en la memoria del controlador.

![Lógica Ladder](docs/capturas/03_logica_ladder_segmentos.png)

![Interbloqueo](docs/capturas/04_logica_ladder_interbloqueo.png)

### Variables de proceso

![Tabla de variables](docs/capturas/02_tabla_variables.png)

---

## Interfaz SCADA

El diagrama unifilar sigue el código de color industrial:

- **Verde** = equipo abierto, condición segura y sin potencial
- **Rojo** = equipo cerrado, barra energizada

Los objetos gráficos del seccionador y del interruptor se vincularon por sus propiedades de apariencia a las variables de estado `S1_Cerrado` e `I1_Cerrado`, de modo que el estado del PLC se refleja en pantalla en tiempo real.

---

## Pruebas y resultados

Se validaron tres escenarios:

**1. Secuencia de energización.** Partiendo de la bahía desenergizada, se cerró S1 y luego I1. Ambos objetos conmutaron a rojo confirmando la comunicación bidireccional PLC–SCADA.

![Prueba de energización](docs/capturas/06_prueba_energizacion.png)

**2. Secuencia de desenergización.** Se abrió primero I1 (extinguiendo la corriente) y luego S1, restituyendo la bahía a condición de mantenimiento sin registrar fallas.

![Prueba de desenergización](docs/capturas/07_prueba_desenergizacion.png)

**3. Maniobras prohibidas.** Se intentó cerrar I1 sin haber cerrado S1, y abrir S1 con I1 cerrado. En ambos casos el PLC **bloqueó la instrucción** y el supervisor de secuencia activó la alarma, sin que el estado de los equipos cambiara.

El informe técnico completo, con el desarrollo detallado y las conclusiones, está en [`docs/Informe_PLC_SCADA_Subestacion.pdf`](docs/Informe_PLC_SCADA_Subestacion.pdf).

---

## Contenido del repositorio

```
├── docs/
│   ├── Informe_PLC_SCADA_Subestacion.pdf   Informe técnico completo
│   └── capturas/                            Capturas del proyecto y de las pruebas
└── proyecto/
    └── Lab7_SCADA_Subestacion.ap17          Archivo de proyecto TIA Portal V17
```

---

## Qué aprendí con este proyecto

- Traducir una filosofía de seguridad operativa (el procedimiento de maniobra de una subestación) a lógica de contactos verificable en un PLC.
- Que la protección debe vivir en el controlador y no en la interfaz: bloquear el botón en la pantalla no es un interbloqueo, porque el comando puede llegar por otra vía.
- Configurar comunicación PROFINET entre un S7-1200 y un panel HMI, y depurar el enlace de variables entre ambos.
- La diferencia práctica entre una bobina de enclavamiento (SET/RESET) y una bobina simple al diseñar mandos de maniobra.

---

## Contexto

Proyecto desarrollado individualmente para el curso de **Automatización Industrial II**, Facultad de Ingeniería Eléctrica y Electrónica, **Universidad Nacional Mayor de San Marcos** (2026-I).

**Jefferson Tavara Alegre** — Estudiante de Ingeniería Electrónica, UNMSM
[LinkedIn](https://www.linkedin.com/in/jefferson-tavara)
