# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **357** · ventana E (24 h) **352**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 398 · capturados **357 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 398 · capturados **352 (88%)** · sin cuotas 39 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 264 | -0.011 | [-0.154, +0.131] | -0.16 | 0.562 | -8.97% |
| A (A@D) | 2 | 197 | +0.020 | [-0.153, +0.194] | 0.23 | 0.409 | -7.15% |
| A (A@D) | 3 | 126 | -0.024 | [-0.234, +0.186] | -0.22 | 0.589 | -12.50% |
| B (B@D) | 1 | 274 | +0.051 | [-0.089, +0.191] | 0.72 | 0.236 | -5.50% |
| B (B@D) | 2 | 192 | +0.047 | [-0.111, +0.205] | 0.59 | 0.279 | -1.91% |
| B (B@D) | 3 | 134 | +0.022 | [-0.164, +0.209] | 0.24 | 0.406 | -0.70% |
| C (A@E) | 1 | 265 | +0.132 | [-0.091, +0.355] | 1.17 | 0.122 | -20.11% |
| C (A@E) | 2 | 181 | +0.133 | [-0.127, +0.392] | 1.01 | 0.157 | -12.46% |
| C (A@E) | 3 | 121 | +0.116 | [-0.193, +0.424] | 0.74 | 0.230 | -8.64% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (197/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (192/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (181/500)** · SD observada 1.77 -> efecto minimo detectable con n=500: 0.23 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.013, t = 0.72
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.005, t = -0.26

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 43158 en 411 partidos · cambios de lesiones registrados: 2790

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._