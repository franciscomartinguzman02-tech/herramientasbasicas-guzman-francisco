# Análisis de Datos: Educación en el Mundo (1990–2025)

**Autor:** Guzmán, Francisco Martín | **Curso:** Herramientas básicas para el Análisis de Datos (UTN BA) | **Cohorte:** Curso 186376

## Objetivo y preguntas
Este trabajo analiza la evolución de los años promedio de escolarización en adultos (25+) entre 1990 y 2025 a partir de `schooling_limpio.csv` (7.239 registros auditados, separando `Pais` de `Region_o_grupo`):
1. ¿Cómo cambió la escolarización promedio entre 1990 y 2025 según grupos de ingreso y cuál fue su dispersión global?
2. ¿Qué países lideraron el ranking de escolarización promedio en 2025 (con Alemania, Islandia y Suiza al frente)?
3. ¿Cuáles registraron el mayor y menor crecimiento absoluto entre 1990 y 2025 (contraste entre Emiratos Árabes Unidos, Malí y Estados Unidos)?

## Metodología y estructura del notebook
El análisis en Google Colab sigue este orden: **Planteamiento del trabajo**, carga con **Numpy** y **Pandas**, revisión de **Base de datos**, **Limpieza de datos** (incluyendo *Validación de rango y valores*), **Exploración y visualización** y **Conclusiones**. En el informe web de Power BI se mantuvo la trazabilidad usando **Promedio** de `PROMEDIO DE AÑOS DE ESCOLARIZACIÓN` (evitando sumas) y la misma distinción entre entidades y regiones; en la comparación 1990–2025 se priorizó la lectura directa de ambos extremos sin cálculos extra en el editor web.

## Repositorio
- Datos crudos: `data/raw/` | Datos limpios: `data/processed/` | Notebook: `notebooks/` | Dashboard: `dashboard/`

## Enlaces y fuentes
- **Dashboard en Power BI:** https://app.powerbi.com/links/4eQwpgd3QD?ctid=4c818f79-ab84-4552-9b7c-2fe715b0d0d5&pbi_source=linkShare&bookmarkGuid=362f8f2e-1ed5-41e6-999c-c4fd6351ea48 
- **Datos:** UNDP / Our World in Data — *Average years of schooling among adults* ([https://ourworldindata.org/](https://ourworldindata.org/grapher/years-of-schooling?metric_type=average_years_schooling&level=all&sex=both))
- **Documentación:** https://learn.microsoft.com/power-bi/
