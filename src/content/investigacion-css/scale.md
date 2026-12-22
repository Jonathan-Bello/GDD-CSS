---
id: "scale"
title: "scale"
description: "Escala para variantes de enemigos, énfasis visual y retroalimentación de impacto."
date: 2026-08-28
author: "jonathan-bello"
order: 9
---

## Definición

`scale` modifica el tamaño visual de un elemento sin redefinir su contenido. El juego cuenta con variantes de enemigos grandes y retroalimentación de escala ante daño o carga.

## Objetivo pedagógico y uso en juego

El jugador relaciona tamaño con lectura de riesgo: una variante escalada tiene presencia distinta y comunica que no todos los enemigos comparten las mismas condiciones visuales.

## Evidencia

![Captura del nivel de la Ciudadela con personajes y enemigos a escala visible.](/investigacion-css/ciudadela-enemigos.webp)

*La diferencia de tamaños entre elementos favorece la lectura de jerarquía y amenaza.*

**Estado:** Aplicación técnica. **Fuente interna:** `features/enemies/variants/css_flying_enemy_green_big.tscn`, `features/enemies/css_enemy_base.gd`. **Referencia:** [MDN: scale](https://developer.mozilla.org/en-US/docs/Web/CSS/scale).
