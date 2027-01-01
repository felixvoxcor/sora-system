# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **465** · ventana E (24 h) **445**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 506 · capturados **465 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 506 · capturados **445 (88%)** · sin cuotas 54 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 350 | +0.009 | [-0.111, +0.128] | 0.14 | 0.444 | -5.69% |
| A (A@D) | 2 | 259 | +0.031 | [-0.116, +0.177] | 0.42 | 0.339 | -2.83% |
| A (A@D) | 3 | 165 | -0.012 | [-0.193, +0.169] | -0.13 | 0.552 | -8.84% |
| B (B@D) | 1 | 360 | +0.081 | [-0.042, +0.203] | 1.29 | 0.099 | -5.91% |
| B (B@D) | 2 | 254 | +0.051 | [-0.090, +0.192] | 0.71 | 0.238 | -4.88% |
| B (B@D) | 3 | 180 | -0.006 | [-0.170, +0.159] | -0.07 | 0.526 | -2.78% |
| C (A@E) | 1 | 338 | +0.047 | [-0.159, +0.254] | 0.45 | 0.326 | -12.60% |
| C (A@E) | 2 | 229 | +0.087 | [-0.156, +0.331] | 0.71 | 0.240 | -6.79% |
| C (A@E) | 3 | 156 | +0.090 | [-0.207, +0.386] | 0.60 | 0.275 | -4.80% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (259/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (254/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (229/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.94
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.001, t = 0.03

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 56487 en 512 partidos · cambios de lesiones registrados: 3597

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._