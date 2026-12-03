
# ¿Dónde pierde dinero una cartera de préstamos?

**Análisis de riesgo crediticio y propuesta de política de aprobación · Lending Club, 2012–2015**

> La cartera rinde un 8,07% sobre lo prestado, pero el crecimiento de 2015 redujo el retorno de 10,95% a 6,35%: dentro de cada calificación, el riesgo subió y la tasa bajó al mismo tiempo.

![Retorno por calificación](imagenes/retorno_por_calificacion.png)

## Contexto

Escenario: soy analista del área de Riesgo de una plataforma de préstamos personales. La gerencia quiere entender qué genera la mora, si el precio del crédito compensa el riesgo y si conviene ajustar la política de aprobación.

Base: **589.488 préstamos** a 36 meses, originados entre 2012 y 2015, todos con resultado final conocido (pagados o dados de baja).

## Preguntas de negocio

1. ¿Cuál es la tasa de default y cómo evolucionó según el año de originación?
2. ¿Qué segmentos concentran la mora?
3. ¿La tasa de interés compensa el riesgo de cada segmento?
4. ¿Qué variables, conocidas al momento de la solicitud, predicen el default?
5. Si se ajusta la política de aprobación, ¿cuánto baja la mora y cuánto volumen se resigna?

## Datos y herramientas

- **Datos:** [Lending Club Loan Data (Kaggle)](https://www.kaggle.com/datasets/wordsforthewise/lending-club)
- **Python:** pandas, NumPy, matplotlib, scikit-learn
- **SQL:** DuckDB
- **Power BI:** dashboard en desarrollo

## Hallazgos clave

1. **La cartera es rentable.** Se prestaron 7.450,2 millones y se cobraron 8.051,6 millones netos de gastos de cobranza: un retorno de 8,07% sobre la vida de los préstamos.
2. **Un default no es una pérdida total.** De cada 100 dólares prestados a clientes que cayeron en default se recuperaron 62,6. Aun así, los defaults consumieron el 39% de la ganancia generada por los buenos pagadores.
3. **El riesgo alto no se paga.** Todas las calificaciones son rentables, pero el retorno es máximo en B (8,87%) y cae hasta G (3,32%), aunque un préstamo G tiene 7 veces más default que uno A.
4. **El crecimiento de 2015 erosionó el margen.** El capital prestado casi se triplicó entre 2013 y 2015, y el retorno cayó de 10,95% a 6,35%.
5. **La causa: más riesgo y menos precio dentro de cada calificación.** En los papeles la cartera se veía más segura (menos préstamos D a G), pero entre 2013 y 2015 el default subió en todas las calificaciones (D: de 20,4% a 26,2%) y la tasa bajó (D: de 18,66% a 16,64%). No es un efecto de medición: el recupero de 2015 es similar al de años anteriores.
6. **El score crediticio es la variable que más separa el riesgo.** Los clientes con score menor a 680 tienen 18,27% de default; los de 720 o más, 7,16%. Además, quienes no informan su antigüedad laboral tienen 20,52% de default, contra 14,03% del promedio.

![Deterioro dentro de cada calificación](imagenes/deterioro_2015.png)

## Modelo de riesgo

Regresión logística con 10 variables de la solicitud, entrenada con 2012–2014 y evaluada con 2015.

- **AUC de 0,646**, contra 0,679 de la calificación de Lending Club, que usaba el informe crediticio completo. El modelo captura el 82% de su mejora sobre el azar.
- **Confirma el deterioro de 2015:** esperaba un default de 13,79% y el real fue 14,89%.

## Recomendaciones

![Simulación de la política de aprobación](imagenes/simulacion_politica.png)

1. **Rechazar solo el tramo marginal.** Rechazar más clientes baja el default pero reduce la ganancia total, porque incluso los clientes riesgosos dejan ganancia. El 5% más riesgoso, en cambio, rinde apenas 2,7% sobre la vida del préstamo, probablemente por debajo del costo de fondeo. Rechazarlo baja el default de 14,89% a 14,14% y resigna solo el 1,6% del resultado.
2. **Revisar las tasas de las calificaciones C a E**, donde el riesgo subió más y el precio no acompañó.
3. **Monitorear el default por calificación y año de originación**, y recalibrar los modelos periódicamente: en 2015 el deterioro no se veía en los indicadores generales.

## Decisiones metodológicas

- **Solo préstamos maduros:** se excluyeron los vigentes, que subestimarían la mora.
- **Sin data leakage:** el modelo usa solo información disponible al momento de la solicitud. Pagos y recuperos se usan únicamente para medir rentabilidad.
- **Validación temporal:** entrenar con el pasado y evaluar con el año siguiente, como en una operación real.
- **Conciliación de datos:** se verificó que el total pagado ya incluye los recuperos, para no contarlos dos veces.
- **Datos faltantes como señal:** la antigüedad laboral faltante se mantuvo como categoría y resultó predictiva.

## Limitaciones

- Solo se observan clientes aprobados (sesgo de selección).
- El retorno es sobre la vida del préstamo, no anualizado, y no descuenta costo de fondeo ni comisiones.
- La simulación supone que rechazar clientes no cambia el comportamiento del resto.

## Estructura del repositorio

| Carpeta / archivo | Contenido |
|---|---|
| `notebooks/01-carga-y-recorte.ipynb` | Carga y definición de la población |
| `notebooks/02_limpieza_y_exploracion.ipynb` | Limpieza y primeras preguntas |
| `notebooks/03_rentabilidad.ipynb` | Rentabilidad y diagnóstico de 2015 |
| `notebooks/04_modelo_y_politica.ipynb` | Modelo de riesgo y simulación |
| `notebooks/05_consultas_sql.ipynb` | Consultas de negocio en SQL |
| `imagenes/` | Gráficos del README |

## Cómo reproducirlo

1. Descargar `accepted_2007_to_2018Q4.csv.gz` desde Kaggle y guardarlo en `data/`.
2. Ejecutar los notebooks en orden, del 01 al 05.

## English summary

Credit risk analysis of 589,488 Lending Club personal loans (2012–2015). The portfolio returns 8.07% on principal, but 2015 growth cut returns from 10.95% to 6.35% as default rose and interest rates fell within every grade. A logistic regression model (AUC 0.646) supports a recommendation to decline only the riskiest 5% of applicants and reprice grades C to E.

## Autor

**Dante González** · Contador Público · Business & Data Analyst
[LinkedIn](https://www.linkedin.com/in/dantegonzalezcontadornacional)