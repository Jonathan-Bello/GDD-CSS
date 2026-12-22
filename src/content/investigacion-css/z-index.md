---
id: "z-index"
title: "z-index"
description: "Jerarquía de capas como desafío de identificación y contrarrespuesta de combate."
date: 2026-08-28
author: "jonathan-bello"
order: 6
---

## Definición

`z-index` establece el orden de apilamiento de elementos posicionados. La investigación lo vincula con enemigos que se integran entre capas del escenario para alterar su prioridad visual.

## Objetivo pedagógico y uso en juego

El enemigo asociado a `z-index` requiere que el jugador escriba la propiedad en su munición para contrarrestar la jerarquía de capas y exponerlo al daño. Así, la profundidad visual deja de ser decoración y se convierte en una condición de combate.

## Evidencia

![Captura de la Ciudadela con múltiples capas verticales y elementos superpuestos.](/investigacion-css/ciudadela-enemigos.webp)

*La superposición de arquitectura, plataformas y personajes ilustra el problema de lectura que aborda la mecánica.*

**Estado:** Mecánica activa. **Fuente interna:** `features/enemies/css_enemy_base.gd`, `features/enemies/variants/css_flying_enemy_background_decoy.tscn`. **Referencia:** [MDN: z-index](https://developer.mozilla.org/en-US/docs/Web/CSS/z-index).
