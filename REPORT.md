# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **257** · ventana E (24 h) **262**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 298 · capturados **257 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 298 · capturados **262 (88%)** · sin cuotas 29 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 189 | +0.037 | [-0.121, +0.195] | 0.46 | 0.322 | -7.19% |
| A (A@D) | 2 | 136 | +0.044 | [-0.154, +0.242] | 0.44 | 0.330 | -4.75% |
| A (A@D) | 3 | 86 | -0.070 | [-0.277, +0.138] | -0.67 | 0.747 | -11.61% |
| B (B@D) | 1 | 195 | -0.010 | [-0.169, +0.149] | -0.13 | 0.551 | -5.26% |
| B (B@D) | 2 | 136 | +0.007 | [-0.168, +0.183] | 0.08 | 0.467 | -0.60% |
| B (B@D) | 3 | 90 | -0.056 | [-0.245, +0.134] | -0.58 | 0.719 | +1.42% |
| C (A@E) | 1 | 196 | +0.204 | [-0.059, +0.468] | 1.53 | 0.064 | -24.06% |
| C (A@E) | 2 | 132 | +0.205 | [-0.108, +0.517] | 1.29 | 0.099 | -11.77% |
| C (A@E) | 3 | 87 | +0.161 | [-0.221, +0.543] | 0.84 | 0.202 | -3.55% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (136/500)** · SD observada 1.17 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (136/500)** · SD observada 1.04 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (132/500)** · SD observada 1.81 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.006, t = -0.27
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.005, t = -0.24

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 30198 en 310 partidos · cambios de lesiones registrados: 2130

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._