# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **394** · ventana E (24 h) **383**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 435 · capturados **394 (91%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 435 · capturados **383 (88%)** · sin cuotas 45 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 293 | -0.010 | [-0.145, +0.124] | -0.15 | 0.560 | -6.16% |
| A (A@D) | 2 | 219 | +0.023 | [-0.140, +0.186] | 0.28 | 0.391 | -4.15% |
| A (A@D) | 3 | 137 | -0.007 | [-0.211, +0.196] | -0.07 | 0.528 | -9.67% |
| B (B@D) | 1 | 305 | +0.069 | [-0.066, +0.203] | 1.01 | 0.157 | -6.32% |
| B (B@D) | 2 | 216 | +0.069 | [-0.086, +0.225] | 0.88 | 0.189 | -3.96% |
| B (B@D) | 3 | 153 | +0.039 | [-0.145, +0.223] | 0.42 | 0.337 | -0.55% |
| C (A@E) | 1 | 291 | +0.069 | [-0.148, +0.285] | 0.62 | 0.266 | -16.78% |
| C (A@E) | 2 | 197 | +0.081 | [-0.176, +0.338] | 0.62 | 0.267 | -8.98% |
| C (A@E) | 3 | 132 | +0.091 | [-0.216, +0.397] | 0.59 | 0.279 | -6.20% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (219/500)** · SD observada 1.22 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (216/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (197/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.90
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.004, t = 0.24

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 47542 en 438 partidos · cambios de lesiones registrados: 3058

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._