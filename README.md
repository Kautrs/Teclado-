TEA Layout (Serie G) — Distribución de teclado ergonómica diseñada desde cero para el español. Escribe con la calma y fluidez de una taza de té. Dominio Público (CC0).
# 🍵 TEA Layout (Teclado Ergonómico Adaptado)
### *Serie G — Diseño & Ingeniería Experimental*

> **"Escribir no debería sentirse como una carrera contra la fatiga, sino fluir con la calma y el ritmo de una buena taza de té."**

**TEA** es una distribución de teclado ortolineal/dividida diseñada desde cero para la estructura lingüística del **español**. A diferencia de QWERTY (creado en el siglo XIX para evitar atascos mecánicos) o de Colemak y Dvorak (optimizados originalmente para el inglés), TEA está construido en torno al **frente de Pareto** del idioma español: máxima alternancia de manos, mínimo choque de dedos y macros lingüísticas nativas.

---

## 📊 TEA frente a los estándares actuales (Métricas en Español)

Evaluado sobre un corpus literario y técnico en español, **TEA v4.0** supera a QWERTY, Colemak y Dvorak Español en los indicadores clave de velocidad y salud ergonómica:

| Métrica Ergonómica | QWERTY | Colemak | Dvorak ES | **TEA v4.0 (Pareto)** |
| :--- | :---: | :---: | :---: | :---: |
| **Uso de Fila Base (Home Row)** *(más es mejor)* | 33.9% | 71.0% | 74.5% | **75.2%** |
| **Bigramas mismo dedo (SFB)** *(menos es mejor)* | 10.20% | 4.18% | 4.18% | **3.45%** |
| **Alternancia de manos** *(más es mejor)* | 53.1% | 56.6% | 70.9% | **73.1%** |
| **Ahorro neto de pulsaciones** *(menos es mejor)* | 0% | 0% | 0% | **-16.8%** |

---

## ✨ Arquitectura y Filosofía de Diseño

1. **Separación Natural de Manos (73.1% de alternancia):** Consonantes principales a la izquierda (`D S R N T`) y vocales separadas en dedos independientes a la derecha (`E A O I`) para eliminar la fatiga en los índices y lograr un ritmo continuo sílaba a sílaba.
2. **Español Nativo (Cero parches):** La **tilde (`´`)** vive en el pulgar derecho y la **`Ñ`** tiene su propio espacio natural sin sacrificar signos de puntuación.
3. **Capas Inteligentes *Tap-Toggle*:**
   * **`Shift Derecho` (Capa Prefijos):** Un toque rápido la deja abierta para disparar bloques frecuentes como `que`, `por `, `con `, `sin `, `del `, `los `, `más `.
   * **`Alt` (Capa Dígrafos y Puentes):** Acceso directo en un solo golpe a `qui`, `ción`, `para `, `mente`, `ch`, `ll`, `rr`, `sh`, `¿`, `¡` y `ü`.
4. **Combos Simultáneos (Chords) y *Repeat Key*:**
   * Acordes rápidos de dos teclas vecinas (`E+A = el `, `S+R = es `, `N+T = en `, `O+I = Borrar`).
   * Tecla **`★ Repeat`** para duplicar la última letra o bloque sin golpear dos veces con el mismo dedo (`rr`, `ll`, `ee`, `oo`).
5. **Comparador en Vivo con `TAB`:** El simulador web incluido permite alternar instantáneamente entre **TEA**, **QWERTY** y **Colemak** con la tecla `TAB`, además de medir **PPM**, **teclas ahorradas** y mostrar un **mapa de calor** en tiempo real.

---

## 🚀 Pruébalo ahora (Sin instalar nada)

1. Descarga o abre el archivo [`index.html`](./index.html) en cualquier navegador moderno (o accede mediante GitHub Pages si está activado en este repositorio).
2. Empieza a escribir directamente en la caja negra.
3. Presiona **`TAB`** en cualquier momento para comparar tu velocidad entre **TEA**, **QWERTY** y **Colemak**.

---

## 🏛️ Sobre la Serie G y Autoría Moral

Este proyecto forma parte de la **Serie G**, una colección personal de invenciones, experimentos y diseños originales creados con el propósito de explorar soluciones más humanas, eficientes y elegantes a problemas cotidianos.

Este repositorio constituye **evidencia pública y cronológica de autoría intelectual y moral** de su creador.

---

## 📜 Licencia — Dominio Público (CC0 1.0)

El **Teclado TEA (TEA Layout)** se libera bajo la licencia **Creative Commons CC0 1.0 Universal (Dominio Público)**.

* **Eres completamente libre** de usarlo, copiarlo, modificarlo, adaptarlo a teclados físicos (QMK, ZMK, Kanata, AutoHotkey), incluirlo en sistemas operativos o distribuirlo sin pedir permiso y sin costo alguno.
* El único objetivo de esta obra es que **cualquier persona que escriba en español pueda disfrutarlo**.
