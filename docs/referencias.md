# Referencias y fórmulas

Cálculos que usa Adonis y de dónde salen. Cuando una decisión es de diseño propio y no sale de un estudio, se dice.

[← Volver al README](../README.md)

## 1RM estimado

El 1RM es el peso máximo que podrías levantar una sola vez. Adonis lo estima con la **fórmula de Wathan**:

```
1RM = 100 × peso / (48.8 + 53.8 × e^(−0.075 × repeticiones))
```

- Con 1 repetición, el 1RM es el mismo peso.
- De 1 a 15 repeticiones se calcula normal. Con más de 15 se calcula como si fueran 15 y se muestra como un mínimo seguro («1RM ≥ X»).

**Por qué Wathan y no Epley o Brzycki:** las fórmulas no lineales, como Wathan y Mayhew, se han usado hasta con 15 repeticiones, mientras que las lineales se usan con menos de 10 (Reynolds et al., 2006). LeSuer et al. (1997) recomendaron Wathan para el press de banca y la sentadilla. Además, con muchas repeticiones las no lineales se aplanan y nunca dan valores absurdos.

| Fórmula | Ecuación | Tipo |
|---|---|---|
| **Wathan (elegida)** | 100 × peso / (48.8 + 53.8 × e^(−0.075 × reps)) | No lineal |
| Mayhew | 100 × peso / (52.2 + 41.9 × e^(−0.055 × reps)) | No lineal |
| Epley | peso × (1 + reps / 30) | Lineal |
| Brzycki | peso × 36 / (37 − reps) | Lineal |

## Rangos por grupo muscular

- Cada ejercicio tiene umbrales de Plata a Élite que dependen del **sexo** y del **peso corporal**, tomados de estándares de fuerza públicos. Bronce se obtiene con una serie válida.
- El rango de un grupo muscular es el mejor entre los ejercicios cuyo músculo principal es ese grupo, comparando el 1RM estimado contra el objetivo.
- Los rangos guardados nunca bajan.

## Calidad del sueño

```
calidad = 50 % regularidad + 50 % tiempo en cama
```

**Regularidad.** Por separado, se mide cuánto se desvía la hora de acostarse y la de levantarse de su promedio de los últimos 7 días. Cada desviación da un puntaje en línea recta y la regularidad es el promedio de los dos:

```
puntaje(desviación) = 100 × (1 − desviación / 720 min)
regularidad = (puntaje(acostarse) + puntaje(levantarse)) / 2
```

Se descartó el Sleep Regularity Index (Phillips et al., 2017) porque compara contra el día anterior y no contra el promedio de la persona. La regularidad es independiente de la duración del sueño, por eso se combinan como dos factores distintos.

**Tiempo en cama.** Vale 100 % dentro del rango recomendado por la National Sleep Foundation para la edad del perfil (Hirshkowitz et al., 2015):

| Edad | Rango recomendado |
|---|---|
| Menos de 18 años | 8 a 10 h |
| 18 a 64 años | 7 a 9 h |
| 65 años o más | 7 a 8 h |

Fuera del rango baja en línea recta hasta 0 %: en 4 horas si se duerme de menos y en 12 si se duerme de más.

*Decisiones de diseño de Adonis, no de un estudio:* la forma de la curva, los pesos de 50 % y 50 %, y medir tiempo en cama (de «Iniciar sueño» a «Ya me levanté») en vez de horas de sueño.

## Metabolismo y meta calórica

El gasto en reposo se calcula con la **ecuación de Mifflin-St Jeor** y se ajusta con la actividad y el objetivo del cuestionario inicial:

```
Hombres: 10 × peso (kg) + 6.25 × estatura (cm) − 5 × edad + 5
Mujeres: 10 × peso (kg) + 6.25 × estatura (cm) − 5 × edad − 161
```

Si la meta queda por debajo de un mínimo saludable, se ajusta y la app lo avisa. Un día cuenta como «en meta» si las calorías quedan dentro de ±10 % de la meta.

## Calorías de un alimento creado por el usuario

Se calculan con los factores generales de Atwater (FAO, 2003):

```
calorías por 100 g = 4 × proteína + 4 × carbohidratos + 9 × grasa
```

## Catálogos

- **Ejercicios:** 43 ejercicios curados de [hasaneyldrm/exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset), con animaciones de Gym Visual (licencia comprada).
- **Alimentos:** 200 alimentos en 10 categorías, por 100 g. Es una compilación aproximada con base en USDA FoodData Central, tablas del INCMNSZ y etiquetas nutrimentales. Se generó con ayuda de IA y una parte se revisó contra fuentes reales; por eso se presenta como aproximada.

## Citas

- Wathan, D. (1994). Load assignment. En T. R. Baechle (Ed.), *Essentials of Strength Training and Conditioning* (pp. 435–446). Human Kinetics.
- Mayhew, J. L., Ball, T. E., Arnold, M. D. y Bowen, J. C. (1992). Relative muscular endurance performance as a predictor of bench press strength in college men and women. *Journal of Applied Sport Science Research, 6*(4), 200–206.
- LeSuer, D. A., McCormick, J. H., Mayhew, J. L., Wasserstein, R. L. y Arnold, M. D. (1997). The accuracy of prediction equations for estimating 1-RM performance in the bench press, squat, and deadlift. *Journal of Strength and Conditioning Research, 11*(4), 211–213.
- Reynolds, J. M., Gordon, T. J. y Robergs, R. A. (2006). Prediction of one repetition maximum strength from multiple repetition maximum testing and anthropometry. *Journal of Strength and Conditioning Research, 20*(3), 584–592.
- Fischer, D., Klerman, E. B. y Phillips, A. J. K. (2021). Measuring sleep regularity: Theoretical properties and practical usage of existing metrics. *Sleep, 44*(10), zsab103. https://doi.org/10.1093/sleep/zsab103
- Phillips, A. J. K., Clerx, W. M., O'Brien, C. S., et al. (2017). Irregular sleep/wake patterns are associated with poorer academic performance and delayed circadian and sleep/wake timing. *Scientific Reports, 7*, 3216.
- Hirshkowitz, M., Whiton, K., Albert, S. M., et al. (2015). National Sleep Foundation's sleep time duration recommendations: Methodology and results summary. *Sleep Health, 1*(1), 40–43. https://doi.org/10.1016/j.sleh.2014.12.010
- Mifflin, M. D., St Jeor, S. T., Hill, L. A., Scott, B. J., Daugherty, S. A. y Koh, Y. O. (1990). A new predictive equation for resting energy expenditure in healthy individuals. *The American Journal of Clinical Nutrition, 51*(2), 241–247.
- FAO. (2003). *Food energy – methods of analysis and conversion factors* (FAO Food and Nutrition Paper 77).
