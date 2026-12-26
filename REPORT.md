# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **418** · ventana E (24 h) **404**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 459 · capturados **418 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 459 · capturados **404 (88%)** · sin cuotas 48 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 313 | +0.010 | [-0.120, +0.139] | 0.15 | 0.442 | -6.69% |
| A (A@D) | 2 | 231 | +0.035 | [-0.124, +0.194] | 0.43 | 0.334 | -5.04% |
| A (A@D) | 3 | 144 | +0.007 | [-0.192, +0.206] | 0.07 | 0.473 | -10.08% |
| B (B@D) | 1 | 325 | +0.089 | [-0.041, +0.220] | 1.35 | 0.090 | -5.65% |
| B (B@D) | 2 | 228 | +0.066 | [-0.083, +0.214] | 0.87 | 0.192 | -3.99% |
| B (B@D) | 3 | 161 | +0.031 | [-0.146, +0.208] | 0.35 | 0.365 | -0.76% |
| C (A@E) | 1 | 307 | +0.094 | [-0.120, +0.309] | 0.87 | 0.193 | -14.94% |
| C (A@E) | 2 | 207 | +0.121 | [-0.139, +0.380] | 0.92 | 0.180 | -7.89% |
| C (A@E) | 3 | 137 | +0.139 | [-0.181, +0.459] | 0.86 | 0.197 | -5.49% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (231/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (228/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (207/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.020, t = 1.15
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.15

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 51269 en 467 partidos · cambios de lesiones registrados: 3261

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._