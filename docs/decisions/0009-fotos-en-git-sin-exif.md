# 0009. Fotos del devlog en git, achicadas y sin EXIF

- Estado: aceptada
- Fecha: 2026-12-04

## Contexto

El devlog lleva fotos, incluidos los errores. El repo es público y las fotos de celular traen
EXIF, a veces con la ubicación GPS.

## Opciones

- **En git, unos 1600 px, JPEG, sin EXIF.** Todo queda en el repo. Contra: el repo crece (unos
  60 MB por cada 200 fotos).
- **Git LFS.** Contra: cuotas del plan gratis no verificadas; otra herramienta que configurar.
- **Adjuntas en issues o PR.** Contra: dependen de GitHub.

## Decisión

Fotos en git, achicadas a unos 1600 px de lado, JPEG y sin EXIF, con una herramienta en `tools/`
que escribe el usuario.

## Cómo se verifica

`exiftool` sobre las fotos de `docs/devlog/` no muestra GPS ni datos de la cámara.
