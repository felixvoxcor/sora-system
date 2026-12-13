# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **323** · ventana E (24 h) **324**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 364 · capturados **323 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 364 · capturados **324 (89%)** · sin cuotas 33 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 235 | -0.004 | [-0.137, +0.128] | -0.06 | 0.525 | -9.18% |
| A (A@D) | 2 | 174 | -0.011 | [-0.174, +0.151] | -0.14 | 0.555 | -7.00% |
| A (A@D) | 3 | 111 | -0.144 | [-0.318, +0.029] | -1.65 | 0.949 | -14.45% |
| B (B@D) | 1 | 247 | -0.024 | [-0.156, +0.107] | -0.36 | 0.642 | -8.31% |
| B (B@D) | 2 | 172 | -0.023 | [-0.168, +0.121] | -0.32 | 0.624 | -6.07% |
| B (B@D) | 3 | 119 | -0.067 | [-0.220, +0.085] | -0.87 | 0.808 | -5.85% |
| C (A@E) | 1 | 240 | +0.167 | [-0.065, +0.398] | 1.42 | 0.079 | -22.88% |
| C (A@E) | 2 | 164 | +0.165 | [-0.109, +0.439] | 1.19 | 0.119 | -15.01% |
| C (A@E) | 3 | 107 | +0.131 | [-0.197, +0.459] | 0.79 | 0.215 | -12.69% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (174/500)** · SD observada 1.09 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo B (B@D): **EN CURSO (172/500)** · SD observada 0.96 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (164/500)** · SD observada 1.78 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.014, t = -0.78
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.001, t = -0.04

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 38843 en 370 partidos · cambios de lesiones registrados: 2510

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._