# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **450** · ventana E (24 h) **434**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 491 · capturados **450 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 491 · capturados **434 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 338 | +0.009 | [-0.114, +0.132] | 0.14 | 0.444 | -5.17% |
| A (A@D) | 2 | 250 | +0.032 | [-0.119, +0.183] | 0.42 | 0.338 | -2.40% |
| A (A@D) | 3 | 158 | -0.006 | [-0.194, +0.182] | -0.07 | 0.526 | -8.46% |
| B (B@D) | 1 | 350 | +0.083 | [-0.043, +0.209] | 1.30 | 0.098 | -5.37% |
| B (B@D) | 2 | 246 | +0.061 | [-0.084, +0.206] | 0.83 | 0.204 | -4.10% |
| B (B@D) | 3 | 174 | +0.006 | [-0.163, +0.175] | 0.07 | 0.473 | -2.70% |
| C (A@E) | 1 | 327 | +0.040 | [-0.173, +0.253] | 0.37 | 0.357 | -13.15% |
| C (A@E) | 2 | 222 | +0.086 | [-0.164, +0.336] | 0.67 | 0.250 | -7.26% |
| C (A@E) | 3 | 151 | +0.086 | [-0.219, +0.391] | 0.56 | 0.289 | -5.41% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (250/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (246/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (222/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.90
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.10

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 54797 en 497 partidos · cambios de lesiones registrados: 3476

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._