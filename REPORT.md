# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **266** · ventana E (24 h) **270**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 307 · capturados **266 (87%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 307 · capturados **270 (88%)** · sin cuotas 30 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 195 | +0.031 | [-0.124, +0.185] | 0.39 | 0.347 | -8.12% |
| A (A@D) | 2 | 142 | +0.035 | [-0.157, +0.227] | 0.36 | 0.359 | -6.14% |
| A (A@D) | 3 | 90 | -0.089 | [-0.292, +0.114] | -0.87 | 0.807 | -11.38% |
| B (B@D) | 1 | 202 | -0.025 | [-0.180, +0.130] | -0.31 | 0.623 | -5.75% |
| B (B@D) | 2 | 141 | -0.014 | [-0.187, +0.158] | -0.16 | 0.565 | -1.47% |
| B (B@D) | 3 | 93 | -0.075 | [-0.263, +0.112] | -0.80 | 0.786 | +0.15% |
| C (A@E) | 1 | 203 | +0.192 | [-0.065, +0.449] | 1.47 | 0.071 | -24.76% |
| C (A@E) | 2 | 136 | +0.199 | [-0.108, +0.505] | 1.28 | 0.101 | -12.94% |
| C (A@E) | 3 | 90 | +0.144 | [-0.230, +0.519] | 0.77 | 0.223 | -4.61% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (142/500)** · SD observada 1.16 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo B (B@D): **EN CURSO (141/500)** · SD observada 1.04 -> efecto minimo detectable con n=500: 0.14 pts
- Brazo C (A@E): **EN CURSO (136/500)** · SD observada 1.81 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente -0.006, t = -0.27
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente -0.008, t = -0.37

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 31230 en 314 partidos · cambios de lesiones registrados: 2191

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._