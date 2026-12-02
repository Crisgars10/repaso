# Guía de repaso – Sistemas Informáticos (examen)

Material de repaso para el examen de Sistemas Informáticos.

## 1. Conversión entre octal, decimal, hexadecimal y binario

Todo se resuelve con una idea: **el binario es el puente**. Si te dan octal o hexadecimal, pasa a binario agrupando bits; si te dan decimal, divide; para ir a decimal, suma potencias.

### Los cuatro métodos

1. **Decimal → otra base (2, 8 o 16):** divide entre la base hasta que el cociente sea menor que la base. El resultado son los restos leídos **de abajo arriba** (último cociente primero).
2. **Otra base → decimal:** Teorema Fundamental de la Numeración: suma de *dígito × base^posición*, contando posiciones desde 0 por la derecha. En hexadecimal A=10, B=11, C=12, D=13, E=14, F=15.
3. **Binario ↔ octal:** grupos de **3 bits** desde la coma hacia fuera (en la parte entera se rellena con ceros por la izquierda).
4. **Binario ↔ hexadecimal:** grupos de **4 bits**. Octal ↔ hexadecimal: pasa siempre por binario.

### Tabla de equivalencias (apréndela, sale en todo)

| Decimal | Binario | Octal | Hexadecimal |
| --- | --- | --- | --- |
| 0 | 0000 | 0 | 0 |
| 1 | 0001 | 1 | 1 |
| 2 | 0010 | 2 | 2 |
| 3 | 0011 | 3 | 3 |
| 4 | 0100 | 4 | 4 |
| 5 | 0101 | 5 | 5 |
| 6 | 0110 | 6 | 6 |
| 7 | 0111 | 7 | 7 |
| 8 | 1000 | 10 | 8 |
| 9 | 1001 | 11 | 9 |
| 10 | 1010 | 12 | A |
| 11 | 1011 | 13 | B |
| 12 | 1100 | 14 | C |
| 13 | 1101 | 15 | D |
| 14 | 1110 | 16 | E |
| 15 | 1111 | 17 | F |

### Tres ejemplos resueltos (uno por cada base de partida)

**A) Parto de decimal: 107₁₀**

- Divisiones entre 2: 107→53 (resto 1), 53→26 (1), 26→13 (0), 13→6 (1), 6→3 (0), 3→1 (1), 1→0 (1). Leído de abajo arriba: **1101011₂**.
- Octal: 001 101 011 = **153₈**.
- Hexadecimal: 0110 1011 = **6B₁₆**.

**B) Parto de octal: 345₈**

- A decimal: 3·8² + 4·8 + 5 = 192 + 32 + 5 = **229₁₀**.
- A binario: 3=011, 4=100, 5=101 → **11100101₂**.
- A hexadecimal: 1110 0101 = **E5₁₆**.

**C) Parto de hexadecimal: 4D2₁₆**

- A decimal: 4·16² + 13·16 + 2 = 1024 + 208 + 2 = **1234₁₀**.
- A binario: 4=0100, D=1101, 2=0010 → **10011010010₂**.
- A octal: 10 011 010 010 = **2322₈**.

### Con decimales (por si lo piden)

- Parte fraccionaria decimal → binario: multiplica por 2 y apunta la parte entera, repitiendo con lo que queda. Ejemplo del temario: 107,645₁₀ = 1101011,10100101₂ (aproximado, 8 decimales).
- Octal ↔ binario: 55,35₈ = 101101,011101₂.
- Binario ↔ hexadecimal: 1011111,110001₂ = 0101 1111 , 1100 0100 = 5F,C4₁₆.

### Ejercicios al estilo del examen

El profesor pondrá una tabla con **un valor por fila** y habrá que rellenar el resto. Tapa la tabla de soluciones, resuelve a mano y compara.

| Nº | Dado | Decimal | Binario | Octal | Hexadecimal |
| --- | --- | --- | --- | --- | --- |
| 1 | 426 (decimal) | dado | ? | ? | ? |
| 2 | 11011111 (binario) | ? | dado | ? | ? |
| 3 | 740 (octal) | ? | ? | dado | ? |
| 4 | 69DE (hexadecimal) | ? | ? | ? | dado |
| 5 | 2A (hexadecimal) | ? | ? | ? | dado |
| 6 | 255 (decimal) | dado | ? | ? | ? |
| 7 | 1011 (binario) | ? | dado | ? | ? |
| 8 | 1000 (decimal) | dado | ? | ? | ? |
| 9 | AB (hexadecimal) | ? | ? | ? | dado |

**Soluciones** (calculadas y comprobadas):

| Nº | Decimal | Binario | Octal | Hexadecimal |
| --- | --- | --- | --- | --- |
| 1 | 426 | 110101010 | 652 | 1AA |
| 2 | 223 | 11011111 | 337 | DF |
| 3 | 480 | 111100000 | 740 | 1E0 |
| 4 | 27102 | 110100111011110 | 64736 | 69DE |
| 5 | 42 | 101010 | 52 | 2A |
| 6 | 255 | 11111111 | 377 | FF |
| 7 | 11 | 1011 | 13 | B |
| 8 | 1000 | 1111101000 | 1750 | 3E8 |
| 9 | 171 | 10101011 | 253 | AB |

**Truco de comprobación:** pasa siempre el resultado a decimal y compáralo con el dato de partida. Si en el examen te sobra tiempo, es la forma más rápida de pillar un fallo.

## 2. Arquitectura de Von Neumann

Es el modelo en el que **programas y datos comparten la misma memoria** y la CPU los va leyendo y ejecutando en orden. Es la base de casi todos los ordenadores actuales.

### Componentes (los de tu presentación de la unidad 1)

| Bloque | Qué es | Qué hace |
| --- | --- | --- |
| CPU (Unidad Central de Proceso) | El procesador | Controla y ejecuta todas las operaciones |
| Unidad de Control (UC) | Parte de la CPU | Interpreta cada instrucción y dirige al resto de componentes |
| Unidad Aritmético-Lógica (UAL / ALU) | Parte de la CPU | Hace las operaciones aritméticas (suma, resta...) y lógicas (AND, OR, NOT) |
| Registros | Parte de la CPU | Memorias mínimas y muy rápidas dentro de la CPU para datos intermedios |
| Memoria principal (RAM/ROM) | Memoria central | Guarda **instrucciones y datos** en la misma memoria |
| Unidad de E/S y periféricos | Entrada, salida o mixtos | Comunican la CPU con el exterior a través de los puertos |
| Bus de datos | Canal | Lleva los datos entre CPU, memoria y E/S |
| Bus de direcciones | Canal | Indica la posición de memoria o el dispositivo al que se accede |
| Bus de control | Canal | Lleva las señales de control (leer, escribir, reloj...) |

También forma parte de la CPU el generador de reloj, que marca el ritmo en ciclos por segundo (Hz, MHz, GHz).

### Ideas clave que suelen preguntar

- **Programa almacenado:** las instrucciones se guardan en memoria igual que los datos, codificadas en binario.
- **Memoria única** para instrucciones y datos (en la arquitectura Harvard van separadas).
- **Ejecución secuencial:** una instrucción tras otra, salvo saltos.
- **Cuello de botella de Von Neumann:** como datos e instrucciones usan el mismo bus y la misma memoria, la CPU puede quedarse esperando a la memoria.
- Tratamiento de la información en tres fases: **entrada → proceso → salida**.

### Ciclo de instrucción (añadido, no está en tus apuntes)

1. **Búsqueda (fetch):** la UC lee de memoria la siguiente instrucción (el contador de programa apunta a ella).
2. **Decodificación:** la UC interpreta qué hay que hacer.
3. **Ejecución:** la UAL opera o se accede a memoria o E/S.
4. **Escritura del resultado** y vuelta al paso 1.

Dibujo de cómo se conecta todo (también sirve para el examen si te piden un esquema):

```text
 +--------------------------------------+        +-------------------------------+
 | CPU (Unidad Central de Proceso)      |        | MEMORIA PRINCIPAL             |
 |  +--------------------------------+  |        | instrucciones + datos         |
 |  | Unidad de Control (UC)         |  |        +---------------+---------------+
 |  +--------------------------------+  |                        |
 |  | Unidad Aritmetico-Logica (UAL) |<-+-- BUSES ---------------+
 |  +--------------------------------+  |  (datos, direcciones,  |
 |  | Registros                      |  |   control)             |
 |  +--------------------------------+  |        +---------------+---------------+
 |  | Generador de reloj             |  |        | UNIDAD DE E/S                 |
 |  +--------------------------------+  |        | perifericos: entrada, salida, |
 +--------------------------------------+        | mixtos                        |
                                                 +-------------------------------+
```

La CPU (UC, UAL y registros) se une a la memoria y a la E/S por el mismo conjunto de buses.

## 3. Nomenclatura de procesadores Intel y AMD

El nombre de un procesador se lee por partes: **marca + gama + generación + número de modelo + letra final**. Lo que sigue es lo que dicen tus PDFs de familia Intel y familia AMD.

### Intel: ejemplo Core i7-8650U

| Parte | Valor | Significado |
| --- | --- | --- |
| Marca | Core | La línea de procesadores |
| Gama | i7 | Familia o gama (i3 < i5 < i7 < i9) |
| Generación | **8**650 | **El primer dígito** del número es la generación: 8ª generación (en la 10ª y posteriores son los dos primeros, p. ej. i7-10700K = 10ª) |
| SKU / modelo | 8**650** | Identificador del producto; en general, a mayor número, mejores prestaciones |
| Sufijo | U | Serie del procesador: bajo consumo (portátil) |

### Gamas Intel

- **Core i3:** gama de entrada; 2 núcleos y 4 hilos, buen rendimiento por núcleo para equipos económicos.
- **Core i5:** la mejor relación rendimiento-precio; 4 núcleos y 4 hilos (los modelos U, 2 núcleos y 4 hilos).
- **Core i7:** 4 núcleos y 8 hilos los básicos; los modelos U, 2 núcleos y 4 hilos.
- **Core i7 / i9 Extreme:** entre 6 y 18 núcleos, memoria en cuádruple canal y más líneas PCIe; precio muy alto, pensados para aplicaciones profesionales multihilo.
- Por debajo: **Celeron** (básico) y **Pentium**.

### Letras finales (sufijos)

| Sufijo | Significado | Dato del PDF |
| --- | --- | --- |
| K | Multiplicador desbloqueado (permite overclock) | Sobremesa |
| F | Sin gráfica integrada (o desactivada) | 9ª gen; **KF** = desbloqueado y sin gráfica |
| (ninguno) | Con gráfica integrada | Ej.: i3-9400 con Intel UHD 630 |
| U | Bajo consumo | Portátil |
| Y | Consumo ultrabajo | Portátil |
| H | Portátil de alto rendimiento / gráficos de alto rendimiento | En la 10ª gen tu PDF lo describe como "con gráficos integrados" |
| HQ | Alto rendimiento gráfico y CPU de cuatro núcleos | Portátil |
| HK | Alto rendimiento gráfico y multiplicador desbloqueado | Portátil |
| T | Optimizado para potencia / bajo consumo | Sobremesa |
| S | Baja potencia | Ivy Bridge |
| G | Incluye gráfica discreta en el mismo encapsulado (die) | 8ª gen |
| M | Xeon Mobile | 8ª gen |
| C | Multiplicador desbloqueado y alto rendimiento gráfico | 5ª gen, ya no se usa |
| R | Para socket BGA1364 en móviles | 5ª gen, ya no se usa |

Ejemplos del PDF (9ª gen): i9-9900KF = 8 núcleos y 16 hilos, 3,6 a 5 GHz, sin gráfica y desbloqueado. i3-9400 = con gráfica integrada UHD 630.

### Generaciones y microarquitecturas (según tu PDF)

| Microarquitectura | Proceso | Socket / dato clave |
| --- | --- | --- |
| Nehalem (nace i7, i5, i3, 2008) | 45 nm | LGA 1156 |
| Sandy Bridge (2011) | 32 nm | Gráfica integrada en el mismo chip |
| Ivy Bridge (2012) | 22 nm | LGA 1155; transistores tri-gate (3D) |
| Haswell (4ª gen, 2013) | 22 nm | LGA 1150 |
| Broadwell (5ª gen, 2014) | 14 nm | Primero en usar 14 nm |
| Skylake (2015) | 14 nm | LGA 1151 |
| Kaby Lake / Coffee Lake (2017) | 14 nm | Optimizaciones de 14 nm |
| Cannon Lake / Ice Lake / Tiger Lake | 10 nm | Procesos de 10 nm |

Modelo **Tick-Tock**: *tick* = se reduce el proceso de fabricación (nm); *tock* = nueva microarquitectura.

### Hitos de Intel para repasar

- **4004 (1971):** primer procesador de un solo chip, 4 bits. **8080 (1974):** 8 bits, base de los primeros microordenadores.
- **8086 / 8088 (1978–79):** empieza la arquitectura **x86**, 16 bits; el 8088 se usó en el IBM PC XT.
- **80286:** modo protegido. **80386:** 32 bits. **80486.**
- **Pentium (1993):** se llamó así porque no se puede registrar una serie de números. **Pentium Pro:** arquitectura P6. **Pentium II:** cartucho en Slot 1. **Pentium 4:** NetBurst y Hyper-Threading. **Core 2:** Core Microarchitecture. **Core i7/i5/i3:** Nehalem.

### AMD: cómo leer cada serie

| Serie | Ejemplo | Cómo se lee | Socket |
| --- | --- | --- | --- |
| **FX** | FX-8350 | 1er número = núcleos (8). 2º = arquitectura (Piledriver, mejora de Bulldozer). 3er número = frecuencia base (a mayor número, más GHz; el FX-4350 va a 4,2–4,3 GHz). Versiones de 4, 6 y 8 núcleos | AM3+ |
| **Athlon** | Athlon X4 serie 800 | 1er número = arquitectura. 2º = modelos de mayor velocidad. Nunca pasaron de 4 núcleos y no tienen caché L3 | FM2 / FM2+ |
| **APU** (CPU + gráficos integrados) | A6 9500 / A8 9600 | Letra + número = núcleos: A6 o inferior = 2 núcleos, A8 o superior = 4. 1er dígito = arquitectura y generación (6000 Piledriver, 7000 Steamroller, 8000 Excavator, 9000 Excavator v2). Resto = velocidad. Sufijo **K** = multiplicador desbloqueado | FM2 / AM4 |
| **Ryzen** | Ryzen 7 1800X | 7 = gama (Ryzen 7 = 8 núcleos, Ryzen 5 = 6, Ryzen 3 = 4). **1** = generación (1000 = Zen, 2000 = Zen+, 5000 = Zen 3). **800** = rendimiento / velocidad. **X** = mayor frecuencia (1700X 3,4–3,8 GHz frente al 1700 a 3–3,7 GHz). Algunos con SMT (2 hilos por núcleo) | AM4, multiplicador desbloqueado |
| **APU Ryzen** | Ryzen 5 2400G / Ryzen 5 2500U | Mismo esquema, con gráficos Radeon Vega. **G** = versión estándar de escritorio. **U** = bajo consumo para ultraportátiles | AM4 (escritorio) |
| **Ryzen / Athlon PRO** | Ryzen 7 PRO 4750GE | 7 = gama. **PRO** = división para empresas. 4 = generación (4000). 750 = serie dentro de la familia. **G** = gráficos integrados. **E** = bajo consumo. No se venden sueltos, vienen en PCs montados de fábrica |  |
| **Threadripper** (alto rendimiento HEDT) | Threadripper 1950X | 1er número = generación (series 1000 y 2000). Los últimos indican la escala de núcleos e hilos: 1950X = 16 núcleos y 32 hilos, 1920X = 12 y 24. **X** = distintivo de alto rendimiento |  |
| **EPYC** | EPYC | Servidores y sistemas integrados, basados en Zen; sustituyen a los antiguos **Opteron**. Más líneas PCIe, más RAM y varios procesadores en una placa |  |

**Resumen para el test:** en Intel la generación es el primer dígito del modelo y la letra final es la serie; en AMD Ryzen el segundo número (1000, 2000...) es la generación, la X marca más frecuencia y G/U/E indican gráficos, portátil o bajo consumo. K en ambas marcas = multiplicador desbloqueado.

### Hitos de AMD para repasar

- **Am9080 (1975):** clon por ingeniería inversa del Intel 8080. Am286, Am386 y Am486 fueron clones de los Intel.
- **K5 (1996):** primer x86 propio de AMD. **K6 (1997):** basado en Socket 7, nace de la compra de NexGen.
- **K7 Athlon (1999):** Slot A, primer procesador en llegar a 1 GHz. Luego Thunderbird y Athlon XP.
- **K8 Athlon 64 (2003):** primera extensión de 64 bits (AMD64); Opteron para servidores. **Athlon 64 X2 (2005):** primer procesador con 2 núcleos reales.
- **K10 Phenom y Phenom II (2007):** de 2 a 6 núcleos en un solo chip. **Llano (2011):** primeras APU, socket FM1.
- **Bulldozer (FX, 2011), Piledriver (2012), Steamroller (2014), Excavator (2015):** serie FX y APU. El FX-9590 llegó a 5 GHz.
- **Zen (Ryzen, 2017)**, **Zen+ (2018)** y **Zen 3 (serie 5000)**, socket AM4.

## 4. La placa base: componentes que te pueden señalar

En el examen te darán una foto de placa y tendrás que nombrar lo que te marquen. Estos son los elementos y cómo reconocerlos (la imagen "Computer Hardware Chart" que subiste es un buen repaso visual).

### Factor de forma (pregunta 3 y 4 del cuestionario)

El **factor de forma** es el estándar que fija el tamaño de la placa, la posición de los agujeros de anclaje a la caja y la disposición de conectores y componentes. Sirve para que placa, caja y fuente sean compatibles entre fabricantes.

| Formato | Dato de tus apuntes | Estado |
| --- | --- | --- |
| XT, AT, LPX, NLX, WTX | Formatos antiguos | En desuso |
| **ATX** | 305 × 244 mm (12" × 9,6"), de 1995. Mejor disposición: CPU y memoria lejos de las tarjetas de expansión y cerca de los ventiladores; conector de alimentación de una sola pieza que no se puede conectar al revés; conectores IDE y disquetera más cerca | El más utilizado |
| **MicroATX** | Versión reducida de ATX, máx. 244 × 244 mm | Muy utilizado |
| **Mini-ITX** | 170 × 170 mm, bajo consumo y poco espacio (existen nano-ITX y pico-ITX, más pequeños) | Muy utilizado en equipos compactos |

**ATX frente a BTX** (esto no viene en tus diapositivas, lo añado de mi conocimiento por la pregunta 3): BTX (Balanced Technology eXtended) lo presentó Intel hacia 2004 para mejorar la refrigeración con un flujo de aire recto de la parte delantera a la trasera, con el procesador cerca del frontal. Es **más moderno** que ATX, pero no triunfó y se abandonó, así que el **más utilizado es ATX**. Para distinguirlas en una foto, en BTX el procesador queda hacia la parte delantera, alineado con los ventiladores y el flujo de aire, y la disposición general es distinta a la de ATX (fíjate en dónde está el socket respecto a las ranuras de expansión). Tus diapositivas atribuyen ATX a IBM; si te preguntan quien lo desarrolló, responde lo de tus apuntes.

### El socket (zócalo del procesador)

- **Según el número de conexiones:** de 40 a 2011. A mayor potencia y menor voltaje, más conexiones. Se nombran por ese número (socket 775, 1366) o por una letra o número cuando hay varios iguales (socket F, 7).
- **Según la fuerza de inserción:** **LIF** (fuerza de inserción baja) y **ZIF** (fuerza cero: tiene una palanca deslizante que facilita insertar el micro).
- **Según el tipo de conexión:**
  - **PGA** (matriz de rejilla de pines): los pines están en el procesador y encajan en los orificios del zócalo.
  - **LGA** (matriz de rejilla de contactos): los pines están en el socket y el procesador solo tiene contactos; mayor zona de contacto y más velocidad.
  - **BGA** (matriz de rejilla de bolas): el micro va soldado a la placa.
  - **SLOT** (Slot 1 de Intel, Slot A de AMD): ranura tipo cartucho; no aportó ventajas y se desechó.
- AMD e Intel son incompatibles entre sí.
- **¿Cómo conectamos el micro? (pregunta 7):** se levanta la palanca del socket ZIF, se alinea la marca de referencia (esquina con el triángulo) del procesador con la del socket, se deja caer sin forzar, se baja la palanca y después se coloca pasta térmica y el disipador con el ventilador.

### El chipset: puente norte y puente sur (preguntas 8 y 9)

El **chipset** es un conjunto de circuitos integrados que ayuda al microprocesador a controlar y comunicar los dispositivos de la placa.

|  | Puente norte (Northbridge) | Puente sur (Southbridge) |
| --- | --- | --- |
| Dónde está | Arriba, cerca del micro; es el chip más grande tras la CPU y suele llevar disipador | Abajo, cerca de las ranuras de expansión y conectores de E/S |
| Qué gestiona | Memoria RAM; buses rápidos (AGP, PCI-Express); conexión **FSB** con el micro; comunicación con el puente sur | BIOS; chips de audio, Ethernet, SATA, USB; buses PCI e ISA; bus **LPC** (ratón, teclado, COM, LPT); comunicación con el puente norte |
| Otro nombre | MCH | ICH (concentrador de controladores de E/S) |

- El puente sur carga con cada vez más dispositivos y crea cuellos de botella con el norte; para solucionarlo aparecen **HyperTransport, DMI y V-Link**.
- **En los procesadores nuevos** (añadido de mi conocimiento) el puente norte **desaparece como chip aparte**: el controlador de memoria, la gráfica integrada y los carriles PCIe pasan a estar dentro de la CPU. Se mantiene un único chip, el antiguo puente sur, que Intel llama **PCH** (Platform Controller Hub) y AMD llama simplemente chipset o FCH; se une a la CPU por DMI.
- Chips auxiliares como el **Super I/O** descargan de trabajo a los puentes (almacenamiento, puertos antiguos).
- Características de un chipset: velocidad del bus, tipos de memoria soportada, tamaño máximo de módulos, tipo de CPU, caché máxima y funciones (AGP, USB, Firewire, PS/2...).

### Zócalos de memoria RAM

| Tipo | Contactos | Voltaje | Ancho de bus | Notas para reconocerlo |
| --- | --- | --- | --- | --- |
| SIMM | 30 | 5 V | 8 bits (de 4 en 4 en sistemas de 32) | El más antiguo, blanco |
| SIMM | 72 | 5 V o 3,3 V | 32 bits | Guías en el extremo y en el medio |
| DIMM SDR | 168 (84 por lado) | 3,3 V | 64 bits | Dos guías a lo largo del zócalo |
| DIMM DDR | 184 (92 por lado) | 2,5 V | 64 bits | Una sola guía hacia la mitad |
| DIMM DDR2 / DDR3 | 240 (120 por lado) | 1,5 a 1,8 V | 64 bits | Una guía, en posición distinta según el tipo |
| RIMM (RDRAM) | 184 |  |  | Dos guías centrales; máximo 3 en placa |
| SO-DIMM | 72, 100, 144, 200, 204 | 3,3 V a 1,5 V | 32 o 64 bits | Portátiles, sujeción con pinzas metálicas |
| Micro-DIMM | 144, 172, 214 | 3,3 V a 1,5 V |  | Portátiles más pequeños |

Los zócalos DIMM tienen anclajes móviles en los extremos para sujetar el módulo.

### Buses y ranuras de expansión (pregunta 10)

Un **bus** es un canal por el que fluye información entre dispositivos; si solo comunica dos, es un puerto. **Ancho de bus** = bits que transmite a la vez. **Ancho de banda** = ancho de bus × frecuencia. Ejemplo de tus apuntes: 32 bits × 33,33 MHz = 133,33 MB/s.

| Bus | Ancho | Velocidad | Voltaje / rasgos | Ancho de banda aprox. |
| --- | --- | --- | --- | --- |
| ISA XT (1980) | 8 bits | 4,77 MHz | 62 contactos, negro | 4,77 MB/s |
| ISA AT | 16 bits | 8 MHz | Añade 36 contactos | 16 MB/s |
| EISA | 32 bits | 8,33 MHz | Carcasa marrón, contactos a dos niveles | 33,3 MB/s |
| VESA (VLB) | 32 bits | 40 MHz | Conector marrón extra de 112 contactos, orientado a gráficos | 160 MB/s |
| PCI | 32 bits (1 guía) o 64 bits (2 guías) | 33 o 66 MHz | 3,3 V o 5 V, blanco | 133 MB/s (32 bits, 33 MHz) y 533 MB/s (64 bits, 66 MHz) |
| PCI-X | 64 bits | Hasta 133 MHz | Variante mejorada de PCI | Mayor que PCI |
| AGP | 32 bits | 66 MHz con x1, x2, x4, x8 | 1,5 V, 3,3 V o universal (la posición de la muesca indica el voltaje); marrón, 66 contactos; solo uno; va al puente norte | 266 MB/s x1, hasta 2133 MB/s x8 |
| AGP Pro | 32 bits | Igual que AGP | Más contactos a ambos lados (10 + 14) para tarjetas más potentes |  |
| PCI Express | Carriles (lanes) x1, x4, x8, x16 | En serie, punto a punto, full-duplex | Hendiduras laterales ("tejadillos"); admite conexión en caliente | 250 MB/s por carril y sentido en PCIe 1.0 (x16 = 4 GB/s) |
| CardBus / PCMCIA | 32 bits | 10 MHz | 3,3 V o 5 V, portátiles |  |
| Mini-PCI | 32 bits | 33 MHz | 3,3 V, portátiles, 100 o 124 contactos |  |
| Mini-PCIe / ExpressCard | PCIe x1 o USB 2.0 (ExpressCard 2.0 usa USB 3.0) |  | ExpressCard/34 y /54 |  |

El ancho de banda de PCI, AGP y PCIe lo he calculado yo (ancho × frecuencia); tus diapositivas solo dan el ejemplo de PCI. Para identificar el voltaje de PCI y AGP en una foto fijáte en la **muesca** del conector: cambia de sitio según sea 3,3 V, 5 V o universal.

### Conectores de la placa

- **Alimentación:** AT (en desuso), **ATX 20 pines**, **ATX 24 pines** (más corriente), **ATX 12 V de 4 pines** (línea extra de 12 V para la CPU), **EATX 12 V** (dos líneas extra, fuentes tipo EPS), **PEG 6 pines** (gráficas PCIe, 75 W) y **PEG 8 pines** (150 W), **Molex 4 pines** (dispositivos varios), **conector de ventilador** de 3 o 4 pines.
- **Discos:** **IDE 40 pines** (ATA, 16 bits, hasta 166 MB/s), IDE 44 pines (portátiles), IDE 34 pines (disquetera) y **SATA** (serie, conexión directa dispositivo-controlador).
- **Audio interno:** analógico (CD\_IN, AUX\_IN) y digital (SPDIF\_IN).
- **Cabeceras:** panel frontal (interruptores y LED), **USB** (cada cabecera da dos puertos), **Firewire** (un puerto por cabecera), **COM** y audio frontal.
- **Otros elementos:** chip de la **BIOS**, **pila CMOS**, ranuras de RAM, disipador del chipset y condensadores.

## 5. Panel trasero: qué es cada conector y dónde va cada periférico (preguntas 5 y 6)

Los periféricos se conectan a la CPU por **puertos**, gestionados por la unidad de E/S. Un periférico es de **entrada** si manda datos al ordenador, de **salida** si los saca, y **mixto** (E/S) si hace ambas cosas.

### Conectores del panel trasero

| Conector | Cómo reconocerlo | Qué se conecta | Tipo |
| --- | --- | --- | --- |
| **PS/2** | Redondo de 6 pines; verde = ratón, morado = teclado | Ratón y teclado antiguos | Entrada |
| **USB** | Rectangular, plano | Ratón, teclado, impresora, escáner, pendrive, disco duro externo, webcam | Entrada, salida o mixto según el dispositivo |
| **FireWire (IEEE 1394)** | Pequeño, 4 o 6 pines | Cámaras de vídeo, discos externos | Mixto |
| **RJ-45 (Ethernet)** | Parecido a un teléfono pero más ancho, 8 contactos | Cable LAN (red) | Mixto |
| **Serie (COM, RS-232)** | DB-9 macho, 9 pines en dos filas | Ratón serie, módem externo, periféricos antiguos | Según el dispositivo |
| **Paralelo (LPT)** | DB-25 hembra (Centronics en la impresora), 25 pines, rosa/magenta | Impresora LPT, escáner antiguo | Salida (impresora) |
| **VGA (DE-15)** | Azul, 15 pines en tres filas | Monitor VGA (analógico) | Salida |
| **DVI** | Blanco, rectangular, con muchos pines | Monitor DVI (digital; DVI-I también analógico) | Salida |
| **HDMI** | Plano, forma de trapecio | Monitor o TV con vídeo y audio digital | Salida |
| **DisplayPort** | Parecido a HDMI con una esquina cortada | Monitor digital | Salida |
| **Audio (minijack 3,5 mm)** | Verde = salida de altavoces/auriculares; rosa = micrófono; azul claro = entrada de línea (Line In); naranja = centro/subwoofer; negro = traseros; gris = laterales | Altavoces, micrófono, equipo de música | Salida (altavoces), entrada (micrófono) |
| **S/PDIF** (óptico o coaxial) | Cuadrado con luz (óptico) o RCA (coaxial) | Audio digital a un amplificador | Salida |
| **eSATA** | Como un SATA plano, en el panel | Disco duro externo SATA | Mixto |

### Pregunta 6: dónde conectar cada periférico

| Periférico | Conector (puede haber varios) |
| --- | --- |
| Impresora (moderna) | USB (algunas también por red RJ-45) |
| Ratón | USB o PS/2 (verde) |
| Teclado | USB o PS/2 (morado) |
| Monitor VGA | Puerto VGA (azul) de la placa o de la tarjeta gráfica |
| Impresora LPT | Puerto paralelo (LPT) |
| Cable LAN | RJ-45 (Ethernet) |
| Monitor HDMI | Puerto HDMI |
| Monitor DVI | Puerto DVI |
| Altavoces | Salida de audio verde (o salidas naranja, negra y gris si son envolventes) |
| Micrófono | Entrada de audio rosa |
| Disco duro externo SATA | eSATA; si no hay, USB mediante adaptador (el disco interno va a un conector SATA de la placa) |
| Ratón en serie | Puerto serie COM (DB-9) |

Si la foto de la placa no tiene un puerto (por ejemplo, no hay LPT ni serie), escribe que **no se puede conectar directamente** y qué adaptador haría falta. El enunciado avisa de que puede no haber conector o haber varios: indícalos todos igualmente.

### Clasificación rápida (de tu unidad 1)

- **Entrada:** teclado, ratón, escáner, micrófono, lectora de CD-ROM.
- **Salida:** monitor, impresora, altavoces.
- **Mixtos (E/S):** disco duro, CD-RW, módem, tarjeta de red, pendrive.
- No confundas el **periférico** (la unidad de disquete) con el **soporte** (el disquete, que es el que guarda la información).

## 6. Fuente de alimentación, refrigeración y cajas (preguntas 11 y 12)

### Fuente de alimentación

La fuente **transforma la corriente alterna de la red en corriente continua de entre 5 V y 12 V**, que es la que soporta el equipo.

| Parte | Función |
| --- | --- |
| Transformador | Baja la tensión de entrada de la red a una de salida entre 5 V y 12 V |
| Rectificador | Convierte la corriente alterna en continua |
| Filtro | Evita oscilaciones de voltaje |
| Regulador | Evita que subidas o bajadas de la entrada afecten a la salida |

**Tipos:** **AT** (para placas AT; la alimentación de la placa va dividida en dos conectores), **ATX** (permite encendido y apagado por software), **modulares** (solo conectas los cables que vas a usar) y **para portátiles** (adaptador de corriente con un cable específico y un conector común, más batería).

| Conector de la fuente | Qué alimenta |
| --- | --- |
| ATX 20 pines (o 20+4 = 24 pines) | La placa base |
| ATX 12 V de 4 pines (EPS 12 V de 4 u 8 pines) | El procesador (línea extra de 12 V) |
| Molex de 4 pines | Discos duros IDE y unidades ópticas |
| SATA de alimentación (5 hilos) | Discos duros y unidades SATA |
| PCI Express de 6 u 8 pines (PEG) | Tarjeta gráfica |
| Berg de 4 pines | Disquetera |
| AT (dos conectores juntos) | Placas AT antiguas |

### Refrigeración

Todo circuito desprende calor al pasar la corriente, y a más velocidad, más calor; con exceso de temperatura el dispositivo comete errores.

- **Por aire:** disipador (superficie metálica con aletas que absorbe el calor del micro) + ventilador encima, que lo extrae. También hay que crear un flujo de aire dentro de la caja.
- **Líquida:** bloque de agua (en contacto con el componente: micro, chipset, gráfica, disco o memoria), **radiador** (enfría el agua con ventiladores), **bomba** (mueve el líquido) y **tanque** (depósito, con aditivos si se quiere).
- **Peltier:** placa termoeléctrica; al pasar corriente, una cara se enfría y la otra se calienta.
- **Por software:** órdenes de ahorro de energía que desactivan partes del micro que no se usan (los sistemas operativos modernos lo hacen solos).

### Tipos de caja, de menor a mayor (pregunta 12)

Esto no está en tus diapositivas; es la clasificación habitual. Si tu profesor dio otra, usa la suya:

1. **Barebone / formato reducido (SFF):** equipos muy compactos, normalmente con placa Mini-ITX.
2. **Sobremesa (desktop, horizontal):** se coloca bajo el monitor.
3. **Minitorre:** vertical, admite placas microATX.
4. **Semitorre (media torre):** la más habitual, admite ATX.
5. **Torre (full tower):** muchas bahías y ventiladores.
6. **Servidor / rack:** para armarios, o torres de servidor.

## 7. BIOS, CMOS y UEFI ("Preguntas tipo BIOS")

Tu PDF de BIOS solo trae las preguntas, sin respuestas. Estas son las respuestas basadas en tu temario (la ROM y el arranque aparecen en la unidad 1) y en conocimiento general, que no está en tus apuntes.

| Pregunta | Respuesta corta |
| --- | --- |
| **¿Qué es la BIOS?** | *Basic Input/Output System*. Programa grabado en un chip de la placa (memoria de solo lectura) que se ejecuta al encender, comprueba el hardware, contiene la información de los componentes y da paso al sistema operativo. |
| **Tipos de BIOS** | Por fabricante: **AMI, Award y Phoenix**. Por tipo de chip donde se guarda: ROM, PROM, EPROM, EEPROM y **Flash** (la actual, se puede actualizar por software). También existe la **UEFI**, que la sustituye. |
| **Pasos del arranque** | Ver lista más abajo. |
| **Define el chip CMOS** | Memoria de baja potencia, volátil, alimentada por una **pila** (CR2032) que guarda la configuración de la BIOS (fecha y hora, orden de arranque, parámetros de discos y RAM). Si se agota la pila o se hace *clear CMOS*, se pierde y vuelve a valores de fábrica. |
| **¿Qué es la UEFI y qué ventajas tiene?** | *Unified Extensible Firmware Interface*, sustituto moderno de la BIOS. Ventajas: interfaz gráfica con ratón, arranque más rápido, trabaja en 32 o 64 bits, soporta discos **GPT** de más de 2,2 TB, **Secure Boot** (solo arranca software firmado), soporte de red antes de cargar el sistema y actualizaciones más sencillas. |
| **¿Qué pasa si se oye 1 tono corto?** | En **Award/Phoenix**, el POST ha terminado **correctamente**. En AMI, un solo pitido corto indica fallo de refresco de la memoria DRAM. Responde con el fabricante que te nombren; si no, la respuesta estándar es que todo está bien. |
| **¿Qué ocurre si encuentra algún error?** | Si es grave, el POST **detiene el arranque** y avisa con una serie de **pitidos** (el patrón indica el componente: RAM, vídeo, teclado...); si el vídeo ya funciona, muestra un mensaje de error en pantalla. Otros errores permiten seguir pidiendo pulsar una tecla (por ejemplo F1). |

### Pasos del arranque

1. Al pulsar el botón, la fuente da tensión estable y se pone en marcha la CPU.
2. La CPU ejecuta el programa de la **BIOS** guardado en la ROM de la placa.
3. El **POST** (*Power-On Self Test*) comprueba CPU, memoria RAM, vídeo, teclado y demás dispositivos. Si hay error, avisa con pitidos o mensajes.
4. La BIOS lee la configuración guardada en el **CMOS** e inicializa los dispositivos.
5. Busca el dispositivo de arranque según el **orden de arranque** (disco, USB, CD...).
6. Carga el **gestor de arranque** desde el sector de arranque del disco (MBR o partición EFI) y este carga el **sistema operativo** en la RAM.

## 8. Instalar una máquina dual (dual boot) con particiones

Tu material no incluye esta parte, así que esta guía es de mi conocimiento general. Asumo lo más habitual en clase: **una sola máquina virtual** (VirtualBox o VMware) con **Windows y Linux (Ubuntu) en el mismo disco**, eligiendo cuál arrancar al encender. Si tu profesor pide otros sistemas o programa, el método es el mismo; dime cuáles y lo adapto.

### Conceptos que debes saber explicar

- **Dual boot:** dos sistemas operativos instalados en el mismo equipo; un **gestor de arranque** (GRUB en Linux, Windows Boot Manager en Windows) te deja elegir cuál iniciar.
- **Partición:** división lógica del disco. Cada sistema necesita la suya, con su **sistema de archivos**: NTFS (Windows), ext4 (Linux), FAT32 (compartido o partición EFI).
- **MBR:** máximo 4 particiones primarias (o 3 + 1 extendida con lógicas), discos de hasta 2 TB, arranque BIOS. **GPT:** hasta 128 particiones, discos enormes, arranque UEFI.
- **Swap:** partición de intercambio de Linux, que actúa como memoria virtual (de 2 a 4 GB en una máquina de pruebas).

### Reparto de disco propuesto (disco virtual de 60 GB)

| Partición | Tamaño | Sistema de archivos | Para qué sirve |
| --- | --- | --- | --- |
| Reservada / EFI (la crea el instalador de Windows) | 100–550 MB | NTFS / FAT32 | Arranque de Windows |
| C: Windows | 30 GB | NTFS | Sistema Windows |
| / (raíz de Linux) | 20 GB | ext4 | Sistema Linux |
| swap | 2 GB | swap | Memoria virtual |
| /home (opcional) | El resto (unos 8 GB) | ext4 | Datos del usuario Linux |

### Pasos con VirtualBox

1. **Crear la máquina:** *Nueva* → nombre, ISO de Windows, tipo Windows. 4 GB de RAM (2 GB como mínimo), 2 CPU, disco virtual **VDI de 60 GB** reservado dinámicamente. Si activas EFI en *Sistema*, el disco será GPT; si no, MBR. Mantén la misma opción al instalar el segundo sistema.
2. **Instalar Windows primero:** arranca con la ISO, elige *Instalación personalizada* y, en la pantalla de particiones, selecciona el espacio sin asignar → **Nuevo** → **30000 MB** → Aplicar. Windows crea sus particiones reservadas. **No uses todo el disco:** deja el resto como *espacio sin asignar*. Instala sobre la partición grande y termina la configuración.
3. **Preparar la ISO de Linux:** apaga la máquina, en *Almacenamiento* sustituye el disco óptico por la ISO de Ubuntu y arranca.
4. **Instalar Ubuntu:** *Instalar Ubuntu*; en *Tipo de instalación* hay dos caminos.
   - Automático: *Instalar Ubuntu junto a Windows Boot Manager*, y marcas cuánto espacio das a Linux.
   - Manual (lo que suelen pedir en examen): *Más cosas / Particionado manual* → selecciona el **espacio libre** → **+** y crea: swap de 2048 MB (área de intercambio), **/** de 20 GB ext4 y, si se pide, **/home** ext4 con el resto.
5. **Gestor de arranque:** deja el cargador (GRUB) en el disco principal (`/dev/sda`, o la partición EFI si usas UEFI). Continúa el instalador y reinicia, quitando la ISO.
6. **Comprobar:** al arrancar debe aparecer el menú **GRUB** con *Ubuntu* y *Windows Boot Manager*. Arranca los dos.

### Comprobaciones que puedes enseñar al profesor

- En Windows: **Administrador de discos** (`diskmgmt.msc`) y comprobar la partición NTFS y el espacio ext4 sin formato.
- En Linux: `lsblk` o `sudo fdisk -l` para ver las particiones, y `df -h` para ver las montadas.

### Si prefieres particionar por línea de comandos en el instalador de Windows (Shift+F10)

```
diskpart
list disk
select disk 0
create partition primary size=30000
format fs=ntfs quick
active
exit
```

El espacio restante queda libre para Linux.

### Errores frecuentes

- **Instalar Linux primero y Windows después:** Windows reemplaza el gestor de arranque y desaparece GRUB. Solución: arrancar con la ISO de Ubuntu en modo *Probar*, y ejecutar `sudo grub-install /dev/sda` seguido de `sudo update-grub` (o la herramienta Boot-Repair).
- **Dar todo el disco a Windows:** Linux no tendrá espacio. Solución: en Windows, *Administrador de discos* → clic derecho en C: → **Reducir volumen**, y se libera espacio sin asignar.
- **Mezclar BIOS y UEFI:** si un sistema se instaló en un modo y el otro en otro, no arranca. Usa el mismo para los dos.
- **Olvidar quitar la ISO** y volver a entrar en el instalador.

**Consejo:** el ejercicio se hace con tiempo limitado, así que practica el proceso completo al menos una vez antes del examen y anota los tamaños que vas a usar.

## 9. Banco de preguntas tipo test y cortas

### Dónde está la respuesta a las 12 preguntas de tu cuestionario

| Nº | Tema | Sección de esta guía |
| --- | --- | --- |
| 1, 2 | Identificar componentes y modelo de una placa | 4 (componentes) y la imagen Computer Hardware Chart; el modelo suele estar serigrafiado en la placa, cerca del socket o de las ranuras PCI |
| 3, 4 | Factor de forma, ATX frente a BTX | 4, Factor de forma |
| 5 | Paneles laterales, entrada o salida | 5, Conectores del panel trasero |
| 6 | Dónde conectar cada periférico | 5, Pregunta 6 |
| 7 | Tipos de socket y cómo se conecta el micro | 4, El socket |
| 8, 9 | Puente norte y sur | 4, El chipset |
| 10 | Buses de expansión, voltaje y ancho de banda | 4, Buses |
| 11 | Conectores de la fuente | 6 |
| 12 | Tipos de caja | 6 |

### Preguntas tipo test (con respuesta)

| Nº | Pregunta | Respuesta |
| --- | --- | --- |
| 1 | El sistema octal tiene base... y cada cifra equivale a... bits | Base 8, 3 bits |
| 2 | El sistema hexadecimal tiene base... y cada cifra equivale a... bits | Base 16, 4 bits (símbolos 0–9 y A–F) |
| 3 | FF en hexadecimal vale en decimal | 255 |
| 4 | 1010 en binario es en hexadecimal | A |
| 5 | 17 en octal vale en decimal | 15 |
| 6 | 1 byte son... bits; 1 KB son... bytes; 1 nibble son... bits | 8; 1024; 4 |
| 7 | ¿Qué unidad de la CPU hace las operaciones aritméticas y lógicas? | La UAL (ALU) |
| 8 | ¿Qué unidad interpreta las instrucciones y dirige el resto? | La unidad de control (UC) |
| 9 | En Von Neumann, instrucciones y datos se guardan en... | La misma memoria |
| 10 | ¿Qué bus indica la posición de memoria a la que se accede? | El bus de direcciones |
| 11 | En Core i7-8650U, ¿qué indican el 8 y la U? | 8 = octava generación; U = bajo consumo |
| 12 | La letra K en un procesador indica | Multiplicador desbloqueado (overclock) |
| 13 | En un Intel de 9ª generación, la F indica | Sin gráfica integrada |
| 14 | En AMD Ryzen 7 1800X, ¿qué significan el primer 1 y la X? | 1 = generación Zen; X = mayor frecuencia |
| 15 | ¿Qué es una APU? | CPU con gráficos integrados (AMD) |
| 16 | En AMD, ¿qué indican G, U y E? | G = gráficos integrados; U = portátil de bajo consumo; E = bajo consumo |
| 17 | Socket de los Ryzen / de los FX | AM4 / AM3+ |
| 18 | ZIF significa | Fuerza de inserción cero (palanca deslizante) |
| 19 | En un socket LGA, los pines están en... | El socket (el micro solo tiene contactos) |
| 20 | ¿Qué gestiona el puente norte? | RAM, buses rápidos (AGP, PCIe) y FSB |
| 21 | ¿Qué gestiona el puente sur? | BIOS, USB, SATA, audio, Ethernet, PCI/ISA y bus LPC |
| 22 | Contactos de un DIMM DDR / DDR2 y DDR3 | 184 (2,5 V) / 240 (1,5 a 1,8 V) |
| 23 | Los SO-DIMM se usan en | Portátiles |
| 24 | El bus AGP se usa para | Tarjetas gráficas (un solo slot marrón, conectado al puente norte) |
| 25 | PCI Express es un bus... | En serie, punto a punto, por carriles x1, x4, x8, x16; admite conexión en caliente |
| 26 | Ancho de banda de un bus de 32 bits a 33,33 MHz | 133,33 MB/s |
| 27 | Conector principal de la fuente ATX | 20 o 24 pines |
| 28 | Conector de alimentación de una gráfica PCIe | PEG de 6 pines (75 W) u 8 pines (150 W) |
| 29 | Conector de la fuente para la disquetera | Berg de 4 pines |
| 30 | La fuente transforma... | Corriente alterna en continua de 5 a 12 V |
| 31 | Orden de partes de la fuente | Transformador, rectificador, filtro, regulador |
| 32 | Refrigeración que enfría una cara de una placa y calienta la otra | Peltier |
| 33 | Medidas del formato Mini-ITX / microATX / ATX | 170×170 mm / 244×244 mm / 305×244 mm |
| 34 | La pila de la placa mantiene | El CMOS (configuración de la BIOS y el reloj) |
| 35 | Autotest que hace la BIOS al arrancar | POST |
| 36 | ASCII usa... bits y da... caracteres | 7 bits, 128 (extendido: 8 bits y 256) |
| 37 | Unicode usa | 16 bits (2 bytes) |
| 38 | ¿Qué mide el hercio? | Ciclos por segundo (frecuencia de reloj) |
| 39 | Diferencia entre compilador e intérprete | El compilador traduce todo el programa antes y es más rápido; el intérprete analiza instrucción a instrucción y detecta antes los errores |
| 40 | Software de sistema frente a de aplicación | Sistema = sistema operativo, drivers, lenguajes; aplicación = procesadores de texto, hojas de cálculo, bases de datos |

### Preguntas cortas que pueden caer

- **Diferencia entre hardware y software:** el hardware son los componentes físicos y tangibles; el software, los componentes lógicos (programas, instrucciones y datos).
- **Diferencia entre RAM y ROM:** la RAM es de lectura y escritura, y los programas deben estar cargados en ella para ejecutarse; la ROM es de solo lectura y contiene los programas de arranque y datos del hardware.
- **Generaciones de ordenadores:** 1ª válvulas de vacío (ENIAC, UNIVAC), 2ª transistor, 3ª circuitos integrados, 4ª microprocesador y 5ª sistemas inteligentes (IA, sistemas expertos).
- **¿Por qué el ordenador trabaja en binario?** Sus circuitos solo tienen dos estados (encendido y apagado), y toda la información digital se reduce a combinaciones de 0 y 1.
- **Entrada, proceso y salida:** las tres fases del tratamiento de la información.

## 10. Erratas y cosas a tener en cuenta de tus apuntes

En el examen responde lo que diga tu profesor, pero estos puntos de los documentos no cuadran y conviene saberlo:

- **Unidad 1, octal ↔ binario:** el ejemplo 11011111,11111₂ aparece como 237,76₈, pero el resultado correcto es **337,76₈** (la propia tabla del ejemplo muestra 3, 3, 7). Comprobé que 11011111₂ = 223₁₀ = 337₈.
- **Unidad 1, Unicode:** dice "65.535 caracteres"; con 16 bits son **65.536** valores (el mayor es 65.535).
- **Unidad 1, Kb y KB:** el texto escribe Kb para kilobyte. Correcto: **KB = kilobyte** (1024 bytes) y **Kb = kilobit**. Tu presentación distingue además KB (1000 bytes) de KiB (1024 bytes).
- **Placa base I, ATX:** las diapositivas dicen que lo desarrolló IBM en 1995; en realidad fue Intel. Si preguntan, contesta lo de las diapositivas.
- **Familia Intel, 10ª generación:** el PDF dice H = "con gráficos integrados". En las demás generaciones del mismo PDF H = alto rendimiento en portátil; es la definición que se usa realmente.
- **Familia AMD, Ryzen:** el PDF dice que el primer número es el número de núcleos. En realidad es la **gama** (3, 5, 7, 9) y solo orienta sobre los núcleos. Para el examen puedes decir ambas cosas.
- **BTX:** no está en tus diapositivas aunque la pregunta 3 del cuestionario lo pide: la parte de BTX de esta guía es de conocimiento general. Si dispones de la diapositiva de BTX, compárala con mis datos.

**Lo que más te conviene practicar:** (1) la tabla de conversión a mano, con 10 números, (2) instalar el dual boot una vez entero, (3) la nomenclatura Intel y AMD con 5 modelos al azar cada uno, y (4) señalar componentes en una foto de placa.
