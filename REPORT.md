# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **283** · ventana E (24 h) **284**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 324 · capturados **283 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 324 · capturados **284 (88%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 204 | +0.015 | [-0.135, +0.164] | 0.19 | 0.423 | -7.51% |
| A (A@D) | 2 | 148 | +0.014 | [-0.173, +0.200] | 0.14 | 0.443 | -6.08% |
| A (A@D) | 3 | 94 | -0.106 | [-0.304, +0.092] | -1.07 | 0.856 | -9.07% |
| B (B@D) | 1 | 215 | -0.023 | [-0.171, +0.124] | -0.31 | 0.622 | -7.95% |
| B (B@D) | 2 | 149 | -0.020 | [-0.184, +0.143] | -0.24 | 0.596 | -4.27% |
| B (B@D) | 3 | 99 | -0.071 | [-0.247, +0.106] | -0.80 | 0.786 | -2.18% |
| C (A@E) | 1 | 211 | +0.204 | [-0.052, +0.459] | 1.57 | 0.059 | -23.12% |
| C (A@E) | 2 | 141 | +0.206 | [-0.100, +0.511] | 1.33 | 0.093 | -12.01% |
| C (A@E) | 3 | 93 | +0.183 | [-0.185, +0.551] | 0.99 | 0.163 | -5.63% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (148/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (149/500)** · SD observada 1.01 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (141/500)** · SD observada 1.83 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.011, t = -0.56
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.004, t = -0.20

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 32912 en 327 partidos · cambios de lesiones registrados: 2284

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._