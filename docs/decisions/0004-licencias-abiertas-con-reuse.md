# 0004. Licencias abiertas con REUSE

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

El repo es público y todo debe ser libre de usar. Conviven hardware, gateware, código, docs y fotos.

## Opciones

- **Permisivas por tipo:** CERN-OHL-P-2.0, MIT y CC BY 4.0. Contra: quien derive no está obligado
  a abrir lo suyo.
- **Copyleft:** CERN-OHL-S y GPL (no discutida). Contra: obliga a quien derive a abrir lo suyo,
  más restrictivo que "libre de usar".

## Decisión

CERN-OHL-P-2.0 para hardware y gateware, MIT para código y CC BY 4.0 para docs y fotos. Los
textos van en `LICENSES/` y la asignación por ruta en `REUSE.toml`.

## Cómo se verifica

`reuse lint` en `mise run check` y en la CI.
