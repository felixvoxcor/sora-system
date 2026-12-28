# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **433** · ventana E (24 h) **417**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 474 · capturados **433 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 474 · capturados **417 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 325 | +0.018 | [-0.107, +0.144] | 0.29 | 0.386 | -4.90% |
| A (A@D) | 2 | 242 | +0.041 | [-0.112, +0.194] | 0.53 | 0.298 | -3.10% |
| A (A@D) | 3 | 152 | +0.020 | [-0.171, +0.211] | 0.20 | 0.419 | -8.60% |
| B (B@D) | 1 | 336 | +0.092 | [-0.035, +0.219] | 1.43 | 0.077 | -5.38% |
| B (B@D) | 2 | 235 | +0.072 | [-0.073, +0.218] | 0.98 | 0.164 | -3.63% |
| B (B@D) | 3 | 166 | +0.036 | [-0.137, +0.210] | 0.41 | 0.341 | -1.46% |
| C (A@E) | 1 | 317 | +0.057 | [-0.159, +0.272] | 0.52 | 0.302 | -13.41% |
| C (A@E) | 2 | 214 | +0.107 | [-0.144, +0.359] | 0.84 | 0.201 | -7.33% |
| C (A@E) | 3 | 143 | +0.119 | [-0.190, +0.428] | 0.76 | 0.224 | -5.42% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (242/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (235/500)** · SD observada 1.13 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (214/500)** · SD observada 1.87 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.019, t = 1.16
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.10

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 52790 en 479 partidos · cambios de lesiones registrados: 3357

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._