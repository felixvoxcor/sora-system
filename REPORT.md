# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **349** · ventana E (24 h) **345**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 390 · capturados **349 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 390 · capturados **345 (88%)** · sin cuotas 38 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 256 | +0.008 | [-0.135, +0.151] | 0.11 | 0.457 | -10.61% |
| A (A@D) | 2 | 193 | +0.016 | [-0.161, +0.192] | 0.17 | 0.431 | -8.17% |
| A (A@D) | 3 | 123 | -0.033 | [-0.247, +0.182] | -0.30 | 0.618 | -13.45% |
| B (B@D) | 1 | 267 | +0.034 | [-0.106, +0.174] | 0.47 | 0.318 | -6.62% |
| B (B@D) | 2 | 185 | +0.022 | [-0.136, +0.179] | 0.27 | 0.393 | -3.38% |
| B (B@D) | 3 | 129 | -0.016 | [-0.198, +0.167] | -0.17 | 0.567 | -1.28% |
| C (A@E) | 1 | 258 | +0.167 | [-0.059, +0.392] | 1.45 | 0.074 | -22.36% |
| C (A@E) | 2 | 178 | +0.146 | [-0.117, +0.409] | 1.10 | 0.137 | -14.25% |
| C (A@E) | 3 | 119 | +0.134 | [-0.177, +0.446] | 0.85 | 0.197 | -10.36% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (193/500)** · SD observada 1.24 -> efecto minimo detectable con n=500: 0.17 pts
- Brazo B (B@D): **EN CURSO (185/500)** · SD observada 1.08 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (178/500)** · SD observada 1.78 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.013, t = 0.70
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.012, t = -0.65

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 42525 en 398 partidos · cambios de lesiones registrados: 2721

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._