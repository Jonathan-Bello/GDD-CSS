---
id: "fill"
title: "fill"
description: "Afinidad cromática de la munición y lectura de objetivos interactivos."
date: 2026-08-28
author: "jonathan-bello"
order: 1
---

## Definición

`fill` define el color de relleno de formas SVG. En el prototipo se traduce a una afinidad cromática que el jugador reconoce y aplica al construir munición.

## Objetivo pedagógico y uso en juego

Relacionar una propiedad visual con una decisión funcional: una bala con el valor correcto puede activar plataformas o dañar objetivos con la misma metadata. Los bloques destructibles usan `fill: red` y los enemigos voladores y plataformas registran afinidades azules.

## Evidencia

![Captura de exploración con elementos de color y objetivos del juego.](/investigacion-css/ciudadela-enemigos.webp)

*La captura permite observar la lectura cromática de elementos interactivos dentro de la Ciudadela.*

**Estado:** Mecánica activa. **Fuente interna:** `features/obstacles/css_destructible_block.gd`, `features/enemies/css_enemy_base.gd`. **Referencia:** [MDN: fill](https://developer.mozilla.org/en-US/docs/Web/CSS/fill).
