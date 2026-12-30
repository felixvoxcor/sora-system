# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **447** · ventana E (24 h) **431**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 488 · capturados **447 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 488 · capturados **431 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 335 | +0.012 | [-0.111, +0.135] | 0.19 | 0.424 | -4.87% |
| A (A@D) | 2 | 247 | +0.036 | [-0.114, +0.187] | 0.48 | 0.317 | -1.97% |
| A (A@D) | 3 | 156 | +0.013 | [-0.176, +0.201] | 0.13 | 0.447 | -7.28% |
| B (B@D) | 1 | 347 | +0.086 | [-0.039, +0.212] | 1.35 | 0.088 | -5.09% |
| B (B@D) | 2 | 243 | +0.066 | [-0.079, +0.210] | 0.90 | 0.185 | -3.68% |
| B (B@D) | 3 | 172 | +0.023 | [-0.146, +0.192] | 0.27 | 0.393 | -1.56% |
| C (A@E) | 1 | 326 | +0.046 | [-0.167, +0.259] | 0.42 | 0.336 | -12.89% |
| C (A@E) | 2 | 221 | +0.095 | [-0.155, +0.345] | 0.75 | 0.228 | -6.84% |
| C (A@E) | 3 | 150 | +0.100 | [-0.206, +0.406] | 0.65 | 0.260 | -4.78% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (247/500)** · SD observada 1.20 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (243/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (221/500)** · SD observada 1.89 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.99
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.002, t = 0.12

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 54512 en 495 partidos · cambios de lesiones registrados: 3472

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._