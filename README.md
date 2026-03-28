El motor Monte Carlo: simula 1,000 trayectorias de 5 años por carrera, donde las crisis ocurren aleatoriamente en timing y severidad. El score final es el ingreso acumulado mediano + percentiles de riesgo.
Funcionamiento
Cómo funciona el modelo, explicado:
1. Parámetros de cada carrera — definidos con datos reales de INEGI ENOE, OCC Mundial e IMSS 2024: salario base, desviación estándar, tasa de desempleo normal y en crisis, y un income_crisis_factor (ICF). Ese ICF es la clave: turismo tiene 0.20 (colapso casi total) y enfermería tiene 1.30 (gana más en crisis sanitarias).
2. Generación de crisis — usa un Proceso de Poisson: cada mes hay una probabilidad pequeña de que empiece una crisis. Si empieza, dura un número aleatorio de meses alrededor de la media del slider. Esto replica cómo funcionan las crisis reales — impredecibles en timing pero modelables en distribución.
3. Cada mes de cada simulación — se calcula si la persona está empleada (dado su tasa de desempleo contextual), y si sí, su ingreso = salario base × tendencia compuesta × ruido gaussiano × ICF si hay crisis. El ingreso se acumula 60 meses.
4. Resilience Score — normaliza dos cosas: el ingreso acumulado mediano (55% del peso) y la estabilidad, medida como coeficiente de variación invertido (45%). Una carrera que gana mucho, pero con altísima volatilidad pierde puntos de estabilidad.
