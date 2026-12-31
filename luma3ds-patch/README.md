# Cambios de ZynkUI en Luma3DS

Código de los cambios que llevan `boot_zynkui.firm` y `boot_zynkui_es.firm`, con licencia GPLv3 (ver [`COPYING`](COPYING)).

| Archivo | Se aplica sobre |
| --- | --- |
| `zynkui-home-hook-v13.5.patch` | [Luma3DS v13.5](https://github.com/LumaTeam/Luma3DS/tree/v13.5) |
| `zynkui-home-hook-v13.5-spanish.patch` | [Luma3DS-Spanish v13.5](https://github.com/LopezTutoriales/Luma3DS-Spanish/tree/v13.5) |

```bash
git clone --branch v13.5 https://github.com/LumaTeam/Luma3DS
cd Luma3DS
git apply ../zynkui-home-hook-v13.5.patch
make
```
