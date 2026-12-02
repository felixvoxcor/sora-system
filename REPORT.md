# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **264** · ventana E (24 h) **268**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 305 · capturados **264 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 305 · capturados **268 (88%)** · sin cuotas 30 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 193 | +0.026 | [-0.130, +0.182] | 0.33 | 0.372 | -8.15% |
| A (A@D) | 2 | 140 | +0.029 | [-0.166, +0.223] | 0.29 | 0.386 | -6.15% |
| A (A@D) | 3 | 89 | -0.090 | [-0.295, +0.115] | -0.87 | 0.807 | -12.51% |
| B (B@D) | 1 | 201 | -0.025 | [-0.181, +0.131] | -0.31 | 0.623 | -6.22% |
| B (B@D) | 2 | 140 | -0.014 | [-0.188, +0.159] | -0.16 | 0.565 | -2.11% |
| B (B@D) | 3 | 93 | -0.075 | [-0.263, +0.112] | -0.80 | 0.786 | +0.15% |
| C (A@E) | 1 | 201 | +0.199 | [-0.060, +0.458] | 1.51 | 0.066 | -24.98% |
| C (A@E) | 2 | 135 | +0.207 | [-0.101, +0.516] | 1.33 | 0.093 | -13.73% |
| C (A@E) | 3 | 89 | +0.157 | [-0.221, +0.536] | 0.83 | 0.205 | -5.72% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (140/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (140/500)** · SD observada 1.04 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (135/500)** · SD observada 1.81 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.007, t = -0.34
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.007, t = -0.32

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 31214 en 314 partidos · cambios de lesiones registrados: 2189

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._