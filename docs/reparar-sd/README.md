# Cómo usar ZynkUI Reparar SD

**[Descargar para Windows](https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Reparar_SD.exe)** · [English](README.en.md) · [Volver a ZynkUI](../../README.md)

Programa de Windows 10 y 11 para la tarjeta SD de la consola. No se instala: es un solo archivo .exe.

> ✅ **Probado con una tarjeta real.** Luisigle97, autor de ZynkUI, lo usó con su propia tarjeta SD y todo fue bien. Cada tarjeta es distinta, así que copia antes al PC lo importante.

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
