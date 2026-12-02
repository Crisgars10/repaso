# Actividad 1: Preguntas tipo del primer examen (resueltas)

Respuestas a las 12 preguntas del PDF "Preguntas tipo primer examen". Las respuestas se basan en los apuntes de la asignatura y en las fotos de las placas.

> **Aviso:** donde una pieza no se distingue bien en la foto, la respuesta lleva la palabra *probable*. Revisa esas con el profesor o con la placa delante.

---

## 1. Placa 1: componentes y modelo

**Modelo:** Gigabyte **GA-780T-D3L** (la serigrafía de la foto se corta en "GA-780T-D3"). Socket **AM3+** (se lee "AM3+" y "HT3.0" junto al zócalo) con memoria **DDR3**.

| Nº | Componente | Explicación |
| --- | --- | --- |
| 1 | Ranuras **PCI** (blancas) | Bus de expansión de 32 bits para tarjetas (sonido, red...) |
| 2 | Ranura **PCI Express x1** | Para tarjetas pequeñas (red, sonido, USB) |
| 3 | Ranura **PCI Express x16** (azul) | Para la tarjeta gráfica |
| 5 | Conector **ATX 12 V de 4 pines** | Alimentación extra de 12 V para el procesador |
| 6 | Cabecera del **panel frontal** (F_PANEL) | Botones de encendido y reset, y LEDs de la caja |
| 7 | Conectores **SATA** (azules) | Discos duros y unidades ópticas SATA |
| 8 | Conector **IDE** (blanco, 40 pines) | Discos y unidades antiguas IDE/PATA |
| 9 | **Pila CMOS** (CR2032) | Mantiene la configuración de la BIOS y el reloj |
| 10 | **Puente sur** (con disipador) | Controla SATA, USB, audio, BIOS y buses lentos |
| 11 | Conector de alimentación **ATX de 24 pines** (*probable*) | La línea apunta a la zona del conector principal de la placa |
| 12 | **Puente norte** (con disipador "GIGABYTE") | Gestiona la RAM y los buses rápidos (PCIe) |
| 13 | **Socket AM3+** | Zócalo del procesador AMD, tipo PGA con palanca ZIF |
| 14 | **Zócalos de memoria DIMM DDR3** | Módulos de RAM de 240 contactos |

## 2. Placa 2: componentes y modelo

**Modelo:** no se lee en la foto (no hay serigrafía legible). Es una placa para procesadores Intel con socket **LGA 775**, con RAM DIMM de dos colores y una ranura PCI Express x16 negra.

El enunciado indica que **no se hagan el 9, el 12 y el 17**.

| Nº | Componente | Explicación |
| --- | --- | --- |
| 1 | **Socket LGA 775** | Los pines están en el socket y el procesador solo tiene contactos |
| 2 | Conector de alimentación de 4 pines (*probable* ATX 12 V) | Alimenta el procesador |
| 3 | Pequeña cabecera del borde (*probable* ventilador o altavoz interno) | No se distingue bien |
| 4 | **Zócalos de memoria DIMM** (probable DDR2) | Cuatro ranuras de RAM en dos pares de color |
| 5 | **Disipador del puente norte** | Bajo el metal está el chip que gestiona RAM y buses rápidos |
| 6 | **Pila CMOS** | Guarda la configuración de la BIOS |
| 7 | Ranura **PCI Express x1** (*probable*) | Más corta que las PCI |
| 8 | **Puente sur** (chip sin disipador) | Controla periféricos, USB, SATA y buses lentos |
| 10 | Conector **ATX de 24 pines** | Alimentación principal de la placa |
| 11 | Ranura **PCI Express x16** (negra) | Tarjeta gráfica |
| 13 | Ranura **PCI** (blanca) | Tarjetas de expansión de 32 bits |
| 14 | Conector de alimentación de 4 pines (*probable* tipo Molex o ventilador) | Alimenta un dispositivo auxiliar |
| 15 | Conector de datos **IDE** o de disquetera (*probable*) | Unidades antiguas |
| 16 | **Chip de la BIOS** (*probable*) | Guarda el programa de arranque |

---

## 3. Factor de forma, ATX y BTX

**¿Qué es el factor de forma?** Es el estándar que define el **tamaño de la placa base**, la posición de los **agujeros de anclaje** a la caja y la **disposición de conectores y componentes**.

**¿Para qué sirve?** Para que placa, caja y fuente de alimentación de distintos fabricantes sean **compatibles** entre sí.

**Croquis ATX** (305 × 244 mm; CPU y RAM arriba, a la derecha; ranuras abajo; panel de conectores a la izquierda):

```text
+-----------------------------------------+
| Panel E/S |  [ SOCKET ]   [ RAM RAM RAM ]|
| (puertos) |               [ RAM RAM     ]|
|           |  chipset            Alim. 24p|
|           |                              |
|  [PCIe x16 ========================]     |
|  [PCI  ============]                     |
|  [PCIe x1 ======]          [SATA][SATA]  |
+-----------------------------------------+
```

**Croquis BTX** (placa en espejo respecto a ATX, con el procesador hacia la parte delantera para que el aire cruce en línea recta):

```text
+-----------------------------------------+
|  [ RAM RAM ]   [ SOCKET ]     | Panel E/S|
|  [ RAM RAM ]                  | (puertos)|
|          chipset                         |
|  Alim. 24p         [PCIe x16 ==========] |
|  [SATA][SATA]      [PCI  ======]         |
+-----------------------------------------+
         flujo de aire  ->  ->  ->
```

**¿Cuál es más moderno?** **BTX** (Intel, hacia 2004). **¿Cuál es más utilizado?** **ATX** (1995), porque BTX no triunfó y se abandonó.

## 4. Identificar ATX y BTX en dos placas

- **Primera placa** (negra, socket Intel de muchos contactos, panel de conectores a la **izquierda**, RAM a la derecha): es **ATX** (formato reducido, microATX).
- **Segunda placa** (Dell, socket LGA 775, panel de conectores a la **derecha**, disposición en espejo): es **BTX** (*probable*).

**Más moderna:** BTX. **Más utilizada:** ATX.

**Por qué ese formato:**

- **ATX:** mejor disposición que sus antecesoras. La CPU y la RAM quedan lejos de las tarjetas y cerca de los ventiladores, el conector de la fuente es de una sola pieza y no se puede conectar mal, y los conectores IDE y de disquetera están más cerca (cables más cortos). Es barato y compatible con casi todo.
- **BTX:** se diseñó para **refrigerar mejor**, con un flujo de aire recto de delante hacia atrás que pasa por la CPU y el chipset. Exigía cajas y fuentes nuevas, y por eso no se impuso.

---

## 5. Paneles laterales: componentes, periféricos y tipo

### Panel 1 (cada cuadro de la foto)

| Zona | Conector | Periféricos | Tipo |
| --- | --- | --- | --- |
| Arriba 1 | **PS/2** (verde y morado) | Ratón y teclado antiguos | Entrada |
| Arriba 2 | **S/PDIF óptico** | Equipo de sonido, altavoces digitales | Salida |
| Arriba 3 | **VGA** (azul, DE-15) | Monitor analógico | Salida |
| Arriba 4 | **eSATA** (rojo) | Disco duro externo | Entrada y salida |
| Arriba 5 | **RJ-45** (Ethernet) | Cable de red, router | Entrada y salida |
| Abajo 1 | **USB 2.0** (negro) | Ratón, teclado, impresora, pendrive | Entrada, salida o mixto |
| Abajo 2 | **HDMI** | Monitor o TV (vídeo y audio) | Salida |
| Abajo 3 | **DisplayPort** | Monitor digital | Salida |
| Abajo 4 | **DVI** (blanco) | Monitor digital | Salida |
| Abajo 5 | **USB 3.0** (azul) | Discos externos, pendrives rápidos | Entrada, salida o mixto |
| Abajo 6 | **Audio** (minijack) | Altavoces y micrófono | Salida (verde, naranja, negro, gris) y entrada (rosa y azul) |

### Panel 2 (numerado en la foto)

| Nº | Conector | Periférico | Tipo |
| --- | --- | --- | --- |
| 1 | **PS/2 verde** | Ratón | Entrada |
| 2 | **PS/2 morado** | Teclado | Entrada |
| 3 | **Puerto paralelo (LPT)**, DB-25 rosa | Impresora antigua | Salida |
| 4 | **VGA** (azul) | Monitor | Salida |
| 5 | **USB** (doble) | Ratón, teclado, pendrive, impresora | Entrada, salida o mixto |
| 6 | **RJ-45** (con USB debajo) | Cable de red | Entrada y salida |
| 7 | **Audio azul** (Line In) | Equipo de música | Entrada |
| 8 | **Audio verde** (Line Out) | Altavoces o auriculares | Salida |
| 9 | **Audio rosa** | Micrófono | Entrada |

---

## 6. Dónde conectar cada periférico en las dos placas

**Panel 1 (moderno):**

| Periférico | Conector |
| --- | --- |
| Impresora | USB (o por red RJ-45 si es de red) |
| Ratón | USB o PS/2 |
| Teclado | USB o PS/2 |
| Monitor VGA | VGA |
| Impresora LPT | No hay puerto paralelo: hace falta un adaptador USB a paralelo |
| Cable LAN | RJ-45 |
| Monitor HDMI | HDMI |
| Monitor DVI | DVI |
| Altavoces | Jack verde (los envolventes, también naranja, negro y gris) |
| Micrófono | Jack rosa |
| Disco duro externo SATA | eSATA (también USB con adaptador) |
| Ratón serie | No hay puerto serie: adaptador serie a USB |

**Panel 2 (antiguo):**

| Periférico | Conector |
| --- | --- |
| Impresora | USB (5) o puerto paralelo (3) |
| Ratón | PS/2 verde (1) o USB (5) |
| Teclado | PS/2 morado (2) o USB (5) |
| Monitor VGA | VGA (4) |
| Impresora LPT | Puerto paralelo (3) |
| Cable LAN | RJ-45 (6) |
| Monitor HDMI | No hay HDMI (adaptador desde VGA) |
| Monitor DVI | No hay DVI |
| Altavoces | Jack verde (8) |
| Micrófono | Jack rosa (9) |
| Disco duro externo SATA | No hay eSATA: USB con carcasa o adaptador (5) |
| Ratón serie | No se ve puerto serie en la foto |

---

## 7. Tipos de socket y conexión del procesador

**Tipos según el número de contactos:** de 40 a 2011; a mayor potencia y menor voltaje, más contactos. Se nombran con ese número (socket 775, 1366) o con una letra (socket F, socket 7).

**Tipos según la fuerza de inserción:** **LIF** (fuerza baja) y **ZIF** (fuerza cero, con palanca deslizante).

**Tipos según la conexión:**

- **PGA** (rejilla de pines): los pines están en el procesador y entran en los agujeros del zócalo.
- **LGA** (rejilla de contactos): los pines están en el socket y el procesador solo tiene contactos. Es la que permite más velocidad.
- **BGA** (rejilla de bolas): el procesador va soldado a la placa.
- **SLOT** (Slot 1 de Intel y Slot A de AMD): ranura en forma de cartucho. Se abandonó.

**Cómo se conecta el procesador:** se levanta la palanca del socket ZIF, se alinea la marca de referencia (esquina con triángulo) del procesador con la del zócalo, se deja caer sin forzar, se baja la palanca para fijarlo y después se coloca pasta térmica y el disipador con el ventilador. En un socket LGA, además, se baja la placa metálica de sujeción.

## 8. Puente norte y puente sur

| | **Puente norte** | **Puente sur** |
| --- | --- | --- |
| Situación | Arriba, cerca del procesador | Abajo, cerca de las ranuras de expansión |
| Se conecta a | Procesador (bus FSB), memoria RAM, buses rápidos (AGP, PCI Express) y puente sur | Puente norte, BIOS, USB, SATA/IDE, audio, Ethernet, buses PCI e ISA y bus LPC (ratón, teclado, puertos COM y LPT) |

**En los procesadores nuevos:** el **puente norte desaparece** como chip independiente, porque el controlador de memoria, los carriles PCIe y la gráfica integrada pasan a estar **dentro del procesador**. Se mantiene **un solo chip**, el antiguo puente sur, que Intel llama **PCH** (Platform Controller Hub) y que se conecta al procesador por DMI.

## 9. Esquema de los puentes norte y sur

```text
                    +-----------------+
                    |  MICROPROCESADOR|
                    +--------+--------+
                             | FSB
              +--------------+--------------+
 RAM  <------>|        PUENTE NORTE         |<------> AGP / PCI Express x16
              +--------------+--------------+          (gráfica)
                             | HyperTransport / DMI / V-Link
              +--------------+--------------+
              |         PUENTE SUR          |
              +--+----+----+----+----+---+--+
                 |    |    |    |    |   |
               BIOS  USB  SATA PCI  Audio Ethernet
                      /IDE  ISA        (+ bus LPC: teclado, ratón,
                                              puertos COM y LPT)
```

## 10. Buses de expansión: tipo, voltaje y ancho de banda

| Imagen | Bus | Voltaje | Ancho de bus y banda |
| --- | --- | --- | --- |
| 3 ranuras blancas (PCI1, PCI2, PCI3) | **PCI** | 5 V o 3,3 V según la muesca de la ranura (en la foto, tipo 5 V) | 32 bits a 33 MHz = **133 MB/s** |
| Ranura marrón larga, rodeada en amarillo (*probable*) | **AGP** (gráficos, un único slot) | 1,5 V o 3,3 V según la muesca, o universal | 32 bits a 66 MHz = **266 MB/s** en x1; 533 (x2), 1066 (x4) y 2133 MB/s (x8) |
| Ranura azul larga con pestillo | **PCI Express x16** | La ranura alimenta con 12 V y 3,3 V | En serie por carriles: PCIe 1.0 = 250 MB/s por carril (**4 GB/s** en x16); PCIe 2.0 = 500 MB/s por carril (**8 GB/s** en x16) |

Para decidir el voltaje de PCI o AGP, fíjate en la posición de la **muesca**.

## 11. Conectores de la fuente de alimentación

| Nº | Conector | Qué alimenta |
| --- | --- | --- |
| 1 | **ATX de 24 pines** | La placa base |
| 2 | **ATX 12 V de 4 pines** | El procesador |
| 3 | **EPS 12 V de 8 pines** | El procesador (en placas con más consumo) |
| 4 | **Molex de 4 pines** (cables amarillo, rojo y negro) | Discos IDE, unidades ópticas y ventiladores |
| 5 | **SATA de alimentación** (15 pines) | Discos duros y unidades SATA |

## 12. Tipos de caja, de menor a mayor

Clasificación habitual (no viene en las diapositivas; usa la del profesor si es otra):

1. **Barebone / formato reducido (SFF):** muy compacta, placa Mini-ITX.
2. **Sobremesa (desktop):** horizontal, bajo el monitor.
3. **Minitorre:** vertical, admite placas microATX.
4. **Semitorre (media torre):** la más habitual, admite ATX.
5. **Torre (full tower):** muchas bahías y ventiladores.
6. **Servidor / rack:** para armarios de servidores.
