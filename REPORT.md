# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **333** · ventana E (24 h) **331**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 374 · capturados **333 (89%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 374 · capturados **331 (89%)** · sin cuotas 36 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 242 | +0.012 | [-0.123, +0.148] | 0.18 | 0.429 | -9.45% |
| A (A@D) | 2 | 180 | +0.017 | [-0.150, +0.184] | 0.20 | 0.422 | -6.93% |
| A (A@D) | 3 | 116 | -0.086 | [-0.275, +0.103] | -0.90 | 0.816 | -13.23% |
| B (B@D) | 1 | 254 | +0.004 | [-0.129, +0.136] | 0.06 | 0.477 | -7.88% |
| B (B@D) | 2 | 176 | -0.017 | [-0.160, +0.126] | -0.24 | 0.593 | -4.99% |
| B (B@D) | 3 | 122 | -0.066 | [-0.216, +0.085] | -0.86 | 0.805 | -5.06% |
| C (A@E) | 1 | 246 | +0.154 | [-0.074, +0.383] | 1.33 | 0.093 | -22.43% |
| C (A@E) | 2 | 169 | +0.148 | [-0.124, +0.420] | 1.08 | 0.142 | -14.13% |
| C (A@E) | 3 | 111 | +0.117 | [-0.209, +0.444] | 0.71 | 0.239 | -10.67% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (180/500)** · SD observada 1.14 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (176/500)** · SD observada 0.96 -> efecto minimo detectable con n=500: 0.13 pts
- Brazo C (A@E): **EN CURSO (169/500)** · SD observada 1.79 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.003, t = -0.15
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.008, t = -0.46

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 40549 en 382 partidos · cambios de lesiones registrados: 2615

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._