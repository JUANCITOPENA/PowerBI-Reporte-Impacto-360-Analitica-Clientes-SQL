![Portada Reporte Impacto 360](recursos/portada_impacto_360.png)

# 📊 Reporte Impacto 360 — Analítica de Clientes, Pareto ABC, Logística & Rentabilidad

[![Power BI](https://img.shields.io/badge/Power%20BI-PBIP%20%7C%20PBIR%20%7C%20TMDL-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)]() [![SQL Server](https://img.shields.io/badge/SQL%20Server-Star%20Schema%20%26%20Views-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)]() [![DAX](https://img.shields.io/badge/DAX-96%20Medidas%20Enterprise-2563EB?style=for-the-badge)]() [![Zero-Frown](https://img.shields.io/badge/Quality%20Gate-100%25%20Zero--Frown-10B981?style=for-the-badge)]()

> **Manual Técnico y Tutorial End-to-End** • Diseñado y desarrollado por **Ing. Juancito Peña Vizcaíno** (`@JuancitoDevV`).

---

## 🧭 Índice del Manual

1. [Introducción y Planteamiento del Problema](#-1-introducción-y-planteamiento-del-problema)
2. [Solución Arquitectónica e Impacto en el Negocio](#-2-solución-arquitectónica-e-impacto-en-el-negocio)
3. [Capa de Datos en SQL Server (Diagrama ERD y Vistas)](#-3-capa-de-datos-en-sql-server-diagrama-erd-y-vistas)
4. [Catálogo Completo de las 96 Medidas DAX](#-4-catálogo-completo-de-las-96-medidas-dax)
5. [Guía de Visuales, Menú Interactivo, Slicers y Vista Móvil](#-5-guía-de-visuales-menú-interactivo-slicers-y-vista-móvil)
6. [Recorrido Completo por las 6 Páginas del Dashboard](#-6-recorrido-completo-por-las-6-páginas-del-dashboard)
7. [Los 11 Report Page Tooltips de Storytelling (HTML + SVG)](#-7-los-11-report-page-tooltips-de-storytelling-html--svg)
8. [Cómo Ejecutar el Proyecto Paso a Paso](#-8-cómo-ejecutar-el-proyecto-paso-a-paso)
9. [Conclusión y Autoría Oficial](#-9-conclusión-y-autoría-oficial)

---

## 🎯 1. Introducción y Planteamiento del Problema

Las organizaciones comerciales modernas enfrentan un reto crítico: **tienen datos dispersos de ventas, clientes, entregas e inventario, pero carecen de una visión unificada 360°** que permita responder en segundos:
- **¿Qué clientes generan el 80% de los ingresos (Pareto ABC) y quiénes están en riesgo o nunca han comprado?**
- **¿Qué segmentos (`Enterprise`, `Corporativo`, `Gobierno`, `PyME`, `Retail`) tienen mayor frecuencia y ticket promedio?**
- **¿Dónde se concentra la erosión de margen por descuentos excesivos o incidencias logísticas (cancelados, devueltos, averiados)?**
- **¿Qué productos están en stock crítico (`<20` unidades) poniendo en riesgo la facturación?**

---

## 🏗️ 2. Solución Arquitectónica e Impacto en el Negocio

**Reporte Impacto 360** resuelve este desafío mediante una arquitectura **End-to-End** lista para producción:
- **Base de Datos Relacional en SQL Server (`VentasAnalitica360`):** Esquema en Estrella (Kimball) con 4 dimensiones, 1 tabla de hechos (`5,200` ventas, `2,000` clientes, `2024–2026`) y **2 vistas analíticas optimizadas** (`vw_ReporteImpacto360` y `vw_Clientes360_ABC`).
- **Modelo Semántico Modular (PBIP / TMDL):** `4` tablas, `96` medidas DAX protegidas con `COALESCE(..., 0)` y formateo `RD$`.
- **Experiencia Ejecutiva PBIR:** `6` páginas principales (`1280×720`) + `11` Report Page Tooltips (`460×340` y `520×380`) + **Vista Móvil (`324px`)** para las 6 páginas.

### 💼 Valor que aporta a la organización
| Área | Decisión habilitada | Impacto directo |
|---|---|---|
| **Dirección General** | Visibilidad instantánea de Ingresos, Utilidad, Margen y YoY | Decisiones basadas en datos en <10 segundos |
| **Comercial / CRM** | Segmentación RFM + Pareto ABC + rescate de 100 clientes sin compras | Mayor retención y foco en el 33% de clientes que genera el 80% |
| **Logística y Operaciones** | Control de SLA por ciudad/vendedor e impacto económico de incidencias | Reducción de pérdidas por cancelaciones y devoluciones |
| **Compras e Inventario** | Alertas semafóricas de stock (`<20` crítico) y elasticidad de descuentos | Cero quiebres de stock y protección del margen neto |

---

## 🗄️ 3. Capa de Datos en SQL Server (Diagrama ERD y Vistas)

El script completo y autocontenido se encuentra en [`sql/VentasAnalitica360_Completo_360.sql`](sql/VentasAnalitica360_Completo_360.sql).

### 📐 Diagrama del Modelo Relacional (Star Schema)
![Diagrama SQL Server VentasAnalitica360](recursos/diagrama_sql_ventas_analitica_360.png)

### 🔍 Vistas Analíticas Clave
1. **`dbo.vw_ReporteImpacto360` (`5,200` filas):** Consolida `Fact_Ventas` con `Dim_Clientes`, `Dim_Productos`, `Dim_Vendedores` (incluyendo jerarquía de `Supervisor`) y `Dim_Tiempo`, calculando `VentaNeta`, `CostoTotal` y `UtilidadNeta` con diferenciación realista por segmento (`Enterprise`, `Corporativo`, `Gobierno`, `PyME`, `Retail`).
2. **`dbo.vw_Clientes360_ABC` (`2,000` filas):** Parte de `Dim_Clientes` con `LEFT JOIN Fact_Ventas` para incluir tanto a los clientes vitales como a los **100 clientes que nunca han comprado (`0` pedidos)**. Calcula `PctAcumuladoPareto`, `SegmentoABC` (`A - Vitales 80%`, `B - Intermedios 15%`, `C - Cola Larga 5%`, `D - Sin Compras 0%`), `AntiguedadDias`, `DiasRecencia` y `EstatusActividad`.

### 📊 Vista Ilustrada de los Datos Reales
![Auditoría Visual de Datos SQL Server](recursos/datos_vistas_sql_preview.png)

---

## 📐 4. Catálogo Completo de las 96 Medidas DAX

Todas las medidas están organizadas en `_Medidas.tmdl` dentro de **9 carpetas de presentación**, con protección `COALESCE(..., 0)` y formato `RD$`:


### 📂 `01. Finanzas` (10 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `Ingresos Netos` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 2 | `Costo Total` | Totaliza el costo directo de los productos vendidos para auditar márgenes. | Comparar contra Ingresos Netos en análisis de rentabilidad. |
| 3 | `Utilidad Neta` | Mide la ganancia neta real (`VentaNeta - CostoTotal`) generada por la operación. | Clave para priorizar clientes VIP y productos más rentables. |
| 4 | `Margen Neto %` | Evalúa la rentabilidad porcentual (`Utilidad / Ingresos`) para controlar erosión de precios. | Usar en gráficos combinados (línea) y tarjetas de salud financiera. |
| 5 | `Descuento Promedio %` | Controla el nivel de descuento otorgado en campañas y negociaciones. | Cruzar contra Margen Neto % para medir elasticidad de pricing. |
| 6 | `Pedidos Totales` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 7 | `Unidades Vendidas` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 8 | `Ingresos Netos RD$` | Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`. | Ideal para tablas ejecutivas, etiquetas de datos y tarjetas. |
| 9 | `Costo Total RD$` | Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`. | Ideal para tablas ejecutivas, etiquetas de datos y tarjetas. |
| 10 | `Utilidad Neta RD$` | Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`. | Ideal para tablas ejecutivas, etiquetas de datos y tarjetas. |

### 📂 `02. Tiempo` (10 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `Ingresos AA` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 2 | `Var Ingresos YoY %` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 3 | `Utilidad AA` | Mide la ganancia neta real (`VentaNeta - CostoTotal`) generada por la operación. | Clave para priorizar clientes VIP y productos más rentables. |
| 4 | `Var Utilidad YoY %` | Mide la ganancia neta real (`VentaNeta - CostoTotal`) generada por la operación. | Clave para priorizar clientes VIP y productos más rentables. |
| 5 | `Margen AA %` | Evalúa la rentabilidad porcentual (`Utilidad / Ingresos`) para controlar erosión de precios. | Usar en gráficos combinados (línea) y tarjetas de salud financiera. |
| 6 | `Var Margen YoY pts` | Evalúa la rentabilidad porcentual (`Utilidad / Ingresos`) para controlar erosión de precios. | Usar en gráficos combinados (línea) y tarjetas de salud financiera. |
| 7 | `Descuento AA %` | Controla el nivel de descuento otorgado en campañas y negociaciones. | Cruzar contra Margen Neto % para medir elasticidad de pricing. |
| 8 | `Var Descuento YoY pts` | Controla el nivel de descuento otorgado en campañas y negociaciones. | Cruzar contra Margen Neto % para medir elasticidad de pricing. |
| 9 | `Unidades AA` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 10 | `Var Unidades YoY %` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |

### 📂 `03. Clientes` (9 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `Clientes Activos` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 2 | `Clientes Recurrentes` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 3 | `Tasa Recurrencia %` | Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual. | Usar en KPIs de control, líneas de tendencia y semáforos SLA. |
| 4 | `Ticket Promedio Cliente` | Mide el valor promedio y la recurrencia de compra por cliente o pedido. | Ejes principales de la Matriz RFM para segmentación comercial. |
| 5 | `Frecuencia Promedio` | Mide el valor promedio y la recurrencia de compra por cliente o pedido. | Ejes principales de la Matriz RFM para segmentación comercial. |
| 6 | `Ventas con Campaña` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 7 | `Participacion Campaña %` | Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual. | Usar en KPIs de control, líneas de tendencia y semáforos SLA. |
| 8 | `Clientes Sin Asignar` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 9 | `Pct Sin Asignar %` | Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual. | Usar en KPIs de control, líneas de tendencia y semáforos SLA. |

### 📂 `04. Logística` (11 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `Pedidos Entregados` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 2 | `Tasa Entrega Exitosa %` | Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual. | Usar en KPIs de control, líneas de tendencia y semáforos SLA. |
| 3 | `Pedidos Cancelados` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 4 | `Impacto Cancelados` | Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco. | Integrada en los visuales ejecutivos y tooltips del modelo. |
| 5 | `Pedidos Devueltos` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 6 | `Impacto Devueltos` | Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco. | Integrada en los visuales ejecutivos y tooltips del modelo. |
| 7 | `Pedidos Averiados` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 8 | `Impacto Averiados` | Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco. | Integrada en los visuales ejecutivos y tooltips del modelo. |
| 9 | `Venta Perdida` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 10 | `Ventas a Crédito` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 11 | `Participacion Crédito %` | Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual. | Usar en KPIs de control, líneas de tendencia y semáforos SLA. |

### 📂 `05. Inventario` (5 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `Stock Actual Total` | Monitorea la disponibilidad actual de inventario para prevenir quiebres. | Cruzar con rotación de ventas para alertas de reposición. |
| 2 | `Productos Stock Critico` | Monitorea la disponibilidad actual de inventario para prevenir quiebres. | Cruzar con rotación de ventas para alertas de reposición. |
| 3 | `SKUs Activos` | Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco. | Integrada en los visuales ejecutivos y tooltips del modelo. |
| 4 | `Producto Estrella Nombre` | Métrica analítica protegida con `COALESCE(..., 0)` para evitar valores en blanco. | Integrada en los visuales ejecutivos y tooltips del modelo. |
| 5 | `Producto Estrella Ventas` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |

### 📂 `06. Semáforos` (4 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `Semaforo Margen Zona` | Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio. | Se agrega como última columna en tablas/matrices para lectura instantánea. |
| 2 | `Semaforo Fidelidad Cliente` | Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio. | Se agrega como última columna en tablas/matrices para lectura instantánea. |
| 3 | `Semaforo Cumplimiento Vendedor` | Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio. | Se agrega como última columna en tablas/matrices para lectura instantánea. |
| 4 | `Semaforo Stock Producto` | Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio. | Se agrega como última columna en tablas/matrices para lectura instantánea. |

### 📂 `07. KPIs HTML P1` (5 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `HTML KPI P1 1 Ingresos Netos` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 2 | `HTML KPI P1 2 Utilidad Neta` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 3 | `HTML KPI P1 3 Margen Neto` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 4 | `HTML KPI P1 4 Descuento Promedio` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 5 | `HTML KPI P1 5 Pedidos Totales` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |

### 📂 `07. Tooltips Storytelling` (11 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `HTML Tooltip 01 Evolucion Mensual` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 2 | `HTML Tooltip 02 Categoria Rentabilidad` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 3 | `HTML Tooltip 03 Segmento Cliente RFM` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 4 | `HTML Tooltip 04 Zona Supervision` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 5 | `HTML Tooltip 05 Campanas Descuento` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 6 | `HTML Tooltip 06 Cliente VIP Cartera` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 7 | `HTML Tooltip 07 Logistica Ciudad` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 8 | `HTML Tooltip 08 Cobranza Pago` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 9 | `HTML Tooltip 09 Incidencias Tendencia` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 10 | `HTML Tooltip 10 Producto Inventario` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |
| 11 | `HTML Tooltip 11 Clientes ABC Ejecutivo` | Tooltip narrativo con KPIs grandes, gráficos SVG multi-elemento y recomendación de negocio. | Se vincula a una página oculta tipo `Tooltip` y a los gráficos del dashboard. |

### 📂 `08. Clientes ABC` (15 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `ABC Total Cartera` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 2 | `ABC Clientes Clase A` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 3 | `ABC Clientes Sin Compras` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 4 | `ABC Tasa Retencion %` | Indicador relativo (%) que mide desempeño, cumplimiento o crecimiento interanual. | Usar en KPIs de control, líneas de tendencia y semáforos SLA. |
| 5 | `ABC Antiguedad Prom Dias` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 6 | `ABC Ingresos Netos` | Cuantifica la facturación neta después de descuentos aplicados. | Base para comparativas YoY, Pareto ABC y participación por segmento. |
| 7 | `ABC Ingresos Netos RD$` | Versión formateada en moneda dominicana (`RD$ #,##0`) protegida con `COALESCE`. | Ideal para tablas ejecutivas, etiquetas de datos y tarjetas. |
| 8 | `ABC Pedidos Totales` | Cuantifica el volumen operativo de transacciones o unidades despachadas. | Usar en evolución temporal, logística y frecuencia de compra. |
| 9 | `ABC Recencia Prom Dias` | Indicador de ciclo de vida, Pareto ABC (80/20) y retención de cartera de clientes. | Usar en la Página #5 (`Clientes ABC & Pareto`) para estrategias CRM. |
| 10 | `ABC Semaforo Cartera` | Indicador condicional con emojis (`🟢/🟡/🔴`) según umbrales de negocio. | Se agrega como última columna en tablas/matrices para lectura instantánea. |
| 11 | `HTML KPI P5 1 Total Cartera` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 12 | `HTML KPI P5 2 Clase A Pareto` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 13 | `HTML KPI P5 3 Tasa Retencion` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 14 | `HTML KPI P5 4 Sin Compras` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 15 | `HTML KPI P5 5 Antiguedad Prom` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |

### 📂 `08. KPIs HTML P2` (5 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `HTML KPI P2 1 Clientes Activos` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 2 | `HTML KPI P2 2 Tasa Recurrencia` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 3 | `HTML KPI P2 3 Ticket Promedio` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 4 | `HTML KPI P2 4 Impacto Campañas` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 5 | `HTML KPI P2 5 Sin Asignar` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |

### 📂 `09. Autor y Footer` (1 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `HTML Pagina Autor Oficial` | Tarjeta canónica de autoría con foto oficial, biografía, 13 logos SVG de stack y footer. | Se renderiza en la Página #6 (`Acerca del Autor`) vía `HTML Content`. |

### 📂 `09. KPIs HTML P3` (5 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `HTML KPI P3 1 Entrega Exitosa` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 2 | `HTML KPI P3 2 Pedidos Cancelados` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 3 | `HTML KPI P3 3 Pedidos Devueltos` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 4 | `HTML KPI P3 4 Producto Averiado` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 5 | `HTML KPI P3 5 Ventas Credito` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |

### 📂 `10. KPIs HTML P4` (5 medidas)

| # | Medida DAX | Intención y qué logra | Cómo aplicarla |
|---:|---|---|---|
| 1 | `HTML KPI P4 1 Unidades Vendidas` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 2 | `HTML KPI P4 2 Costo Total` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 3 | `HTML KPI P4 3 Producto Estrella` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 4 | `HTML KPI P4 4 Stock Actual Total` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |
| 5 | `HTML KPI P4 5 Stock Critico` | Tarjeta KPI ejecutiva en HTML/CSS con semáforo e indicador visual. | Se asigna al visual `HTML Content` en la fila superior de KPIs. |

---

## 🎨 5. Guía de Visuales, Menú Interactivo, Slicers y Vista Móvil

1. **Menú Lateral Interactivo (`nav_sidebar`):** Implementado con el visual nativo `pageNavigator` en las 6 páginas con bordes semi redondeados (`roundEdge: 12L`), iconos alusivos por página y estados dinámicos (`default`, `hover` con borde `#38BDF8`, `press` y `selected` `#2563EB`).
2. **Segmentadores Sincronizados (`syncGroup`):** Los 20+ slicers cuentan con tamaño uniforme (`10pt`, `height: 67.5`), selección múltiple, casilla **"Seleccionar todo"**, búsqueda integrada (`selfFilterEnabled`) en listas largas y sincronización automática (`Sync_Anio`, `Sync_TipoCliente`, `Sync_Zona`, `Sync_Ciudad`).
3. **KPI Cards en `HTML Content` + DAX:** 25 tarjetas HTML de alta densidad con borde superior de acento, tipografía `20px` y badges comparativos.
4. **Vista Móvil (`mobile.json`):** Configurada para las **6 páginas principales** en lienzo oficial de `324px` (grilla `2+2+1` para slicers y KPIs, y gráficos apilados a ancho completo `308px`).

---

## 🖥️ 6. Recorrido Completo por las 6 Páginas del Dashboard

### 1️⃣ Resumen Ejecutivo (`📊 Resumen Ejecutivo`)
Consolida la salud financiera global: evolución mensual de Ingresos vs Utilidad, rentabilidad por categoría, participación por tipo de cliente (Donut con valor central nativo) y matriz de desempeño por Zona/Supervisor.
![Página 1 Resumen Ejecutivo](recursos/p1_resumen_ejecutivo.png)

### 2️⃣ Analítica de Clientes (`👥 Analítica de Clientes`)
Profundiza en el comportamiento de la cartera: **Matriz RFM** con 5 segmentos claramente diferenciados en sus 4 cuadrantes, efectividad de campañas por nivel de descuento, Top 10 Clientes por Utilidad y tabla detallada con semáforo de fidelidad (`VIP`, `Frecuente`, `Ocasional`, `Riesgo`).
![Página 2 Analítica de Clientes](recursos/p2_analitica_clientes.png)

### 3️⃣ Logística y Entregas (`🚚 Logística y Entregas`)
Audita el nivel de servicio (SLA): distribución 100% apilada de entregas por ciudad, facturación por condición y método de pago, tendencia mensual de incidencias y cumplimiento por vendedor.
![Página 3 Logística y Entregas](recursos/p3_logistica_entregas.png)

### 4️⃣ Productos y Rentabilidad (`💎 Productos y Rentabilidad`)
Optimiza el catálogo e inventario: Top 10 Productos por Utilidad y Margen, elasticidad precio-descuento, Treemap de stock por categoría y matriz de control de inventario con semáforo (`<20` Crítico, `20–45` Alerta, `>45` Óptimo).
![Página 4 Productos y Rentabilidad](recursos/p4_productos_rentabilidad.png)

### 5️⃣ Clientes ABC & Pareto (`🎯 Clientes ABC & Pareto`)
Conectada a `dbo.vw_Clientes360_ABC`, revela el **Principio de Pareto 80/20** (`665` clientes Clase A generan `RD$ 1,032.4M`), el estatus de retención y actividad, la relación antigüedad vs ingresos y el listado accionable de los **100 clientes sin compras**.
![Página 5 Clientes ABC y Pareto](recursos/p5_clientes_abc_pareto.png)

### 6️⃣ Acerca del Autor (`👨‍💻 Acerca del Autor`)
Presentación institucional del **Ing. Juancito Peña Vizcaíno** con foto oficial, badges de rol, biografía completa, **13 logos oficiales en SVG** del ecosistema tecnológico y zona inferior reservada para enlaces de redes sociales.
![Página 6 Acerca del Autor](recursos/p6_acerca_del_autor.png)

---

## 💡 7. Los 11 Report Page Tooltips de Storytelling (HTML + SVG)

Cada gráfico y tabla del dashboard dispara un **Tooltip Ejecutivo personalizado** (`460×340` en páginas 1–4 y **`520×380`** en Página #5) que combina 3–4 KPIs grandes, gráficos SVG multi-elemento (Donuts, Gauges, Mini-Matriz RFM, Barras apiladas, Columnas y Termómetros de Stock), semáforos condicionales y una **recomendación accionable de negocio**.

| # | Tooltip | Gráfico SVG Integrado | Visuales Vinculados |
|---:|---|---|---|
| 1 | `tt_01_evolucion_mensual` | Barras comparativas Ingresos vs Costos vs Utilidad | `p1_evolucion_mensual` |
| 2 | `tt_02_categoria_rentabilidad` | Donut Participación % + Barras Margen vs Meta 30% | `p1_ingresos_categoria`, `p4_stock_categoria` |
| 3 | `tt_03_segmento_cliente` | Mini Matriz de 4 Cuadrantes RFM con posición dinámica | `p1_participacion_tipo_cliente`, `p2_matriz_rfm` |
| 4 | `tt_04_zona_supervisor` | Velocímetro (Gauge semicircular) de SLA % | `p1_matriz_zona_supervisor`, `p3_auditoria_vendedores` |
| 5 | `tt_05_campanas_descuento` | Barras comparativas Margen Neto % vs Descuento % | `p2_efectividad_campanas`, `p4_elasticidad_descuento` |
| 6 | `tt_06_cliente_vip_cartera` | Donut de Margen % + Scorecard vs Meta VIP | `p2_top10_clientes`, `p2_detalle_cartera` |
| 7 | `tt_07_logistica_ciudad` | Barra apilada 100% de 4 estatus logísticos | `p3_entregas_ciudad` |
| 8 | `tt_08_cobranza_pago` | Donut de Peso en Facturación % + Ticket Promedio | `p3_condicion_metodo_pago` |
| 9 | `tt_09_incidencias_tendencia` | Gráfico de 3 columnas (Cancelados, Devueltos, Averiados) | `p3_evolucion_incidencias` |
| 10 | `tt_10_producto_inventario` | Termómetro de Stock de 3 zonas con marcador actual | `p4_top10_productos`, `p4_control_inventario` |
| 11 | `tt_11_clientes_abc` | **Resumen Ejecutivo Grande (`520×380`)**: Donut + Balance Pareto | `p5_pareto_abc`, `p5_estatus_retencion`, `p5_antiguedad_recencia`, `p5_detalle_abc` |

### 🖼️ Demos de Tooltips en Acción
![Demo Tooltip RFM](recursos/tooltip_storytelling_demo_1.png)
![Demo Tooltip Ejecutivo Pareto ABC](recursos/tooltip_storytelling_demo_2.png)

---

## 🚀 8. Cómo Ejecutar el Proyecto Paso a Paso

1. **Crear la Base de Datos en SQL Server:**
   Ejecuta [`sql/VentasAnalitica360_Completo_360.sql`](sql/VentasAnalitica360_Completo_360.sql) en SQL Server Management Studio (SSMS) o `sqlcmd` sobre `(localdb)\MSSQLLocalDB`.
2. **Abrir el Proyecto Power BI:**
   Abre [`Reporte_Impacto_360.pbip`](Reporte_Impacto_360.pbip) en **Power BI Desktop** (con soporte PBIP/PBIR habilitado).
3. **Actualizar Datos:**
   Haz clic en **Inicio → Actualizar (Refresh)** para cargar las vistas `dbo.vw_ReporteImpacto360` y `dbo.vw_Clientes360_ABC`.
4. **Explorar Desktop y Móvil:**
   Navega por las 6 páginas desde el menú lateral (`Ctrl + Clic` en Desktop), pasa el cursor sobre los gráficos para activar los 11 tooltips y abre **Ver → Diseño para móviles** para ver el layout `324px`.

---

## 🏛️ 9. Conclusión y Autoría Oficial

**Reporte Impacto 360** demuestra cómo integrar **ingeniería de datos en SQL Server**, **modelado semántico profesional en TMDL/PBIR**, **DAX avanzado** y **storytelling visual con HTML/SVG** en una solución 100% reproducible y orientada a resultados reales de negocio.

---

### 👨‍💻 Desarrollado por: Ing. Juancito Peña Vizcaíno

<p align="left">
  <img src="https://avatars.githubusercontent.com/u/38921558?v=4" width="96" style="border-radius: 50%;" alt="Ing. Juancito Peña Vizcaíno" />
</p>

**Data Analyst** | **Full Stack Dev** | **AI & API Expert** | **Líder I+D+i**

> **Ingeniero en Sistemas y Computación** con Postgrado en **Ingeniería de Software** y Maestría en **Sistemas Mención Gerencial** (*Universidad Dominicana O&M*). Con más de **15 años de trayectoria**, transformo problemas de alta complejidad en soluciones escalables. Enfocado en **I+D+i**, arquitecturas de **IA Generativa (RAG / LLMs)**, agentes autónomos, bases de datos empresariales y Business Intelligence. Docente universitario y creador del canal educativo **@JuancitoDevV**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juancitope%C3%B1a/)
[![YouTube](https://img.shields.io/badge/YouTube-@JuancitoDevV-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@JuancitoDevV)
[![GitHub](https://img.shields.io/badge/GitHub-JUANCITOPENA-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JUANCITOPENA)
[![X](https://img.shields.io/badge/X-@JuancitoPenaV-000000?style=for-the-badge&logo=x&logoColor=white)](https://twitter.com/JuancitoPenaV)
[![Instagram](https://img.shields.io/badge/Instagram-juancito.pena.v-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/juancito.pena.v/)
[![Facebook](https://img.shields.io/badge/Facebook-juancito.p.v-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/juancito.p.v)
[![Email](https://img.shields.io/badge/Email-juancito.pena%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:juancito.pena@gmail.com)

---
*© 2026 Ing. Juancito Peña Vizcaíno • Todos los derechos reservados.*
