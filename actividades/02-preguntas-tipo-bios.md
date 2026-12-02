# Actividad 2: Preguntas tipo de BIOS (resueltas)

Respuestas a las 7 preguntas del PDF "Preguntas tipo BIOS".

## 1. ¿Qué es la BIOS?

La **BIOS** (*Basic Input/Output System*) es un programa grabado en un chip de la placa base. Se ejecuta al encender el ordenador, comprueba el hardware, contiene la información de los componentes y da paso al sistema operativo.

## 2. Tipos de BIOS

- **Por fabricante:** AMI, Award y Phoenix.
- **Por el tipo de chip donde se guarda:** ROM, PROM, EPROM, EEPROM y **Flash** (la actual, que se puede actualizar por software).
- La **UEFI** es el sustituto moderno de la BIOS.

## 3. ¿Cuáles son los pasos del arranque de la BIOS?

1. Al pulsar el botón de encendido, la fuente da tensión estable y se pone en marcha la CPU.
2. La CPU ejecuta el programa de la **BIOS** guardado en la ROM de la placa.
3. El **POST** (*Power-On Self Test*) comprueba CPU, memoria RAM, vídeo, teclado y demás dispositivos. Si hay error, avisa con pitidos o mensajes.
4. La BIOS lee la configuración guardada en el **CMOS** e inicializa los dispositivos.
5. Busca el dispositivo de arranque según el **orden de arranque** (disco, USB, CD...).
6. Carga el **gestor de arranque** desde el sector de arranque del disco, y este carga el **sistema operativo** en la RAM.

## 4. Define el chip CMOS

Es una memoria de **baja potencia y volátil**, alimentada por una **pila** (CR2032), que guarda la configuración de la BIOS: fecha y hora, orden de arranque y parámetros de discos y RAM. Si se agota la pila o se hace un *clear CMOS*, se pierde y vuelve a los valores de fábrica.

## 5. ¿Qué es la UEFI y qué ventajas tiene?

La **UEFI** (*Unified Extensible Firmware Interface*) es el sustituto moderno de la BIOS. Ventajas:

- Interfaz gráfica que se maneja con el ratón.
- Arranque más rápido.
- Funciona en 32 o 64 bits.
- Admite discos **GPT** de más de 2,2 TB.
- **Secure Boot**: solo arranca software firmado.
- Soporte de red antes de cargar el sistema.
- Actualizaciones más sencillas.

## 6. ¿Qué pasa si se escucha 1 tono corto?

En una BIOS **Award o Phoenix**, el POST ha terminado **correctamente** y el equipo arranca con normalidad. En una **AMI**, un solo pitido corto indica un fallo de refresco de la memoria DRAM. La respuesta estándar, si no te indican el fabricante, es que **todo está bien**.

## 7. ¿Qué ocurre si encuentra algún error?

Si el error es grave, el POST **detiene el arranque** y lo avisa con una **serie de pitidos**, cuyo patrón indica el componente que falla (RAM, vídeo, teclado...). Si el vídeo ya funciona, muestra un **mensaje de error en pantalla**. Otros errores no graves permiten seguir pidiendo pulsar una tecla (por ejemplo F1).
