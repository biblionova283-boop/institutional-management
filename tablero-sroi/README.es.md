[English](README.md) · **Español**

<p align="center"><img src="../assets/ficha.svg" alt="" width="100%"></p>

# N.º 05 · Tablero SROI

**Estado:** ● En operación · **Pilar:** Gestión institucional · **Versión:** 1.0 · **Corte de datos:** 9 de octubre de 2026 (panel de seguimiento) y 4 de diciembre de 2026 (revisión)

**Fecha de corte de datos: 7 de diciembre de 2026 (hoja de estadística del equipo)**

> El Tablero SROI pone en un solo informe el costo y el uso de cada recurso, año por año, como base para valorar el retorno social de la inversión de la biblioteca.

**Ficha técnica completa:** [Google Docs](https://docs.google.com/document/d/1ermUmBkErbYgd1n7f4aAujtP0gOY0asQ87sz7IHNSQE/preview) · **Réplica interactiva:** [abrir](https://biblionova283-boop.github.io/institutional-management/tablero-sroi/demo/?lang=es)

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 1. Identificación de la iniciativa

| Campo | Información |
| --- | --- |
| Nombre | Tablero SROI: costos por recurso y año para estimar el retorno social de la inversión. |
| Institución y unidad | Institución de Educación Superior - Área de Biblioteca. |
| Pilar en BiblioNova | Gestión institucional. |
| Estado | En operación según el panel (9 de octubre de 2026). Informe público abierto el 3 de diciembre de 2026. |
| Público | Dirección de biblioteca, decanaturas y áreas administrativas. |
| Equipo | Equipo de Bibliotecas. |
| Contacto | biblionova283@gmail.com |

## 2. Problema y oportunidad

Una biblioteca invierte cada año en bases de datos, libros y revistas, pero convertir ese gasto y el uso de los recursos en una valoración del retorno que recibe la institución no es una tarea trivial.

La oportunidad es reunir costos y uso por recurso y por año en un tablero que permita decidir qué mantener y mostrar el valor social de la biblioteca.

El método de valoración y los supuestos no están documentados; figuran en la sección 9.

## 3. Solución e innovación

El tablero es un informe de Looker Studio con una página principal y una pestaña «SROI». Muestra el histórico de uso por recurso de 2020 a 2026 y dos tablas de costos por año, en dos monedas, como base para estimar el retorno social de la inversión.

**Qué lo diferencia**

- Costos y uso en un mismo lugar, por recurso y por año.
- Serie de siete años (2020 a 2026) en dos monedas.
- Pensado para convertir datos de uso en decisiones y en evidencia del valor social de la biblioteca.

**En una frase:** El Tablero SROI pone en un solo informe el costo y el uso de cada recurso, año por año, como base para valorar el retorno social de la inversión de la biblioteca.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 4. Funcionamiento y soporte tecnológico

Una persona autorizada abre el informe, consulta el histórico de uso y las tablas de costos, y las filtra por recurso y año para comparar inversión y uso.

| Componente | Función | Soporte |
| --- | --- | --- |
| Histórico de uso por recurso | Uso de 2020 a 2026. | Informe de Looker Studio. |
| Tabla de costos en pesos | Costo por recurso y año; el contador marca 97 filas. | Informe de Looker Studio. |
| Tabla de costos en dólares | Costo por recurso y año en otra moneda. | Informe de Looker Studio. |
| Pestaña «SROI» | Prevista para el cálculo del retorno. | No revisada. |

## 5. Resultados y cifras disponibles

| Dato | Valor | Fecha y fuente | Cómo leerlo |
| --- | --- | --- | --- |
| Años cubiertos | 7 | 3 de diciembre de 2026. Informe público. | 2020 a 2026. |
| Filas en la tabla en pesos | 97 | 3 de diciembre de 2026. | Contador de la tabla; no se leyeron todas. |
| Cálculos de retorno vistos | 0 | 3 de diciembre de 2026. | No se vio un cálculo en la página leída. |
| Estado en el panel | En operación | 9 de octubre de 2026. Panel de seguimiento de la biblioteca. | Con enlace publicado. |
| Proveedores mapeados | 97 (dato por confirmar) | Sin periodo informado. Reportado en la hoja de estadística del equipo, corte 7 de diciembre de 2026. | La celda de la hoja dice «97 Proveedores mapeados 147 recursos medidos»; se lee así, pero es ambigua: dato por confirmar. |
| Recursos medidos | 147 (dato por confirmar) | Sin periodo informado. Misma fuente. | Misma celda ambigua: dato por confirmar. |
| Solicitudes realizadas | Sin dato | 7 de diciembre de 2026. Hoja de estadística del equipo. | La hoja no trae cifra. |

No se publican importes. En la lectura se observaron valores repetidos en la columna de 2021 y un encabezado de año duplicado en la tabla en dólares; se listan en la sección 9. Un tablero de costos no es todavía un cálculo de retorno.

## 6. Impacto en estudiantes, docentes y gestión

| Grupo | Impacto esperado | Evidencia hasta hoy |
| --- | --- | --- |
| Estudiantes | Indirecto: decisiones de suscripción mejor informadas. | Ninguna medición. |
| Docentes | Indirecto: continuidad de los recursos más usados en su área. | Ninguna medición. |
| Gestión | Comparar costo y uso por recurso para decidir renovaciones y justificar la inversión. | Informe con siete años de costos y uso; sin cálculo de retorno. |

El impacto en gestión es una expectativa de diseño. Se confirmará cuando exista un método de retorno documentado y decisiones tomadas con él.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 7. Implementación, dificultades y continuidad

| Hito | Fecha | Estado |
| --- | --- | --- |
| Registro en el panel de seguimiento | 9 de octubre de 2026 | En operación, con enlace publicado. |
| Lectura del informe público | 3 de diciembre de 2026 | Realizada. |

**Dificultades**

- No se vio el cálculo de retorno ni su método.
- Existen dos identificadores de informe distintos; no se sabe cuál es el vigente.
- Valores repetidos y un encabezado de año duplicado por validar.

**Continuidad**

- Próximos pasos: documentar método, supuestos y periodo del SROI; corregir los valores repetidos y el encabezado; definir la fuente de datos y quién lo mantiene.
- Sostenibilidad: automatizar la actualización anual de costos y uso.
- Ampliación: sumar indicadores de valor social y comparación entre recursos.
- Réplica: la estructura de costos y uso por recurso puede reutilizarse en otras bibliotecas.

## 8. Evidencias para la postulación

| Cód. | Evidencia | Qué respalda | Acceso |
| --- | --- | --- | --- |
| E01 | Informe público de Looker Studio, abierto el 3 de diciembre de 2026. | Costos por recurso y año en dos monedas. | Público. |
|  | Registro del panel de seguimiento, 9 de octubre de 2026. | Estado de la iniciativa. | Interno. |

## 9. Datos pendientes de validación

- Fuente de datos del informe y responsable de su mantenimiento.
- Método SROI, supuestos y periodo; revisión de la pestaña «SROI».
- Validación de los valores repetidos y del encabezado de año duplicado.
- Confirmar la celda de la hoja «97 Proveedores mapeados 147 recursos medidos» y su periodo (sin periodo informado).
- Cuál de los dos identificadores de informe es el vigente.
- Código de la ficha, fecha de inicio, responsables, presupuesto y métricas de finalización.

<p align="center"><img src="../assets/divider.svg" alt="" width="100%"></p>

## 10. Narrativa de innovación para WURI

Las bibliotecas suelen saber cuánto cuestan sus recursos, pero rara vez muestran qué retorno devuelven a la institución. El Tablero SROI es el primer paso: poner costo y uso por recurso, año por año, en un mismo informe.

La innovación está en orientar el tablero hacia el retorno social de la inversión, no solo hacia el gasto, para que la biblioteca pueda justificar sus decisiones con datos.

Hoy el tablero está en operación con siete años de costos y uso. El cálculo de retorno aún no se ha visto ni documentado, y la ficha lo declara abiertamente.

---

Todo lo que figura arriba procede de la ficha técnica vigente; lo marcado como pendiente no está verificado.
