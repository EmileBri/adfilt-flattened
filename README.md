# adfilt-flattened

Versión aplanada de AnnoyancesList de [DandelionSprout/adfilt](https://github.com/DandelionSprout/adfilt), con todas las directivas `!#include` resueltas y fusionadas en un solo archivo.

Los bloqueadores de anuncios (Brave, AdGuard, uBO) no resuelven `!#include` en listas personalizadas de terceros, solo en listas empaquetadas por el proveedor. Este repositorio reúne los includes en un único archivo de texto plano y lo regenera cada día mediante GitHub Actions.

## Uso en Brave

En `brave://settings/shields/filters`, dentro de la opción Add custom filter list, agrega esta URL:

```text
https://raw.githubusercontent.com/EmileBri/adfilt-flattened/main/AnnoyancesList_merged.txt
```

## Cómo funciona

- `scripts/merge.py` descarga de forma recursiva la lista raíz y cada `!#include`, normalizando la codificación de URL porque las rutas del repositorio fuente mezclan `%20` con caracteres Unicode sin codificar.
- `.github/workflows/update-filterlist.yml` ejecuta el proceso cada día a las 06:00 UTC (o de forma manual con `workflow_dispatch`) y confirma cambios solo cuando el archivo varía.

## Licencia y atribución

La licencia MIT de este repositorio cubre `scripts/merge.py` y el flujo de trabajo en `.github/workflows/`. Las reglas contenidas en `AnnoyancesList_merged.txt` provienen del proyecto original [DandelionSprout/adfilt](https://github.com/DandelionSprout/adfilt) y conservan su atribución y licencia correspondientes.
