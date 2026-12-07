# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **292** · ventana E (24 h) **293**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 333 · capturados **292 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 333 · capturados **293 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 209 | +0.014 | [-0.132, +0.161] | 0.19 | 0.423 | -7.92% |
| A (A@D) | 2 | 151 | +0.013 | [-0.170, +0.196] | 0.14 | 0.443 | -5.45% |
| A (A@D) | 3 | 96 | -0.104 | [-0.298, +0.090] | -1.07 | 0.856 | -9.05% |
| B (B@D) | 1 | 222 | -0.027 | [-0.170, +0.116] | -0.37 | 0.645 | -8.31% |
| B (B@D) | 2 | 155 | -0.026 | [-0.183, +0.132] | -0.32 | 0.627 | -4.34% |
| B (B@D) | 3 | 104 | -0.077 | [-0.245, +0.092] | -0.91 | 0.816 | -3.26% |
| C (A@E) | 1 | 215 | +0.205 | [-0.047, +0.456] | 1.61 | 0.055 | -22.79% |
| C (A@E) | 2 | 144 | +0.201 | [-0.098, +0.501] | 1.33 | 0.093 | -11.21% |
| C (A@E) | 3 | 95 | +0.179 | [-0.183, +0.540] | 0.98 | 0.164 | -5.64% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (151/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (155/500)** · SD observada 0.99 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (144/500)** · SD observada 1.82 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.011, t = -0.56
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.005, t = -0.25

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 34522 en 340 partidos · cambios de lesiones registrados: 2347

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._