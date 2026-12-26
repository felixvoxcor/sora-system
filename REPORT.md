# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **416** · ventana E (24 h) **403**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 457 · capturados **416 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 457 · capturados **403 (88%)** · sin cuotas 47 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 311 | +0.010 | [-0.120, +0.139] | 0.15 | 0.442 | -6.69% |
| A (A@D) | 2 | 229 | +0.035 | [-0.125, +0.195] | 0.43 | 0.334 | -5.02% |
| A (A@D) | 3 | 144 | +0.007 | [-0.192, +0.206] | 0.07 | 0.473 | -10.08% |
| B (B@D) | 1 | 325 | +0.089 | [-0.041, +0.220] | 1.35 | 0.090 | -5.65% |
| B (B@D) | 2 | 228 | +0.066 | [-0.083, +0.214] | 0.87 | 0.192 | -3.99% |
| B (B@D) | 3 | 161 | +0.031 | [-0.146, +0.208] | 0.35 | 0.365 | -0.76% |
| C (A@E) | 1 | 306 | +0.092 | [-0.123, +0.306] | 0.84 | 0.201 | -14.66% |
| C (A@E) | 2 | 206 | +0.117 | [-0.144, +0.377] | 0.88 | 0.189 | -7.44% |
| C (A@E) | 3 | 137 | +0.139 | [-0.181, +0.459] | 0.86 | 0.197 | -5.49% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (229/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (228/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (206/500)** · SD observada 1.90 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.020, t = 1.14
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.17

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 50538 en 466 partidos · cambios de lesiones registrados: 3237

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._