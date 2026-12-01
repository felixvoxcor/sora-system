# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **262** · ventana E (24 h) **266**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 303 · capturados **262 (86%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 303 · capturados **266 (88%)** · sin cuotas 30 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 191 | +0.037 | [-0.119, +0.193] | 0.46 | 0.322 | -7.19% |
| A (A@D) | 2 | 138 | +0.043 | [-0.151, +0.238] | 0.44 | 0.330 | -4.79% |
| A (A@D) | 3 | 88 | -0.068 | [-0.271, +0.134] | -0.67 | 0.747 | -11.52% |
| B (B@D) | 1 | 199 | -0.015 | [-0.171, +0.141] | -0.19 | 0.575 | -5.28% |
| B (B@D) | 2 | 139 | +0.000 | [-0.173, +0.173] | 0.00 | 0.500 | -1.41% |
| B (B@D) | 3 | 92 | -0.054 | [-0.239, +0.131] | -0.58 | 0.719 | +1.24% |
| C (A@E) | 1 | 199 | +0.201 | [-0.060, +0.462] | 1.52 | 0.065 | -24.22% |
| C (A@E) | 2 | 133 | +0.211 | [-0.100, +0.521] | 1.34 | 0.091 | -12.43% |
| C (A@E) | 3 | 87 | +0.161 | [-0.221, +0.543] | 0.84 | 0.202 | -3.55% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (138/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (139/500)** · SD observada 1.03 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (133/500)** · SD observada 1.81 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.006, t = -0.26
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.006, t = -0.28

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 30866 en 311 partidos · cambios de lesiones registrados: 2148

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._