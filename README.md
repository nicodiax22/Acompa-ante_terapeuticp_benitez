# Ana Gisele Benítez · Landing profesional

Landing estática para publicar en Vercel usando GitHub como repositorio fuente.

## Stack

- HTML, CSS y JavaScript estático.
- Sin build step.
- Sin dependencias externas ni CDN.

## Seguridad

- No contiene secrets ni deploy keys dentro del repo.
- Incluye Content Security Policy restrictiva en `index.html`.
- Incluye headers básicos de seguridad para Vercel en `vercel.json`.

## Deploy recomendado: Vercel

Configuración al importar el repositorio en Vercel:

- Framework Preset: `Other`
- Root Directory: `./`
- Build Command: vacío / none
- Output Directory: `./`
- Install Command: vacío / none

Slug sugerido del proyecto:

```txt
acompanante-terapeutico-benitez
```

URL esperada en Vercel:

```txt
https://acompanante-terapeutico-benitez.vercel.app
```

## Deploy anterior

El sitio también puede funcionar en GitHub Pages desde `main` / root, pero la URL pública mostraría `github.io` salvo que se conecte un dominio propio.
