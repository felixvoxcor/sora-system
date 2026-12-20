# Reporte NBA CLV Lab (protocolo v1.2)

Partidos con snapshot + cierre + resultado: ventana D **377** · ventana E (24 h) **368**

## Cobertura de las ventanas (control de sesgo de seleccion)

- Ventana D (1-2 h antes): observados 418 · capturados **377 (90%)** · sin cuotas 10 · perdidos por el cron 17 · respaldo DX 14
- Ventana E (~24 h antes): observados 418 · capturados **368 (88%)** · sin cuotas 43 · perdidos por el cron 0
- Minimo exigido: 80% en cada ventana usada.

## CLV por brazo (puntos; positivo = la linea se movio hacia nuestro lado)

| Brazo | Umbral | n | CLV medio | IC 95% | t | p (1 cola) | ROI papel (informativo) |
|---|---|---|---|---|---|---|---|
| A (A@D) | 1 | 279 | -0.014 | [-0.152, +0.124] | -0.20 | 0.581 | -6.98% |
| A (A@D) | 2 | 208 | +0.019 | [-0.149, +0.187] | 0.23 | 0.411 | -5.57% |
| A (A@D) | 3 | 132 | -0.038 | [-0.243, +0.168] | -0.36 | 0.642 | -10.62% |
| B (B@D) | 1 | 291 | +0.072 | [-0.062, +0.207] | 1.06 | 0.146 | -4.46% |
| B (B@D) | 2 | 203 | +0.079 | [-0.075, +0.232] | 1.01 | 0.156 | -1.61% |
| B (B@D) | 3 | 142 | +0.042 | [-0.137, +0.221] | 0.47 | 0.321 | +1.73% |
| C (A@E) | 1 | 278 | +0.097 | [-0.124, +0.318] | 0.86 | 0.194 | -17.67% |
| C (A@E) | 2 | 188 | +0.085 | [-0.179, +0.349] | 0.64 | 0.263 | -9.63% |
| C (A@E) | 3 | 126 | +0.087 | [-0.229, +0.404] | 0.55 | 0.293 | -6.23% |

Decide SOLO el umbral 2 y el CLV; el ROI en papel no decide nada.

## Veredicto pre-registrado (umbral primario = 2 pts, alfa por brazo = 0.0167)

- Brazo A (A@D): **EN CURSO (208/500)** · SD observada 1.23 -> efecto minimo detectable con n=500: 0.16 pts
- Brazo B (B@D): **EN CURSO (203/500)** · SD observada 1.11 -> efecto minimo detectable con n=500: 0.15 pts
- Brazo C (A@E): **EN CURSO (188/500)** · SD observada 1.84 -> efecto minimo detectable con n=500: 0.24 pts

## Prueba de liderazgo en la ventana D (exploratoria)

- Movimiento snapshot->cierre ~ (modelo A - linea): pendiente 0.016, t = 0.86
- Movimiento snapshot->cierre ~ ajuste de lesiones: pendiente 0.003, t = 0.15

## Datos para el analisis de las 24 horas (exploratorio, no decide nada)

- Puntos de trayectoria de linea: 46149 en 425 partidos · cambios de lesiones registrados: 2969

_Esto es papel, no dinero. Ninguna cifra aqui autoriza apostar hasta cumplir FALSIFICATION.md._