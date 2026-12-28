---
title: 'upscale-once: pasar fotos a HD en tu Mac sin dejar rastros'
summary: 'Un script de bash que baja un modelo de IA, duplica la resolución de una carpeta de fotos y borra todo lo que bajó.'
date: '2026-12-28'
draft: false
tags:
  - Bash
  - AI
  - CLI
  - MacOS
repoUrl: 'https://github.com/PatricioPoncini/upscale-once'
---

## ¿Qué es upscale-once?

upscale-once es un script de bash para Macs con Apple Silicon. Le pasás una carpeta de fotos, duplica el ancho y el alto de cada una con el modelo SeedVR2 3B y, cuando termina bien, borra el modelo.

## ¿Por qué lo hice?

Quería pasar fotos viejas a HD sin subirlas a un servicio online, y tenía ganas de probar un modelo de IA local. Pero es algo que uso cada tanto, y no quería dejar 7 GB ocupados.

## ¿Cómo funciona?

![El flujo de upscale-once](/photos/upscale-once-flow.svg)

- **Local:** las fotos nunca salen de tu Mac.
- **Limpio:** el modelo y los paquetes se bajan en una carpeta del proyecto, que se borra al final.
- **Retomable:** si se interrumpe, el próximo intento sigue con las fotos que faltan.
- **Seguro:** los originales no se modifican, y si algo falla el modelo se conserva.

## Cómo usarlo

```sh
brew install uv
git clone https://github.com/PatricioPoncini/upscale-once.git
cd upscale-once
./upscale.sh ~/Desktop/fotos
```

Los resultados quedan en `~/Desktop/fotos_hd`. Hacen falta unos 10 GB libres mientras corre, y por defecto saltea las fotos de más de 2,25 MP.

Con `--compare` se abre una página para comparar el antes y el después, y con `--try` probás con una sola foto antes de seguir con el resto.

## Tecnologías usadas

- **Bash**, compatible con la versión 3.2 que trae macOS
- **[mflux](https://github.com/filipstrand/mflux)**, para correr el modelo sobre MLX
- **[uv](https://docs.astral.sh/uv/)**, para ejecutar mflux sin instalarlo de forma permanente

Los problemas que aparecieron en el camino los cuento en [este post](/blog/upscaling-local-descartable).
