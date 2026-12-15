# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **336** · ventana E (24 h) **334**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 377 · capturados **336 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 377 · capturados **334 (89%)** · sin cuotas 36 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 245 | +0.012 | [-0.122, +0.146] | 0.18 | 0.429 | -8.16% |
| A (A@D) | 2 | 183 | +0.016 | [-0.148, +0.181] | 0.20 | 0.422 | -5.25% |
| A (A@D) | 3 | 118 | -0.085 | [-0.270, +0.101] | -0.90 | 0.816 | -11.37% |
| B (B@D) | 1 | 257 | +0.004 | [-0.127, +0.135] | 0.06 | 0.477 | -6.67% |
| B (B@D) | 2 | 179 | -0.017 | [-0.157, +0.123] | -0.24 | 0.593 | -3.30% |
| B (B@D) | 3 | 125 | -0.064 | [-0.211, +0.083] | -0.86 | 0.805 | -2.64% |
| C (A@E) | 1 | 249 | +0.169 | [-0.059, +0.396] | 1.46 | 0.073 | -21.11% |
| C (A@E) | 2 | 172 | +0.169 | [-0.100, +0.438] | 1.24 | 0.109 | -12.37% |
| C (A@E) | 3 | 114 | +0.149 | [-0.173, +0.471] | 0.92 | 0.180 | -8.10% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (183/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (179/500)** · SD observada 0.95 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (172/500)** · SD observada 1.79 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.003, t = -0.16
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.008, t = -0.46

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 40556 en 383 partidos · cambios de lesiones registrados: 2616

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._