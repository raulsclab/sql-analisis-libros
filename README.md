# Análisis de una base de datos de libros con SQL

Proyecto final del bootcamp de **Data Analyst de TripleTen**.

## Problema
Durante la pandemia más personas empezaron a leer en casa y varias startups crearon aplicaciones para amantes de los libros. Con la base de datos de un servicio de la competencia, el objetivo fue generar información para la **propuesta de valor de un nuevo producto**.

## Datos
Base de datos PostgreSQL con cinco tablas: `books` (1,000 libros), `authors` (636), `publishers` (340), `ratings` (6,456 calificaciones) y `reviews`.

## Qué hice
Escribí consultas SQL con `JOIN`, subconsultas, CTE (`WITH`), filtros y agregaciones para responder cinco preguntas de negocio:
1. ¿Cuántos libros se publicaron después del 1 de enero de 2000?
2. ¿Cuántas reseñas y qué calificación promedio tiene cada libro?
3. ¿Qué editorial publicó más libros de más de 50 páginas?
4. ¿Qué autor tiene la mejor calificación promedio (libros con al menos 50 calificaciones)?
5. ¿Cuántas reseñas escriben en promedio los usuarios que calificaron más de 50 libros?

## Resultados
- **819 de los 1,000 libros** se publicaron después del año 2000.
- Cada libro tiene en promedio **2.79 reseñas** y una calificación de **3.9**; el más reseñado no es el mejor calificado.
- **Penguin Books** es la editorial con más libros de más de 50 páginas (42).
- **J.K. Rowling/Mary GrandPré** tiene la mejor calificación promedio (4.28).
- Los 6 usuarios más activos escriben en promedio **24.33 reseñas**, frente a 17.46 del promedio general.

**Recomendaciones:** destacar libros populares y bien calificados, buscar acuerdos con las editoriales con más títulos (empezando por Penguin Books) y premiar a los lectores más activos.

## Entregables
- 📓 Notebook: [`analisis_libros_sql.ipynb`](analisis_libros_sql.ipynb) (las credenciales de la base de datos se reemplazaron por marcadores).

## Herramientas
SQL (PostgreSQL) · Python · pandas · SQLAlchemy

---
**Raúl Serapio Campos** · Data Analyst · [LinkedIn](https://www.linkedin.com/in/raul-serapio-campos-6250ba24a/) · raul.serapio.campos@gmail.com
