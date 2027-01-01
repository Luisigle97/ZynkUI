# Cómo usar ZynkUI Reparar SD

**[Descargar para Windows](https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Reparar_SD.exe)** · [Hacerlo a mano](#hacerlo-a-mano-sin-el-programa) · [English](README.en.md) · [Volver a ZynkUI](../../README.md)

Programa de Windows 10 y 11 para la tarjeta SD de la consola. No se instala: es un solo archivo .exe. Probado por el creador de ZynkUI con su propia SD: funciona bien. Antes de cambiar algo guarda una copia de esos archivos, así que puedes volver atrás.

Necesitas una 3DS o 2DS que ya tenga custom firmware (Luma3DS).

<img src="estado.png" alt="Página Estado del programa" width="700">

## Abrirlo

1. Apaga la consola, saca la SD y ponla en el PC.
2. Abre el .exe desde el PC, no desde la propia SD.
3. Si sale «Windows protegió su PC», pulsa «Más información» y «Ejecutar de todas formas». Sale porque el programa no está firmado.
4. Si no ves tu tarjeta arriba, pulsa «Buscar tarjetas».

## Instalar o actualizar ZynkUI

1. Entra en «Versiones» y pulsa «Instalar» en la que dice «La última».
2. Espera al mensaje «La SD está lista».
3. Pulsa «Expulsar», pon la SD en la consola y enciéndela.
4. La primera vez, ZynkUI instala también ZynkUI Manager y la consola se reinicia sola. No la apagues.

Si falta Luma3DS o es antiguo, el programa pone el 13.5 oficial. En ese caso la consola puede mostrar su configuración la primera vez: marca «Enable game patching» con A y pulsa START.

En una SD que la consola todavía no ha usado para instalar aplicaciones, ZynkUI Manager no puede quedar preparado. ZynkUI funciona igual. Si lo quieres, instala con FBI el archivo cias/ZynkUI_Manager.cia.

## Volver a una versión anterior

En «Versiones», pulsa «Volver a esta» en la que quieras. Tus carpetas, tu cuenta y tus ajustes se conservan.

## Qué se copia antes de cambiar algo

No hace falta copiar toda la SD. El programa guarda solo, antes de cada cambio, los archivos que va a tocar. Quedan en la SD, en `3ds/ZynkUI_copias`, en una carpeta con la fecha y la hora. Suelen ocupar unos 16 MB. Si no caben en la tarjeta, se quedan en el PC. ZynkUI Manager hace lo mismo desde la 5.9.2.

Para volver atrás, abre «Copias» y pulsa «Deshacer». Empieza por la más reciente.

Tus juegos, tus partidas y la carpeta `Nintendo 3DS` no se tocan. Si además quieres tu propia copia en el PC, basta con esto (es normal que falte algo de la lista):

- `boot.firm` y `boot.3dsx`
- `luma/config.ini` y la carpeta `luma/titles`
- la carpeta `3ds/ZynkUI`
- `cias/ZynkUI_Manager.cia`

No compartas la carpeta `3ds/ZynkUI`: dentro está tu cuenta de la Plaza.

Si Windows dice que la tarjeta tiene errores, copia también tus partidas antes de usar «Buscar errores», porque esa reparación puede quitar archivos dañados.

## Hacerlo a mano, sin el programa

Necesitas Luma3DS 13.5 y FBI en la consola.

**Instalar o actualizar**

1. Haz la copia de la lista de arriba.
2. Descarga `ZynkUI_Manager.cia` desde la [última versión](https://github.com/Luisigle97/ZynkUI/releases/latest).
3. Ponlo en la carpeta `cias` de la SD. Si no existe, créala.
4. Expulsa la SD, ponla en la consola y enciéndela.
5. Abre FBI, entra en SD > cias, elige el archivo y pulsa «Install CIA».
6. Abre ZynkUI Manager y elige «Instalar el menú HOME» o «Actualizar el menú HOME».
7. Pulsa R para reiniciar.

Si sigue saliendo el menú de Nintendo, enciende la consola con SELECT pulsado, marca «Enable game patching» con A y pulsa START.

**Volver a una versión anterior**

Haz lo mismo con el `ZynkUI_Manager.cia` de la [versión que quieras](https://github.com/Luisigle97/ZynkUI/releases). En ZynkUI Manager, la opción puede llamarse «Volver a la versión de este Manager».

**Volver al menú de Nintendo**

- Desde la consola: enciéndela con L + R + START pulsados, o elige «Volver al menú de Nintendo» en ZynkUI Manager.
- Desde el PC, si no pasa del logo: entra en `luma/titles` y busca las carpetas que tienen dentro `zynkui.txt`. En cada una, cambia el nombre de `code.bin` a `code.bin.off` y el de `exheader.bin` a `exheader.bin.off`. Cambia siempre los dos: con uno solo, la consola puede no arrancar. Para volver a ZynkUI, quita el `.off` a los dos.

**Deshacer un cambio a mano**

1. En `3ds/ZynkUI_copias`, abre la carpeta más reciente y luego `copia.txt`. Si alguna línea empieza por M, no sigas a mano: usa el programa.
2. Borra de la SD los archivos de las líneas que empiezan por N. Son los que no existían antes.
3. Copia todo lo que hay dentro de la carpeta `sd` a la raíz de la tarjeta y acepta reemplazar. Copia siempre todo, nunca un archivo suelto.
4. Para ir más atrás, repite con la carpeta anterior, en orden.

## Qué hace cada página

- **Estado:** revisa la tarjeta, Luma3DS y ZynkUI. «Reparar todo» arregla lo que se puede arreglar solo.
- **Versiones:** instala la última versión, vuelve a una anterior o usa un ZynkUI_Manager.cia que ya tengas.
- **Menú al encender:** elige si la consola abre ZynkUI o el menú de Nintendo, sin borrar nada.
- **Copias:** antes de cada cambio se guardan solo los archivos que se van a tocar, en la carpeta 3ds/ZynkUI_copias de la SD. «Deshacer» los vuelve a poner. También sirve para los cambios que hizo ZynkUI Manager desde la 5.9.2.
- **Herramientas, Buscar errores:** usa el comprobador de Windows para arreglar la tarjeta. Pide permiso de administrador.
- **Herramientas, Vaciar la caché:** sirve si faltan iconos o la lista de juegos sale mal.
- **Herramientas, Guardar un informe:** crea un texto para pedir ayuda en Discord. No incluye cuentas ni claves, pero sí los códigos de los juegos que abriste.

## Quitar ZynkUI

En «Estado» o en «Menú al encender», pulsa «Quitar ZynkUI». Vuelve el menú de Nintendo. No se tocan tus juegos, partidas ni fotos, y se quedan tu cuenta de la Plaza y las copias de partidas que hizo ZynkUI. El icono de ZynkUI Manager se borra en la consola: Configuración de la consola > Gestión de datos > Nintendo 3DS > Programas.

## Si algo falla

- **No se puede escribir en la tarjeta:** sube la pestaña LOCK del adaptador.
- **La tarjeta está en exFAT:** la consola solo lee FAT32. Copia todo al PC y dale formato FAT32.
- **Windows no dejó cambiar un archivo:** puede ser el antivirus o la protección de carpetas. Permite el programa y prueba otra vez.
- **Sigue fallando:** guarda un informe en Herramientas y mándalo en el canal de soporte de Discord.
