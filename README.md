# Análisis de prueba A/B para nuevo embudo de pago
## Descripción del Proyecto
Este es un proyecto de análisis de pruebas A/B para una tienda en línea internacional. La situación es que los analistas anteriores no completaron el trabajo y debo retomarlo y finalizarlo.
## Contexto del Negocio
La prueba a realizar:
-	Objetivo: Probar un sistema de recomendaciones mejorado
-	Grupos: A (control) vs B (nuevo embudo de pago)
-	Período: Diciembre 2020 - Enero 2021
-	Audiencia: 15% de nuevos usuarios de la región EU
## ¿Qué se espera que logres?
Resultado esperado: Mejorar la conversión en cada etapa del embudo:
-	product_page → product_cart → purchase
-	Meta: al menos 10% de aumento en cada etapa
### ¿Qué habilidades se manejaron en este proyecto?
1.	Análisis exploratorio de datos (EDA)
2.	Análisis de embudos de conversión
3.	Pruebas estadísticas (prueba z)
4.	Interpretación de resultados A/B

## Conclusión
Durante el análisis exploratorio EDA observamos que no obtuvimos las participantes esperadas para la prueba, se esperaban al menos 6000 y obtuvimos ~5000. Los días de mayor actividad en la página fueron los lunes y martes y el flujo del embudo esperado seria así:

                      - Login → Product page → Product cart → Purchase
                        
También se esperaba que hubiera al menos un 10% de aumento en el grupo B vs grupo A y no ocurrio. Un patrón que se observo es que 'purchase' obtuvo mas conversión que 'product cart', una explicacion podría ser que hubo mas compras de un solo articulo, donde fueron directamente a pagar que los usuarios que agregaron productos al carrito y siguieron observando otros articulos. Posteriormente se hizo una prueba estadística Z-test para ver si esas diferencias son significativas.

Los resultados de la prueba Z nos arrojaron los siguientes resultados:                     Estadístico Z: 2.1240
Valor p: 0.0337

El estadístico Z mide que tan raro o inusual es un resultado, en nuestro caso esto nos indica que tenemos una diferencia en las proporciones de los usuarios que convirtieron para 'purchase entre el grupo A y el grupo B. Nuestro intervalo de confianza es de alpha=0.05 y el valor-P mostro nuevamente una diferencia entre estos grupos.
Esto sugiere que sí hay diferencias significativas entre los grupos, por lo que aceptamos nuestra hipótesis alternativa:

Hipótesis alternativa (H1): Sí hay diferencia en las proporciones de conversión.

Sin embargo, aunque hay diferencias estadísticamente signifícativas, las tasas de conversion más altas se presentaron en el grupo control A, por lo que no recomendamos el nuevo sistema que se implemento para el grupo B.
Dos observaciones a tener en cuenta, uno, la prueba fue lanzada en fin de año cuando los hábitos de consumo cambian y no sabemos si el nuevo sistema fue diseñado para temporadas o para compras habituales, y dos, como mencione al inicio, es que no obtuvimos el número minímo de participantes para la prueba, esto pudo impactar en:

- La potencia estadística del test
- La precisión de las estimaciones
- La capacidad de detectar diferencias reales entre grupos
