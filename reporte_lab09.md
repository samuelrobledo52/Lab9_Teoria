# Laboratorio 9 - Simulacion del album real

## Portada

Universidad del Valle de Guatemala  
MM3014 Teoria de Probabilidades  
Laboratorio 9  
Etapa 5: Simulacion del album real  
Nombre: Samuel Robledo  
Carne: 241282  

## Introduccion

En este laboratorio se trabajo con el caso real del album del Mundial 2026. El album tiene 980 estampas diferentes y cada sobre trae 7 estampas. Como al comprar sobres pueden salir estampas repetidas, el proceso de llenar el album tiene bastante incertidumbre.

La simulacion ayuda a estimar que puede pasar en distintos escenarios: comprar hasta completar, usar un presupuesto fijo, intercambiar repetidas, comparar cajas contra sobres sueltos y cambiar la cantidad de estampas por sobre. La idea no es encontrar una respuesta exacta unica, sino entender el comportamiento promedio y el riesgo de cada estrategia.

## Metodologia

Se programaron simulaciones en Python usando `numpy`, `pandas` y `matplotlib`. En cada corrida se generan sobres al azar, tomando cada estampa como un numero entre 0 y 979. Luego se cuenta cuantas estampas unicas hay, cuantas son repetidas y si el album queda completo.

Para que los resultados sean reproducibles se uso la semilla `np.random.seed(2026)`. Las simulaciones mas pesadas usaron menos repeticiones, porque completar todo el album puede requerir muchos sobres. Las simulaciones de presupuesto fijo o sobres fijos usaron mas repeticiones porque son mas rapidas.

Parametros usados:

| Parametro | Valor |
|---|---:|
| Total de estampas diferentes | 980 |
| Estampas por sobre | 7 |
| Precio sobre individual | Q9.50 |
| Precio caja | Q975.00 |
| Sobres por caja | 104 |

## Pregunta 1

**Si compro sobres sin hacer intercambios, cuantos sobres necesito en promedio para completar el album real?**

Resultado principal:

| Medida | Valor |
|---|---:|
| Repeticiones | 800 |
| Sobres promedio | 1035.12 |
| Mediana de sobres | 1003.00 |
| Percentil 5 | 802.80 |
| Percentil 95 | 1360.00 |
| Repetidas promedio | 6265.86 |
| Costo promedio | Q9833.66 |

Grafica sugerida: `graficas/pregunta1_sobres_completar.png`

Interpretacion: En promedio se necesitan alrededor de 1035 sobres para completar el album sin intercambio. Esto representa cerca de Q9834 si todo se compra en sobres sueltos. Lo fuerte del resultado es ver cuantas repetidas aparecen: mas de 6200 en promedio. Esto era esperado hasta cierto punto, porque las ultimas estampas son las mas dificiles de conseguir.

## Pregunta 2

**Con un presupuesto de Q10,000, que tan cerca se llega de completar el album y cual es la probabilidad de completarlo?**

Resultado principal:

| Medida | Valor |
|---|---:|
| Repeticiones | 3000 |
| Sobres comprados | 1052 |
| Progreso promedio | 99.94% |
| Mediana de progreso | 100.00% |
| Percentil 5 | 99.80% |
| Percentil 95 | 100.00% |
| Estampas unicas promedio | 979.45 |
| Repetidas promedio | 6384.55 |
| Probabilidad de completar | 57.17% |

Grafica sugerida: `graficas/pregunta2_presupuesto.png`

Interpretacion: Con Q10,000 casi siempre se llega muy cerca del album completo, pero la probabilidad de terminarlo fue de aproximadamente 57%. Esto me parece interesante porque muestra que estar en 99% no garantiza completar. Puede faltar una estampa y el presupuesto ya no alcanza para seguir intentando.

## Pregunta 3

**Cuanto cambia el numero de sobres necesarios si se pueden cambiar repetidas por faltantes con tasas K = 3, K = 4 y K = 5?**

Resultado principal:

| K | Sobres promedio | Mediana | Percentil 5 | Percentil 95 | Costo promedio |
|---:|---:|---:|---:|---:|---:|
| 3 | 205.23 | 205.00 | 202.00 | 208.00 | Q1949.73 |
| 4 | 224.98 | 225.00 | 221.00 | 229.00 | Q2137.32 |
| 5 | 240.70 | 241.00 | 235.00 | 246.00 | Q2286.61 |

Grafica sugerida: `graficas/pregunta3_intercambio.png`

Interpretacion: El intercambio ayuda muchisimo. Incluso con K = 5, el numero promedio de sobres baja a cerca de 241, que es muchisimo menos que completar sin intercambio. Esto pasa porque las repetidas dejan de ser un problema tan grande y se convierten en una forma de conseguir faltantes.

## Pregunta 4

**Si tengo alrededor de Q9,750, conviene mas comprar 10 cajas o usar el mismo dinero en sobres sueltos?**

Resultado principal:

| Escenario | Sobres | Costo | Estampas unicas promedio | Repetidas promedio | Probabilidad de completar |
|---|---:|---:|---:|---:|---:|
| 10 cajas | 1040 | Q9750.00 | 979.42 | 6300.58 | 56.50% |
| Sobres sueltos con Q9,750 | 1026 | Q9747.00 | 979.36 | 6202.64 | 51.93% |

Grafica sugerida: `graficas/pregunta4_cajas_vs_sueltos.png`

Interpretacion: La caja conviene un poco mas porque da mas sobres por casi el mismo dinero. La diferencia no cambia totalmente el panorama, pero si sube la probabilidad de completar el album. Si alguien de verdad va a gastar cerca de Q9,750, comprar cajas parece una mejor estrategia que comprar todo suelto.

## Pregunta 5

**Si se compran 600 sobres, cuanto cambia el progreso si cada sobre trajera 6, 7 u 8 estampas?**

Resultado principal:

| Estampas por sobre | Estampas unicas promedio | Repetidas promedio | Progreso promedio |
|---:|---:|---:|---:|
| 6 | 955.06 | 2644.94 | 97.46% |
| 7 | 966.50 | 3233.50 | 98.62% |
| 8 | 972.67 | 3827.33 | 99.25% |

Grafica sugerida: `graficas/pregunta5_estampas_por_sobre.png`

Interpretacion: Una estampa mas por sobre si mejora el avance, pero tambien aumenta la cantidad de repetidas. Con 600 sobres, pasar de 6 a 7 estampas mejora bastante, y pasar de 7 a 8 tambien ayuda. Aun asi, el salto no es perfecto porque cuando el album ya esta muy avanzado muchas estampas nuevas terminan siendo repetidas.

## Conclusion final

El resultado mas claro del laboratorio es que llenar el album se vuelve dificil al final. Al inicio se avanza rapido, pero cuando ya faltan pocas estampas cada sobre tiene mayor probabilidad de traer repetidas.

Sin intercambio, el costo promedio para completar el album queda cerca de Q9834. Con Q10,000 se tiene una buena oportunidad de terminar, pero no es seguro. La estrategia que mas cambia el resultado es el intercambio, porque aprovecha las repetidas para conseguir faltantes. Tambien se observo que las cajas dan una ventaja pequena frente a sobres sueltos, y que aumentar las estampas por sobre mejora el avance, aunque no elimina el problema de las ultimas estampas.

En general, la simulacion ayuda a ver que no solo importa comprar muchos sobres, sino tambien la estrategia para manejar las repetidas.

## Uso de inteligencia artificial

Se utilizo inteligencia artificial como apoyo para organizar la estructura del notebook, revisar la redaccion del reporte y proponer una forma clara de implementar las simulaciones. Los resultados obtenidos fueron revisados e interpretados por el equipo.
