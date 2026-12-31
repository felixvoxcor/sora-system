# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **453** · ventana E (24 h) **437**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 494 · capturados **453 (92%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 494 · capturados **437 (88%)** · sin cuotas 50 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 341 | +0.015 | [-0.108, +0.137] | 0.24 | 0.407 | -5.45% |
| A (A@D) | 2 | 252 | +0.036 | [-0.114, +0.186] | 0.47 | 0.320 | -3.17% |
| A (A@D) | 3 | 159 | -0.006 | [-0.193, +0.181] | -0.07 | 0.526 | -9.03% |
| B (B@D) | 1 | 353 | +0.076 | [-0.048, +0.201] | 1.20 | 0.115 | -5.64% |
| B (B@D) | 2 | 249 | +0.052 | [-0.091, +0.196] | 0.72 | 0.237 | -4.49% |
| B (B@D) | 3 | 177 | -0.006 | [-0.173, +0.161] | -0.07 | 0.527 | -3.27% |
| C (A@E) | 1 | 330 | +0.042 | [-0.169, +0.254] | 0.40 | 0.346 | -13.37% |
| C (A@E) | 2 | 224 | +0.085 | [-0.163, +0.333] | 0.67 | 0.251 | -8.08% |
| C (A@E) | 3 | 152 | +0.079 | [-0.224, +0.382] | 0.51 | 0.304 | -6.03% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (252/500)** · SD observada 1.21 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (249/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (224/500)** · SD observada 1.88 -> efecto minimo detectable con n=500: 0.25 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.015, t = 0.94
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.06

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 55341 en 505 partidos · cambios de lesiones registrados: 3520

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._