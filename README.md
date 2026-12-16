# Simulador de Interferencia en Engranajes a Evolvente

Simulador web interactivo en HTML5/Canvas (sin dependencias externas) para visualizar el engrane de engranajes cilíndricos de dientes rectos con perfil a evolvente y analizar la condición geométrica de interferencia.

## Demo en línea

Una vez activado GitHub Pages, el simulador queda disponible en:

https://angeltomm.github.io/simulador-engranajes/

## Características

- Representación en tiempo real de las circunferencias fundamentales: exterior ($D_e$), primitiva ($D_p$), base ($D_b$) e interior o de raíz ($D_i$).
- Recta de engrane con punto primitivo ($P$), puntos de tangencia límite ($T_1$, $T_2$), inicio/fin de contacto ($A$, $B$) y ángulo de presión ($\phi$).
- Curva trocoidal exacta trazada por la cabeza del diente conjugado en la raíz del piñón y resaltado en tiempo real del solapamiento físico por interferencia.
- Controles interactivos para $\phi$ (con accesos rápidos a `14,5°`, `20°` y `25°`), número de dientes ($Z_1$, $Z_2$), módulo ($M$), velocidad/fase manual, grosor de líneas y activación de capas y áreas coloreadas.
- Cuatro vistas predefinidas (*Vista completa*, *Zoom en engrane*, *Zoom en $T_1$* y *Par de dientes*), zoom con rueda, arrastre, barra de escala en milímetros y tema claro/oscuro.
- Tabla de parámetros geométricos, número mínimo de dientes sin interferencia ($Z_{1,\min}$ para el par y frente a cremallera) y relación de contacto ($\varepsilon_\alpha$).
