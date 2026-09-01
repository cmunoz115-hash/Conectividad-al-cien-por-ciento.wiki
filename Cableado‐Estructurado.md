# Cableado estructurado: cobre y fibra combinados

## Cobre — Par trenzado Cat6A

Cubre el **cableado horizontal** hacia los 300 puntos de datos: soporta 10GBase-T y PoE++ (necesario para cámaras y puntos de acceso), con enlace permanente ≤ 90 m más 10 m de patch cords, cumpliendo el límite de 100 m de la norma ANSI/TIA-568.

- Certificación por punto según categoría 6A, etiquetado normalizado (TIA-606).
- Canaleta perimetral y bandejas portacables independientes de energía y datos.

## Fibra óptica — Multimodo OM4

Cubre el **backbone entre edificios** (120 m) y los enlaces verticales dentro de cada edificio. A esta distancia, la fibra multimodo OM4 es suficiente y más económica que monomodo, sin sacrificar ancho de banda (10–40 Gbps).

- Dos rutas físicamente separadas entre Edificio A y B: eliminan el punto único de falla del enlace.
- Conectores LC/UPC, patch panels de fibra en cada cuarto técnico.

> Regla de diseño: **cobre para el último tramo** (usuario final, cámaras, APs) y **fibra para todo enlace troncal o entre edificios**, donde la distancia y la necesidad de inmunidad electromagnética lo justifican.

---
[[◀ Topología lógica|Topologia-Logica]] · [[Siguiente: Alta disponibilidad ▶|Alta-Disponibilidad]]
