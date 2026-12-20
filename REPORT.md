# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **374** · ventana E (24 h) **368**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 415 · capturados **374 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 415 · capturados **368 (89%)** · sin cuotas 40 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 277 | -0.014 | [-0.154, +0.125] | -0.20 | 0.581 | -7.68% |
| A (A@D) | 2 | 207 | +0.019 | [-0.149, +0.188] | 0.23 | 0.411 | -6.04% |
| A (A@D) | 3 | 131 | -0.038 | [-0.245, +0.169] | -0.36 | 0.642 | -11.40% |
| B (B@D) | 1 | 288 | +0.076 | [-0.059, +0.212] | 1.11 | 0.134 | -4.78% |
| B (B@D) | 2 | 202 | +0.084 | [-0.070, +0.238] | 1.08 | 0.141 | -2.06% |
| B (B@D) | 3 | 141 | +0.050 | [-0.130, +0.229] | 0.55 | 0.293 | +1.11% |
| C (A@E) | 1 | 278 | +0.097 | [-0.124, +0.318] | 0.86 | 0.194 | -17.67% |
| C (A@E) | 2 | 188 | +0.085 | [-0.179, +0.349] | 0.64 | 0.263 | -9.63% |
| C (A@E) | 3 | 126 | +0.087 | [-0.229, +0.404] | 0.55 | 0.293 | -6.23% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (207/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (202/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (188/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.86
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.20

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 45244 en 425 partidos · cambios de lesiones registrados: 2928

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._