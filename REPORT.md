# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **310** · ventana E (24 h) **311**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 351 · capturados **310 (88%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 351 · capturados **311 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 225 | -0.009 | [-0.147, +0.129] | -0.13 | 0.550 | -8.52% |
| A (A@D) | 2 | 166 | -0.018 | [-0.188, +0.152] | -0.21 | 0.583 | -7.10% |
| A (A@D) | 3 | 108 | -0.148 | [-0.327, +0.030] | -1.65 | 0.949 | -12.08% |
| B (B@D) | 1 | 238 | -0.025 | [-0.161, +0.111] | -0.37 | 0.643 | -7.26% |
| B (B@D) | 2 | 165 | -0.030 | [-0.181, +0.120] | -0.40 | 0.654 | -4.37% |
| B (B@D) | 3 | 113 | -0.080 | [-0.239, +0.080] | -0.99 | 0.837 | -4.19% |
| C (A@E) | 1 | 230 | +0.174 | [-0.067, +0.415] | 1.42 | 0.078 | -23.64% |
| C (A@E) | 2 | 159 | +0.157 | [-0.125, +0.439] | 1.10 | 0.136 | -13.54% |
| C (A@E) | 3 | 104 | +0.125 | [-0.212, +0.462] | 0.74 | 0.232 | -10.17% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (166/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (165/500)** · SD observada 0.98 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (159/500)** · SD observada 1.80 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.015, t = -0.81
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.07

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 37210 en 356 partidos · cambios de lesiones registrados: 2447

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._