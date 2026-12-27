# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **421** · ventana E (24 h) **405**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 462 · capturados **421 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 462 · capturados **405 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 314 | +0.013 | [-0.116, +0.142] | 0.19 | 0.423 | -6.39% |
| A (A@D) | 2 | 232 | +0.039 | [-0.120, +0.197] | 0.48 | 0.315 | -4.63% |
| A (A@D) | 3 | 145 | +0.014 | [-0.184, +0.212] | 0.14 | 0.445 | -9.40% |
| B (B@D) | 1 | 327 | +0.092 | [-0.038, +0.221] | 1.39 | 0.082 | -5.08% |
| B (B@D) | 2 | 229 | +0.070 | [-0.078, +0.218] | 0.93 | 0.177 | -3.58% |
| B (B@D) | 3 | 161 | +0.031 | [-0.146, +0.208] | 0.35 | 0.365 | -0.76% |
| C (A@E) | 1 | 308 | +0.094 | [-0.119, +0.308] | 0.87 | 0.193 | -14.61% |
| C (A@E) | 2 | 208 | +0.120 | [-0.138, +0.378] | 0.92 | 0.180 | -7.43% |
| C (A@E) | 3 | 137 | +0.139 | [-0.181, +0.459] | 0.86 | 0.197 | -5.49% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (232/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (229/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (208/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.021, t = 1.18
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.13

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 51362 en 475 partidos · cambios de lesiones registrados: 3290

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._