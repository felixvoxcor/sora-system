# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **270** · ventana E (24 h) **274**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 311 · capturados **270 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 311 · capturados **274 (88%)** · sin cuotas 30 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 196 | +0.031 | [-0.123, +0.184] | 0.39 | 0.347 | -8.59% |
| A (A@D) | 2 | 143 | +0.035 | [-0.156, +0.226] | 0.36 | 0.359 | -6.79% |
| A (A@D) | 3 | 90 | -0.089 | [-0.292, +0.114] | -0.87 | 0.807 | -11.38% |
| B (B@D) | 1 | 205 | -0.015 | [-0.169, +0.139] | -0.19 | 0.574 | -6.21% |
| B (B@D) | 2 | 142 | -0.014 | [-0.185, +0.157] | -0.16 | 0.565 | -2.16% |
| B (B@D) | 3 | 94 | -0.074 | [-0.260, +0.111] | -0.80 | 0.786 | -0.92% |
| C (A@E) | 1 | 204 | +0.186 | [-0.070, +0.442] | 1.43 | 0.077 | -24.19% |
| C (A@E) | 2 | 136 | +0.199 | [-0.108, +0.505] | 1.28 | 0.101 | -12.94% |
| C (A@E) | 3 | 90 | +0.144 | [-0.230, +0.519] | 0.77 | 0.223 | -4.61% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (143/500)** · SD observada 1.15 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (142/500)** · SD observada 1.03 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (136/500)** · SD observada 1.81 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.007, t = -0.32
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.006, t = -0.27

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 31850 en 322 partidos · cambios de lesiones registrados: 2193

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._