# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **384** · ventana E (24 h) **375**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 425 · capturados **384 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 425 · capturados **375 (88%)** · sin cuotas 43 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 285 | -0.011 | [-0.148, +0.127] | -0.15 | 0.560 | -6.91% |
| A (A@D) | 2 | 212 | +0.028 | [-0.139, +0.196] | 0.33 | 0.370 | -5.54% |
| A (A@D) | 3 | 133 | -0.015 | [-0.224, +0.194] | -0.14 | 0.556 | -11.29% |
| B (B@D) | 1 | 297 | +0.061 | [-0.077, +0.198] | 0.87 | 0.194 | -6.39% |
| B (B@D) | 2 | 208 | +0.058 | [-0.103, +0.218] | 0.71 | 0.240 | -3.97% |
| B (B@D) | 3 | 146 | +0.021 | [-0.171, +0.212] | 0.21 | 0.416 | -1.06% |
| C (A@E) | 1 | 284 | +0.085 | [-0.135, +0.304] | 0.76 | 0.224 | -18.05% |
| C (A@E) | 2 | 191 | +0.084 | [-0.180, +0.347] | 0.63 | 0.266 | -10.04% |
| C (A@E) | 3 | 128 | +0.109 | [-0.205, +0.424] | 0.69 | 0.246 | -6.18% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (212/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (208/500)** · SD observada 1.17 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo C (A@E): **EN CURSO (191/500)** · SD observada 1.85 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.018, t = 0.95
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.07

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 46809 en 435 partidos · cambios de lesiones registrados: 2986

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._