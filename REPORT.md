# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **254** · ventana E (24 h) **260**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 295 · capturados **254 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 295 · capturados **260 (88%)** · sin cuotas 28 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 186 | +0.027 | [-0.132, +0.186] | 0.33 | 0.369 | -8.79% |
| A (A@D) | 2 | 135 | +0.030 | [-0.168, +0.227] | 0.30 | 0.383 | -5.49% |
| A (A@D) | 3 | 86 | -0.070 | [-0.277, +0.138] | -0.67 | 0.747 | -11.61% |
| B (B@D) | 1 | 193 | +0.000 | [-0.159, +0.159] | 0.00 | 0.500 | -5.26% |
| B (B@D) | 2 | 135 | +0.022 | [-0.152, +0.197] | 0.25 | 0.401 | +0.14% |
| B (B@D) | 3 | 89 | -0.034 | [-0.220, +0.153] | -0.36 | 0.640 | +2.56% |
| C (A@E) | 1 | 194 | +0.191 | [-0.075, +0.456] | 1.42 | 0.079 | -25.26% |
| C (A@E) | 2 | 130 | +0.185 | [-0.131, +0.501] | 1.16 | 0.125 | -13.37% |
| C (A@E) | 3 | 86 | +0.140 | [-0.244, +0.523] | 0.72 | 0.236 | -4.65% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (135/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (135/500)** · SD observada 1.03 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (130/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.007, t = -0.34
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.000, t = -0.00

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 29385 en 299 partidos · cambios de lesiones registrados: 2058

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._