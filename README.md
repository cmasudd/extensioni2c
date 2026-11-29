# Extensión I²C con PCF8574AT

Placa de expansión de entradas y salidas digitales basada en el `PCF8574AT`. El diseño expone las ocho líneas `P0`–`P7`, el bus I²C y varias conexiones auxiliares de alimentación mediante headers de paso `2,54 mm` y conectores JST-XH.

El proyecto fue creado con Autodesk EAGLE `9.6.2` y contiene tanto el esquemático como el diseño de PCB.

## Características

- Expansor de E/S I²C `PCF8574AT` en encapsulado SOIC-16.
- Ocho líneas de E/S cuasi-bidireccionales: `P0` a `P7`.
- Conector I²C de cuatro pines con `SDA`, `SCL`, `GND` y `VDD`.
- Línea de interrupción `~INT` con resistencia de pull-up.
- Resistencias de pull-up en `SDA` y `SCL`.
- Entradas de dirección `A0`, `A1` y `A2` conectadas a `GND`.
- Conexiones auxiliares para las líneas de `3V3` y `5V`.
- PCB de dos capas y dimensiones aproximadas de `51 × 42,7 mm`.

## Archivos

| Archivo | Descripción |
| --- | --- |
| `base.sch` | Esquemático del circuito en formato Autodesk EAGLE. |
| `base.brd` | Diseño y ruteo de la placa en formato Autodesk EAGLE. |
| `LICENSE` | Texto completo de la licencia CERN-OHL-S-2.0. |

## Conectores

La numeración indicada a continuación corresponde a la definida en el esquemático. Antes de conectar o fabricar la placa, comprueba también la orientación física y la serigrafía en `base.brd`.

### JP4 — Bus I²C

| Pin | Señal |
| ---: | --- |
| 1 | `SDA` |
| 2 | `SCL` |
| 3 | `GND` |
| 4 | `VDD` |

### JP3 — E/S del PCF8574AT

| Pin | Señal |
| ---: | --- |
| 1 | `P0` |
| 2 | `P1` |
| 3 | `P2` |
| 4 | `P3` |
| 5 | `P4` |
| 6 | `P5` |
| 7 | `P6` |
| 8 | `P7` |

### JP1 y JP2 — Salidas auxiliares

| Conector | Pin 1 | Pin 2 | Pin 3 |
| --- | --- | --- | --- |
| `JP1` | `GND5V` | `GND` | `P0` |
| `JP2` | `GND3V3` | `GND` | `P1` |

### Otros conectores

- `JP7`: sus cuatro pines están conectados a `GND`.
- `X1`: `3V3` y `GND`.
- `X2`: `5V` y `GND`.
- `X3`: `3V3` y `GND3V3`.
- `X4`: `5V` y `GND5V`.
- En `JP5`, los pines 1 y 4 están unidos a `GND3V3`; los pines 2 y 3 no tienen conexión funcional en el esquema.
- En `JP6`, los pines 1 y 4 están unidos a `GND5V`; los pines 2 y 3 no tienen conexión funcional en el esquema.

## Dirección I²C

Las entradas de selección `A0`, `A1` y `A2` del `PCF8574AT` están conectadas a tierra. Para la variante **A** del dispositivo, esta configuración corresponde normalmente a la dirección I²C de 7 bits `0x38`. Confirma la dirección y los límites eléctricos con la hoja de datos del componente utilizado.

## Componentes principales

| Referencia | Componente |
| --- | --- |
| `U1` | `PCF8574AT`, SOIC-16 |
| `10KSCL` | Pull-up de `SCL` |
| `10KSDA` | Pull-up de `SDA` |
| `10KSCL1` | Pull-up de `~INT` |
| `C1`, `C2` | Capacitores auxiliares/de desacoplo |
| `JP1`–`JP7` | Headers de paso `2,54 mm` |
| `X1`–`X4` | Conectores JST-XH de dos pines |

## Uso del diseño

1. Abre `base.sch` y `base.brd` con Autodesk EAGLE 9.6.2 o una versión compatible de Autodesk Fusion Electronics.
2. Ejecuta las comprobaciones ERC y DRC con las reglas de fabricación de tu proveedor.
3. Revisa y completa los valores de todos los componentes.
4. Verifica encapsulados, orientación, separación, tensión de alimentación y pinout físico.
5. Genera los Gerbers, archivos de perforado y documentación de ensamblaje necesarios para tu fabricante.

## Estado y advertencias

Este repositorio contiene los archivos fuente de diseño, pero no incluye Gerbers, lista de materiales, archivos pick-and-place ni resultados documentados de ERC/DRC.

Los valores de `C1`, `C2` y de las tres resistencias aparecen vacíos en el diseño. Aunque los nombres de las resistencias sugieren `10 kΩ`, ese valor debe verificarse y cargarse explícitamente antes de fabricar o ensamblar la placa. El diseño se entrega sin garantía; valida siempre el circuito para tu aplicación y consulta la hoja de datos oficial del `PCF8574AT`.

## Autor

**Carlos Roman Alejandro Rebolledo**

Copyright © 2026 Carlos Roman Alejandro Rebolledo.


## Licenciamiento propuesto — en revisión

El esquema descrito en
[`LICENCIAMIENTO_PROPUESTO.md`](LICENCIAMIENTO_PROPUESTO.md) es una **propuesta
en revisión**. Todavía no constituye una política institucional aprobada ni una
concesión definitiva de licencia. Debe ser validado por las unidades jurídica
y de transferencia tecnológica de la Universidad del Desarrollo antes de su
adopción.

El archivo [`LICENSE`](LICENSE) existente (CERN-OHL-S-2.0) no se modifica y sigue
vigente mientras la revisión no concluya.

Mientras esa revisión no termine, no debe asumirse que los logos, marcas,
código, documentación o datos de este repositorio pueden reutilizarse bajo las
licencias propuestas.

**Aviso de uso:** los diseños, prototipos, software y firmware de este proyecto
se proporcionan tal como están y sin garantía, conforme a la licencia
aplicable. Su publicación no constituye certificación de seguridad,
rendimiento ni idoneidad para un uso particular. Quien fabrique, modifique,
integre u opere estos materiales fuera de una actividad expresamente
supervisada por C+/UDD debe realizar su propia evaluación técnica, de
seguridad y regulatoria. Este aviso no agrega restricciones a los derechos
concedidos por la licencia abierta.
